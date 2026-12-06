# Linux basics & CLI – deel 1: avontuur op de commandline (2 uur)

**Doel:** je leert werken op de Linux-commandline (CLI): rondkijken en navigeren, mappen en bestanden maken, inhoud lezen en wegschrijven, en programma's installeren. Je maakt je terminal kleurrijk en persoonlijk, en je sluit af met een schattenjacht waarin je alles moet gebruiken wat je hebt geleerd.

## Tijdindeling (aanwijzing)

- Inloggen en eerste kennismaking — 10 minuten
- Navigeren — 20 minuten
- Mappen en bestanden — 25 minuten
- Programma's installeren en lol in de terminal — 25 minuten
- Je terminal pimpen met nano — 15 minuten
- Eindbaas: de schattenjacht — 25 minuten

> 💡 **Opdracht: houd een logboek bij**
> Maak een tekstdocument aan en noteer de commando's die je uitvoert, en wat je daarbij opvalt.

> 💡 Het is een goede gewoonte voor een developer om een logboek bij te houden. Vaak moet je voor een project een hele reeks commando's uitvoeren. Werkt het niet en moet je het opnieuw doen, of heb je een nieuw project dat dezelfde setup nodig heeft? Dan pak je je logboek erbij en herhaal je alles snel.
> Bovendien verdwijnen de aanpassingen die je nu aan je container doet als je de container opnieuw *build*. Met je aantekeningen bij de hand heb je alles zo weer terug.

## Stappen

### 1) Inloggen op de Linux-container

Voor deze opdracht gebruiken we een Linux-besturingssysteem dat in een Docker-container draait. We gaan uit van de container **base-docker-xampp** van Koen (https://github.com/KeunSensei/base-docker-xampp), maar het mag elke container zijn die gebaseerd is op Debian met een Apache-webserver.

- Start Docker Desktop.
- Zet de container aan.
- Open een terminal: Bash, CMD of PowerShell.
- Log in op de container met een van de volgende commando's:

```bash
### met bash op windows heb je 2 slashes nodig voor //bin/bash
docker exec -it [containernaam of -id] //bin/bash
# bijvoorbeeld
docker exec -it apache //bin/bash

### met terminal of cmd op windows of apple 1 slash
docker exec -it [containernaam of -id] /bin/bash
# bijvoorbeeld
docker exec -it apache /bin/bash
```

Je ziet nu een **prompt**, iets als `root@apache:/var/www/html#`. Vanaf nu typ je je commando's in Linux!

### 2) Eerste kennismaking

Voer de volgende commando's één voor één uit en kijk wat ze doen:

```bash
whoami
hostname
date
cat /etc/os-release
clear
```

> 💡 **Beantwoord in je logboek:**
> - Als welke gebruiker ben je ingelogd?
> - Welk besturingssysteem draait er in de container, en welke versie?

> 💡 **Twee trucs die je veel tijd besparen**
> - **Pijltje omhoog ↑**: haal je vorige commando terug. Druk vaker op ↑ om nog verder terug te gaan.
> - **Tab-toets**: typ de eerste letters van een map of bestand en druk op **Tab**. Linux vult de rest voor je aan. Gebeurt er niets? Druk dan twee keer op Tab om alle mogelijkheden te zien.
>
> Gebruik deze trucs vanaf nu bij alles wat je doet!

### 3) Navigeren: waar ben ik?

Op de commandline zit je altijd **in** een map. Met deze commando's kijk je rond en loop je van map naar map:

| Commando | Wat doet het? |
|---|---|
| `pwd` | *print working directory*: in welke map ben ik nu? |
| `ls` | laat zien wat er in deze map staat |
| `ls -la` | idem, maar met details en ook verborgen bestanden |
| `cd mapnaam` | ga naar een map |
| `cd ..` | ga één map omhoog |
| `cd /` | ga naar de **root**: de bovenste map van het hele systeem |
| `cd ~` of `cd` | ga naar je eigen thuismap |

Probeer ze allemaal uit. Gebruik na elke `cd` het commando `pwd` om te controleren waar je bent.

> 💡 **Absoluut of relatief pad?**
> Een pad dat begint met `/` is **absoluut**: het begint altijd bij de root, waar je ook bent. Bijvoorbeeld `cd /etc/apache2`.
> Een pad zonder `/` aan het begin is **relatief**: het begint bij de map waar je nu bent. Bijvoorbeeld `cd apache2` werkt alleen als je al in `/etc` staat.

> ℹ️ **Ter info: wat staat er in de root-map?**
> Met `ls /` zie je de mappen in de root. Een paar belangrijke:
> - `/etc`: configuratiebestanden van programma's (bijvoorbeeld van Apache in `/etc/apache2`)
> - `/var`: bestanden die veranderen, zoals logbestanden (`/var/log`) en websites (`/var/www`)
> - `/home`: de thuismappen van gewone gebruikers
> - `/root`: de thuismap van de beheerder `root`
> - `/usr`: geïnstalleerde programma's
> - `/tmp`: tijdelijke bestanden
>
> Meer weten? Kijk bij *Table 3-2. Subdirectories of the root directory* op https://tldp.org/LDP/intro-linux/html/sect_03_01.html

**🎯 Uitdaging: de snelste route**
Begin elke keer in je thuismap (`cd ~`) en zoek het antwoord op door te navigeren met `cd` en `ls`. Noteer in je logboek de commando's die je gebruikt hebt.

1. Hoeveel bestanden staan er in de map `sites-available` van Apache? (Tip: die staat ergens in `/etc`.)
2. Hoe heet de map in `/var/www`?
3. Ga met **één** `cd`-commando vanuit je thuismap naar `/var/log/apache2`. Welke bestanden staan daar? Bekijk ze ook met `ls -la`: wat zou de pijl `->` betekenen?
4. Je staat in `/var/log/apache2`. Ga met **één** `cd`-commando naar `/var/www`, en gebruik daarbij `..`. Hoe ziet je commando eruit?

### 4) Mappen en bestanden

Nu ga je zelf dingen maken. Ga eerst naar `/home`:

```bash
cd /home
```

| Commando | Wat doet het? |
|---|---|
| `mkdir game` | maak de map `game` |
| `mkdir -p game/levels/level1` | maak meerdere mappen in één keer, ook de tussenliggende |
| `touch speler.txt` | maak een leeg bestand |
| `echo "tekst" > bestand.txt` | schrijf tekst **in** een bestand (wat er al stond, wordt **overschreven**!) |
| `echo "tekst" >> bestand.txt` | voeg tekst **onderaan** een bestand toe |
| `cat bestand.txt` | laat de inhoud van een bestand zien |
| `cp bron.txt kopie.txt` | kopieer een bestand |
| `mv oud.txt nieuw.txt` | verplaats of hernoem een bestand |
| `rm bestand.txt` | verwijder een bestand (er is **geen** prullenbak!) |
| `rm -r map` | verwijder een map met alles erin |

Probeer het verschil tussen `>` en `>>` uit:

```bash
echo "regel 1" > test.txt
echo "regel 2" >> test.txt
cat test.txt
echo "regel 3" > test.txt
cat test.txt
```

> 💡 **Beantwoord in je logboek:** wat gebeurde er met *regel 1* en *regel 2* na het laatste `echo`-commando? Waarom?

**🎯 Uitdaging: bouw je eigen game-project**

Maak in `/home` de volgende mappen en bestanden. Je krijgt **geen** commando's: gebruik de tabel hierboven.

```
/home/game
├── README.txt        → met daarin de naam van je game
├── levels
│   ├── level1
│   │   └── vijanden.txt   → met 3 vijanden, elk op een eigen regel
│   └── level2
└── spelers
    └── highscores.txt     → met 3 regels, bijv. "Sam 1200"
```

Daarna:
- Laat met `cat` de inhoud van `vijanden.txt` en `highscores.txt` zien.
- Voeg met één commando een **vierde** highscore toe aan `highscores.txt`, zonder de andere te verliezen.
- Kopieer `vijanden.txt` naar `level2`.
- Hernoem `level2` naar `bonuslevel`.

In stap 5 installeer je een programma waarmee je je bouwwerk in één keer kunt controleren!

### 5) Programma's installeren en lol in de terminal

Op Linux installeer je programma's met een **pakketbeheerder**. Op Debian is dat `apt`. Het werkt een beetje als een appstore: eerst haal je de nieuwste lijst met programma's op, daarna installeer je wat je wilt.

```bash
apt update
apt install tree
```

> 💡 `apt update` installeert zelf niets: het ververst alleen de lijst met beschikbare programma's. Sla je het over, dan krijg je bij het installeren vaak de foutmelding `Unable to locate package`.

**Controleer je game-project** van stap 4:

```bash
tree /home/game
```

Lijkt het op de tekening uit stap 4 (met `bonuslevel` in plaats van `level2`)? 🎉

**Nu wordt het leuk.** Installeer de volgende programma's. Je kunt meerdere programma's in één keer installeren door ze achter elkaar te zetten:

```bash
apt install -y --no-install-recommends nano figlet toilet cowsay lolcat sl cmatrix htop
```

> 💡 `-y` betekent: antwoord automatisch *yes* op de vraag of je het zeker weet.
> `--no-install-recommends` betekent: installeer alleen wat echt nodig is, en geen extra *aanbevolen* pakketten. Zonder deze optie installeert `apt` ook toetsenbordinstellingen, en dan krijg je een vraagscherm over je toetsenbord.

Probeer ze uit:

```bash
figlet Hallo
toilet -f future Linux is cool
cmatrix
htop
```

- `cmatrix` en `htop` stop je met `q` of `Ctrl+C`.
- `htop` laat alle **processen** zien die nu draaien, en hoeveel geheugen en processorkracht ze gebruiken. Zie je het proces `apache2`?

Probeer nu ook:

```bash
cowsay Boe!
```

Krijg je de melding `command not found`? Dat klopt! Sommige programma's (zoals spelletjes) worden in een andere map geïnstalleerd: `/usr/games`. Linux zoekt alleen in de mappen die in de variabele `PATH` staan:

```bash
echo $PATH
```

Staat `/usr/games` erbij? Nee. Daarom moet je voorlopig het hele pad typen:

```bash
/usr/games/cowsay Boe!
/usr/games/sl
```

**De pipe `|`**
Met het teken `|` (de *pipe*) stuur je de uitvoer van het ene programma door naar het volgende. Zo kun je programma's combineren:

```bash
figlet Hallo | /usr/games/lolcat
ls -la / | /usr/games/lolcat
date | /usr/games/cowsay
```

**🎯 Uitdaging: spreuk van de dag**
- Maak in `/home/game` het bestand `spreuken.txt` met daarin minstens 5 spreuken of grappen, elk op een eigen regel. Gebruik `echo` met `>` en `>>`.
- Het commando `shuf -n 1 bestand.txt` kiest één willekeurige regel uit een bestand. Combineer `shuf` met een pipe en `cowsay`, zodat een koe een willekeurige spreuk uit jouw bestand zegt.
- Voer je commando een paar keer uit (pijltje omhoog!). Krijg je steeds een andere spreuk?

Bonus: `cowsay -l` laat zien welke andere dieren er zijn. Met `cowsay -f dragon` krijg je een draak.

### 6) Je terminal pimpen met nano

`nano` is een eenvoudige teksteditor op de commandline. Je opent een bestand met `nano bestandsnaam`. Onderaan het scherm zie je de belangrijkste sneltoetsen (`^` betekent `Ctrl`):

- `Ctrl+O` en daarna `Enter`: opslaan
- `Ctrl+X`: afsluiten
- `Ctrl+W`: zoeken

Elke keer dat je inlogt, leest Linux het bestand `.bashrc` in je thuismap. Wat je daarin zet, wordt automatisch uitgevoerd. Daarmee ga je je terminal persoonlijk maken.

- Ga naar je thuismap en bekijk met `ls -la` of het bestand `.bashrc` er staat. Waarom zie je het niet met alleen `ls`?
- Open `.bashrc` in nano:

```bash
nano ~/.bashrc
```

- In het bestand staan al een paar regels die met `#` beginnen. Dat is **commentaar**: Linux slaat die regels over. Zoek de volgende regels op en haal het `#` aan het begin weg, zodat `ls` kleuren gaat gebruiken:

```bash
export LS_OPTIONS='--color=auto'
eval "$(dircolors)"
alias ls='ls $LS_OPTIONS'
alias ll='ls $LS_OPTIONS -l'
alias l='ls $LS_OPTIONS -lA'
```

- Ga helemaal naar het einde van het bestand en voeg de volgende regels toe. Vervang `<naam>` door je eigen naam:

```bash
# programma's in /usr/games ook kunnen starten zonder het hele pad
export PATH=$PATH:/usr/games

# een gekleurde prompt
PS1='\[\e[1;35m\]\u\[\e[0m\]@\[\e[1;36m\]\h\[\e[0m\]:\[\e[1;33m\]\w\[\e[0m\]\$ '

# een welkomstbanner
figlet "Hoi <naam>" | lolcat
```

- Sla op en sluit nano af.
- Laad je `.bashrc` opnieuw in (of log uit met `exit` en log opnieuw in):

```bash
source ~/.bashrc
```

Je ziet nu een welkomstbanner, een gekleurde prompt, en `ls` gebruikt kleuren. Probeer ook `cowsay Boe!` en `ll`. Werkt het nu wel zonder het hele pad?

> 💡 **Beantwoord in je logboek:**
> - Wat doet de regel `export PATH=$PATH:/usr/games`?
> - Wat is een `alias`? Maak in `.bashrc` zelf een alias `spreuk` die een willekeurige spreuk uit je `spreuken.txt` laat zien met `cowsay` (uit stap 5).

Bonus: de welkomstbanner mag je helemaal zelf ontwerpen. Met `showfigfonts` zie je welke lettertypes er zijn. Gebruik er een met `figlet -f lettertype "tekst"`, bijvoorbeeld `figlet -f slant "Hoi"`.

### 7) 🏴‍☠️ Eindbaas: de schattenjacht

Op een eiland in je container ligt een schat verstopt. Om hem te vinden heb je alles nodig wat je vandaag hebt geleerd, plus een paar nieuwe commando's die je onderweg tegenkomt.

**De schattenjacht klaarzetten**
Dit is de enige keer dat je een lang stuk code mag kopiëren en plakken. Het is *docentcode*: het bouwt het eiland voor je op. Kopieer het hele blok en plak het in één keer in je terminal. (Spieken in de code mag, maar dan is de lol eraf!)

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

**Spelregels**
- Begin met `cat /home/schattenjacht/LEESMIJ.txt` en volg de aanwijzingen.
- Noteer in je logboek **elk** commando dat je gebruikt, en wat je ermee ontdekte.
- Kom je een commando tegen dat je nog niet kent (`grep`, `tail`, `chmod`)? Zoek op wat het doet en schrijf dat in je logboek. Met `grep --help` krijg je een korte uitleg van het commando.
- Vastgelopen? Vraag eerst een klasgenoot om een **hint** (niet om het antwoord!).

Heb je de schat gevonden? Maak een screenshot van de felicitatie voor je logboek. 🏆

> 💡 **Beantwoord in je logboek:**
> - Wat doen `grep`, `tail` en `chmod +x`?
> - Waarom moest je `./slot.sh` typen en niet gewoon `slot.sh`? (Denk aan wat je over `PATH` hebt geleerd.)

## Klaar?

> 💡 Je logboek staat nu vol met commando's. Die heb je nodig in **deel 2**, waarin je een eigen website host op de domeinnaam `mijnwebsite.local`. Sla je logboek goed op!
