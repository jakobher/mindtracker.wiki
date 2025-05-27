# Testspecifikation

Här har jag samlat testfallen som jag kommer att använda för att testa MindTracker-appen. De är kopplade till mina user stories och ska hjälpa mig att se till att allt fungerar som det ska. För varje test har jag skrivit ner vad jag ska mata in och vad jag förväntar mig ska hända.

Jag har delat upp testerna efter de olika delarna av appen och gett varje test ett eget ID så att det blir lätt att hålla koll på dem. Jag kommer att uppdatera detta dokument när jag lägger till nya funktioner i appen.

## Testfall kopplat till User Stories

### 1. Användarhantering

#### Manuella testfall för inloggning:

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC1.1</td>
<td>US1.1</td>
<td>Registrering med giltiga uppgifter</td>
<td>

1\. Navigera till startsidan 2. Klicka på "Registrera" i menyn

3\. Fyll i formuläret

4\. Klicka på "Registrera"
</td>
<td>

Användarnamn: "test\[ditt-namn\]123"

Lösenord: "Password123456"
</td>
<td>

1\. Kontot skapas

2\. Ett grönt flashmeddelande visas

3\. Användaren omdirigeras till inloggningssidan
</td>
</tr>
<tr>
<td>TC1.2</td>
<td>US1.1</td>
<td>Registrering med upptaget användarnamn</td>
<td>

1\. Navigera till startsidan

2\. Klicka på "Registrera" i menyn

3\. Fyll i formuläret med samma användarnamn som i TC1.1

4\. Klicka på "Registrera"
</td>
<td>

Användarnamn: "test\[ditt-namn\]123"

Lösenord: "Password123456"
</td>
<td>

1\. Ett rött flashmeddelande visas om att användarnamnet redan finns

2\. Användaren stannar på registreringssidan
</td>
</tr>
<tr>
<td>TC1.3</td>
<td>US1.1</td>
<td>Registrering med för kort lösenord</td>
<td>

1\. Navigera till startsidan

2\. Klicka på "Registrera" i menyn

3\. Fyll i formuläret

4\. Klicka på "Registrera"
</td>
<td>

Användarnamn: "test\[ditt-namn\]456"

Lösenord: "kort"
</td>
<td>

1\. Ett rött flashmeddelande visas om att lösenordet är för kort

2\. Användaren stannar på registreringssidan
</td>
</tr>
<tr>
<td>TC1.4</td>
<td>US1.2</td>
<td>Inloggning med korrekta uppgifter</td>
<td>

1\. Navigera till startsidan

2\. Klicka på "Logga in" i menyn

3\. Fyll i formuläret med uppgifter från TC1.1

4\. Klicka på "Logga in"
</td>
<td>

Användarnamn: "test\[ditt-namn\]123"

Lösenord: "Password123456"
</td>
<td>

1\. Inloggning lyckas

2\. Ett grönt flashmeddelande visas

3\. Användaren dirigeras till startsidan
</td>
</tr>
<tr>
<td>TC1.5</td>
<td>US1.2</td>
<td>Inloggning med felaktigt lösenord</td>
<td>

1\. Navigera till startsidan

2\. Klicka på "Logga in" i menyn

3\. Fyll i formuläret med felaktigt lösenord

4\. Klicka på "Logga in"
</td>
<td>

Användarnamn: "test\[ditt-namn\]123"

Lösenord: "FelLösenord"
</td>
<td>

1\. Ett rött flashmeddelande visas om ogiltiga inloggningsuppgifter

2\. Användaren stannar på inloggningssidan
</td>
</tr>
<tr>
<td>TC1.6</td>
<td>US1.3</td>
<td>Utloggning från applikationen</td>
<td>

1\. Logga in som i TC1.4 2. Klicka på "Logga ut" i menyn
</td>
<td>

\-
</td>
<td>

1\. Användaren loggas ut

2\. Ett grönt flashmeddelande visas

3\. Användaren dirigeras till startsidan

4\. Menyn visar "Logga in" och "Registrera" istället för "Logga ut"
</td>
</tr>
<tr>
<td>TC1.7</td>
<td>US1.4</td>
<td>Återställning av lösenord</td>
<td>

</td>
<td>

</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
<tr>
<td>TC1.8</td>
<td>US1.5</td>
<td>Borttagning av konto</td>
<td>

1. Registrera och logga in som i TC1.1 och TC1.2.
2. Navigera till "Mitt konto"
3. Klicka på "Ta bort mitt konto"
4. Klicka på "Ja, ta bort mitt konto permanent"
</td>
<td>

\-
</td>
<td>

1. Ett meddelande visas om att kontot har tagits bort
2. Användaren dirigeras till startsidan
</td>
</tr>
</table>

**Säkerhetstestfall:**

<table>
<tr>
<th>

**Test-ID**
</th>
<th>

**User Story**
</th>
<th>

**Beskrivning**
</th>
<th>

**Teststeg**
</th>
<th>

**Förväntad indata**
</th>
<th>

**Förväntat resultat**
</th>
</tr>
<tr>
<td>TC1.9</td>
<td>US1.2</td>
<td>Försök komma åt skyddade sidor utan inloggning</td>
<td>

1\. Navigera direkt till /exposures utan att vara inloggad
</td>
<td>URL: /exposures</td>
<td>

1\. Användaren omdirigeras till inloggningssidan

2\. Flashmeddelande visas om att inloggning krävs
</td>
</tr>
</table>

### 2. Exponeringsmodul

#### 2.1 Exponeringsstege (US2.1.x)

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC2.1.1</td>
<td>US2.1.1</td>
<td>Navigera till exponeringsmallar</td>
<td>

1\. Logga in enligt TC1.4

2\. Klicka på "Exponeringsmodul" i menyn 3. Klicka på "Exponeringsstege" i dropdown-menyn
</td>
<td>

\-
</td>
<td>

1\. Sidan för exponeringsmallar visas 2. Sidrubrik "Min exponeringsstege" visas
</td>
</tr>
<tr>
<td>TC2.1.2</td>
<td>US2.1.1</td>
<td>Skapa ny mall</td>
<td>

1\. Navigera till exponeringsstege enligt TC2.1.1

2\. Klicka på "Lägg till ny mall" 3. Fyll i formuläret

4\. Klicka på "Spara mall"
</td>
<td>

Titel: "Prata med kassör"

Beskrivning: "Småprata kort med kassören i affären" Svårighetsgrad: 5
</td>
<td>

1\. Mallen sparas

2\. Ett grönt flashmeddelande visas 3. Mallen visas i exponeringsstegen

4\. Mallen visas i mellansvåra sektionen (nivå 5-7)
</td>
</tr>
<tr>
<td>TC2.1.3</td>
<td>US2.1.2</td>
<td>Ange svårighetsgrad för mall</td>
<td>

1\. Navigera till "Skapa ny mall" enligt TC2.1.1

2\. Fyll i titel och beskrivning

3\. Dra svårighetsgradsslidern till 8

4\. Klicka på "Spara mall"
</td>
<td>

Titel: "Hålla presentation"

Beskrivning: "Hålla en kort presentation för en grupp" Svårighetsgrad: 8
</td>
<td>

1\. Mallen sparas

2\. Mallen visas i den svåra sektionen (nivå 8-10) på stegen
</td>
</tr>
<tr>
<td>TC2.1.4</td>
<td>US2.1.3</td>
<td>Redigera mall</td>
<td>

1\. Navigera till exponeringsstege enligt TC2.1.1

2\. Hitta mallen "Prata med kassör"

3\. Klicka på "Redigera-ikonen"

4\. Ändra titel och svårighetsgrad

5\. Klicka på "Spara ändringar"
</td>
<td>Ny titel: "Prata med kassören" Ny svårighetsgrad: 7</td>
<td>

1\. Mallen uppdateras

2\. Ett grönt flashmeddelande visas 3. Mallen visas med ny titel och svårighetsgrad
</td>
</tr>
<tr>
<td>TC2.1.5</td>
<td>US2.1.4</td>
<td>Ta bort mall</td>
<td>

1\. Navigera till exponeringsstege enligt TC2.1.1

2\. Hitta en mall

3\. Klicka på "Ta bort-ikonen"

4\. Bekräfta borttagning i dialogruta
</td>
<td>

\-
</td>
<td>

1\. Mallen tas bort från exponeringsstegen

2\. Ett grönt flashmeddelande visas 3. Mallen finns inte längre i listan
</td>
</tr>
</table>

### 2.2 Exponeringsövningar (US2.2.x)

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC2.2.1</td>
<td>US2.2.1</td>
<td>Navigera till exponeringsövningar</td>
<td>

1\. Logga in enligt TC1.4 2. Klicka på "Exponeringsmodul" i menyn

3\. Klicka på "Mina övningar" i dropdown-menyn
</td>
<td>

\-
</td>
<td>

1\. Sidan för exponeringsövningar visas 2. Sidrubrik "Exponeringsövningar" visas
</td>
</tr>
<tr>
<td>TC2.2.2</td>
<td>US2.2.1</td>
<td>Skapa exponeringsövning manuellt</td>
<td>

1\. Navigera till exponeringsövningar enligt TC2.2.1

2\. Klicka på "Lägg till ny övning"

3\. Fyll i formuläret

4\. Klicka på "Spara övning"
</td>
<td>

Titel: "Handla mat"

Plats: "ICA Maxi"

Datum: "2025-04-20"

Förväntad ångest: 7
</td>
<td>

1\. Övningen sparas

2\. Ett grönt flashmeddelande visas

3\. Övningen visas i listan över övningar

4\. Övningen har status "Planerad"
</td>
</tr>
<tr>
<td>TC2.2.3</td>
<td>US2.2.2</td>
<td>Skapa övning från mall</td>
<td>

1\. Navigera till exponeringsstege enligt TC2.1.1

2\. Hitta en mall eller skapa en ny enligt TC2.1.2

3\. Klicka på "Planera övning"

4\. Fyll i plats och datum 5. Klicka på "Planera övning"
</td>
<td>

Titel: (förifylld med mallens namn)

Plats: "ICA Maxi"

Datum: "2025-04-25"

Förväntad ångest: (förifylld med mallens svårighetsgrad)
</td>
<td>

1\. Övningen sparas

2\. Ett grönt flashmeddelande visas

3\. Användaren omdirigeras till listan över övningar

4\. Den nya övningen visas i listan med status "Planerad"
</td>
</tr>
<tr>
<td>TC2.2.4</td>
<td>US2.2.3</td>
<td>Ange förväntad ångestnivå vid skapande</td>
<td>

1\. Börja skapa en ny övning enligt TC2.2.2

2.Fyll i formuläret

3\. Dra slidern för förväntad ångest till 7

4\. Slutför skapandet av övningen
</td>
<td>Förväntad ångest: 7</td>
<td>

1\. Övningen sparas med den angivna ångestnivån

2\. Ångestnivån visas korrekt i övningslistan
</td>
</tr>
<tr>
<td>TC2.2.5</td>
<td>US2.2.4</td>
<td>Markera övning som genomförd</td>
<td>

1\. Navigera till övningslistan

2\. Klicka på "Genomför" för en planerad övning 3. Klicka på "Markera som genomförd"
</td>
<td>

\-
</td>
<td>

1\. Övningen markeras som genomförd

2\. Ett grönt flashmeddelande visas

3\. Övningens status ändras till "Genomförd" i listan
</td>
</tr>
<tr>
<td>TC2.2.6</td>
<td>US2.2.5</td>
<td>Registrera faktisk ångestnivå</td>
<td>

1\. Navigera till en övning enligt steg 1-2 i TC2.2.5 2. Dra slidern för faktisk ångest till 5

3\. Klicka på "Markera som genomförd"
</td>
<td>Faktisk ångestnivå: 5</td>
<td>

1\. Övningen sparas med den faktiska ångestnivån

2\. Ett grönt flashmeddelande visas
</td>
</tr>
<tr>
<td>TC2.2.7</td>
<td>US2.2.5</td>
<td>Jämföra förväntad och faktisk ångestnivå</td>
<td>

1\. Navigera till övningslistan

2\. Klicka på "Detaljer" för en genomförd övning
</td>
<td>

\-
</td>
<td>

1\. Detaljvyn visar både förväntad och faktisk ångestnivå

2\. Nivåerna visas visuellt med statusbar
</td>
</tr>
<tr>
<td>TC2.2.8</td>
<td>US2.2.6</td>
<td>Lägga till reflektion efter övning</td>
<td>

1\. Följ steg 1-2 i TC2.2.6 2. Skriv en reflektion i kommentarsfältet

3\. Klicka på "Markera som genomförd"
</td>
<td>Faktisk ångestnivå: 5 Reflektion: "Det var lättare än jag trodde"</td>
<td>

1\. Reflektionen sparas tillsammans med övningen 2. Reflektionen visas i detaljvyn för övningen
</td>
</tr>
<tr>
<td>TC2.2.9</td>
<td>US2.2.7</td>
<td>Redigera befintlig övning</td>
<td>

1\. Navigera till övningslistan

2\. Klicka på "Redigera-ikonen" för en planerad övning 3. Ändra plats

4\. Klicka på "Spara ändringar"
</td>
<td>Ny plats: "Coop"</td>
<td>

1\. Övningen uppdateras

2\. Ett grönt flashmeddelande visas

3\. Övningen visas med uppdaterad information i listan
</td>
</tr>
<tr>
<td>TC2.2.10</td>
<td>US2.2.8</td>
<td>Ta bort en övning</td>
<td>

1\. Navigera till övningslistan

2\. Klicka på "Detaljer" för en övning

3\. Klicka på "Ta bort-ikonen"

4\. Bekräfta borttagning i dialogruta
</td>
<td>

\-
</td>
<td>

1\. Övningen tas bort

2\. Ett grönt flashmeddelande visas

3\. Användaren omdirigeras till övningslistan

4\. Den borttagna övningen visas inte längre i listan
</td>
</tr>
</table>

#### 2.3 Organisation av övningar (US2.3.x)

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC2.3.1</td>
<td>US2.3.1</td>
<td>Filtrera övningar efter status "Genomförda"</td>
<td>

1\. Navigera till övningslistan 2. Klicka på filtreringsknappen "Genomförda"
</td>
<td>

\-
</td>
<td>

1\. Listan uppdateras

2\. Endast övningar med status "Genomförd" visas

3\. Filtreringsknappen "Genomförda" är markerad
</td>
</tr>
<tr>
<td>TC2.3.2</td>
<td>US2.3.1</td>
<td>Filtrera övningar efter status "Planerade"</td>
<td>

1\. Navigera till övningslistan 2. Klicka på filtreringsknappen "Planerade"
</td>
<td>

\-
</td>
<td>

1\. Listan uppdateras

2\. Endast övningar med status "Planerad" visas

3\. Filtreringsknappen "Planerade" är markerad
</td>
</tr>
<tr>
<td>TC2.3.3</td>
<td>US2.3.2</td>
<td>Sortera listan efter datum (stigande)</td>
<td>

</td>
<td>

\-
</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
<tr>
<td>TC2.3.4</td>
<td>US2.3.3</td>
<td>Sortera listan efter ångestnivå (fallande)</td>
<td>

</td>
<td>

\-
</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
</table>

### 3. Tankeutmanare (US3.x)

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC3.1</td>
<td>US3.1</td>
<td>Logga negativ tanke</td>
<td>

</td>
<td>

</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
<tr>
<td>TC3.2</td>
<td>US3.2</td>
<td>Kategorisera tanke</td>
<td>

</td>
<td>

</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
<tr>
<td>TC3.3</td>
<td>US3.3</td>
<td>Dokumentera alternativ tanke</td>
<td>

</td>
<td>

</td>
<td>

EJ IMPLEMENTERAD -

Funktionen finns inte ännu
</td>
</tr>
</table>

### 4. Framstegsspårning (US4.x)

<table>
<tr>
<th>Test-ID</th>
<th>User Story</th>
<th>Beskrivning</th>
<th>Teststeg</th>
<th>Förväntad indata</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>TC4.1</td>
<td>US4.1</td>
<td>Visa diagram över ångestnivåer</td>
<td>

1\. Logga in enligt TC1.4

2\. Genomför minst 5 exponeringsövningar

3\. Navigera till "Min utveckling" i menyn
</td>
<td>

\-
</td>
<td>

1\. Ett diagram visas som visar förväntad och faktisk ångestnivå över tid

2\. Diagrammet innehåller data från genomförda övningar
</td>
</tr>
<tr>
<td>TC4.2</td>
<td>US4.2</td>
<td>Visa sammanställning av övningar</td>
<td>

1\. Logga in enligt TC1.4 2. Genomför minst

3 exponeringsövningar

3\. Navigera till "Min utveckling" i menyn
</td>
<td>

\-
</td>
<td>

1\. En sammanställning av genomförda övningar visas

2\. Sammanställningen innehåller information om antal genomförda övningar

3\. Information om genomsnittlig skillnad mellan förväntad och faktisk ångest visas
</td>
</tr>
<tr>
<td>TC4.3</td>
<td>US4.3</td>
<td>Exportera framstegsdata</td>
<td>

</td>
<td>

\-
</td>
<td>EJ IMPLEMENTERAT - Funktionen finns inte ännu</td>
</tr>
<tr>
<td>TC4.4</td>
<td>US4.1</td>
<td>Testa "Senaste 5" knapp i framstegsspårning</td>
<td>

1\. Navigera till framsteg med minst 5 övningar

2\. Klicka på "Senaste 5"
</td>
<td>

</td>
<td>Diagrammet uppdateras, knappen markeras som aktiv</td>
</tr>
</table>

## Manuella Enhetstester

### Användarhantering

| Test-ID | Modul/Funktion | Beskrivning | Testdata | Förväntat resultat |
|---------|----------------|-------------|----------|--------------------|
| UT1.1 | AuthController.registerPost | Validering av lösenordslängd | username: "testuser" password: "kort" | Registrering misslyckas med felmeddelande om att lösenordet är för kort |
| UT1.2 | AuthController.loginPost | Autentisering med felaktigt lösenord | username: "testuser" password: "felaktigt" | Inloggning misslyckas, felmeddelande visas |
| UT1.3 | AuthController.logout | Utloggning fungerar korrekt | Autentiserad användare | Session tas bort, användare dirigeras till startsidan |

### Åtkomstkontroll

| Test-ID | Modul/Funktion | Beskrivning | Testdata | Förväntat resultat |
|---------|----------------|-------------|----------|--------------------|
| UT3.1 | isAuthenticated middleware | Skydd av privata routes | Försök besöka /exposures utan att vara inloggad | Omdirigeras till /auth/login |
| UT3.2 | isOwner middleware | Kontroll av ägande | Försök visa annan användares övning genom direkt URL | Åtkomst nekas (403) |

## Integrationstester

<table>
<tr>
<th>Test-ID</th>
<th>Beskrivning</th>
<th>Vad som testas</th>
<th>Förväntat resultat</th>
</tr>
<tr>
<td>IT1</td>
<td>Hela användarflödet</td>
<td>

1\. Registrera användare

2\. Logga in

3\. Skapa exponeringsmall

4\. Skapa övning från mall

5\. Markera övning som genomförd

6\. Visa framsteg
</td>
<td>Hela flödet fungerar utan fel, data sparas korrekt mellan alla steg</td>
</tr>
</table>