# User stories

## User story overzicht

| Story ID | Naam |
|:---------|:-----|
|[Story 1](#story1) | Als gebruiker kan ik mij registreren. |
|[Story 2](#story2) | Als geregistreerde gebruiker kan ik inloggen. |
|[Story 3](#story3) | Als ingelogde gebruiker kan ik wachten op tegenstanders. |
|[Story 4](#story4) | Als ingelogde gebruiker in de wachtruimte kan ik informatie opvragen over mijn status in de wachtruimte.  |
|[Story 5](#story5) | Als ingelogde gebruiker in de wachtruimte wordt ik gekoppeld aan een tegenstander. |
|[Story 6](#story6) | Als ingelogde gebruiker in de wachtruimte kan ik beslissen om de wachtruimte te verlaten. |
|[Story 7](#story7) | Als speler zie ik een leeg spelbord. |
|[Story 8](#story8) | Als speler krijg ik informatie over het spel. |
|[Story 9](#story9) | Als speler kan ik mijn speelstukken op het spelbord plaatsen. |
|[Story 10](#story10) | Als speler kan ik aangeven dat ik klaar ben met het plaatsen van mijn speelstukken op het spelbord. |
|[Story 11](#story11) | Als speler zie ik waar mijn tegenstander zijn speelstukken heeft geplaatst. |
|[Story 12](#story12) | Als speler verplaats ik een speelstuk als het mijn beurt is. |
|[Story 13](#story13) | Als speler kan ik een speelstuk van mijn tegenstander aanvallen. |
|[Story 14](#story14) | Als speler krijg ik informatie over een aanval. |
|[Story 15](#story15) | Als speler kan ik het spel winnen door de vlag van mijn tegenstander te veroveren. |


## User story details

### <a name="story1">User story 1</a>

#### Beschrijving

| Story ID | 1                                                            |
| :------------------- | :----------------------------------------------------------- |
| Naam                 | Als gebruiker kan ik mij registreren zodat ik toegang krijg met mijn credentials (username en paswoord) tot de spelomgeving. |
| Screen               | Registration  screen                                         |
| Type                 | Frontend (backend is reeds volledig)                         |
| Script               | Als gebruiker die zich wenst te registreren vul ik de volgende informatie in:<br />-    E-mailadres  <br/>-    Username <br/>-    Wachtwoord  <br />-    Wachtwoord verificatie<br />Wanneer de gebruiker klikt op de "Registreer"-knop wordt gecontroleerd of alle velden ingevuld zijn. Daarna wordt gecontroleerd of beide ingevulde wachtwoorden identiek zijn en voldoen aan volgende regels:<br />Controleer vooraleer je het wachtwoord doorstuurt naar de backend dat het wachtwoord min. uit 6 karakters bestaat.<br />De ingevulde gegevens worden vervolgens verstuurd naar de backend. Indien de registratie succesvol is verlopen, wordt het login-scherm getoond zodat de gebruiker kan inloggen. Indien er een fout is opgetreden wordt de foutboodschap getoond. |
| Deadline             | week 3                                                       |
| Acceptance  criteria | - Er wordt een foutboodschap getoond indien er gegevens ontbreken.<br />- Er wordt een foutboodschap getoond indien beide paswoorden niet overeenkomen.<br />- Er wordt een foutboodschap getoond indien het wachtwoord te kort is.<br />- Er wordt een foutboodschap getoond indien er een fout is opgetreden in de backend bij het registeren van de gebruiker.<br />- Het login-scherm wordt getoond indien de registratie van de gebruiker correct is verlopen. Het e-mailadres van de geregistreerde gebruiker is reeds ingevuld zodat hij enkel zijn wachtwoord moet invullen. |
| Frontend pagina's    | register.html<br/>js/register.js                         |
| Backend URL          | http://{host}:{port}/api/Authentication/register             |


### <a name="story2">User story 2</a>

#### Beschrijving

| Story  ID           | 2                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als geregistreerde gebruiker kan ik inloggen in de spelomgeving. |
| Screen              | Login screen                                                |
| Type                | Frontend (Backend is reeds volledig)                         |
| Script              | Als geregistreerde gebruiker kan ik op de login pagina mijn e-mailadres en wachtwoord invullen. Wanneer ik op de "Inloggen"-knop druk worden mijn inloggegevens gecontroleerd door de backend. Indien de inloggegevens correct zijn wordt ik doorgestuurd naar de lobby pagina. |
| Deadline            | Week 3                                                       |
| Acceptatie criteria | - Er wordt een foutmelding getoond indien er gegevens niet zijn ingevuld.<br />- Er wordt een foutmelding getoond indien de inloggegevens niet correct zijn.<br />- De lobby pagina wordt getoond indien de gebruiker correct is ingelogd. |
| Frontend pagina's   | index.html<br/>js/login.js                         |
| Backend URL         | http://{host}:{port}/api/Authentication/token                |


### <a name="story3">User story 3</a>

#### Beschrijving

| Story ID | 3                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als ingelogde gebruiker kan ik mij toevoegen aan de wachtruimte (Waiting Pool). |
| Screen              | Lobby pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als ingelogde gebruiker kan ik op de lobby pagina op een knop drukken waardoor ik aan de wachtruimte (Waiting Pool) wordt toegevoegd. De gebruiker hoeft geen instellingen aan te passen. De default GameSettings zijn een quick game waarbij de gebruiker automatisch gekoppeld wordt aan een tegenstander. Op het scherm verschijnt een melding dat er een tegenstander wordt gezocht. |
| Deadline            | Week 5                                                     |
| Acceptatie criteria | - Op de lobby pagina krijg ik de mogelijkheid om mij toe te voegen aan de wachtruimte.<br/>- Wanneer ik ben toegevoegd aan de wachtruimte is dit duidelijk zichtbaar en krijg ik een boodschap dat er een tegenstander voor mij wordt gezocht. |
| Backend URL         | http://{host}:{port}/api/WaitingPool/join                    |
| Frontend pagina's   | lobby.html<br/>js/lobby.js                                   |

#### Backend testen

- GameCandidateFactoryTests
  - [ ] CreateNewForUser_ShouldCreateCandidateForUser
- GameCandidateTest
  - [ ] Constructor_ShouldInitializeProperly
- WaitingPoolTests
  - [ ] Join_ShouldCreateACandidateAndAddItUsingTheGameCandidateRepository

### <a name="story4">User story 4</a>

#### Beschrijving

| Story  ID           | 4                                                            |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als gebruiker in de wachtruimte kan ik informatie opvragen over mijn status in de wachtruimte. |
| Screen              | Lobby pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als ingelogde gebruiker kan ik informatie over mijn status in de wachtruimte opvragen. Zodra er één of meerdere tegenstanders beschikbaar zijn in de wachtruimte wordt er een nieuw spel aangemaakt voor mij en een willekeurige tegenstander (zie story 5). De unieke id van het nieuw aangemaakt spel wordt zichtbaar in de statusinformatie van mijn kandidatuur in de wachtruimte. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Zolang er geen tegenstander voor mij wordt gevonden, krijg ik een boodschap te zien dat er gewacht wordt op een tegenstander. |
| Backend URL         | http://{host}:{port}/api/WaitingPool/candidates/me           |
#### Backend testen
- WaitingPoolTests
  - [ ] GetCandidate_ShouldUseTheGameCandidateRepository

### <a name="story5">User story 5</a>

#### Beschrijving

| Story  ID           | 5                                                         |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als ingelogde gebruiker in de wachtruimte wordt ik gekoppeld aan een tegenstander. |
| Screen              | Lobby pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als gebruiker in de wachtruimte (GameCandidate) wordt ik gekoppeld aan een tegenstander zodra er een mogelijke tegenstander in de wachtruimte (WaitingPool) terecht komt. Op het ogenblik dat er een tegenstander voor mij wordt gevonden wordt er een nieuw spel (Game) aangemaakt. Het gegenereerde gameId wordt beschikbaar in mijn statusinformatie van mijn kandidatuur in de wachtruimte. Zodra het gameId gekend is wordt ik automatisch doorgestuurd naar de pagina game.html. Het nieuw aangemaakt spel bevat informatie over het spelbord (Board), beide spelers (HumanPlayer) en de legers van beide spelers (Army). In deze user story voorzie je enkel de quick game versie. In deze quick game versie bestaat een leger uit 10 speelstukken: 1 vlag, 2 bommen, 1 spion, 2 verkenners, 2 mineurs, 1 generaal en 1 maarschalk.  |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Zolang ik in de wachtruimte zit en er geen tegenstander voor mij wordt gevonden, krijg ik een boodschap te zien dat er gewacht wordt op een tegenstander.<br />- Zodra er een tegenstander is gevonden, wordt een nieuw spel aangemaakt en wordt de gameId van het nieuw aangemaakte spel doorgegeven via de statusinformatie van de kandidatuur van de wachtruimte.<br/>- Zodra het gameId bekend wordt, wordt ik automatisch doorverwezen naar de pagina game.html.<br/>- Alle relevante informatie van het nieuw aangemaakte spel kan opgevraagd worden. Zorg dat je endpoint correct werkt. Je moet nog geen informatie op de game.html pagina tonen. |
| Backend URL         | http://{host}:{port}/api/Game/{gameId}           |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen

- PiecesTests
  - [ ] Constructor_ShouldInitializePieceCorrectly
- GameCandidateTests<br/>
  - [ ] CanChallenge_ChallengerAlreadyInGame_ShouldReturnFailure<br/>
  - [ ] CanChallenge_ChallengedCandidateAlreadyInGame_ShouldReturnFailure<br/>
  - [ ] CanChallenge_ChallengeYourself_ShouldReturnFailure
  - [ ] CanChallenge_DifferentGameModes_ShouldReturnFailure
  - [ ] CanChallenge_AllValidationsPass_ShouldReturnSuccess
  - [ ] Challenge_ShouldUseCanChallengeMethod
  - [ ] Challenge_ShouldSetTheProposedOpponentAndReturnSuccess
  - [ ] Challenge_InvalidChallenge_ShouldReturnFailure
  - [ ] AcceptChallenge_AlreadyInGame_ShouldReturnFailure
  - [ ] AcceptChallenge_ChallengeWasForOtherCandidate_ShouldReturnFailure
  - [ ] AcceptChallenge_ValidChallenge_ShouldSetProposedOpponentAndReturnSuccess
- GameFactoryTests
  - [ ] CreateNewForUsers_ShouldCreateGameWith2HumanPlayers
- GameTests
  - [ ] Constructor_ShouldInitializeProperly
 - ArmyTests
   - [ ] Constructor_QuickGame_ShouldCreateArmyOf10Pieces
 - BoardCoordinatesTests
   - [ ] Constructors_ShouldInitializeProperly
   - [ ] IsOutOfBounds_ShouldReturnTrueWhenCoordinateIsNotWithinBoard
 - HumanPlayerTests
   - [ ] Constructor_ShouldInitializeProperly
 - BoardTests
   - [ ] Constructor_QuickGameBoard_ShouldInitializeAn8x8Board
   - [ ] Constructor_QuickGameBoard_ShouldHave3RowsOfHomeTerritoryForBothPlayers
   - [ ] Constructor_QuickGameBoard_ShouldHave2ObstaclesOf1by2
- InMemoryGameCandidateRepositoryTests<br/>
   - [ ] FindCandidatesThatCanBeChallengedBy_RepoContainsCandidatesThatCanBeChallenged_ShouldReturnThem
- BasicGameCandidateMatcherTests
   - [ ] SelectOpponentToChallenge_OneOrMoreCandidates_ShouldReturnTheFirst
   - [ ] SelectOpponentToChallenge_NoCandidates_ShouldReturnNull
- WaitingPoolTests<br/>
   - [ ] Join_WithAutoMatchingAndOtherCandidateWaiting_ShouldChallengeTheOtherCandidateAndCreateANewGame
   - [ ] Join_WithAutoMatchingAndNoOtherMatchingCandidatesWaiting_ShouldNotChallengeAnotherCandidate
- InMemoryGameCandidateRepositoryTests<br/>
   - [ ] FindCandidatesThatCanBeChallengedBy_RepoContainsNoCandidatesThatCanBeChallenged_ShouldReturnEmptyList

### <a name="story6">User story 6</a>

#### Beschrijving

| Story ID           | 6                                                           |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als ingelogde gebruiker in de wachtruimte, kan ik beslissen om de wachtruimte te verlaten. |
| Screen              | Lobby pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als ingelogde speler die wacht op een tegenstander in de wachtruimte (WaitingPool) kan ik op de lobby pagina op een knop drukken waardoor ik verwijderd wordt uit de wachtruimte (Waiting Pool). Nadat ik uit de wachtruimte verwijderd ben, heb ik wel terug de mogelijkheid om mij weer toe te voegen aan de wachtruimte. |
| Deadline            |  Week 7                                                   |
| Acceptatie criteria | - Enkel wanneer ik ben toegevoegd aan de wachtruimte, heb ik de mogelijkheid om de wachtruimte weer te verlaten.<br/> - Als ik de wachtruimte heb verlaten, heb ik steeds weer de mogelijkheid om mij weer toe te voegen aan de wachtruimte.  |
| Backend URL         | http://{host}:{port}/api/WaitingPool/leave                    |
| Frontend pagina's   | lobby.html<br/>js/lobby.js                                    |

#### Backend testen
- WaitingPoolTests
  - [ ] Leave_ShouldUseTheGameCandidateRepository                                               

### <a name="story7">User story 7</a>

#### Beschrijving

| Story  ID           | 7                                                          |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler die gekoppeld is aan een tegenstander zie ik een leeg spelbord. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als ingelogde speler die gekoppeld is aan een tegenstander zie ik een leeg spelbord met de correcte afmetingen ([*quick game* variant](https://stratego.fandom.com/wiki/Stratego_Quick_Game)).|
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Zodra ik gekoppeld wordt aan een tegenstander, wordt de spelpagina (game.html) geopend.<br/>- De eigenschappen van het spelbord worden opgevraagd aan de backend.<br/>- Een leeg spelbord met de correcte afmetingen wordt weergegeven op de spelpagina.<br/>- De territoria van het blauwe en het rode leger worden correct weergegeven.<br/>- De obstacles in het spelbord zijn duidelijk herkenbaar.  |
| Backend URL         | http://{host}:{port}/api/Game/{id}/board                    |
| Frontend pagina's   | game.html<br/>js/game.js                                    |

#### Backend testen
- GameServiceTests
  - [ ] GetBoardDto_Should_RetrieveTheGameFromTheRepositoryAndExtractADtoFromIt     
- BoardDtoFactoryTests
  - [ ] CreateFromBoard_ConvertsTheSquareMatrixOfTheGridToAJaggedArray
  - [ ] CreateFromBoard_GeneratesTheCorrectBoardSquareDtos


### <a name="story8">User story 8</a>

#### Beschrijving

| Story  ID           | 8                                                          |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik informatie over het spel. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler krijg ik informatie over het spel zoals welke kleur mijn leger heeft en welke speelstukken ik op mijn spelbord moet plaatsen. |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Als speler is het duidelijk welke kleur mijn leger heeft.<br/>- Als speler weet ik welke speelstukken ik op mijn spelbord moet plaatsen.<br/> |
| Backend URL         | http://{host}:{port}/api/Game/{id}                    |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen
- GameServiceTests
  - [ ] GetPlayerGameDto_Should_RetrieveTheGameFromTheRepositoryAndExtractADtoFromIt
- PlayerGameDtoFactoryTests
  - [ ] CreateFromGame_UsesAGameToGetTheInfoFromThePerspectiveOfThePlayer
- GameTests<br/>
  - [ ] IsStarted_ShouldBeFalseWhenAPlayerIsNotReady
  - [ ] IsStarted_ShouldBeTrueWhenBothPlayersAreReady
  - [ ] IsOver_ShouldBeTrueWhenOneOfTheArmiesIsDefeated
  - [ ] IsOver_ShouldBeFalseWhenNoArmyIsIsDefeated
  - [ ] IsPlayersTurn_ShouldAlwaysReturnFalseWhenTheGameIsNotStartedYet
  - [ ] GetPlayerById_ShouldReturnTheMatchingPlayer
  - [ ] GetPlayerById_NonExistingId_ShouldThrowApplicationException
  - [ ] GetOpponent_ShouldReturnTheOtherPlayer
- ArmyTests
  - [ ] FindPieces_SomePiecesAreDeath_ShouldOnlyReturnPiecesWithMatchingIsAliveProperty

### <a name="story9">User story 9</a>

#### Beschrijving

| Story  ID           | 9                                                     |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik mijn speelstukken op het spelbord plaatsen. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler kan ik op een gebruiksvriendelijke manier de beschikbare speelstukken ([*quick game* variant](https://stratego.fandom.com/wiki/Stratego_Quick_Game)) op het spelbord plaatsen. Een speler mag zijn speelstukken enkel in het eigen territorium plaatsen. Het lukt niet om een speelstuk te plaatsen op een co&ouml;rdinaat in het territorium van de tegenstander, of op een obstakel, of buiten het territorium. Als je een ongeplaatst speelstuk plaatst op een co&ouml;rdinaat waar reeds een speelstuk staat, wordt het reeds geplaatste speelstuk van het spelbord genomen. Als je een reeds geplaatst speelstuk plaatst op een co&ouml;rdinaat waar reeds eens speelstuk staat, worden de speelstukken van plaats verwisseld. Een geplaatst speelstuk kan ook steeds verplaatst worden naar een lege plaats in het eigen territorium.  |
| Deadline            | Week 5                                                       |
| Acceptatie criteria | - Een ongeplaatst speelstuk kan ik plaatsen op een lege plaats in mijn territorium.<br/>- Een reeds geplaatst speelstuk kan ik verplaatsen naar een lege plaats in mijn territorium.<br/>- Een ongeplaatst speelstuk kan ik plaatsen op een reeds ingenomen plaats in mijn territorium. Het oorspronkelijke speelstuk wordt van het spelbord genomen.<br/>- Een geplaatst speelstuk kan ik plaatsen op een reeds ingenomen plaats in mijn territorium, hierdoor worden beide speelstukken gewisseld.<br/>- Een speelstuk kan nooit op de plaats van een obstakel geplaatst worden.<br/>- Een speelstuk kan nooit in het territorium van de tegenstander geplaatst worden. |
| Backend URL         | http://{host}:{port}/api/Game/{id}/position-piece                    |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen
- GameServiceTests
  - [ ] PositionPiece_Should_RetrieveTheGameFromTheRepositoryAndPositionThePiece
- GameTests<br/>
  - [ ] PositionPiece_ShouldReturnFailureWhenGameIsAlreadyStarted
  - [ ] PositionPiece_ShouldRetrieveThePieceFromTheArmyAndPositionItOnTheBoard
- ArmyTests<br/>
  - [ ] GetPieceById_ShouldReturnThePieceWithTheMatchingId
  - [ ] GetPieceById_ShouldThrowApplicationExceptionWhenThePieceIsNotFound
- BoardTests<br/>
  - [ ] PositionPiece_ShouldReturnFailureWhenTargetCoordinateIsOutOfBounds
  - [ ] PositionPiece_ShouldReturnFailureWhenTargetIsAnObstacle
  - [ ] PositionPiece_ShouldReturnFailureWhenAPieceIsNotPositionedInHomeTerritory
  - [ ] PositionPiece_ValidEmptyTargetPosition_ShouldPositionThePiece
  - [ ] PositionPiece_TargetPositionContainsPiece_ShouldTakeOtherPieceOfTheBoard
  - [ ] PositionPiece_TargetAndSourcePieceAlreadyOnTheBoard_ShouldSwapThePieces
- BoardCoordinatesTests<br/>
  - [ ] IsOutOfBounds_ShouldReturnTrueWhenCoordinateIsNotWithinBoard


### <a name="story10">User story 10</a>

#### Beschrijving

| Story  ID           | 10                                                  |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik aangeven dat ik klaar ben met het plaatsen van mijn speelstukken op het spelbord. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler kan ik aangeven (bijv. met een knop) dat al mijn speelstukken op het spelbord zijn geplaatst en dat ik klaar ben om het spel te starten. Wanneer ook de tegenstander heeft aangegeven dat hij klaar is kan het spel beginnen. Zolang mijn tegenstander niet klaar is, krijgt ik een duidelijke boodschap. |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Indien niet alle speelstukken op het spelbord geplaatst zijn, kan de speler niet aangeven dat hij klaar is.<br/>- Wanneer alle speelstukken van een speler op een geldige positie op het spelbord zijn geplaatst, kan de speler aangeven dat hij klaar is en dat het spel gestart kan worden.<br/>- Zolang de tegenstander niet klaar is met het plaatsen (of verplaatsen) van zijn speelstukken, kan het spel niet starten en krijg ik een duidelijke boodschap dat er gewacht wordt tot de tegenstander klaar is. |
| Backend URL         | http://{host}:{port}/api/Game/{id}/ready                    |
| Frontend pagina's   | game.html<br/>js/game.js                                    |

#### Backend testen
- GameServiceTests
  - [ ] SetPlayerReady_Should_RetrieveTheGameFromTheRepositoryAndMarkThePlayerAsReady
- GameTests<br/>
  - [ ] SetPlayerReady_ShouldSetTheIsReadyPropertyOfThePlayer
- HumanPlayerTests
  - [ ] IsReady_SetTrue_ArmyNotPositionedYet_ShouldThrowApplicationException
  - [ ] IsReady_SetTrue_ArmyPositioned_ShouldSucceed
- ArmyTests<br/>
  - [ ] IsPositionedOnBoard_AllPiecesOnTheBoard_ShouldReturnTrue
  - [ ] IsPositionedOnBoard_NotAllPiecesOnTheBoard_ShouldReturnFalse|

### <a name="story11">User story 11</a>

#### Beschrijving

| Story  ID           | 11                                                         |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler zie ik waar mijn tegenstander zijn speelstukken heeft geplaatst.|
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler zie ik waar mijn tegenstander zijn speelstukken heeft geplaatst. Ik zie natuurlijk niet welke speelstukken hij waar heeft geplaatst. De speler met het rode leger mag steeds beginnen. Zodra ik een speelstuk mag verplaatsen krijg ik hierover een duidelijke melding. Als mijn tegenstander een speelstuk verplaatst, is dit duidelijk voor mij en krijg ik het resultaat van de verplaatsing te zien. Als speler zie ik steeds de positie van de speelstukken van de tegenstander.   |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als speler zie ik steeds de positie van de speelstukken van de tegenstander.<br/>- Als speler weet ik steeds wie aan de beurt is om een speelstuk te verplaatsen. |
| Backend URL         | http://{host}:{port}/api/Game/{id}                    |
| Frontend pagina's   | game.html<br/>js/game.js                |

#### Backend testen

- GameTests
  - [ ] IsPlayersTurn_ShouldReturnTrueForTheRedPlayerWhenNoMoveHasBeenMadeYet

### <a name="story12">User story 12</a>

#### Beschrijving

| Story  ID           | 12                                                          |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler verplaats ik een speelstuk als het mijn beurt is. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler kan ik mijn beweegbare speelstukken verplaatsen wanneer ik aan de beurt ben. De meeste speelstukken kunnen 1 stap horizontaal of verticaal verplaatst worden. De bom en vlag kunnen niet verplaatst worden. De verkenner kan meerdere stappen zetten. Het verplaatsen van een speelstuk is duidelijk zichtbaar op het spelbord. Het aanvallen van speelstukken is voor user story 13, in deze user story implementeren we enkel het verplaatsen van en speelstuk naar een geldige, lege plaats.  |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als speler kan ik de bommen (Bomb) en vlag (Flag) niet verplaatsen.<br/>- Als speler kan mijn verkenner een grotere aantal stappen zetten, hij kan echter niet over andere speelstukken heen springen.<br/>- Alle speelstukken uitgezonderd van bom, vlag en verkenner kunnen 1 stap horizontaal of verticaal zetten.<br/>- Diagonale verplaatsingen zijn niet toegelaten.<br/>- Als speler kan ik enkel een speelstuk verplaatsen als ik aan de beurt ben.<br/>- Als speler kan ik een speelstuk niet verplaatsen naar een plaats waar reeds een eigen speelstuk staat.    |
| Backend URL         | http://{host}:{port}/api/Game/{id}/move-piece                    |
| Frontend pagina's   | game.html<br/>js/game.js                            |

#### Backend testen

- GameServiceTests
  - [ ] MovePiece_Should_RetrieveTheGameFromTheRepositoryAndMoveThePiece
- GameTests
  - [ ] MovePiece_ShouldReturnFailureWhenGameIsNotStartedYet
  - [ ] MovePiece_ShouldReturnFailureWhenItsNotThePlayersTurn
  - [ ] MovePiece_ShouldRetrieveThePieceFromTheArmy_MoveItOnTheBoard_AndRememberTheMove
  - [ ] IsPlayersTurn_ShouldBeTrueIfTheOpponentMadeTheLastMove
- BoardTests
  - [ ] MovePiece_ShouldReturnFailureWhenTargetIsAnObstacle
  - [ ] MovePiece_PieceCannotMoveAnyDistance_ShouldReturnFailureWhenMovingOverMultipleSquares
  - [ ] MovePiece_PieceCanMoveAnyDistance_ShouldReturnFailureWhenJumpingOverAnObstacle
  - [ ] MovePiece_PieceCanMoveAnyDistance_ShouldReturnFailureWhenJumpingOverAPiece
  - [ ] MovePiece_ToEmptySquare_ShouldMoveThePieceToTheTargetPosition
BoardCoordinatesTests
  - [ ] GetStraightPathTo_LeftToRight_ShouldReturnCorrectPath
  - [ ] GetStraightPathTo_RightToLeft_ShouldReturnCorrectPath
  - [ ] GetStraightPathTo_UpToDown_ShouldReturnCorrectPath
  - [ ] GetStraightPathTo_DownToUp_ShouldReturnCorrectPath
  - [ ] GetStraightPathTo_NoStraightPathPossible_ShouldReturnAnEmptyList
SpecialPieceTests
  - [ ] BombAndFlagShouldNotBeMoveable
  - [ ] AScoutCanMoveAnyDistance

### <a name="story13">User story 13</a>
#### Beschrijving

| Story  ID           | 13                                                         |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik een speelstuk van mijn tegenstander aanvallen. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Als speler kan ik een speelstuk, met een geldige verplaatsing, verplaatsen naar een plaats waar een speelstuk van de tegenstander staat. Op dat ogenblik valt mijn speelstuk, het speelstuk van de tegenstander aan. Bij een aanval gelden de volgende regels:<br/>- Over het algemeen geldt dat het hoogste stuk wint, en het andere van het bord wordt gehaald. Als beide even hoog zijn, worden beide speelstukken van het spelbord verwijderd.<br/>- Als de spion, die de laagste in rang is van alle stukken, het hoogste stuk aanvalt (de maarschalk), dan wordt de maarschalk wel verslagen. Valt de maarschalk echter de spion aan, dan verdwijnt de spion van het bord.<br/>- Een bom wint van elk speelstuk dat probeert hem aan te vallen, met uitzondering van de mineur.<br/>- De vlag verliest van elke rang en het veroveren ervan is tevens het doel van het spel (zie user story 15).|
| Deadline            | Week 7                                                      |
| Acceptatie criteria | - Als mijn speelstuk een speelstuk met een hogere rang aanvalt, verdwijnt mijn speelstuk van het spelbord.<br/>- Als mijn speelstuk een speelstuk met een lagere rang aanvalt, verdwijnt het speelstuk van de tegenstander van het spelbord.<br/>- Als mijn speelstuk een speelstuk met dezelfde rang aanvalt, verdwijnen beide speelstukken van het spelbord.<br/>- Als mijn mineur een bom van de tegenstander aanvalt, verdwijnt de bom van de tegenstander van het spelbord.<br/>- Als mijn spion een maarschalk aanvalt, verdwijnt de aangevallen maarschalk van het spelbord. |
| Backend URL         | http://{host}:{port}/api/Game/{id}/move-piece                    |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen

- GameTests
  - [ ] MovePiece_ToEmptySquare_ShouldMoveThePieceToTheTargetPosition
  - [ ] MovePiece_AttackAndWin_ShouldRemoveTheAttackedPieceFromTheBoard
  - [ ] MovePiece_AttackAndLose_ShouldRemoveTheAttackingPieceFromTheBoard
  - [ ] MovePiece_AttackWithDraw_ShouldRemoveBothPiecesFromTheBoard
- PieceTests
  - [ ] Attack_AgainstPieceWithLowerStrength_ShouldKillTheOtherPiece
  - [ ] Attack_AgainstPieceWithSameStrength_ShouldKillBothPieces
  - [ ] Attack_AgainstPieceWithHigherStrength_ShouldKillTheAttackingPiece
- SpecialPieceTests<br/>
  - [ ] Attack_ShouldThrowApplicationExceptionWhenTheFlagTriesToAttack
  - [ ] Attack_ShouldThrowApplicationExceptionWhenABombTriesToAttack
  - [ ] Attack_MarshalShouldDieWhenAttackedByASpy
  - [ ] Attack_SpyShouldDieWhenAttackingANonMarshal
  - [ ] Attack_BombShouldDieWhenAttackedByAMiner
  - [ ] Attack_MinerShouldDieWhenAttackingANonBombWithHigherStrength

### <a name="story14">User story 14</a>
#### Beschrijving

| Story  ID           | 14                                                       |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler krijg ik informatie over een aanval. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Wanneer ik een speelstuk van de tegenstander heb aangevallen krijg ik duidelijke informatie welke 2 speelstukken betrokken zijn in het gevecht. Ook het resultaat van het de aanval is duidelijk voor beide spelers. |
| Deadline            | Week 7                                                       |
| Acceptatie criteria | - Als speler zie ik duidelijk welke stuk van de tegenstander ik heb aangevallen.<br/>- Als speler zie ik duidelijk door welk speelstuk van de tegenstander ik wordt aangevallen.<br/>- Als speler zie ik duidelijk wat het resultaat van een aanval is. |
| Backend URL         | http://{host}:{port}/api/Game/{id}/move-piece                    |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen

- GameServiceTests
    - [ ] GetLastMove_Should_RetrieveTheGameFromTheRepositoryAndReturnTheLastMove

### <a name="story15">User story 15</a>
#### Beschrijving

| Story  ID           | 15                                                        |
| :------------------ | :----------------------------------------------------------- |
| Naam                | Als speler kan ik het spel winnen door de vlag van mijn tegenstander te veroveren. |
| Screen              | Game pagina                                                 |
| Type                | Frontend en backend                                          |
| Script              | Wanneer ik er in slaag om de vlag van mijn tegenstander te veroveren is het spel afgelopen en win ik het spel. Wanneer de tegenstander echter mijn vlag aanvalt, verlies ik het spel. Ook als al mijn beweegbare speelstukken gevallen zijn, verlies ik het spel.|
| Deadline            | Week 7                                                      |
| Acceptatie criteria | - Zodra een vlag wordt aangevallen is het spel afgelopen.<br/>- Zodra een speler geen beweegbare speelstukken meer heeft, is het spel afgelopen.<br/>- Wanneer het spel is afgelopen, is dit duidelijk voor de spelers.<br/>- Als speler zie ik duidelijk of ik het spel heb gewonnen of verloren. |
| Backend URL         | http://{host}:{port}/api/Game/{id}/move-piece                    |
| Frontend pagina's   | game.html<br/>js/game.js                                                             |

#### Backend testen

- ArmyTests
  - [ ] IsDefeated_AllMoveablePiecesAreDead_ShouldReturnTrue
  - [ ] IsDefeated_FlagAndSomeMoveablePiecesAreAlive_ShouldReturnFalse
  - [ ] IsDefeated_FlagIsDead_ShouldReturnTrue
  - [ ] IsDefeated_AllMoveablePiecesAreDead_ShouldReturnTrue
