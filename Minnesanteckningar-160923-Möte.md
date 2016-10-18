### 2016-09-23  Minnesanteckningar Verktygsgruppen
* Närvarande: Gert, Johan, Mozafar, Ulf, Ann-Charlotte, Jeanette
* Frånvaro: Allan (förhinder), Ray (sjuk)


* Val av sekreterare, Ann-Charlotte M
 
* Föregående protokoll
 
* Jeanette presenterade sig. Är praktikant några dagar i veckan fram till januari 2017.
Föregående protokoll lades till handlingarna.


**Utvecklarutbildning**
* Mozaar, Johan, Ray och Ulf samt 3 från Sweco SWE och 3 från Sokigo. Niels Mörck från Sweco DK håll i kursen första dagen.
Mozafar och Johan tyckte att det vara en bra utbildning. 
 

**Utvecklingsgrupp**
* Vi tittade i GitHuben och i Sprint 2. 
Johan är iblandad i #68 Utred kodning, mappstruktur, testning m m som handlar om att göra en grundplatta för att sedan ha som grund till andra submiljöer. Just nu jobbas det på bl a en iFrame för metadata, en startruta samt lär av ny variant av adhoc-analys med kod från utbildningen.


**Riktlinjer för utvecklare och administratörer**
* Björn Nilsson – strategi utveckling versionering-github-kloner-förvaltning. 
Behöver dokumentera riktlinjer för både administratörer och utvecklare. Ägande till koden. Hur hanterar vi versioner samt vilken är aktuell version. Hur uppgradera servrar utan avbrott. M m, m m Detta arbete är beställt av Björn på Sweco SWE, tid uppskattad till ca 3 tim (+ 2 timmar för startmöte)


**Svar från Niels Mörck**
  * Vad testar ni CSM, Minimap och Mobil på? 
   * CSM: IE11, Edge, senaste Safari, Firefox och Chrome (Minimap och Mobile se readme.txt i modulerna)

* Hur kommer man åt wms-tjänsterna som sätts upp i CSM?
 * Svaret var positivt. Ulf har fått något att testa på.

* Infoknappen är lite gammeldags, tyckte vi.
 * Niels höll med. Kan bli utan infoknapp i någon kommande release.

* Postgis – önskemål kunna använda tabeller med namn både i gemener och versaler iCSM.
 * Ska kollas upp...

* EN nivå till i temaväljaren?
  *Kommer i 3.12 sa Niels. Men vi behöver fler nivåer, menade vi! Han uppmande oss 
att först titta i 3.12.
 

**Lägesrapport**
* Servern är nu beställd.
* #36 Fastighetsgränslinjehistorik behandla av Björn Nilsson med Ann-Charlotte som kravställare.
* #46, #35 #19 Platsrapport/Blixten. Ann-Charlotte och Ulf försöker samordna kravspecifikationen kring detta verktyg.

**Spatial Suite Demosite på egna datorn**
* Kolla demosite - temaväljaren. Ulf har fått tillgång till Sweco DKs demosite  http://311da.demo.spatialsuite.com/spatialmap?  Går att öppna i SSM och se hur saker är gjorda.
Vi tittade på en profil som heter Massiv i denna testsite – men vi tyckte inte riktigt om den eftersom vi vill att "lager-bild" och symbologi ska vara den samma samt att legendbilden inte ta så stor plats. 
!!  Vi får hjälpas åt att hitta bra exempel på lagerväljare/-presentation till nästa möte.
 
**Ange hur mycket tid ni lagt ner**
* Alla beräknar sin hittills nedlagda tid och mailar till Ulf senast den 30 september för vidare presentation i styrgruppen. Tid anges månad för månad.
 
**Vad händer framåt**
 * Utvecklargruppen arbetar mycket vidare och träffas en gång i vecka....

**Övrigt**
 * Nästa möte
Fredagen den 4 november kl 13 – 14.30 (kommentar, ändrat till 11 november)



***

**Bilaga **

**Dessa riktlinjer fick Björn till punkten **Riktlinjer för utvecklare och administratörer****

Modul/tool utveckling i CSM.

Vi behöver:
Regler och riktlinjer för utvecklare (interna som externa). Behöver få detta dokumenterat.
Viktigt att riktlinjer fungerar att överlämna när projeket överlämnas till förvaltargrupp.

Några punkter att ha med:

Vilka webläsare och enheter ska utveckling testas för. 
-Hela paketet

-Modul Minimap

-Modul Mobile? (den har vi inte)

Var och hur dokumenterar utvecklare sin modul (readme.txt?)

5 förvaltningar (kan bli fler). Ska ha varsin site (klon). (De får en startsite att börja med, grundplattform).

Behövs en site för utvecklare?

Vi ska ha stagingmiljö på var förvaltning.

Hur lägger vi in nya moduler/tools i förvaltningarnas respektive siter.

mMap ska äga koden.
Licens AGPLv3.

Hur minifiera kod. (behövs detta i CSM?)

Utveckling av egen kod görs i Github.
Hur hanterar vi versionshantering av moduler/tools i GITHUB.

Görs modieringar av befintliga moduler får kod till dem inte ligga öppet för vem som helst? (Sweco DK äger väl den koden?). Var ska den koden ligga?

Riktlinjer för att få konfigurerbara/generella moduler.

Finns det saker i malmo.se/wag vi måste förhålla oss till?

Hur håller vi reda på nya och gamla versioner av kod och moduler och vilka de olika siterna använder?

Hur ska en ny eller modifierad modul/tool testas så den är stabil och klarar alla enheter och webläsare.

Hur ska en ny eller modifierad modul/tool acceptanstestas? Dvs att den utför den uppgift den är avsedd att göra.


