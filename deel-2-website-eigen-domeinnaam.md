# Linux basics & CLI – deel 2: een website op je eigen domeinnaam (2 uur)

**Doel:** je host een extra website in je Docker-container, op je eigen domeinnaam **http://mijnwebsite.local**. Dat doe je door in Apache een *virtual host* toe te voegen. Je gebruikt daarbij de commando's die je in deel 1 hebt geleerd.

**Voorkennis:** je hebt **deel 1** afgerond en je hebt je logboek bij de hand.

> 💡 In deze opdracht krijg je **niet** voor alles het commando. Staat er bijvoorbeeld *"maak de map ..."*, dan zoek je zelf uit welk commando je nodig hebt. Kijk daarvoor in je logboek van deel 1. Alleen nieuwe commando's worden uitgelegd.
> Noteer ook nu weer **alle** commando's die je uitvoert in je logboek, onder een nieuw kopje *"Deel 2: mijnwebsite.local"*.

## Tijdindeling (aanwijzing)

- Rondkijken bij Apache — 15 minuten
- De website maken — 20 minuten
- De virtual host instellen — 30 minuten
- Je computer de domeinnaam leren — 15 minuten
- Testen en uitbreiden — 25 minuten
- Logboek afmaken en inleveren — 15 minuten

## Hoe werkt het?

Apache kan op één server **meerdere websites** tegelijk draaien. Elke website heeft een eigen **virtual host**: een stukje configuratie waarin staat:

- op welke **domeinnaam** de website reageert (`ServerName`);
- in welke **map** de bestanden van de website staan (`DocumentRoot`).

Als je browser vraagt om `mijnwebsite.local`, kijkt Apache welke virtual host bij die naam hoort en stuurt de bestanden uit de bijbehorende map terug.

## Stappen

### 1) Inloggen en rondkijken bij Apache

- Start Docker Desktop en zet je container aan.
- Log in op de container, zoals in deel 1.
- Ga naar de map `/etc/apache2/sites-available`. Daar staan de configuratiebestanden van de websites.
- Bekijk welke bestanden er in deze map staan.
- Laat de inhoud van het bestand `000-default.conf` zien. Dit is de configuratie van de standaardwebsite.

> 💡 **Beantwoord in je logboek:**
> 1. Welke regel in `000-default.conf` vertelt in welke map de bestanden van de standaardwebsite staan? Welke map is dat?
> 2. Er staat een regel `#ServerName www.example.com` in. Waarom doet die regel op dit moment niets?

### 2) De website maken

Je website komt in een eigen map. Elke website krijgt een map in `/var/www`, en daarin een map `public_html` met de bestanden die bezoekers te zien krijgen.

- Maak de map `/var/www/mijnwebsite.local/public_html`. Doe dat met **één** commando. (Welke optie van `mkdir` maakt ook de tussenliggende mappen?)
- Ga naar die map.
- Maak met `nano` het bestand `index.html` en schrijf er een eenvoudige HTML-pagina in. Je bent webdeveloper, dus dat lukt je wel! Zet er in elk geval in:
  - een `<title>` met de naam van je website;
  - een `<h1>` met de tekst *"Hallo, ik ben &lt;naam&gt;"*;
  - een paar zinnen over jezelf.
- Sla het bestand op en controleer met `cat` of de inhoud klopt.

### 3) De virtual host instellen

Je maakt de configuratie voor je website niet vanaf nul. Je gebruikt `000-default.conf` als voorbeeld.

- Ga naar de map met de configuratiebestanden van de websites (zie stap 1).
- Kopieer het bestand `000-default.conf` naar `mijnwebsite.local.conf`.
- Controleer of het nieuwe bestand er staat.
- Open `mijnwebsite.local.conf` in nano.
- Zoek de regel `#ServerName www.example.com` op. Haal het `#` weg en vervang `www.example.com` door jouw domeinnaam: `mijnwebsite.local`.
- Zoek de regel met `DocumentRoot` op en verander het pad in de map die je in stap 2 hebt gemaakt: `/var/www/mijnwebsite.local/public_html`.

Zonder het commentaar ziet het begin van je bestand er dan zo uit:

```bash
<VirtualHost *:80>
	ServerName mijnwebsite.local

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/mijnwebsite.local/public_html
```

- Sla je wijzigingen op en sluit nano af.
- Controleer of je geen typefouten hebt gemaakt. Dat doe je met een nieuw commando:

```bash
apache2ctl configtest
```

Zie je `Syntax OK`? Dan is het goed. (Een waarschuwing over *"fully qualified domain name"* mag je negeren.) Zie je een foutmelding? Lees in welk bestand en op welke regel de fout zit, en verbeter die met nano.

**Nieuw: de website aanzetten**
Een bestand in `sites-available` is een website die **beschikbaar** is, maar nog niet **aan** staat. Je zet hem aan met:

```bash
a2ensite mijnwebsite.local.conf
```

Apache meldt dat je de configuratie opnieuw moet laden. Dat doe je met:

```bash
service apache2 reload
```

> ⚠️ **Let op:** gebruik altijd `service apache2 reload` en **nooit** `service apache2 restart`. In deze Docker-container is Apache het hoofdproces: als je Apache herstart, stopt de hele container.
> Is het toch gebeurd? Start de container dan opnieuw met `docker start apache` (in een terminal op je eigen computer) en log weer in. Je aanpassingen zijn niet weg.

> 💡 **Beantwoord in je logboek:**
> 3. Bekijk met `ls -la` wat er in de map `/etc/apache2/sites-enabled` staat. Wat heeft `a2ensite` daar gedaan? (Denk aan de pijl `->` uit deel 1.)
> 4. Met welk commando zou je een website weer **uit** zetten? (Tip: `a2ensite` betekent *apache2 enable site*.)

### 4) Testen in de container

Je kunt al testen of Apache je website kent, zonder browser. Het programma `curl` haalt een webpagina op en laat de HTML zien:

```bash
curl --resolve mijnwebsite.local:80:127.0.0.1 http://mijnwebsite.local
```

> 💡 De container weet zelf niet waar `mijnwebsite.local` staat. Met `--resolve mijnwebsite.local:80:127.0.0.1` vertel je `curl` dat die domeinnaam op deze computer (`127.0.0.1`) staat.

Zie je de HTML van je eigen `index.html`? 🎉 Zie je de standaardpagina (of een witte pagina)? Controleer dan `ServerName` en `DocumentRoot` in je configuratiebestand. Met `apache2ctl -S` zie je welke websites Apache kent.

### 5) Je computer de domeinnaam leren

Je browser draait op je **eigen computer**, niet in de container. Je computer moet dus ook weten dat `mijnwebsite.local` op je eigen computer staat. Dat regel je in het `hosts`-bestand.

> 💡 Deze stap doe je **op je eigen computer**, dus **niet** in de container. Open daarvoor een nieuwe terminal.

- Heb je **macOS**?
  - Open een terminal (`Command` + `spatiebalk`, typ *terminal*).
  - Open het bestand `/etc/hosts` in nano. Omdat dit een systeembestand is, zet je `sudo` voor je commando (je moet dan je wachtwoord intypen).
- Heb je **Windows**?
  - Open Kladblok (Notepad) **als administrator** (rechtermuisknop → *Als administrator uitvoeren*).
  - Open het bestand `hosts` in de map `C:\Windows\System32\drivers\etc`. Kies rechtsonder *Alle bestanden* om het te kunnen zien.
- Voeg helemaal onderaan het `hosts`-bestand deze regel toe:

```bash
127.0.0.1 mijnwebsite.local
```

- Sla het bestand op.

> 💡 **Beantwoord in je logboek:**
> 5. Wat betekent het IP-adres `127.0.0.1`?
> 6. Hoe komt het dat je computer `google.com` wel kan vinden zonder dat het in je `hosts`-bestand staat? (Zoek op wat **DNS** is.)

### 6) Testen in de browser

- Ga in je browser naar http://mijnwebsite.local/ en kijk of het werkt!
- Maak een screenshot voor je logboek.

**Kijk live mee met je webserver**
Apache houdt bij wie je website bezoekt. In deze container schrijft Apache die logregels naar de uitvoer van de container. Open op je **eigen computer** een terminal en voer uit:

```bash
docker logs -f apache
```

Ververs nu een paar keer je website in de browser. Je ziet bij elk bezoek een nieuwe regel verschijnen! Stop met `Ctrl+C`.

> 💡 **Beantwoord in je logboek:**
> 7. Neem één logregel over in je logboek. Welke informatie kun je erin herkennen?
> 8. Vraag een klasgenoot om in jouw browser een pagina op te vragen die niet bestaat, bijvoorbeeld http://mijnwebsite.local/geheim.html. Welke statuscode zie je in de logregel?

### 7) Uitbreiden

**🎯 Uitdaging: een tweede pagina**
- Maak in de map van je website een tweede pagina `over.html` met een paar zinnen over je hobby's.
- Pas `index.html` aan, zodat er een link naar `over.html` op staat.
- Test in je browser of de link werkt.

**🎯 Uitdaging: ASCII-art op je website**
Weet je nog hoe je met `>` en `>>` tekst in een bestand schrijft? Dat werkt ook met de uitvoer van programma's!
- Maak in de map van je website het bestand `ascii.html`. Gebruik **alleen** `echo`, `figlet`, `>` en `>>`, dus geen nano.
- De pagina moet beginnen met `<pre>`, dan de uitvoer van `figlet` met je naam, en eindigen met `</pre>`.
- Krijg je `command not found`? Installeer `figlet` dan opnieuw, zoals in deel 1.
- Bekijk het resultaat op http://mijnwebsite.local/ascii.html. Werkt het? Zet dan ook een link naar deze pagina op je `index.html`.

> 💡 Waarom heb je `<pre>` nodig? Probeer het eens zonder!

**🎯 Bonus: nog een website**
Host nog een **tweede** website, met een eigen domeinnaam (bijvoorbeeld `mijnportfolio.local`) en een eigen map. Je hebt alle stappen in je logboek staan!

## Problemen oplossen

| Probleem | Oplossing |
|---|---|
| De container is gestopt na `service apache2 restart` | Voer op je eigen computer `docker start apache` uit en log opnieuw in. Gebruik voortaan `service apache2 reload`. |
| `apache2ctl configtest` geeft een foutmelding | Lees welk bestand en welk regelnummer er genoemd worden. Open dat bestand met nano en zoek de typefout. |
| `curl` laat de standaardpagina zien in plaats van je eigen pagina | Controleer `ServerName` en `DocumentRoot`. Staat het `#` voor `ServerName` er nog? Heb je `a2ensite` en `service apache2 reload` uitgevoerd? |
| `403 Forbidden` | Staat `index.html` in de map `public_html`, en heet het bestand precies `index.html`? |
| De browser kan `mijnwebsite.local` niet vinden | Controleer je `hosts`-bestand: staat de regel er precies goed in en heb je het opgeslagen? Probeer ook een andere browser of een privévenster. |
| Je kunt het `hosts`-bestand niet opslaan | Je hebt Kladblok niet als administrator geopend, of je bent op macOS `sudo` vergeten. |

## Inleveren

> 💡 **Klaar?** Je logboek staat nu vol met alle commando's van deel 1 en deel 2.
> - Controleer of de antwoorden op de vragen van deel 1 en deel 2 en je screenshots erin staan.
> - Zet ook de complete inhoud van je bestand `mijnwebsite.local.conf` in je logboek.
> - Maak online een repo aan op GitHub.
> - Clone deze naar je computer.
> - Sla je logboek hierin op, en commit en push het naar GitHub.
> - Geef je GitHub-repo door aan de docenten via dit formulier: https://forms.cloud.microsoft/e/2UYKCN5LUm
