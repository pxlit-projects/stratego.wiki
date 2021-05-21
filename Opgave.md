# Stratego
In dit project maken jullie een versie van het bekende bordspel **Stratego**. In dit spel is het de bedoeling om jouw team strategisch op te stellen en daarna de vlag van je tegenstander te bemachtigen.

De regels van het spel kan je o.a. op [Wikipedia](https://nl.wikipedia.org/wiki/Stratego) vinden.

In eerste instantie maken jullie met het team een versie waarmee je tegen een andere menselijke speler kan spelen.
Als eventuele extra kunnen jullie er in een latere fase voor zorgen dat het spel ook tegen een computerspeler gespeeld kan worden. Dit is een extra.

Om het geheel te realiseren, moeten er twee grote componenten ontwikkeld worden: de **backend** en de **frontend**

## Backend

De backend moet ervoor zorgen dat alle nodige data beschikbaar is voor de frontend. Enkele zaken waarvoor de backend zorgt: gebruikers registreren, gebruikers bijhouden in de database, checken van login gegevens, matchmaking, actieve spelletjes bijhouden, het communiceren van acties tijdens deze spelletjes, ...

Jullie moeten deze component in .NET ontwikkelen. We hebben al een groot stuk van de backend voor jullie voorzien, waarbij jullie het vervolg zelf moeten uitwerken. In deze git repository (zie 'Backend/Source') vinden jullie een skelet waarin jullie _**enkele gaten**_ moeten opvullen. 
In deze Wiki geven we wat [uitleg over de werking die we verwachten van de backend](Backend).

De backend zal in eerste instantie lokaal gehost worden. Spelers zullen in dat geval enkel tegen elkaar kunnen spelen als ze op dezelfde laptop elk een eigen browser-tab openen en gebruiken. Als extra kunnen jullie er eventueel voor zorgen dat de applicatie ook echt online gespeeld kan worden.

## Frontend

De [frontend](Frontend) zal gemaakt worden met webtechnologie. (HTML, CSS, JavaScript) Jullie hebben hiervoor de nodige kennis opgedaan in de vakken **Web Essentials** en **Web Scripting**.
Jullie bepalen als team zelf hoe de applicatie er precies uit zal zien. Houd hierbij rekening dat de applicatie intuïtief en gebruiksvriendelijk moet zijn voor de spelers. Ga bijvoorbeeld eens kijken bij andere online versies van het spel om wat inspiratie op te doen. Overleg met je team welke elementen er in de layout moeten zitten en waar die best geplaatst worden.

Pas zo goed mogelijk de aangeleerde methoden uit de twee bovenstaande vakken toe om een robuuste applicatie te bouwen. De code moet leesbaar en makkelijk uitbreidbaar zijn, zodat je teamgenoten er steeds aan kunnen verder werken.

Op de pagina over de [frontend](Frontend) kan je nog wat extra tips vinden.

## Het spel

Een speler kan een account maken en hiermee inloggen. Eens ingelogd, kan de speler een andere speler uitdagen of een [*quick game*](https://stratego.fandom.com/wiki/Stratego_Quick_Game) starten, waarmee hij gematcht wordt met de eerst mogelijk andere speler. Voorzie dus een scherm waarop de speler terecht komt na inloggen. Vanop deze pagina kan het spel gestart worden op één van deze manieren, al dan niet met een aantal opties i.v.m. de regels die toegepast zullen worden tijdens het spel.

Bij de start van een spel moet de speler eerst al de pionnen van zijn leger plaatsen. Alle beschikbare speelstukken moeten in het startgebied van de speler gezet worden. De backend doet de nodige checks, maar de frontend kan ook zeker al wat foutieve acties voorkomen. Denk na over een duidelijke, snelle manier om deze _setup_ te kunnen realiseren.

Wanneer een speler tevreden is over de opstelling, geeft deze aan (aan de backend) dat hij of zij klaar is om het spel te starten. Wanneer beide spelers dit gedaan hebben, gaat het spel ook effectief van start. Elke speler ziet uiteraard zijn eigen leger, bij de tegenstander ziet hij enkel _**waar**_ een speelstuk staat, maar niet welk.

De spelers komen om de beurt aan zet en mogen dan een beweging doen met één speelstuk. Alle stukken bewegen op dezelfde manier: 1 vakje vooruit naar boven, onder, links of rechts. Enkel de Verkenner mag een onbeperkt aantal stappen vooruit gaan. Er zijn in het midden van het bord enkele vakjes waar geen enkel speelstuk in mag bewegen. Neem de regels eens door om zeker alles juist te implementeren. Denk er aan dat alle bewegingen op geldigheid gecheckt worden door de backend. In de frontend is dit dus niet absoluut noodzakelijk.

Wanneer een speelstuk naast het speelstuk van de tegenstander staat, kan dit _geslagen_ worden. Er wordt dan gekeken welk stuk de hoogte rang heeft (eigenschap _strength_ in de backend). Dit stuk wint het gevecht, het verliezende stuk verdwijnt van het bord. Bommen en vlaggen kunnen niet bewogen worden, bommen winnen tegen alle spelstukken, behalve de _mineur_. De maarschalk is het sterkste bewegende stuk, maar verliest wel van de spion - het zwakste stuk van het leger - in een rechtstreeks gevecht. Opnieuw, denk er aan dat al deze checks in de backend geïmplementeerd worden.

Wanneer een speler de vlag van de tegenstander slaat, stopt het spel onmiddellijk en heeft deze speler het spel gewonnen.

Na afloop van het spel wordt de speler terug gebracht naar het hoofdscherm met de mogelijkheid om een nieuw spel te starten. Eventueel kan er eerst nog een overzicht van het afgelopen spel getoond worden.

## <a name="minimalevereisten"></a>Minimale vereisten

We geven een overzicht van de minimale vereisten voor dit project. Als deze minimale vereisten aanwezig zijn bij de [eindpresentatie](#eindpresentatie) leveren ze 15 punten op voor een team met 4 leden. 3 punten hiervan zijn al te verdienen tijdens de [tussentijdse deadlines](#opvolging).

* Registratie van nieuwe gebruiker
* Inloggen met bestaande gebruiker
* (Automatisch) een tegenstander vinden in de wachtruimte
* Starten van nieuw spel (de [*quick game* variant](https://stratego.fandom.com/wiki/Stratego_Quick_Game))
* Plaatsen van leger
* Spel spelen
* Einde van het spel: winnaar tonen

**Een meer gedetailleerde omschrijving van de requirements vind je in de [user stories](User-stories).**

## <a name="extras"></a>Extra's

Wanneer de minimale vereisten van hierboven voldaan zijn, kunnen er extra's naar keuze toegevoegd worden. Hiermee kan je je als team onderscheiden van de rest en extra punten scoren.

**Begin pas aan de extra's als alle minimale vereisten klaar zijn.** Je krijgt geen punten voor extra's als de minimale vereisten niet aanwezig zijn.

We geven enkele ideeën, maar jullie zijn zeker vrij om - in samenspraak met de docenten - een eigen idee als extra te implementeren.

* Kiezen tussen Normal game(40 stukken, bord 10x10) en Quick game (2 punten). 
* Kiezen tussen automatching of kiezen wie van de anderen je in de waiting pool wil uitdagen (2 punten) 
* Je favoriete opstellingen bewaren en laden (in file) (2 punten)
     * In de backend zijn hiervoor al 2 "hooks" voorzien in het Api project (POST /api/game/id/upload-army-positions en  POST /api/game/id/download-army-positions) 
* Een random opstelling genereren (die daarna nog manueel aangepast kan worden) (1 - 2 punten, afhankelijk van de intelligentie van het algoritme) 
     * In de backend is hiervoor een "hook" voorzien in het Api project (POST /api/game/id/position-all-pieces)
* Overzicht tonen van de geslagen stukken van de tegenstander en de eigen geslagen stukken (1 punt) 
* Mogelijke vakken tonen waarnaar een stuk kan schuiven als je er op klikt (door een CSS effect op die vakken) (1 punt)  
     * In de backend is hiervoor een "hook" voorzien in het Api project (GET /api/game/id/pieces/pieceId/possible-targets)
* Informatie tonen van een stuk als je er op klikt (rank, mogelijke bewegingen, extra info (bv. spion kan maarschalk verslaan)) (1 punt) 
* Beperkte tijd per beurt (aftelklok tonen) (1 punt) 
* Animatie bij het verschuiven van een stuk (sliden ipv verspringen) (1 punt) 
* Sound effect / animatie bij een battle / ontploffing (1 punt) 
* Ranking van spelers bijhouden (database). In de waiting pool wordt er rekening gehouden met de rank van de spelers om te matchen (3 punten)   
     * In *GameService.cs* zal je gebruik kunnen maken van de *IUserRepository* die geïnjecteerd wordt in de constructor. De implementatie van *IUserRepository*, namelijk *UserDbRepository* (in het Infrastructure project) verzorgt het ophalen en opslaan van gebruikers. Hier hoef je niets te wijzigen.
* Vrienden toevoegen / een vriend uitdagen (2 punten) 
     * In de backend zijn hiervoor een aantal hooks voorzien:
          * Api: een aantal endpoints waarvan de url begint met */api/friendships/*. De logica zit in *FriendshipsController.cs*. Hier zou je niets moeten wijzigen.
          * Infrastructure: een implementatie van *IUserRepository*, namelijk *UserDbRepository*. Deze verzorgt het ophalen en opslaan van gebruikers. Hier hoef je niets te wijzigen. 
* Hosting (2 punten) 
* Chatfunctie (3 punten) 
     * Om dit te implementeren in de backend zal je wijzigingen moeten doen aan het Api project. Tip: doe eens wat onderzoek naar *SignalR*. 
* Slimme AI (zeer uitdagend) (5 punten) 

### Wat met kleinere of grotere teams?
In uitzonderlijke gevallen kan het voorvallen dat een team niet uit 4 personen bestaat. In dat geval is de puntenverdeling als volgt:
* 2 leden: de minimale vereisten leveren 19 punten op. Het overige punt kan met een extra verdiend worden.
* 3 leden: de minimale vereisten leveren 17 punten op. De 3 overige punten kunnen met extra's verdiend worden.
* 5 leden: de minimale vereisten leveren 13 punten op. De 7 overige punten kunnen met extra's verdiend worden.

## Projectverloop

Aangezien jullie in team gaan werken, zullen jullie een git repository gebruiken om de laatste versie van jullie project voor iedereen beschikbaar te maken. Jullie hebben in het vak Web Essentials enkele opdrachten in git moeten uitvoeren, dus hebben al enige kennis hiervoor. Meer uitleg over het werken met git voor dit project vind je op de [Git pagina](Git)

Voorzie ook een communicatietool waarmee jullie makkelijk met elkaar kunnen communiceren wanneer jullie niet samen zitten. De keuze is vrij, tools als Slack, Discord, Microsoft Teams, ... zijn allemaal prima opties hiervoor.

Om jullie een duidelijk overzicht te geven van de verschillende componenten die geïmplementeerd moeten worden, hebben we al een lijst met [user stories](User-stories) voorzien. Neem zeker eens een kijkje, het hele project wordt opgedeeld in een aantal subtaken, om het geheel **overzichtelijk** en **opdeelbaar** te maken.

We raden zeker aan om af en toe aan pair programming te doen, waarbij één student code schrijft en de andere mee volgt om zo mee te denken en onmiddellijk fouten op te sporen. Dit is een vaak gebruikte techniek die zeker nuttig kan zijn.
Probeer te voorkomen dat het hele team op één scherm bezig is. Dit vertraagt het project omdat er maar één persoon actief bezig is. Het is beter om jullie op te delen in twee paren (bv. front- en backend) en zo aan pair programming te doen. 

## Verplichte aanwezigheid

Iedereen is **verplicht aanwezig** op alle begeleide projectsessies, voor de **volledige duur** van de sessie!

Bij gewettigde afwezigheid, moet je dit zo snel mogelijk melden aan je teamleden en de docent.
Wanneer je te vaak afwezig bent (zelfs gewettigd), kan je niet slagen voor het project.

Precieze info kan je vinden in de [studiegids](https://ibamaflexweb.pxl.be/BMFUIDetailxOLOD.aspx?b=1&c=1&a=68733).

## <a name="opvolging"></a>Opvolging

We maken per team een MS Team aan waarin jullie kunnen communiceren met elkaar en de vaklectoren. Feedback- en evaluatiemomenten vinden plaats in deze teams. Jullie zorgen dat jullie beschikbaar zijn in MS Teams gedurende elke sessie van het project. (de hele duur!)

Er zullen enkele tussentijdse deadlines plaatsvinden, om jullie vooruitgang beter in te kunnen schatten. 
Jullie kunnen hier telkens al een punt mee verdienen dat in het eindresultaat meegeteld zal worden.

**Deadline 1 - Week 3:** Registratie en login moet werken. (1 punt)

**Deadline 2 - Week 5:** Wachtruimte vervoegen, spel (automatisch) starten en het plaatsen van het leger). (2 punten)

**Finale versie - Week 7:** Eindpresentatie. Resultaat afgewerkte applicatie/game.

## <a name="eindpresentatie"></a>Eindpresentatie

Na afloop van het project wordt er een eindpresentatie gegeven door het hele team. Hierin wordt een demo gegeven van de geïmplementeerde applicatie. Er worden ook enkele inhoudelijke en technische vragen gesteld door de vaklectoren. Elk teamlid moet kunnen antwoorden op vragen uit elk component van de oplossing.

## Evaluatie

Het team krijgt een groepscijfer op 20 (grootste deel op basis van de 
 eindpresentatie, deels tussentijdse deadlines, deels backend tests). Dat cijfer kan nadien in positieve of negatieve zin bijgestuurd worden door een peer-evaluatie. Bijvoorbeeld 12/20 voor het team, kan individueel  16/20 worden of 7/20. Daarnaast kunnen de lectoren het cijfer ook bijsturen op basis van vaststellingen, zoals studenten die geen bijdrage leveren, geen *git commits* doen, ...

Zoals eerder aangehaald werd, worden de punten als volgt toegekend:
* 15/20 te behalen met minimale vereisten
  * 3 punten hiervan te verdienen tijdens tussentijdse deadlines
* Rest van de punten te verdienen met geïmplementeerde [extra's](#extras)
