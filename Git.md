## Algemeen

Werken met git is een belangrijk onderdeel van het project. 
Als je de basisconcepten van git nog niet goed begrijpt, bekijk dan zeker eens het volgend materiaal:

* Pluralsight
     * [Basisconcepten van Git](https://www.pluralsight.com/courses/code-school-git-real)
     * [Hoe werkt Git onder de motorkap?](https://www.pluralsight.com/courses/how-git-works)
* [Git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)

## Getting started

Voor dit project zal er gewerkt worden met GitHub Classroom. Het idee is dat je een online kopie neemt van de repository van de lectoren (die de startcode bevat). Enkel jouw team zal toegang hebben tot deze repository.

Om verder te kunnen gaan heb je een github account nodig. Als je er nog geen hebt, ga dan naar [https://github.com](https://github.com) en registreer je.

### Voeg je bij een team

Jouw lector zal je een teamnaam toewijzen. Deze zal de vorm _Army[nn]_ hebben waarbij _[nn]_ een volgnummer is. Bijvoorbeeld: _Army04_.

Als je een teamnaam hebt gekregen ga je naar de volgende url: [https://classroom.github.com/g/RjldaIYQ](https://classroom.github.com/g/RjldaIYQ)

Op deze pagina heb je twee mogelijkheden:
* 'Join' een team dat al bestaat (een ander teamlid heeft het team al aangemaakt)
* Maak zelf een nieuw team aan als jij het eerste teamlid bent. Gebruik _Army[nn]_ als naam (vervang _[nn]_ door je teamnummer.

Spreek goed af wie het team aanmaakt. Probeer dubbele teams te vermijden.

Teams die niet voldoen aan de juiste naamgeving worden verwijderd.

Voor elk team wordt er (automatisch) een **online** kopie gemaakt van deze repository. 

GitHub Classroom zal je de url van je team repository (je online kopie) tonen.
Deze zal volgende vorm hebben: _https://github.com/pxlit-projects/stratego-army[nn]_ waabij _[nn]_ je teamnummer is.
Surf naar deze url en sla hem op in je favorieten.

De volgende stap is om een **lokale** kopie (clone) te maken van de repository van je team.

## Clone je team repository

In deze handleiding tonen we hoe je Visual Studio kan gebruiken om met git te werken. Je bent echter vrij om je eigen favoriete git tool te gebruiken (command line, GitHub Desktop, ...).

* Start Visual Studio en selecteer "Clone a repository".

![Clone in Visual Studio](images/clone_vs.png)

* Surf met een browser naar de repository **van je team** en klik op de _Clone or download_ knop bovenaan rechts.
* Kopieer de url van je repository

![Get clone url](images/clone_url.png)

* Plak de url in Visual Studio in het veld "Repository Location".
* Kies een lokaal pad. Dit is de folder waarin de bestanden van de repository gekopieerd zullen worden.
* Klik op de _Clone_ knop.

![Clone in Visual Studio](images/clone_vs_2.png)

Nu heb je een lokale kopie van de online team repository en kan je aan de frontend en backend beginnen werken.

# Aan de slag
Om functionaliteit toe te voegen aan de frontend of backend open je de gewenste bestanden in je favoriete tool. 
Voor de frontend kan dit _WebStorm_ of _Visual Studio Code_ zijn. Voor de backend open je het .sln bestand (solution) in _Visual Studio 2019_.

Je kan bestanden toevoegen, wijzigen of wissen. 
Git zal automatisch detecteren welke bestanden gewijzigd, toegevoegd of gewist zijn.

In git werkt ieder teamlid aan zijn eigen lokale kopie van de code.
Als je klaar bent met een stuk code, dan deel je deze code best met je teamgenoten. 
Hiervoor doorloop je 3 stappen:

1. Maak een **lokale commit** (een lokaal restore point) waarin je wijzigingen vervat zitten.
2. Voeg deze commit toe aan de online versie van de code door een **push** te doen naar de **remote** *repository*.
3. Vraag aan je teamgenoten om de nieuwe versie van de code binnen te halen door ze een **pull** te laten doen.

Waar nodig gaat git code van jou automatisch samenvoegen met de code van anderen (**merge commit**). 
Als dat niet automatisch lukt, dan is er een **merge conflict** (bijvoorbeeld als je met 2 hetzelfde bestand hebt aangepast). 
In dat geval zal je de conflichten manueel moeten oplossen vooraleer de *merge commit* gemaakt kan worden. Dit wordt verderop meer toegelicht.

## Commits
Zorg dat je start met de laatste versie van de code (zie *Pull*) en begin te werken aan de code. 
Zodra je een werkend geheel hebt kan je beslissen om je code te delen met je teamgenoten. 
Een eerste stap hierin is het maken van een commit die je wijzigingen bevat:

* Ga via het menu bovenaan naar *Git -> Commit or Stash...*

![Git - Menu](images/git_menu.png)
![Git - Commit](images/git_commit.png)

* Hier kan je eventueel controleren wat er allemaal gewijzigd is. Als je dubbelklikt op een bestand dan krijg je de verschillen met de vorige versie te zien.
* Elke commit heeft een omschrijving. Vul minstens 1 regel in die samenvat wat er (functioneel) gewijzigd is. Eventueel voeg je nog een lege regel toe gevolgd door een meer uitgebreide omschrijving.
* Klik op *Commit All* om de wijzigingen lokaal vast te leggen in een commit.

Als je een commit hebt gemaakt, dan wil dat nog niet zeggen dat je teamgenoten deze code ook hebben. 
Om daarvoor te zorgen, moet je eerst je lokale commit met een *push* toevoegen aan de online code in GitHub (*remote* repository).

## Synchronisatie
Een commit bevat de wijzigingen ten opzichte van de vorige commit. Commits zijn dus aan elkaar gelinkt als een ketting. 
Als je in team werkt is het belangrijk dat iedereen (uiteindelijk) lokaal werkt met dezelfde ketting van commits. 
Dit kan doordat elk teamlid zijn/haar commits synchroniseert met een centrale online (remote) repository (de *origin*).

Synchronisatie bestaat uit 2 delen:

* Enerzijds ga je code (commits) van de remote repository binnenhalen (**= Pull**).
* Anderzijds ga je je eigen code (commits) toevoegen aan de remote remote repository (**= Push**)

### Pull
Een pull omvat eigenlijk 2 acties:

1. Download alle nieuwe commits van de remote repository (**=fetch**)
2. Als er een lokale commit is, voeg deze dan samen met de laatste commit van de remote repository in een nieuwe *merge commit* (**=merge**) 

Als je enkel wil kijken of er wijzigingen van teamgenoten zijn, dan klik je op *fetch* (menu bovenaan: *Git -> Fetch). 
Als je de wijzigingen ook onmiddellijk wil samenvoegen met je lokale commits dan klik je op *Pull* (menu bovenaan: *Git -> Fetch).

**Let op: lokale wijzigingen die niet in een commit zitten, gaan bij een *Pull* mogelijks verloren!!!** Sla je lokale wijzigingen eerst op in een commit.

Na een fetch of pull kan je de geschiedenis van de commits bekijken via *Git -> View Branch History*.

![Git - Branch history](images/git_branch_history.png)

In de branch history kan je mooi zien wanneer er meerdere commits gebaseerd waren op dezelfde commit en wanneer deze samengevoegd zijn in een merge commit.

Doe regelmatig een pull. Om zo de kans op conflicten bij het mergen te minimaliseren.

### Push
Klik in het menu bovenaan op *Git -> Push* om de commits die je lokaal hebt staan toe te voegen aan de remote repository (*origin*). 
De *origin* is de online kopie van de code in GitHub. 

Doe regelmatig een push en laat je teamgenoten weten dat er wijzigingen zijn zodat zij een pull kunnen doen.
**Hoe langer je wacht met het pushen van je code, hoe groter de kans is op merge conflicten!**

Via *Git -> View Branch History* kan je ook een push doen.
Je kan daar mooi zien welke commits er lokaal zijn, maar nog niet in de remote repository (*origin*). 
Dat zijn de *Outgoing* commits. Bij de *Outgoing* commits staat ook een *push* link om deze commits te pushen naar de remote.

![Git - Push](images/git_push.png)
![Git - Branch history - Outgoing](images/git_push_branch_history.png)

### Merge conflicten

Als een lokale commit en een remote commit samengevoegd worden (merge) dan kunnen er zich conflicten voordoen als beide commits wijzigingen doen op dezelfde plaatsen. 

Via *Git -> Commit or Stash...* kan je onderzoeken bij welke bestander er problemen zijn. 
De bestanden met conflicten worden getoond onder *Unmerged changes*.

![Git - Merge conflict](images/git_merge_conflict.png)

Dubbelklik op een bestand waarvoor je de conflicten wil oplossen. 
Het bestand wordt in 3-voud getoond:

* Links de versie in de commit in de *origin*
* Rechts de versie in de lokale commit
* Beneden de versie na de merge

Overal waar er rode markeringen zijn, zijn er conflicten.
Je kan aanvinken welke wijzigingen je wil houden in de linker en rechter versie. 
Of je kan ook beneden rechtstreeks nieuwe code typen.

![Git - Merge file](images/git_merge_file.png)

Als je de conflicten in het bestand hebt opgelost, klik je rechts boven op *Accept Merge*:

![Git - Accept merge](images/git_merge_accept.png)

Als alle conflicten in alle bestanden opgelost zijn, kan je op *Commit Staged* klikken om de merge op te slaan in een lokale commit.

![Git - Commit merge](images/git_merge_commit.png)

**Enkele tips om merge conflicten te vermijden:**

* Doe voor dat je aan iets nieuws begint eerst een pull (Minstens 1 keer per dag)
* Maak kleine commits. Hoe groter een commit, hoe meer kansen dat er conflicten zullen zijn.
* Push elke commit die je maakt en laat je teamgenoten weten dat er nieuwe code klaar staat.

### Synchroniseren met de code van de lectoren

Het is mogelijk dat de lectoren wijzigingen maken aan de originele startcode (de repository waarvan je online team repository een kopie is). 
Om deze wijzigingen in jouw project te krijgen ga je als volgt te werk:

#### Bij de eerste wijziging

Als je voor het eerst wijzigingen van de originele startcode gaat binnen halen, dan moet je eenmalig een git configuratie uitvoeren: 

* Ga in het menu bovenaan naar *Git -> Manage Remotes...*
     * Er is 1 remote geconfigureerd, namelijk de *origin*. Deze wijst naar de online repository van je team. 
* Voeg een nieuwe remote **_upstream_** toe die wijst naar de online repository van de lectoren
     * Klik op de *Add* knop.
         * Name: *upstream*
         * Fetch: https://github.com/pxlit-projects/stratego.git
         * Push: https://github.com/pxlit-projects/stratego.git   
     * Klik op *Save*

Als de _upstream_ repository geconfigureerd is, dan kan je de nieuwe commits van de upstream repository binnen halen en mergen als volgt: 

* Open een command prompt en ga naar de folder waarin je lokale clone van de repository staat (Via het menu bovenaan kan je een command prompt openen die onmiddelijk naar de juiste folder wijst: *Git -> Open Repository in -> Command Prompt*).
    * Type het commando **_git pull upstream main --allow-unrelated-histories_**. Dit commando haalt de commits van de lectoren binnen en probeert deze te mergen met jouw laatste commit (**Let op: lokale wijzigingen die niet in een commit zitten, gaan bij een *Pull* mogelijks verloren!!!**).
* Sluit de command prompt. In het _Branch History_ venster zie je nu commits (die van de lectoren en eventueel een merge commit) die je kan pushen naar de online repository van je team (_origin_). Mogelijks is bij de pull de merge niet gelukt door conflicten en zal je niet kunnen pushen. Los dan eerst de conflicten op zoals omschreven in de sectie *Merge conflicten*. Kies bij het mergen steeds voor de versie van de lectoren (remote). Commit de merge en probeer dan nog eens te pushen.
* Na het pushen breng je de andere teamleden op de hoogte zodat zijn een pull van de _origin_ kunnen doen.

#### Bij de volgende wijzigingen

* Open een command prompt en ga naar de folder waarin je lokale clone van de repository staat (Via het menu bovenaan kan je een command prompt openen die onmiddelijk naar de juiste folder wijst: *Git -> Open Repository in -> Command Prompt*).
    * Type het commando **_git pull upstream main_**. Dit commando haalt de commits van de lectoren binnen en probeert deze te mergen met jouw laatste commit. (Ter info: het commando _git pull origin main_ haalt de commits van de online repository van je team binnen.)
    * **Let op: lokale wijzigingen die niet in een commit zitten, gaan bij een *Pull* mogelijks verloren!!!**
* Sluit de command prompt. In het _Branch History_ venster zie je nu commits (die van de lectoren en eventueel een merge commit) die je kan pushen naar de online repository van je team (_origin_).
* Na het pushen breng je de andere teamleden op de hoogte zodat zijn een pull van de _origin_ kunnen doen.