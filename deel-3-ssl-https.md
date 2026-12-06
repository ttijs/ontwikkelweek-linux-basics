# Linux basics & CLI – deel 3: je website beveiligen met SSL / HTTPS (2 uur)

**Doel:** studenten begrijpen wat HTTPS en een SSL-certificaat zijn en kunnen de Apache-webserver in hun Docker-container zo instellen dat `mijnwebsite.local` bereikbaar is via **https://mijnwebsite.local**.

**Voorkennis:** je hebt **deel 1 (Linux basics & CLI)** en **deel 2 (een website op je eigen domeinnaam)** afgerond. Je eigen website `http://mijnwebsite.local` werkt en je hebt een logboek met alle commando's die je daarvoor hebt gebruikt.

## Tijdindeling (aanwijzing)

- Wat is HTTPS? — 15 minuten
- Container klaarmaken (poort 443) — 20 minuten
- SSL-module aanzetten en certificaat maken — 25 minuten
- Apache instellen voor HTTPS en testen — 40 minuten
- Logboek afmaken en inleveren — 20 minuten

## Stappen

### 0) Pak je logboek erbij

> 💡 **Opdracht: houd je logboek bij**
> Ga verder in het logboek van deel 1 en deel 2. Maak een nieuw kopje *"SSL / HTTPS"* en noteer weer alle commando's die je uitvoert, met je opmerkingen en de antwoorden op de vragen uit deze opdracht.

Je hebt je logboek in deze opdracht echt nodig: in stap 2 maak je de container opnieuw aan, en dan ben je je website kwijt. Met je logboek zet je die zo weer terug.

### 1) Wat is HTTPS?

Je website werkt nu via **http://**. Alles wat tussen je browser en de webserver heen en weer gaat (ook wachtwoorden uit een inlogformulier), gaat dan als **leesbare tekst** over het netwerk. Iedereen die meekijkt op het netwerk, bijvoorbeeld op een openbare wifi, kan dat lezen.

Bij **https://** wordt de verbinding **versleuteld**. Daarvoor heeft de webserver een **SSL-certificaat** nodig (de officiële naam van de techniek is tegenwoordig **TLS**, maar iedereen zegt nog SSL). Een certificaat bestaat uit twee delen:

| Onderdeel | Bestand | Geheim? |
|---|---|---|
| **Certificaat** (met de publieke sleutel) | `mijnwebsite.local.crt` | Nee, dit krijgt elke bezoeker te zien |
| **Privésleutel** | `mijnwebsite.local.key` | **Ja!** Deze mag alleen de webserver kennen |

Een echte website krijgt een certificaat van een **certificaatautoriteit (CA)**, bijvoorbeeld het gratis *Let's Encrypt*. Die controleert eerst of het domein echt van jou is. Een domein als `mijnwebsite.local` bestaat niet op internet, dus daar geeft geen enkele CA een certificaat voor. Daarom maak je in deze opdracht een **self-signed certificaat**: een certificaat dat je zelf ondertekent. Voor het ontwikkelen op je eigen computer is dat prima.

> 💡 **Beantwoord in je logboek:**
> 1. Wat is het verschil tussen http en https? Op welke poort draait http standaard en op welke poort https?
> 2. Waarom mag je de privésleutel (het `.key`-bestand) nooit delen, bijvoorbeeld door het op GitHub te zetten?
> 3. Wat is een self-signed certificaat? Wat denk je dat je browser ervan vindt?

### 2) Poort 443 openzetten voor je container

HTTPS gebruikt **poort 443**. In de `docker-compose.yml` van de *base-docker-xampp*-container staat nu alleen poort 80 open. Die moet je dus eerst uitbreiden.

> 💡 Deze stap doe je **op je eigen computer**, dus **niet** in de container.

- Open de map waarin je de *base-docker-xampp*-repo hebt gecloned.
- Open `docker-compose.yml` in een editor (bijvoorbeeld VS Code).
- Zoek de service `apache` op en voeg bij `ports` de regel `- 443:443` toe:

```yaml
  apache:
    # ...
    ports:
      - 80:80
      - 443:443
```

- Sla het bestand op.
- Open een terminal in deze map en maak de container opnieuw aan:

```bash
docker compose up -d
```

- Log weer in op de container:

```bash
### met bash op windows heb je 2 slashes nodig voor //bin/bash
docker exec -it apache //bin/bash

### met terminal of cmd op windows of apple 1 slash
docker exec -it apache /bin/bash
```

- Ga in je browser naar http://mijnwebsite.local/. Krijg je je eigen pagina niet meer te zien? Dat klopt: de container is opnieuw aangemaakt en jouw aanpassingen zijn weg. **Voer met behulp van je logboek de stappen van deel 2 opnieuw uit**, tot http://mijnwebsite.local/ weer werkt.

> 💡 **Beantwoord in je logboek:**
> 4. Hoe lang duurde het om je website terug te zetten met behulp van je logboek? Ontbrak er iets in je logboek?

### 3) De SSL-module van Apache aanzetten

Apache kan standaard nog geen HTTPS. Daarvoor moet je de module `ssl` aanzetten. Voer in de container uit:

```bash
a2enmod ssl
service apache2 reload
```

> ⚠️ **Let op:** Apache geeft de melding dat je `service apache2 restart` moet uitvoeren. **Doe dat niet!** In deze Docker-container is Apache het hoofdproces. Als je Apache herstart, stopt de hele container. Gebruik altijd `service apache2 reload`.
> Is het toch gebeurd? Start de container dan weer op met `docker start apache` (op je eigen computer) en log opnieuw in. Je aanpassingen zijn dan niet weg.

### 4) Een certificaat maken

Je maakt het certificaat met het programma `openssl`. Het commando is lang. Typ het precies over (of kopieer het): de `\` aan het eind van een regel betekent dat het commando op de volgende regel verdergaat.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/mijnwebsite.local.key \
  -out /etc/ssl/certs/mijnwebsite.local.crt \
  -subj "/CN=mijnwebsite.local" \
  -addext "subjectAltName=DNS:mijnwebsite.local"
```

Wat betekenen de onderdelen?

| Onderdeel | Betekenis |
|---|---|
| `req -x509` | maak een certificaat |
| `-nodes` | zet geen wachtwoord op de privésleutel (anders moet je bij elke start van Apache een wachtwoord intypen) |
| `-days 365` | het certificaat is 1 jaar geldig |
| `-newkey rsa:2048` | maak een nieuwe privésleutel van 2048 bits |
| `-keyout` | waar de **privésleutel** wordt opgeslagen |
| `-out` | waar het **certificaat** wordt opgeslagen |
| `-subj "/CN=..."` | de naam van de website (CN = *Common Name*) |
| `-addext "subjectAltName=..."` | de domeinnaam waarvoor het certificaat geldig is; moderne browsers kijken hiernaar |

Zorg ervoor dat alleen de gebruiker `root` de privésleutel kan lezen:

```bash
chmod 600 /etc/ssl/private/mijnwebsite.local.key
ls -l /etc/ssl/private/
```

Bekijk wat er in je certificaat staat:

```bash
openssl x509 -in /etc/ssl/certs/mijnwebsite.local.crt -noout -subject -issuer -dates
```

> 💡 **Beantwoord in je logboek:**
> 5. Vergelijk `subject` (voor wie is het certificaat) met `issuer` (wie heeft het ondertekend). Wat valt je op? Wat betekent dat?
> 6. Tot welke datum is je certificaat geldig?
> 7. Wat betekent `chmod 600`? Kijk naar de uitvoer van `ls -l`.

### 5) Apache instellen voor HTTPS

Nu vertel je Apache dat `mijnwebsite.local` ook via poort 443 bereikbaar moet zijn, met jouw certificaat.

- Ga naar de map met de website-configuratiebestanden en open je configuratiebestand in nano:

```bash
cd /etc/apache2/sites-available/
nano mijnwebsite.local.conf
```

- Ga helemaal naar **onderen**, onder de regel `</VirtualHost>`. Voeg daar een **tweede** virtual host toe, voor poort 443:

```bash
<VirtualHost *:443>
	ServerName mijnwebsite.local
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/mijnwebsite.local/public_html

	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/mijnwebsite.local.crt
	SSLCertificateKeyFile /etc/ssl/private/mijnwebsite.local.key

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

- Sla de wijzigingen op (`Ctrl+O`, `Enter`) en sluit nano af (`Ctrl+X`).
- Controleer of je geen typefouten hebt gemaakt:

```bash
apache2ctl configtest
```

Je moet `Syntax OK` zien. Zie je een foutmelding? Lees goed in welk bestand en op welke regel de fout zit, en verbeter die met nano.

- Laad Apache opnieuw:

```bash
service apache2 reload
```

> 💡 **Beantwoord in je logboek:**
> 8. Wat is het verschil tussen de eerste `<VirtualHost>` in je bestand en de tweede die je net hebt toegevoegd?
> 9. Welke drie regels zorgen ervoor dat de website HTTPS gebruikt? Leg per regel uit wat die doet.

### 6) Testen

**Test in de container** of je website via HTTPS werkt:

```bash
curl -k --resolve mijnwebsite.local:443:127.0.0.1 https://mijnwebsite.local
```

Je moet de tekst van je eigen `index.html` zien.

> 💡 `-k` betekent: geef geen foutmelding over het certificaat. `--resolve` vertelt `curl` dat `mijnwebsite.local` op dit adres (`127.0.0.1`) staat, want het `hosts`-bestand van de container kent die naam niet. Probeer het commando ook eens **zonder** `-k`. Welke foutmelding krijg je?

**Test in je browser** op je eigen computer:

- Ga naar https://mijnwebsite.local/ (let op: **https**).
- Je krijgt een waarschuwing, zoals *"Je verbinding is niet privé"* of *"Waarschuwing: potentieel beveiligingsrisico"*. Dat klopt: je browser kent jouw zelfgemaakte certificaat niet.
- Klik op **Geavanceerd** en daarna op **Doorgaan naar mijnwebsite.local (onveilig)** (de tekst verschilt per browser).
- Je ziet nu je eigen pagina via HTTPS!
- Klik links van de adresbalk op het (doorgestreepte) slotje en bekijk de gegevens van het certificaat.

> 💡 **Zet in je logboek:**
> 10. Een screenshot van de waarschuwing van je browser.
> 11. Een screenshot van je website via **https://mijnwebsite.local**.
> 12. Een screenshot van de certificaatgegevens. Voor wie is het certificaat uitgegeven, door wie en hoe lang is het geldig?

### 7) HTTP automatisch doorsturen naar HTTPS

Je website werkt nu via http **én** via https. Je wilt natuurlijk dat iedereen de beveiligde versie gebruikt. Daarom stuur je bezoekers van http automatisch door naar https.

- Open je configuratiebestand weer in nano:

```bash
nano /etc/apache2/sites-available/mijnwebsite.local.conf
```

- Voeg in de **eerste** virtual host (die van `*:80`), onder de regel met `DocumentRoot`, de volgende regel toe:

```bash
	Redirect permanent / https://mijnwebsite.local/
```

Dat stuk ziet er dan zo uit:

```bash
<VirtualHost *:80>

	# wat commentaar
	# ...

	ServerName mijnwebsite.local
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/mijnwebsite.local/public_html
	Redirect permanent / https://mijnwebsite.local/
```

- Sla op, controleer de configuratie en laad Apache opnieuw:

```bash
apache2ctl configtest
service apache2 reload
```

- Test in de container:

```bash
curl -I --resolve mijnwebsite.local:80:127.0.0.1 http://mijnwebsite.local
```

Je ziet nu `HTTP/1.1 301 Moved Permanently` en een regel `Location: https://mijnwebsite.local/`.

- Ga in je browser naar http://mijnwebsite.local/ (zonder s). Je komt automatisch op **https://** terecht.

> 💡 **Beantwoord in je logboek:**
> 13. Wat betekent de statuscode `301`? Zoek ook op wat het verschil is met `302`.

## Bonusopdrachten

Klaar? Kies een of meer bonusopdrachten.

### Bonus A: geen waarschuwing meer in je browser

Je kunt je eigen computer vertellen dat hij jouw certificaat mag vertrouwen. Dan krijg je geen waarschuwing meer.

- Kopieer het certificaat (**niet** de sleutel!) uit de container naar je eigen computer. Voer dit uit in een terminal **op je eigen computer**:

```bash
docker cp apache:/etc/ssl/certs/mijnwebsite.local.crt .
```

- **Windows** (Chrome en Edge):
  - Dubbelklik op `mijnwebsite.local.crt` en klik op **Certificaat installeren…**
  - Kies **Huidige gebruiker** en daarna **Alle certificaten in het onderstaande archief opslaan**.
  - Klik op **Bladeren** en kies **Vertrouwde basiscertificeringsinstanties**. Rond de wizard af.
- **Mac** (Safari en Chrome):

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain mijnwebsite.local.crt
```

- **Firefox** heeft een eigen lijst: *Instellingen → Privacy & Beveiliging → Certificaten bekijken… → Autoriteiten → Importeren…* en vink *Deze CA vertrouwen voor het identificeren van websites* aan.
- Sluit je browser helemaal af, start hem opnieuw en ga naar https://mijnwebsite.local/. Het slotje is nu niet meer doorgestreept.

> ⚠️ Een certificaat vertrouwen betekent dat je computer alles gelooft wat ermee is ondertekend. Doe dit alleen met certificaten die je zelf hebt gemaakt, en verwijder het weer als je het niet meer nodig hebt.

### Bonus B: welke versie van TLS gebruikt je server?

Voer in de container uit:

```bash
echo | openssl s_client -connect localhost:443 -servername mijnwebsite.local 2>/dev/null | grep -E "Protocol|Cipher"
```

Welke TLS-versie en welke *cipher* (versleutelmethode) worden gebruikt? Zoek op waarom oude versies zoals SSLv3, TLS 1.0 en TLS 1.1 niet meer gebruikt mogen worden.

### Bonus C: Let's Encrypt

Zoek uit hoe je voor een **echte** website, zoals `www.mijnechtewebsite.nl`, een gratis certificaat aanvraagt met `certbot` van Let's Encrypt. Beschrijf in je logboek (zonder het uit te voeren):

- welke voorwaarden er zijn (wat heb je nodig?);
- welk commando je zou gebruiken;
- hoe lang zo'n certificaat geldig is en hoe je het automatisch laat vernieuwen.

## Problemen oplossen

| Probleem | Oplossing |
|---|---|
| De container is gestopt na `service apache2 restart` | Voer op je eigen computer `docker start apache` uit en log opnieuw in. Gebruik voortaan `service apache2 reload`. |
| `Invalid command 'SSLEngine'` bij `apache2ctl configtest` | De SSL-module staat niet aan. Voer `a2enmod ssl` uit (stap 3). |
| `SSLCertificateFile: file '...' does not exist` | Er zit een typefout in het pad naar je certificaat, of je hebt stap 4 niet (goed) uitgevoerd. Controleer met `ls /etc/ssl/certs/mijnwebsite*`. |
| De browser kan https://mijnwebsite.local/ niet bereiken | Staat `- 443:443` in `docker-compose.yml` en heb je `docker compose up -d` uitgevoerd? Controleer op je eigen computer met `docker ps` of je `0.0.0.0:443->443/tcp` ziet. |
| Je ziet een andere pagina dan je eigen website | Controleer `ServerName` en `DocumentRoot` in de virtual host voor `*:443`. Met `apache2ctl -S` zie je welke virtual hosts Apache kent. |
| De browser zegt `ERR_CERT_COMMON_NAME_INVALID` | Het certificaat hoort niet bij deze domeinnaam. Maak het certificaat opnieuw (stap 4) en controleer de spelling van `mijnwebsite.local`. |
| Iets anders werkt niet | Bekijk de laatste meldingen van Apache. In deze container schrijft Apache die naar de uitvoer van de container: voer op je eigen computer `docker logs --tail 20 apache` uit. |

## Inleveren

> 💡 **Klaar?** Je logboek is nu compleet.
> - Controleer of in je logboek staan: alle commando's die je hebt uitgevoerd, de antwoorden op **vraag 1 t/m 13** en je screenshots.
> - Zet ook de complete inhoud van je bestand `mijnwebsite.local.conf` in je logboek.
> - Sla je logboek op in je GitHub-repo van deel 2, en commit en push.
> - Geef je GitHub-repo door aan de docenten via het formulier.
>
> ⚠️ **Zet nooit je privésleutel (`mijnwebsite.local.key`) in je logboek of op GitHub!**
