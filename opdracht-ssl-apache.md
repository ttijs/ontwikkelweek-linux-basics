# Opdracht: Je Apache-webserver beveiligen met een SSL-certificaat

**Opleiding:** Software Developer / Webdeveloper – mbo niveau 4
**Onderwerp:** Linux basics – Apache, HTTPS en SSL/TLS
**Geschatte tijd:** 2 à 3 uur
**Werkvorm:** individueel

---

## Inleiding

In de vorige opdracht heb je op je Linux-machine een Apache-webserver geïnstalleerd en een eigen lokale voorbeeldwebsite gemaakt die bereikbaar is via **`http://mijnwebsite.local`**.

Die website werkt, maar alle verkeer tussen browser en server gaat **onversleuteld** over het netwerk. Iedereen die meekijkt, kan wachtwoorden, formulierdata en cookies lezen. Daarom gebruikt vrijwel elke website tegenwoordig **HTTPS**: HTTP met een versleutelde verbinding (TLS, vaak nog "SSL" genoemd).

In deze opdracht zorg je ervoor dat jouw website bereikbaar wordt via **`https://mijnwebsite.local`**. Je maakt zelf een SSL-certificaat aan, stelt Apache in om dat certificaat te gebruiken en stuurt bezoekers van HTTP automatisch door naar HTTPS.

> **Let op:** een domein dat eindigt op `.local` bestaat niet op internet. Je kunt hiervoor dus geen certificaat krijgen bij een officiële certificaatautoriteit zoals Let's Encrypt. Je maakt daarom een **self-signed certificaat**: een certificaat dat je zelf ondertekent. Voor ontwikkelen en testen is dat prima; voor een echte, publieke website gebruik je een certificaat van een erkende autoriteit.

---

## Leerdoelen

Na deze opdracht kun je:

1. uitleggen wat HTTPS, TLS/SSL en een certificaat zijn en waarom ze nodig zijn;
2. met `openssl` een privésleutel en een self-signed certificaat aanmaken;
3. de SSL-module van Apache inschakelen;
4. een Apache virtual host configureren die luistert op poort 443 (HTTPS);
5. HTTP-verkeer (poort 80) automatisch doorsturen naar HTTPS;
6. je configuratie controleren en testen met `apache2ctl`, `curl` en `openssl`;
7. problemen opsporen met behulp van de Apache-logbestanden.

---

## Voorkennis en benodigdheden

- De vorige opdracht is af: `http://mijnwebsite.local` toont jouw eigen voorbeeldpagina.
- Een Linux-machine (Ubuntu/Debian) met Apache2, bijvoorbeeld in een virtuele machine of WSL.
- Een gebruiker met `sudo`-rechten.
- Een browser (Firefox of Chrome).

In deze opdracht gaan we uit van de volgende situatie uit de vorige opdracht. Wijkt jouw situatie af? Pas de paden dan aan.

| Onderdeel | Waarde |
|---|---|
| Domeinnaam | `mijnwebsite.local` |
| Map met websitebestanden (DocumentRoot) | `/var/www/mijnwebsite.local` |
| Apache-configuratiebestand | `/etc/apache2/sites-available/mijnwebsite.local.conf` |
| Regel in `/etc/hosts` | `127.0.0.1   mijnwebsite.local` |

Controleer eerst of je startpunt klopt:

```bash
cat /etc/hosts | grep mijnwebsite
```

```bash
curl http://mijnwebsite.local
```

Je moet de HTML van je eigen voorbeeldpagina terugzien. Werkt dit niet? Maak dan eerst de vorige opdracht af.

---

## Deel 1 – Theorie (beantwoord in je verslag)

Zoek de antwoorden op en beantwoord de vragen **in je eigen woorden**.

1. Wat is het verschil tussen HTTP en HTTPS? Op welke poort draait elk standaard?
2. Wat is het verschil tussen SSL en TLS? Welke versie van TLS is op dit moment de nieuwste?
3. Een certificaat werkt met een **publieke sleutel** en een **privésleutel**. Leg uit welke van de twee je nooit mag delen, en waarom.
4. Wat is een **certificaatautoriteit (CA)**? Noem twee voorbeelden.
5. Wat is een **self-signed certificaat**, en waarom geeft je browser daar een waarschuwing bij?
6. Waarom kun je voor `mijnwebsite.local` geen gratis certificaat van Let's Encrypt krijgen?

---

## Deel 2 – De SSL-module van Apache inschakelen

Apache heeft een aparte module nodig voor HTTPS: `mod_ssl`. Schakel die in, samen met `mod_headers` (die gebruik je later voor extra beveiliging):

```bash
sudo a2enmod ssl
```

```bash
sudo a2enmod headers
```

```bash
sudo systemctl restart apache2
```

Controleer of Apache nu ook luistert op poort 443:

```bash
sudo ss -tlnp | grep apache2
```

> **Vraag 7:** Welke poorten zie je in de uitvoer? Maak een screenshot.

---

## Deel 3 – Een privésleutel en certificaat aanmaken

Je maakt met `openssl` in één commando een privésleutel én een self-signed certificaat aan dat 365 dagen geldig is:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/mijnwebsite.local.key \
  -out /etc/ssl/certs/mijnwebsite.local.crt \
  -subj "/C=NL/ST=Utrecht/L=Utrecht/O=Mijn Opleiding/CN=mijnwebsite.local" \
  -addext "subjectAltName=DNS:mijnwebsite.local,DNS:www.mijnwebsite.local"
```

Uitleg van de onderdelen:

| Onderdeel | Betekenis |
|---|---|
| `req -x509` | maak direct een certificaat (in plaats van alleen een aanvraag) |
| `-nodes` | zet geen wachtwoord op de sleutel, zodat Apache zonder jouw hulp kan opstarten |
| `-days 365` | het certificaat is één jaar geldig |
| `-newkey rsa:2048` | maak een nieuwe RSA-sleutel van 2048 bits |
| `-keyout` | waar de **privésleutel** wordt opgeslagen |
| `-out` | waar het **certificaat** wordt opgeslagen |
| `-subj` | gegevens over de eigenaar; **CN** (Common Name) is de domeinnaam |
| `-addext "subjectAltName=..."` | de domeinnamen waarvoor het certificaat geldt; moderne browsers kijken alléén hiernaar |

Vervang in `-subj` de plaats en organisatie door je eigen gegevens.

Zorg ervoor dat alleen de beheerder (root) de privésleutel kan lezen:

```bash
sudo chmod 600 /etc/ssl/private/mijnwebsite.local.key
```

Bekijk de inhoud van je certificaat:

```bash
openssl x509 -in /etc/ssl/certs/mijnwebsite.local.crt -noout -subject -issuer -dates -ext subjectAltName
```

> **Vraag 8:** Wat valt je op als je `subject` en `issuer` met elkaar vergelijkt? Leg uit wat dit zegt over het certificaat.
>
> **Vraag 9:** Tot welke datum is je certificaat geldig?
>
> **Vraag 10:** Waarom zet je de rechten van het `.key`-bestand op `600`? Wat betekent `600` precies?

---

## Deel 4 – Apache instellen voor HTTPS

Open het configuratiebestand van je website:

```bash
sudo nano /etc/apache2/sites-available/mijnwebsite.local.conf
```

Pas het bestand aan zodat het er ongeveer zo uitziet. Het bestand bevat straks **twee** virtual hosts: één voor poort 80 (HTTP) en één voor poort 443 (HTTPS).

```apache
# HTTP: stuur alle bezoekers door naar HTTPS
<VirtualHost *:80>
    ServerName mijnwebsite.local
    ServerAlias www.mijnwebsite.local

    Redirect permanent / https://mijnwebsite.local/
</VirtualHost>

# HTTPS: de beveiligde website
<VirtualHost *:443>
    ServerName mijnwebsite.local
    ServerAlias www.mijnwebsite.local
    DocumentRoot /var/www/mijnwebsite.local

    # SSL inschakelen
    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/mijnwebsite.local.crt
    SSLCertificateKeyFile /etc/ssl/private/mijnwebsite.local.key

    # Alleen veilige protocolversies toestaan
    SSLProtocol -all +TLSv1.2 +TLSv1.3

    <Directory /var/www/mijnwebsite.local>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # Aparte logbestanden voor deze website
    ErrorLog  ${APACHE_LOG_DIR}/mijnwebsite.local-error.log
    CustomLog ${APACHE_LOG_DIR}/mijnwebsite.local-access.log combined
</VirtualHost>
```

> **Tip:** Stonden er in je oude bestand al instellingen die je nodig hebt (bijvoorbeeld een andere `DocumentRoot` of extra `<Directory>`-regels)? Neem die dan over in het blok voor poort 443.

Controleer de configuratie op fouten **voordat** je Apache herstart:

```bash
sudo apache2ctl configtest
```

Je moet `Syntax OK` zien. Krijg je een foutmelding? Lees die goed: Apache vertelt in welk bestand en op welke regel het probleem zit.

Zorg dat je site is ingeschakeld en laad de configuratie opnieuw:

```bash
sudo a2ensite mijnwebsite.local.conf
```

```bash
sudo systemctl reload apache2
```

Gebruik je een firewall (`ufw`)? Zet dan ook poort 443 open:

```bash
sudo ufw allow 'Apache Full'
```

> **Vraag 11:** Wat doet de regel `Redirect permanent`? Welke HTTP-statuscode hoort bij een *permanente* doorverwijzing?
>
> **Vraag 12:** Waarom staan oudere versies zoals SSLv3, TLS 1.0 en TLS 1.1 uit?

---

## Deel 5 – Testen

### 5a. Testen met `curl`

Test eerst of HTTP wordt doorgestuurd naar HTTPS:

```bash
curl -I http://mijnwebsite.local
```

Je zou een `301 Moved Permanently` moeten zien met een `Location: https://mijnwebsite.local/`.

Test daarna HTTPS:

```bash
curl https://mijnwebsite.local
```

Je krijgt waarschijnlijk een foutmelding over het certificaat.

> **Vraag 13:** Welke foutmelding geeft `curl`? Leg uit waarom deze melding verschijnt.

Vertel `curl` nu dat het jouw certificaat mag vertrouwen:

```bash
curl --cacert /etc/ssl/certs/mijnwebsite.local.crt https://mijnwebsite.local
```

Nu moet je de HTML van je eigen website zien.

### 5b. Testen met `openssl`

Bekijk welk certificaat en welke TLS-versie de server gebruikt:

```bash
openssl s_client -connect mijnwebsite.local:443 -servername mijnwebsite.local < /dev/null
```

> **Vraag 14:** Welke TLS-versie en welke *cipher* worden gebruikt? (Zoek in de uitvoer naar `Protocol` en `Cipher`.)

### 5c. Testen in de browser

Open `https://mijnwebsite.local` in je browser.

- Je browser toont een waarschuwing zoals *"Uw verbinding is niet privé"* of *"Waarschuwing: potentieel beveiligingsrisico"*. Dat klopt: je browser kent jouw zelfgemaakte certificaat niet.
- Klik op **Geavanceerd** en kies om toch door te gaan.
- Klik op het slotje (of het waarschuwingsicoon) naast de adresbalk en bekijk de certificaatgegevens.

Maak screenshots van:

1. de waarschuwing van de browser;
2. je website via `https://`;
3. de certificaatgegevens in de browser (uitgegeven aan / uitgegeven door / geldigheid).

> **Werk je met een virtuele machine en draait je browser op je eigen computer (bijv. Windows)?** Dan moet `mijnwebsite.local` ook in het hosts-bestand van je eigen computer staan, met het IP-adres van je VM in plaats van `127.0.0.1`. Op Windows is dat `C:\Windows\System32\drivers\etc\hosts` (openen als administrator).

### 5d. Logbestanden bekijken

Bekijk de laatste regels van de logbestanden van je website:

```bash
sudo tail -n 20 /var/log/apache2/mijnwebsite.local-access.log
```

```bash
sudo tail -n 20 /var/log/apache2/mijnwebsite.local-error.log
```

> **Vraag 15:** Zoek in het access-log je eigen bezoek van zojuist op. Welke informatie staat er in één logregel?

---

## Deel 6 – Extra beveiliging met headers

Voeg binnen het `<VirtualHost *:443>`-blok de volgende regels toe:

```apache
    # Browser onthoudt dat deze site alleen via HTTPS bezocht mag worden
    Header always set Strict-Transport-Security "max-age=31536000"

    # Extra beveiligingsheaders
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
```

Test de configuratie, laad Apache opnieuw en controleer of de headers worden meegestuurd:

```bash
sudo apache2ctl configtest
```

```bash
sudo systemctl reload apache2
```

```bash
curl -I --cacert /etc/ssl/certs/mijnwebsite.local.crt https://mijnwebsite.local
```

> **Vraag 16:** Zoek op wat **HSTS** (`Strict-Transport-Security`) doet. Tegen welk soort aanval beschermt het?
>
> **Vraag 17:** Wat doen `X-Content-Type-Options` en `X-Frame-Options`?

---

## Bonusopdrachten (kies er minimaal één)

**Bonus A – Certificaat vertrouwen in je browser**
Zorg ervoor dat je browser **geen waarschuwing** meer geeft voor `https://mijnwebsite.local`. Importeer hiervoor je certificaat (`mijnwebsite.local.crt`) als vertrouwde certificaatautoriteit in je browser of besturingssysteem. Beschrijf in je verslag stap voor stap hoe je dit hebt gedaan.

**Bonus B – Werken met een eigen lokale CA via `mkcert`**
Onderzoek de tool [`mkcert`](https://github.com/FiloSottile/mkcert). Maak hiermee een nieuw certificaat voor `mijnwebsite.local`, vervang het self-signed certificaat in je Apache-configuratie en laat zien dat je browser de site nu zonder waarschuwing opent. Leg uit wat het verschil is met de aanpak uit Deel 3.

**Bonus C – Test je SSL-instellingen**
Installeer en gebruik de tool `testssl.sh` (of `sslscan`) om je server te testen. Welke zwakke punten vindt de tool? Los er minimaal één op.

**Bonus D – Let's Encrypt**
Leg uit (zonder het uit te voeren) hoe je met `certbot` een officieel certificaat zou aanvragen voor een echte website, bijvoorbeeld `www.mijnechtewebsite.nl`. Welke voorwaarden moeten er zijn? Hoe zorg je ervoor dat het certificaat automatisch wordt vernieuwd?

---

## Problemen oplossen

| Probleem | Mogelijke oorzaak en oplossing |
|---|---|
| `apache2ctl configtest` geeft `Invalid command 'SSLEngine'` | `mod_ssl` staat niet aan → `sudo a2enmod ssl` |
| `Invalid command 'Header'` | `mod_headers` staat niet aan → `sudo a2enmod headers` |
| Apache start niet na herstarten | Bekijk `sudo systemctl status apache2` en `sudo journalctl -u apache2 -n 30` |
| `SSLCertificateFile: file ... does not exist` | Controleer het pad en de bestandsnaam van je certificaat (let op typfouten) |
| De standaard Apache-pagina verschijnt in plaats van je eigen site | Controleer `ServerName` en `DocumentRoot`; bekijk alle actieve sites met `sudo apache2ctl -S` |
| Browser kan de site helemaal niet vinden | Controleer het hosts-bestand (zie Deel 5c) en of poort 443 open staat |
| Browser zegt `ERR_CERT_COMMON_NAME_INVALID` | Het certificaat bevat geen `subjectAltName` voor `mijnwebsite.local` → maak het certificaat opnieuw aan (Deel 3) |

---

## Inleveren

Lever één verslag in (PDF of Markdown) met daarin:

1. je antwoorden op **vraag 1 t/m 17**;
2. de inhoud van je volledige configuratiebestand `mijnwebsite.local.conf`;
3. de uitvoer van:
   - `sudo apache2ctl configtest`
   - `curl -I http://mijnwebsite.local`
   - `curl -I --cacert /etc/ssl/certs/mijnwebsite.local.crt https://mijnwebsite.local`
   - `openssl x509 -in /etc/ssl/certs/mijnwebsite.local.crt -noout -subject -issuer -dates`
4. de screenshots uit **Deel 2** en **Deel 5c**;
5. de uitwerking van minimaal **één bonusopdracht**;
6. een korte reflectie (5–10 zinnen): wat ging goed, waar liep je tegenaan en hoe heb je dat opgelost?

> **Lever nooit je privésleutel (`.key`-bestand) in!** Ook niet als screenshot. Een privésleutel deel je met niemand.

---

## Beoordeling

| Criterium | Onvoldoende | Voldoende | Goed |
|---|---|---|---|
| **Theorie** (vraag 1–6) | Antwoorden ontbreken of zijn grotendeels onjuist | Vragen correct beantwoord | Correct, in eigen woorden en met voorbeelden |
| **Certificaat** | Geen certificaat aangemaakt | Certificaat en sleutel aangemaakt | Daarnaast correcte bestandsrechten en `subjectAltName`; kan uitleggen wat er in het certificaat staat |
| **Apache-configuratie** | Site niet bereikbaar via HTTPS | Site bereikbaar via `https://mijnwebsite.local` | Daarnaast HTTP→HTTPS-redirect, alleen TLS 1.2/1.3 en beveiligingsheaders |
| **Testen** | Geen of onvolledige testuitvoer | Testuitvoer van `curl`, `openssl` en browser aanwezig | Daarnaast logbestanden gebruikt en resultaten goed uitgelegd |
| **Bonus** | Geen bonus | Eén bonus uitgevoerd | Eén of meer bonussen goed uitgevoerd en uitgelegd |
| **Verslag en reflectie** | Onvolledig of onduidelijk | Compleet en verzorgd | Compleet, verzorgd en met een kritische reflectie |

Voor een voldoende moet je website aantoonbaar bereikbaar zijn via **`https://mijnwebsite.local`**.

---

*Succes! Een website zonder HTTPS wordt tegenwoordig door browsers als "Niet veilig" gemarkeerd. Met deze opdracht heb je de basis in handen om dat bij jouw websites te voorkomen.*
