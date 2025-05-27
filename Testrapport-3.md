<html><body>
<!--StartFragment--><h1 dir="auto" data-sourcepos="1:1-1:36"><strong data-sourcepos="1:3-1:36">Testrapport 3 för MindTracker</strong>
</h1>
<p dir="auto" data-sourcepos="3:1-3:22"><strong data-sourcepos="3:1-3:10">Datum:</strong>&nbsp;2025-05-22</p>
<p dir="auto" data-sourcepos="5:1-5:29"><strong data-sourcepos="5:1-5:19">Testad version:</strong>&nbsp;d0b474f3</p>
<p dir="auto" data-sourcepos="7:1-7:15"><strong data-sourcepos="7:1-7:15">Testmiljö:</strong></p>
<ul dir="auto" data-sourcepos="9:1-11:0">
<li data-sourcepos="9:1-9:52">Lokalt (localhost:3000) på Windows 11 med Firefox</li>
<li data-sourcepos="10:1-11:0">Driftsatt miljö (<a rel="nofollow noreferrer noopener" href="https://cscloud7-236.lnu.se" target="_blank">https://cscloud7-236.lnu.se</a>) med Firefox</li>
</ul>
<p dir="auto" data-sourcepos="12:1-12:30"><strong data-sourcepos="12:1-12:12">Testare:</strong>&nbsp;Jakob Hermansson</p>
<h2 dir="auto" data-sourcepos="14:1-14:21">
<a id="user-content-sammanfattning" class="anchor" aria-hidden="true" href="#sammanfattning"></a><strong data-sourcepos="14:4-14:21">Sammanfattning</strong>
</h2>
<p dir="auto" data-sourcepos="16:1-16:43"><strong data-sourcepos="16:1-16:43">Alla testfall passerade framgångsrikt!</strong></p>
<p dir="auto" data-sourcepos="18:1-18:48"><strong data-sourcepos="18:1-18:48">Viktiga förbättringar sedan Testrapport 2:</strong></p>
<ul dir="auto" data-sourcepos="20:1-24:0">
<li data-sourcepos="20:1-20:65">Åtgärdat 500-fel vid åtkomst till /exposures utan inloggning</li>
<li data-sourcepos="21:1-21:74">Implementerat korrekt säkerhetshantering med isAuthenticated middleware</li>
<li data-sourcepos="22:1-22:52">Verifierat HTTPS-funktionalitet i driftsatt miljö</li>
<li data-sourcepos="23:1-24:0">Genomfört integrationstester för hela användarflödet</li>
</ul>
<h2 dir="auto" data-sourcepos="25:1-25:31">
<a id="user-content-detaljerade-testresultat" class="anchor" aria-hidden="true" href="#detaljerade-testresultat"></a><strong data-sourcepos="25:4-25:31">Detaljerade testresultat</strong>
</h2>
<h3 dir="auto" data-sourcepos="27:1-27:29">
<a rel="nofollow noreferrer noopener" id="user-content-1-användarhantering" class="anchor" aria-hidden="true" href="#1-anv%C3%A4ndarhantering" target="_blank"></a><strong data-sourcepos="27:5-27:29">1. Användarhantering</strong>
</h3>

Test-ID | User Story | Resultat (Pass/Fail) | Kommentar
-- | -- | -- | --
TC1.1 | US1.1 | Pass ✅ |  
TC1.2 | US1.1 | Pass ✅ |  
TC1.3 | US1.1 | Pass ✅ |  
TC1.4 | US1.2 | Pass ✅ |  
TC1.5 | US1.2 | Pass ✅ |  
TC1.6 | US1.3 | Pass ✅ |  
TC1.8 | US1.5 | Pass ✅ |  


<h2 dir="auto" data-sourcepos="103:1-103:29">
<a id="user-content-prestandaobservationer" class="anchor" aria-hidden="true" href="#prestandaobservationer"></a><strong data-sourcepos="103:4-103:29">Prestandaobservationer</strong>
</h2>
<ul dir="auto" data-sourcepos="105:1-108:0">
<li data-sourcepos="105:1-105:59">
<strong data-sourcepos="105:3-105:24">Sidladdningstider:</strong>&nbsp;Alla sidor laddar inom 2 sekunder</li>
<li data-sourcepos="106:1-106:71">
<strong data-sourcepos="106:3-106:20">Responsivitet:</strong>&nbsp;Bra prestanda både lokalt och i driftsatt miljö</li>
<li data-sourcepos="107:1-108:0">
<strong data-sourcepos="107:3-107:25">Databasoperationer:</strong>&nbsp;Snabba svarstider för CRUD-operationer</li>
</ul>
<h2 dir="auto" data-sourcepos="109:1-109:44">
<a rel="nofollow noreferrer noopener" id="user-content-förslag-på-framtida-förbättringar" class="anchor" aria-hidden="true" href="#f%C3%B6rslag-p%C3%A5-framtida-f%C3%B6rb%C3%A4ttringar" target="_blank"></a><strong data-sourcepos="109:4-109:44">Förslag på framtida förbättringar</strong>
</h2>
<ol dir="auto" data-sourcepos="111:1-113:0">
<li data-sourcepos="111:1-111:77">
<strong data-sourcepos="111:4-111:31">Sorteringsfunktionalitet</strong>&nbsp;för övningslistor (ej implementerat ännu)</li>
<li data-sourcepos="112:1-113:0">
<strong data-sourcepos="112:4-112:28">Tankeutmanare-modulen</strong>&nbsp;(planerad men ej implementerad)</li>
</ol>
<h2 dir="auto" data-sourcepos="114:1-114:15">
<a id="user-content-slutsats" class="anchor" aria-hidden="true" href="#slutsats"></a><strong data-sourcepos="114:4-114:15">Slutsats</strong>
</h2>
<p dir="auto" data-sourcepos="116:1-116:153"><strong data-sourcepos="116:1-116:43">Applikationen är nu stabil och säker!</strong>&nbsp;Alla kritiska säkerhetsproblem är åtgärdade och alla implementerade funktioner fungerar som förväntat.</p>
<p dir="auto" data-sourcepos="118:1-118:49"><strong data-sourcepos="118:1-118:49">Kvalitetsförbättringar sedan Testrapport 2:</strong></p>
<ul dir="auto" data-sourcepos="120:1-122:0">
<li data-sourcepos="120:1-120:57">
<gl-emoji data-unicode-version="6.0" data-name="white_check_mark" title="white heavy check mark">✅</gl-emoji>&nbsp;100% av testade funktioner fungerar</li>
<li data-sourcepos="121:1-122:0">
<gl-emoji data-unicode-version="6.0" data-name="white_check_mark" title="white heavy check mark">✅</gl-emoji>&nbsp;Integrationstest bekräftar att hela användarflödet fungerar</li>
</ul>
<p dir="auto" data-sourcepos="123:1-123:99">Applikationen är redo för användning och demonstrerar god kodkvalitet och säkerhetsmedvetenhet.</p><!--EndFragment-->
</body>
</html>Testrapport 3 för MindTracker

Datum: 2025-05-22
Testad version: d0b474f3
Testmiljö:

Lokalt (localhost:3000) på Windows 11 med Firefox
Driftsatt miljö (https://cscloud7-236.lnu.se/) med Firefox

Testare: Jakob Hermansson

Sammanfattning

Alla testfall passerade framgångsrikt!
Viktiga förbättringar sedan Testrapport 2:

Åtgärdat 500-fel vid åtkomst till /exposures utan inloggning
Implementerat korrekt säkerhetshantering med isAuthenticated middleware
Verifierat HTTPS-funktionalitet i driftsatt miljö
Genomfört integrationstester för hela användarflödet


Detaljerade testresultat


1. Användarhantering




Test-ID
User Story
Resultat (Pass/Fail)
Kommentar




TC1.1
US1.1
Pass ✅




TC1.2
US1.1
Pass ✅




TC1.3
US1.1
Pass ✅




TC1.4
US1.2
Pass ✅




TC1.5
US1.2
Pass ✅




TC1.6
US1.3
Pass ✅




TC1.8
US1.5
Pass ✅






Säkerhetstester




Test-ID
Beskrivning
Resultat (Pass/Fail)
Kommentar




TC1.9
Åtkomst till skyddade sidor utan inloggning
Pass ✅






2. Exponeringsmodul


2.1 Exponeringsstege




Test-ID
User Story
Resultat (Pass/Fail)
Kommentar




TC2.1.1
US2.1.1
Pass ✅




TC2.1.2
US2.1.1
Pass ✅




TC2.1.3
US2.1.2
Pass ✅




TC2.1.4
US2.1.3
Pass ✅




TC2.1.5
US2.1.4
Pass ✅






2.2 Exponeringsövningar




Test-ID
User Story
Resultat (Pass/Fail)
Kommentar




TC2.2.1
US2.2.1
Pass ✅




TC2.2.2
US2.2.1
Pass ✅




TC2.2.3
US2.2.2
Pass ✅




TC2.2.4
US2.2.3
Pass ✅




TC2.2.5
US2.2.4
Pass ✅




TC2.2.6
US2.2.5
Pass ✅




TC2.2.7
US2.2.5
Pass ✅




TC2.2.8
US2.2.6
Pass ✅




TC2.2.9
US2.2.7
Pass ✅




TC2.2.10
US2.2.8
Pass ✅






2.3 Organisation av övningar




Test-ID
User Story
Resultat (Pass/Fail)
Kommentar




TC2.3.1
US2.3.1
Pass ✅




TC2.3.2
US2.3.1
Pass ✅






4. Framstegsspårning




Test-ID
User Story
Resultat (Pass/Fail)
Kommentar




TC4.1
US4.1
Pass ✅




TC4.2
US4.2
Pass ✅




TC4.4
US4.1
Pass ✅






5. Integrationstester




Test-ID
Beskrivning
Resultat (Pass/Fail)
Kommentar




IT1
Hela användarflödet från registrering till framstegsspårning
Pass ✅






Manuella enhetstester




Test-ID
Modul/Funktion
Resultat (Pass/Fail)
Kommentar




UT1.1
AuthController.registerPost
Pass ✅




UT1.2
AuthController.loginPost
Pass ✅




UT1.3
AuthController.logout
Pass ✅




UT3.1
isAuthenticated middleware
Pass ✅




UT3.2
isOwner middleware
Pass ✅






Prestandaobservationer



Sidladdningstider: Alla sidor laddar inom 2 sekunder

Responsivitet: Bra prestanda både lokalt och i driftsatt miljö

Databasoperationer: Snabba svarstider för CRUD-operationer


Förslag på framtida förbättringar



Sorteringsfunktionalitet för övningslistor (ej implementerat ännu)

Tankeutmanare-modulen (planerad men ej implementerad)


Slutsats

Applikationen är nu stabil och säker! Alla kritiska säkerhetsproblem är åtgärdade och alla implementerade funktioner fungerar som förväntat.
Kvalitetsförbättringar sedan Testrapport 2:


✅ 100% av testade funktioner fungerar

✅ Integrationstest bekräftar att hela användarflödet fungerar

Applikationen är redo för användning och demonstrerar god kodkvalitet och säkerhetsmedvetenhet.