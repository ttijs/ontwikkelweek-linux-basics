# Docentenhandleiding – Linux basics & CLI (deel 1, 2 en 3)

Deze handleiding hoort bij de drie studentenopdrachten:

| Deel | Bestand | Tijd |
|---|---|---|
| 1. Linux basics & CLI: avontuur op de commandline | `deel-1-linux-basics-cli.md` | 2 uur |
| 2. Een website op je eigen domeinnaam | `deel-2-website-eigen-domeinnaam.md` | 2 uur |
| 3. Je website beveiligen met SSL / HTTPS | `deel-3-ssl-https.md` | 2 uur |

Je vindt hier per deel:
- **Tips en aandachtspunten** voor tijdens de les;
- **Antwoorden** op alle vragen en uitdagingen;
- **De complete uitwerking** als commando's die je in één keer kunt kopiëren en plakken, zodat je alles zelf kunt uitvoeren of testen.

> ⚠️ Deze handleiding bevat alle antwoorden, inclusief het wachtwoord van de schattenjacht. **Deel deze pagina niet met studenten.**

Alle commando's in dit document zijn getest in een `php:8.4-apache`-container (Debian 13 *trixie*, Apache 2.4). Dat is dezelfde basis als de container **base-docker-xampp** (https://github.com/KeunSensei/base-docker-xampp).

---

## Voorbereiding

### De omgeving van de studenten

De studenten gebruiken de container **base-docker-xampp**. Belangrijk om te weten:

- De Apache-container heet `apache`. Studenten loggen in met `docker exec -it apache /bin/bash` (in Git Bash op Windows: `//bin/bash`).
- Je bent in de container ingelogd als **root**. Er is geen `sudo` nodig, en ook geen `systemctl`. Apache herlaad je met `service apache2 reload`.
- **Apache is het hoofdproces van de container.** `service apache2 restart` (of `stop`) stopt daardoor de hele container. Herstel: `docker start apache` op de eigen computer. De aanpassingen zijn dan **niet** weg.
- De aanpassingen in de container verdwijnen wel bij `docker compose down`, bij `docker compose up -d` na een wijziging in `docker-compose.yml`, en bij een nieuwe build. Daarom houden studenten een logboek bij.
- In `docker-compose.yml` staat alleen poort **80** open. Voor deel 3 voegen studenten poort **443** toe. Daardoor wordt de container opnieuw gemaakt en moeten ze deel 2 opnieuw uitvoeren met hun logboek. Dat is bewust zo: zo zien ze waarom een logboek handig is.
  > 💡 Is er weinig tijd? Laat studenten dan al vóór deel 1 de regel `- 443:443` toevoegen. Dan blijft hun werk in deel 3 staan.
- De logbestanden van Apache (`/var/log/apache2/*.log`) zijn in deze container **verwijzingen naar `/dev/stdout` en `/dev/stderr`**. Met `tail` zie je daarin dus niets. Logregels bekijk je op de eigen computer met `docker logs apache` (of live met `docker logs -f apache`).
- `man` is niet geïnstalleerd. Laat studenten `commando --help` gebruiken.
- Na het starten van de container is de pakketlijst leeg. Zonder `apt update` geeft `apt install` de fout **`Unable to locate package`**. (Dit ging in de oude versie van de les mis bij `apt-get install nano`.)

### Zelf een testcontainer starten

**Optie 1: met base-docker-xampp, net als de studenten**

```bash
git clone https://github.com/KeunSensei/base-docker-xampp.git
cd base-docker-xampp
cp .env.example .env
```

Zet in `.env` bij `SITES_ROOT` het pad naar een bestaande map op je computer. Voeg voor deel 3 in `docker-compose.yml` bij de service `apache` onder `ports` de regel `- 443:443` toe. Start daarna de containers:

```bash
docker compose build
docker compose up -d
```

**Optie 2: snel, alleen de Apache-container**

```bash
docker run -d --name apache -p 80:80 -p 443:443 php:8.4-apache
```

> 💡 Draait de container van base-docker-xampp al? Stop die dan eerst (`docker compose down` of `docker stop apache`), anders zijn poort 80 en de naam `apache` al in gebruik.

**Inloggen op de container**

```bash
docker exec -it apache /bin/bash
```

**Opnieuw beginnen met een schone container** (alles is daarna weg):

```bash
docker rm -f apache
docker run -d --name apache -p 80:80 -p 443:443 php:8.4-apache
```

(Met base-docker-xampp: `docker compose down` en daarna `docker compose up -d`.)

> 💡 **Tip voor het plakken van de uitwerkingen**
> De uitwerkingen hieronder zijn blokken die je in één keer kunt plakken in de terminal van de container. Ze bevatten bewust **spaties en geen tabs**: een tab die je in de terminal plakt, wordt als *Tab-aanvulling* gezien en verpest dan het commando.

---

## Deel 1 – Linux basics & CLI

### Tips voor de les

- **Leerdoelen:** navigeren (`pwd`, `ls`, `cd`, absolute en relatieve paden), mappen en bestanden (`mkdir -p`, `touch`, `echo >`/`>>`, `cat`, `cp`, `mv`, `rm`), programma's installeren (`apt update`/`apt install`), pipes, `PATH`, `nano`, `.bashrc`, en in de schattenjacht `ls -a`, `grep`, `tail` en `chmod +x`.
- Studenten krijgen in de uitdagingen bewust **geen** commando's. Verwijs ze naar de tabellen in de opdracht en naar hun logboek.
- Laat studenten vanaf het begin de **Tab-toets** en **pijltje omhoog** gebruiken. Dat scheelt veel typefouten.
- `cowsay` en `sl` geven eerst `command not found`, omdat ze in `/usr/games` staan en die map niet in `PATH` staat. Dat is **expres**: zo leren ze wat `PATH` is. In stap 6 lossen ze het op via `.bashrc`.
- `apt install` gebruikt `--no-install-recommends`. Zonder die optie installeert `cmatrix` ook het pakket `kbd` met toetsenbordinstellingen, en dan verschijnt er een blauw vraagscherm over het toetsenbord. Zit een student daar toch in? Kies een willekeurig land of toetsenbord en druk op `Enter`.
- `cmatrix`, `htop` en `sl` stop je met `q` of `Ctrl+C` (`sl` kun je niet stoppen, de trein rijdt gewoon door het scherm 🚂).
- De welkomstbanner uit `.bashrc` verschijnt elke keer dat een student inlogt. Werkt de container daarna niet meer goed, bijvoorbeeld door een typefout in `.bashrc`? Laat de student `nano ~/.bashrc` openen en de fout herstellen.
- **Schattenjacht:** de opzetcode is het enige blok dat studenten mogen kopiëren en plakken. Het script maakt `/home/schattenjacht` en `/tmp/grot` aan en kan veilig opnieuw worden uitgevoerd: het begint opnieuw met een schoon eiland.
- Het wachtwoord van de schatkist staat niet leesbaar in `slot.sh` (alleen een md5-hash). Spieken met `cat slot.sh` helpt dus niet. Het slot accepteert hoofd- en kleine letters en negeert spaties.

### Antwoorden

**Stap 2: eerste kennismaking**
- Gebruiker: `root` (de beheerder).
- Besturingssysteem: **Debian GNU/Linux 13 (trixie)**. De versie kan afwijken als de image wordt bijgewerkt.

**Stap 3: uitdaging *de snelste route***

| Vraag | Antwoord |
|---|---|
| 1. Bestanden in `sites-available` | **2**: `000-default.conf` en `default-ssl.conf` (`cd /etc/apache2/sites-available` en `ls`) |
| 2. Map in `/var/www` | `html` |
| 3. Naar `/var/log/apache2` met één `cd` | `cd /var/log/apache2` (een absoluut pad). Er staan drie bestanden: `access.log`, `error.log` en `other_vhosts_access.log`. De pijl `->` betekent dat het een **symbolische link** (snelkoppeling) is: de bestanden verwijzen naar `/dev/stdout` en `/dev/stderr`. Apache schrijft zijn logregels dus naar de uitvoer van de container (zie deel 2: `docker logs`). |
| 4. Van `/var/log/apache2` naar `/var/www` met `..` | `cd ../../www` |

**Stap 4: `>` en `>>`**
Na `echo "regel 3" > test.txt` staat alleen nog *regel 3* in het bestand. `>` **overschrijft** de hele inhoud van het bestand; `>>` voegt een regel **onderaan** toe.

**Stap 4 en 5: uitdaging game-project**
Zo ziet het resultaat eruit met `tree /home/game`:

```
/home/game
|-- README.txt
|-- levels
|   |-- bonuslevel
|   |   `-- vijanden.txt
|   `-- level1
|       `-- vijanden.txt
`-- spelers
    `-- highscores.txt

5 directories, 4 files
```

De belangrijkste commando's:
- de mappen: `mkdir -p game/levels/level1 game/levels/level2 game/spelers`
- een vierde highscore toevoegen: `echo "Kim 700" >> game/spelers/highscores.txt` (met `>>`, anders zijn de andere scores weg)
- kopiëren: `cp game/levels/level1/vijanden.txt game/levels/level2/`
- hernoemen: `mv game/levels/level2 game/levels/bonuslevel`

**Stap 5: uitdaging *spreuk van de dag***

```bash
shuf -n 1 /home/game/spreuken.txt | /usr/games/cowsay
```

**Stap 6: `.bashrc`**
- Je ziet `.bashrc` niet met `ls`, omdat de naam met een **punt** begint. Zulke bestanden zijn verborgen; je ziet ze met `ls -a` of `ls -la`.
- `export PATH=$PATH:/usr/games` voegt de map `/usr/games` toe aan de lijst met mappen waarin Linux naar programma's zoekt. Daarna werken `cowsay`, `lolcat` en `sl` zonder het hele pad.
- Een `alias` is een eigen, korte naam voor een (langer) commando. Het antwoord op de opdracht:

```bash
alias spreuk='shuf -n 1 /home/game/spreuken.txt | cowsay'
```

**Stap 7: de schattenjacht**

De route:
1. `cat /home/schattenjacht/LEESMIJ.txt` → ga naar de map `eiland`.
2. In `strand`, `berg` en `haven` staat alleen een briefje: *"niks te vinden"*.
3. In `jungle` staat een hint over verborgen bestanden → `ls -a jungle` laat `.geheim.txt` zien.
4. `.geheim.txt` verwijst naar de grot: `/tmp/grot` (een absoluut pad).
5. In de grot staan 200 kisten. `LEESMIJ.txt` geeft de hint `grep KAART /tmp/grot/*` → de kaart zit in **`kist137.txt`**.
6. De kaart verwijst naar `/home/schattenjacht/eiland/haven/logboek-kapitein.txt` (501 regels). `tail -n 1` laat de laatste regel zien.
7. Het wachtwoord is **`PAPEGAAI`**.
8. In `/home/schattenjacht/schatkist`: `echo PAPEGAAI > sleutel.txt`, daarna `chmod +x slot.sh` en `./slot.sh`.
9. De felicitatie (met figlet, lolcat en cowsay, als die geïnstalleerd zijn) noemt de datum en tijd. Die staat op de screenshot van de student.

De vragen:
- `grep` zoekt naar een woord (patroon) in bestanden en laat de regels zien waarin het voorkomt.
- `tail` laat de laatste regels van een bestand zien (standaard 10, met `-n 1` alleen de laatste).
- `chmod +x` maakt een bestand **uitvoerbaar** (*execute*-recht), zodat je het als programma kunt starten.
- `./slot.sh` in plaats van `slot.sh`: Linux zoekt programma's alleen in de mappen in `PATH`, en de huidige map staat daar niet in. Met `./` zeg je: *het programma staat in de map waar ik nu ben*.

### Complete uitwerking deel 1

Plak de blokken achter elkaar in de terminal van de container.

**Blok 1: stap 2 t/m 6**

```bash
# --- Stap 2: kennismaking
whoami
hostname
cat /etc/os-release

# --- Stap 3: uitdaging 'de snelste route'
ls /etc/apache2/sites-available
ls /var/www
cd ~
cd /var/log/apache2
ls -la
cd ../../www
pwd

# --- Stap 4: game-project
cd /home
mkdir -p game/levels/level1 game/levels/level2 game/spelers
echo "Space Linux Invaders" > game/README.txt
echo "Draak" > game/levels/level1/vijanden.txt
echo "Zombie" >> game/levels/level1/vijanden.txt
echo "Robot" >> game/levels/level1/vijanden.txt
echo "Sam 1200" > game/spelers/highscores.txt
echo "Noor 950" >> game/spelers/highscores.txt
echo "Jay 800" >> game/spelers/highscores.txt
cat game/levels/level1/vijanden.txt game/spelers/highscores.txt
echo "Docent 9999" >> game/spelers/highscores.txt
cp game/levels/level1/vijanden.txt game/levels/level2/
mv game/levels/level2 game/levels/bonuslevel

# --- Stap 5: installeren en lol
apt update
apt install -y --no-install-recommends tree nano figlet toilet cowsay lolcat sl cmatrix htop
tree /home/game
figlet Hallo | /usr/games/lolcat
echo "Wie dit leest is gek" > /home/game/spreuken.txt
echo "Linux is leuk" >> /home/game/spreuken.txt
echo "Er zijn 10 soorten mensen: zij die binair snappen en zij die dat niet doen" >> /home/game/spreuken.txt
echo "Eerst koffie, dan code" >> /home/game/spreuken.txt
echo "Het werkt op mijn computer" >> /home/game/spreuken.txt
shuf -n 1 /home/game/spreuken.txt | /usr/games/cowsay

# --- Stap 6: .bashrc pimpen (zonder nano: de # weghalen met sed, de rest erbij met >>)
sed -i -e "s/^# export LS_OPTIONS/export LS_OPTIONS/" -e 's/^# eval "$(dircolors)"/eval "$(dircolors)"/' -e "s/^# alias ls=/alias ls=/" -e "s/^# alias ll=/alias ll=/" -e "s/^# alias l=/alias l=/" ~/.bashrc
cat >> ~/.bashrc <<'BASHRC'
export PATH=$PATH:/usr/games
PS1='\[\e[1;35m\]\u\[\e[0m\]@\[\e[1;36m\]\h\[\e[0m\]:\[\e[1;33m\]\w\[\e[0m\]\$ '
figlet "Hoi Docent" | lolcat
alias spreuk='shuf -n 1 /home/game/spreuken.txt | cowsay'
BASHRC
source ~/.bashrc
```

**Blok 2: de schattenjacht klaarzetten** (hetzelfde als in de studentenopdracht)

```bash
rm -rf /home/schattenjacht /tmp/grot
mkdir -p /home/schattenjacht/eiland/{strand,jungle,berg,haven} /home/schattenjacht/schatkist /tmp/grot
cd /home/schattenjacht
echo "Welkom, avonturier! Ergens op dit eiland ligt een schat verstopt.
Ga naar de map 'eiland' en kijk rond met ls. Lees briefjes met cat." > LEESMIJ.txt
for plek in strand berg haven; do echo "Hier ligt alleen een briefje. Niks te vinden... probeer een andere plek!" > eiland/$plek/briefje.txt; done
echo "Psst... niet alles is te zien. Bestanden waarvan de naam met een punt begint, zijn verborgen. Die zie je alleen met: ls -a" > eiland/jungle/briefje.txt
echo "Goed gezien! De oude piraat heeft zijn kaart verstopt in een grot, ver weg van het eiland.
De grot ligt in /tmp/grot (een absoluut pad: het begint bij de root /)." > eiland/jungle/.geheim.txt
for i in $(seq -w 1 200); do echo "Alleen zand en oude schelpen..." > /tmp/grot/kist$i.txt; done
echo "KAART GEVONDEN! Het wachtwoord staat in het logboek van de kapitein:
/home/schattenjacht/eiland/haven/logboek-kapitein.txt
Het logboek is heel lang. Het wachtwoord staat op de allerlaatste regel. Tip: tail" > /tmp/grot/kist137.txt
echo "In deze grot staan 200 kisten. Ze allemaal openen met cat duurt veel te lang!
Laat de computer zoeken naar het woord KAART:   grep KAART /tmp/grot/*" > /tmp/grot/LEESMIJ.txt
for i in $(seq 1 500); do echo "Dag $i: zee, zout en meeuwen. Niets bijzonders." >> eiland/haven/logboek-kapitein.txt; done
echo "Dag 501: het wachtwoord van de schatkist is PAPEGAAI. Ga naar /home/schattenjacht/schatkist" >> eiland/haven/logboek-kapitein.txt
echo "De schatkist zit op slot. Zo maak je hem open:
1. Maak in deze map het bestand sleutel.txt met daarin alleen het wachtwoord (gebruik echo en >).
2. Start het slot met: ./slot.sh
Krijg je 'Permission denied'? Dan mag slot.sh nog niet uitgevoerd worden. Zoek uit wat chmod +x doet." > schatkist/LEESMIJ.txt
cat > schatkist/slot.sh <<'SLOT'
#!/bin/bash
cd "$(dirname "$0")"
if [ ! -f sleutel.txt ]; then echo "Er zit geen sleutel in het slot. Maak eerst sleutel.txt."; exit 1; fi
code=$(tr -d ' \r\n' < sleutel.txt | tr 'a-z' 'A-Z' | md5sum | cut -d' ' -f1)
if [ "$code" != "f5c5a70bc1264bd5b4c4a6e52c7aad94" ]; then echo "Klik... het slot gaat niet open. Verkeerd wachtwoord!"; exit 1; fi
if [ -x /usr/bin/figlet ] && [ -x /usr/games/lolcat ]; then figlet "SCHAT!" | /usr/games/lolcat; else echo "*** SCHAT! ***"; fi
if [ -x /usr/games/cowsay ]; then /usr/games/cowsay "Gefeliciteerd $(whoami)! Je hebt de schat gevonden op $(date '+%d-%m-%Y om %H:%M')"; else echo "Gefeliciteerd! Je hebt de schat gevonden op $(date '+%d-%m-%Y om %H:%M')"; fi
SLOT
echo "Klaar! De schattenjacht staat klaar. Begin met:  cat /home/schattenjacht/LEESMIJ.txt"
```

**Blok 3: de schattenjacht oplossen**

```bash
cat /home/schattenjacht/LEESMIJ.txt
cd /home/schattenjacht/eiland
ls
cat strand/briefje.txt
cat jungle/briefje.txt
ls -a jungle
cat jungle/.geheim.txt
cd /tmp/grot
cat LEESMIJ.txt
grep KAART /tmp/grot/*
cat /tmp/grot/kist137.txt
tail -n 1 /home/schattenjacht/eiland/haven/logboek-kapitein.txt
cd /home/schattenjacht/schatkist
cat LEESMIJ.txt
echo "PAPEGAAI" > sleutel.txt
chmod +x slot.sh
./slot.sh
```

---

## Deel 2 – Een website op je eigen domeinnaam

### Tips voor de les

- **Leerdoelen:** wat een virtual host is (`ServerName` en `DocumentRoot`), `sites-available` en `sites-enabled`, `a2ensite`, `apache2ctl configtest`, `service apache2 reload`, het `hosts`-bestand en de logregels van Apache.
- Studenten krijgen opdrachten als *"maak de map …"*, zonder het commando. Alleen nieuwe commando's staan letterlijk in de opdracht. Verwijs ze bij vragen eerst naar hun logboek van deel 1.
- **De meest gemaakte fouten:**
  - het `#` voor `ServerName` laten staan → Apache toont de standaardpagina;
  - een typefout in het pad bij `DocumentRoot` → `403 Forbidden` of de verkeerde pagina, en soms een waarschuwing bij `configtest`;
  - `a2ensite` of `service apache2 reload` vergeten;
  - `service apache2 restart` gebruiken → de container stopt (herstel: `docker start apache`).
- Met `apache2ctl -S` zie je welke virtual hosts Apache kent. Daar moet `namevhost mijnwebsite.local` bij staan.
- De waarschuwing `AH00558: Could not reliably determine the server's fully qualified domain name` kun je negeren. In base-docker-xampp verschijnt die niet, omdat daar een algemene `ServerName localhost` is ingesteld.
- **Het hosts-bestand:**
  - Windows: Kladblok moet als **administrator** worden geopend. Kies in het open-venster rechtsonder *Alle bestanden*, anders zie je het bestand `hosts` (zonder extensie) niet. Let op dat Kladblok het bestand niet opslaat als `hosts.txt`.
  - macOS: `sudo nano /etc/hosts`.
  - Werkt de naam niet meteen? Een privévenster of een andere browser helpt vaak, omdat browsers DNS-antwoorden onthouden. Op Windows kun je ook `ipconfig /flushdns` uitvoeren.
  - Sommige virusscanners blokkeren het aanpassen van het `hosts`-bestand.
- **Logregels:** op Docker Desktop is het IP-adres in de logregel meestal niet `127.0.0.1` maar een adres van het Docker-netwerk, zoals `172.18.0.1` of `192.168.65.1`. Dat is normaal: de verbinding komt via Docker binnen.
- **Testen vanaf de eigen computer** (macOS, of Windows met Git Bash):

```bash
curl http://mijnwebsite.local
```

In Windows PowerShell is `curl` een alias voor een ander commando. Gebruik daar `curl.exe http://mijnwebsite.local`.

### Antwoorden

| Vraag | Antwoord |
|---|---|
| 1. Welke regel bepaalt de map? | `DocumentRoot /var/www/html` |
| 2. Waarom doet `#ServerName www.example.com` niets? | De regel begint met `#` en is dus **commentaar**: Apache slaat hem over. |
| 3. Wat doet `a2ensite` in `sites-enabled`? | Het maakt een **symbolische link** `mijnwebsite.local.conf -> ../sites-available/mijnwebsite.local.conf`. Apache leest alleen de websites in `sites-enabled`. |
| 4. Een website uitzetten | `a2dissite mijnwebsite.local.conf` en daarna `service apache2 reload` (*apache2 disable site*). |
| 5. Wat is `127.0.0.1`? | Het **loopback**-adres (`localhost`): het adres van je eigen computer. Docker stuurt poort 80 van je computer door naar de container. |
| 6. Hoe vindt je computer `google.com`? | Via **DNS** (*Domain Name System*): DNS-servers op internet vertalen domeinnamen naar IP-adressen. Het `hosts`-bestand wordt eerst bekeken en gaat vóór DNS. `mijnwebsite.local` staat in geen enkele DNS-server, daarom moet het in het `hosts`-bestand. |
| 7. Informatie in een logregel | Bijvoorbeeld `172.18.0.1 - - [06/Dec/2026:15:03:39 +0000] "GET / HTTP/1.1" 200 294 "-" "Mozilla/5.0 ..."`: het **IP-adres** van de bezoeker, **datum en tijd**, de **methode** (`GET`), het opgevraagde **pad** (`/`), het **protocol** (`HTTP/1.1`), de **statuscode** (`200`), het **aantal bytes**, de **referer** (de pagina waar de bezoeker vandaan kwam) en de **user-agent** (browser en besturingssysteem). |
| 8. Statuscode van een pagina die niet bestaat | **404** (*Not Found*). |

**Uitdaging ASCII-art:**

```bash
cd /var/www/mijnwebsite.local/public_html
echo "<pre>" > ascii.html
figlet Naam >> ascii.html
echo "</pre>" >> ascii.html
```

Zonder `<pre>` voegt de browser alle spaties en regeleinden samen, waardoor de tekening uit elkaar valt. `<pre>` (*preformatted*) laat de tekst precies zo zien als hij in het bestand staat, in een lettertype waarin alle tekens even breed zijn.

**Bonus: een tweede website** (bijvoorbeeld `mijnportfolio.local`)

```bash
mkdir -p /var/www/mijnportfolio.local/public_html
echo "<h1>Mijn portfolio</h1>" > /var/www/mijnportfolio.local/public_html/index.html
cd /etc/apache2/sites-available
cp 000-default.conf mijnportfolio.local.conf
sed -i -e "s|#ServerName www.example.com|ServerName mijnportfolio.local|" -e "s|DocumentRoot /var/www/html|DocumentRoot /var/www/mijnportfolio.local/public_html|" mijnportfolio.local.conf
a2ensite mijnportfolio.local.conf
service apache2 reload
curl --resolve mijnportfolio.local:80:127.0.0.1 http://mijnportfolio.local
```

Studenten moeten daarna ook `127.0.0.1 mijnportfolio.local` aan hun `hosts`-bestand toevoegen.

### Complete uitwerking deel 2

Werkt na deel 1, omdat `figlet` dan al geïnstalleerd is. Begin je met een schone container? Voer dan eerst `apt update` en `apt install -y --no-install-recommends figlet` uit.

In deze uitwerking wordt `nano` vervangen door `sed` en `cat`, zodat je alles in één keer kunt plakken. De studenten doen dit met nano.

```bash
# --- Stap 1: rondkijken
cd /etc/apache2/sites-available
ls
cat 000-default.conf

# --- Stap 2: website maken
mkdir -p /var/www/mijnwebsite.local/public_html
cd /var/www/mijnwebsite.local/public_html
cat > index.html <<'HTML'
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>Mijn website</title>
</head>
<body>
  <h1>Hallo, ik ben Docent</h1>
  <p>Dit is mijn eigen website op mijnwebsite.local.</p>
  <p><a href="over.html">Over mij</a> | <a href="ascii.html">ASCII-art</a></p>
</body>
</html>
HTML
cat index.html

# --- Stap 3: virtual host
cd /etc/apache2/sites-available
cp 000-default.conf mijnwebsite.local.conf
sed -i -e "s|#ServerName www.example.com|ServerName mijnwebsite.local|" -e "s|DocumentRoot /var/www/html|DocumentRoot /var/www/mijnwebsite.local/public_html|" mijnwebsite.local.conf
grep -E "ServerName|DocumentRoot" mijnwebsite.local.conf
apache2ctl configtest
a2ensite mijnwebsite.local.conf
service apache2 reload
ls -la /etc/apache2/sites-enabled

# --- Stap 4: testen in de container
curl --resolve mijnwebsite.local:80:127.0.0.1 http://mijnwebsite.local
apache2ctl -S

# --- Stap 7: uitbreiden
cd /var/www/mijnwebsite.local/public_html
echo '<!DOCTYPE html><html lang="nl"><head><meta charset="UTF-8"><title>Over mij</title></head><body><h1>Over mij</h1><p>Mijn hobby is Linux.</p><p><a href="index.html">Terug</a></p></body></html>' > over.html
echo "<pre>" > ascii.html
figlet Docent >> ascii.html
echo "</pre>" >> ascii.html
curl --resolve mijnwebsite.local:80:127.0.0.1 http://mijnwebsite.local/ascii.html
```

Op je **eigen computer**: zet `127.0.0.1 mijnwebsite.local` in het `hosts`-bestand en kijk live mee met:

```bash
docker logs -f apache
```

---

## Deel 3 – Je website beveiligen met SSL / HTTPS

### Tips voor de les

- **Leerdoelen:** wat HTTPS, TLS en een certificaat zijn, publieke en privésleutel, self-signed certificaat tegenover een certificaatautoriteit, `mod_ssl`, een virtual host op poort 443, en doorsturen van HTTP naar HTTPS.
- **Stap 2 (poort 443)** gebeurt op de eigen computer, in `docker-compose.yml`. Na `docker compose up -d` is de container opnieuw gemaakt en is het werk uit deel 1 en 2 weg (ook de geïnstalleerde programma's en `.bashrc`). Studenten zetten deel 2 terug met hun logboek. Controle: `docker ps` moet `0.0.0.0:443->443/tcp` laten zien.
- Na `a2enmod ssl` zegt Apache zelf dat je `service apache2 restart` moet uitvoeren. **Laat studenten `reload` gebruiken**; `restart` stopt de container. Een `reload` laadt de nieuwe module ook gewoon in.
- In het `openssl`-commando is **`subjectAltName`** essentieel. Zonder die regel geven Chrome en Edge de fout `ERR_CERT_COMMON_NAME_INVALID`, ook als de *Common Name* klopt.
- Studenten mogen hun **privésleutel** (`.key`) nooit in hun logboek of op GitHub zetten. Controleer dat bij het nakijken!
- **`301` wordt door browsers onthouden.** Haalt een student later de `Redirect` weg, dan blijft de browser toch doorsturen naar https. Oplossing: browsercache legen of een privévenster gebruiken.
- **Browserwaarschuwing:** in Chrome en Edge kun je doorklikken via *Geavanceerd → Doorgaan naar mijnwebsite.local (onveilig)*. Lukt dat niet, dan werkt in Chrome het typen van `thisisunsafe` op de waarschuwingspagina (niet in een tekstvak, gewoon typen).
- **Bonus A (certificaat vertrouwen):** laat studenten het certificaat na de les weer verwijderen.
  - Windows: `Win+R` → `certmgr.msc` → *Vertrouwde basiscertificeringsinstanties* → *Certificaten* → `mijnwebsite.local` verwijderen.
  - macOS: *Sleutelhangertoegang* → *Systeem* → `mijnwebsite.local` verwijderen, of via de terminal: `sudo security delete-certificate -c mijnwebsite.local /Library/Keychains/System.keychain`.
- **Testen vanaf de eigen computer** (macOS, of Windows met Git Bash; in PowerShell `curl.exe`):

```bash
curl -k https://mijnwebsite.local
curl -I http://mijnwebsite.local
```

### Antwoorden

| Vraag | Antwoord |
|---|---|
| 1. http tegenover https | Bij **http** gaat alles onversleuteld over het netwerk (poort **80**). Bij **https** is de verbinding versleuteld met TLS (poort **443**), en laat de server met een certificaat zien wie hij is. |
| 2. Waarom de privésleutel nooit delen? | Met de privésleutel kan iemand zich voordoen als jouw website en het versleutelde verkeer ontsleutelen. Wat op GitHub staat, is openbaar en wordt door bots gescand op sleutels en wachtwoorden. |
| 3. Self-signed certificaat | Een certificaat dat niet door een erkende certificaatautoriteit (CA) is ondertekend, maar door zichzelf. De browser kan niet controleren of het te vertrouwen is en geeft daarom een waarschuwing. |
| 4. Reflectie op het logboek | Eigen antwoord. Een goed logboek maakt het terugzetten van deel 2 een kwestie van minuten. Bespreek wat er bij studenten ontbrak. |
| 5. `subject` en `issuer` | Ze zijn **gelijk** (`CN=mijnwebsite.local`): het certificaat heeft zichzelf ondertekend, het is *self-signed*. |
| 6. Geldig tot | 365 dagen na het aanmaken (`notAfter`). |
| 7. `chmod 600` | `ls -l` laat `-rw-------` zien. 6 = lezen (4) + schrijven (2) voor de **eigenaar** (root); 0 = niets voor de **groep**; 0 = niets voor **anderen**. Alleen root kan de sleutel lezen. |
| 8. Verschil tussen de twee virtual hosts | De eerste (`*:80`) is voor **http** op poort 80 (en stuurt na stap 7 alles door naar https). De tweede (`*:443`) is voor **https** op poort 443, met SSL aan. |
| 9. De drie SSL-regels | `SSLEngine on`: zet SSL/TLS aan voor deze virtual host. `SSLCertificateFile`: het pad naar het **certificaat**. `SSLCertificateKeyFile`: het pad naar de **privésleutel**. |
| curl zonder `-k` | `curl: (60) SSL certificate problem: self-signed certificate`: curl vertrouwt het certificaat niet, omdat het niet door een bekende CA is ondertekend. |
| 10–12. Screenshots | Uitgegeven **aan** `mijnwebsite.local`, uitgegeven **door** `mijnwebsite.local`, één jaar geldig. |
| 13. `301` en `302` | `301 Moved Permanently`: de pagina is **permanent** verhuisd; browsers en zoekmachines onthouden het nieuwe adres. `302 Found`: een **tijdelijke** doorverwijzing; de browser blijft het oude adres gebruiken. |

**Bonus B:** `Protocol: TLSv1.3` en `Cipher: TLS_AES_256_GCM_SHA384`. SSLv3, TLS 1.0 en TLS 1.1 zijn verouderd en hebben bekende zwakheden (bijvoorbeeld de aanvallen POODLE en BEAST), en moderne browsers ondersteunen ze niet meer.

**Bonus C (Let's Encrypt):**
- **Voorwaarden:** een echte domeinnaam die je bezit, een DNS-record dat naar het publieke IP-adres van je server wijst, en poort 80 (en 443) moet vanaf internet bereikbaar zijn, zodat Let's Encrypt kan controleren dat het domein van jou is.
- **Commando:** bijvoorbeeld `certbot --apache -d www.mijnechtewebsite.nl` (installeren met `apt install certbot python3-certbot-apache`).
- **Geldigheid:** 90 dagen. Certbot installeert een automatische taak (*systemd timer* of *cron job*) die het certificaat op tijd vernieuwt. Testen kan met `certbot renew --dry-run`.

### Complete uitwerking deel 3

Werkt na deel 2. In deze uitwerking wordt `nano` weer vervangen door `sed` en `cat`.

Eerst op je **eigen computer**: zorg dat poort 443 openstaat. Met base-docker-xampp voeg je `- 443:443` toe in `docker-compose.yml` en voer je `docker compose up -d` uit (daarna eerst deel 2 opnieuw uitvoeren). Met de snelle testcontainer staat poort 443 al open.

Daarna in de container:

```bash
# --- Stap 3: SSL-module
a2enmod ssl
service apache2 reload

# --- Stap 4: certificaat
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/mijnwebsite.local.key \
  -out /etc/ssl/certs/mijnwebsite.local.crt \
  -subj "/CN=mijnwebsite.local" \
  -addext "subjectAltName=DNS:mijnwebsite.local"
chmod 600 /etc/ssl/private/mijnwebsite.local.key
ls -l /etc/ssl/private/
openssl x509 -in /etc/ssl/certs/mijnwebsite.local.crt -noout -subject -issuer -dates

# --- Stap 5 en 7: virtual host voor 443 + redirect op 80
cd /etc/apache2/sites-available
sed -i "s|^\tDocumentRoot /var/www/mijnwebsite.local/public_html|\tDocumentRoot /var/www/mijnwebsite.local/public_html\n\tRedirect permanent / https://mijnwebsite.local/|" mijnwebsite.local.conf
cat >> mijnwebsite.local.conf <<'CONF'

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
CONF
apache2ctl configtest
service apache2 reload

# --- Stap 6 en 7: testen
curl -k --resolve mijnwebsite.local:443:127.0.0.1 https://mijnwebsite.local
curl -I --resolve mijnwebsite.local:80:127.0.0.1 http://mijnwebsite.local

# --- Bonus B
echo | openssl s_client -connect localhost:443 -servername mijnwebsite.local 2>/dev/null | grep -E "Protocol|Cipher"
```

Op je **eigen computer**, voor bonus A:

```bash
docker cp apache:/etc/ssl/certs/mijnwebsite.local.crt .
```

macOS:

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain mijnwebsite.local.crt
```

Windows (PowerShell **als administrator**):

```powershell
Import-Certificate -FilePath .\mijnwebsite.local.crt -CertStoreLocation Cert:\LocalMachine\Root
```

---

## Nakijken: checklist per student

**Deel 1**
- [ ] Logboek met de gebruikte commando's
- [ ] Antwoorden op de vragen van stap 2, 3, 4 en 6
- [ ] Uitdaging *snelste route*: commando's en antwoorden
- [ ] Game-project gebouwd (uitvoer van `tree`)
- [ ] Spreuk-commando en alias `spreuk`
- [ ] Screenshot van de felicitatie van de schattenjacht, plus uitleg van `grep`, `tail`, `chmod +x` en `./`

**Deel 2**
- [ ] Antwoorden op vraag 1 t/m 8
- [ ] Inhoud van `mijnwebsite.local.conf` met de juiste `ServerName` en `DocumentRoot`
- [ ] Screenshot van http://mijnwebsite.local in de browser
- [ ] Uitdagingen `over.html` en `ascii.html` (optioneel: bonus tweede website)
- [ ] Logboek op GitHub en ingeleverd via het formulier

**Deel 3**
- [ ] Antwoorden op vraag 1 t/m 13
- [ ] Inhoud van `mijnwebsite.local.conf` met beide virtual hosts en de `Redirect`
- [ ] Screenshots: waarschuwing, website via https, certificaatgegevens
- [ ] **Géén** privésleutel in het logboek of op GitHub
- [ ] Optioneel: een of meer bonusopdrachten
