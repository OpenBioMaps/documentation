Terepi felmérések szervezése
****************************

Az útmutató egy olyan kampányt mutat be, amelyben a felmérők két fordulóban
keresik fel a névvel ellátott mintavételi egységeket. Minden egységhez tartozik
egy térképi alakzat, a feladat elvállalásához pedig sikeres protokollismereti
teszt kell. Az időpontokat, a megfigyeléseket és a szükséges dokumentációt
a saját terepi protokoll alapján határozza meg.

Hogyan kapcsolódnak a modulok?
==============================

* A **Geometriakezelő** (``geometry_management``) tárolja az újrafelhasználható
  alakzatokat, például a mintaterületeket, transzekteket és pontokat. Az
  adminisztrációs oldalán látható, kinek van tényleges feltöltési joga az
  adott alakzathoz.
* Az **Osztályozás** (``classification``) állandó azonosítót ad a mintavételi
  egységeknek, és hierarchiába rendezi őket. Egy vagy több geometriát kapcsol
  az egységekhez, és megadja a feltöltőűrlapon választható egységeket és
  szülőelemeket.
* A **Felméréskezelő** (``survey_management``) ezekből az egységekből hoz létre
  feladatokat a megadott fordulókra. Kezeli a jelentkezést és a kiosztást,
  hozzáférést ad a feladathoz tartozó alakzatokhoz, és összepárosítja a
  feltöltött megfigyeléseket az ellenőrzésre beküldött munkával.
* A **Tudásteszt** (``knowledge_test``) teszteket tesz közzé és tanúsítványokat
  ad ki. A kampány a jelentkezés és a kiosztás feltételeként előírhat
  tanúsítványokat.

A mintavételi egység egy osztályozási fogalom. A hozzá rendelt geometria
mutatja, hol kell dolgozni. A feladat az egységet egy fordulóhoz és a
protokollsablon egy verziójához köti. Az űrlapon kiválasztott egység, a
térképen látható alakzat és a megfigyeléshez rögzített geometria külön célt
szolgál.

1. A projekt előkészítése
=========================

A :doc:`moduladminisztrációban <modules>` engedélyezze a Geometriakezelőt és
az Osztályozást a kampány beállítása előtt. A Felméréskezelő működéséhez
szükséges az Osztályozás. Ha az OpenBioMapsban kívánja ellenőrizni a felmérők
felkészültségét, engedélyezze a Tudástesztet is. Adjon modul-hozzáférést az
adminisztrátoroknak, a koordinátoroknak és a résztvevőknek. A rendszer a
kampány résztvevői csoportjaiban való tagságot külön ellenőrzi.

Az SPA-kezelőben szükség szerint telepítse az Osztályozás, a Felméréskezelő
és a Tudásteszt modulverzióhoz illő felületét. A kampány és a tesztek
megnyitása előtt gondoskodjon a frissített :doc:`háttérfeldolgozó <jobs>`
futásáról. Az első kampányt a projektadminisztrátor hozza létre, ő jelöli ki
a koordinátorokat is. A koordinátorok a profiljukból kezelhetik a kampányt.

2. Mintavételi egységek és geometriák létrehozása
=================================================

1. Az Osztályozás adminisztrációs oldalán hozzon létre hierarchikus szótárat.
   Például a **Rétek** ág alá vegye fel az **Északi rét** helyszínt, azon belül
   pedig az **N-01** és **N-02 mintaterületet**. A szótár CSV-ből is
   importálható. Alkalmazás előtt ellenőrizze az oszlopok megfeleltetését
   és az előnézetet. Átnevezéskor a fogalom UUID-azonosítója megmarad.
2. Töltse fel a mintavételi alakzatokat a Geometriakezelőbe. Használhat
   például olyan GeoJSON-fájlt, amely mintaterületenként egy névvel
   ellátott poligont tartalmaz. Az adminisztrációs nézetben jelölje ki az
   alakzatokat, válassza ki a megfelelő fogalmakat, és alkalmazás előtt
   ellenőrizze a hozzárendelések előnézetét. Olyan neveket használjon,
   amelyeket a felmérők felismernek a térképen.
3. Ellenőrizze a geometria hozzárendelését minden felmérendő fogalomnál.
   A szülőelem geometriáját a gyermekelemek nem öröklik. Ha egy egységhez
   több alakzat tartozik, a Felméréskezelő együtt használja őket a feladat
   célgeometriájaként. Általános sablonnal geometria nélküli egységhez is
   készülhet feladat. A távolság ellenőrzéséhez célgeometria szükséges.

Az egyszerű címkelisták olyan jellemzőket írhatnak le, mint a megközelíthetőség
vagy az élőhelytípus. A hierarchiában tartsa nyilván a mintavételi egységeket,
a külön szűrhető és szerkeszthető jellemzőkhöz pedig használjon címkelistát.

3. A feltöltőűrlapok előkészítése
=================================

1. Nyissa meg a :doc:`feltöltőűrlap-kezelést <upload_forms>`. Készítse elő a
   megfigyelési űrlapot a használt kliensekhez. Mobilos adatgyűjtéshez tegyen
   közzé API-űrlapot. Ha a felmérők böngészőből is küldenek be adatot,
   használjon meglévő webes űrlapot.
2. A mintavételi egységhez adjon hozzá az Osztályozásból táplálkozó
   listamezőt vagy automatikus kiegészítésű mezőt. Állítsa be a hierarchiát
   és az esetleges szülőmezőket, például a helyszínt és a mintaterületet.
   A sablon bizonyítékforrásában ugyanezt a mintavételiegység-mezőt adja meg.
   A rögzített GPS-pozíció vagy térképi geometria térbeli bizonyíték, külön
   mezőben állítható be.
3. Ellenőrizze a megfigyelési dátumot és a céltáblában dátummezőként
   beállított oszlopot. Állítsa be a :doc:`megfigyelési listákat <observation_events>`
   és a protokollhoz szükséges útvonalnaplókat vagy csatolmánymezőket.
   Ha a protokoll a nemészlelést is rögzíti, határozza meg a hozzá tartozó
   értéket. Egyező megfigyelési rekord híján az ellenőrzés hiányzó
   bizonyítékot jelez.
4. Mentse és tegye közzé a kapcsolt űrlapokat. A Felméréskezelő az űrlap
   legfrissebb közzétett verzióját használja. Az űrlap maradjon aktív, és
   ugyanabba a céltáblába írjon, amelyet bizonyítékforrásként megadott.

Például a mintaterület fogalmának UUID-ja a ``sampling_unit``, a megfigyelési
idő az ``observed_at`` oszlopba kerülhet. A feladatsablon forrásában
a ``sampling_unit`` legyen a mintavételi egység oszlopa. A forrástábla
beállításaiban az ``observed_at`` legyen a megfigyelés dátumoszlopa.
Használja a projektben ténylegesen létező oszlopneveket.

4. A teszt közzététele és a minősítés meghatározása
===================================================

1. A Tudásteszt adminisztrációs oldalán készítsen kérdéseket a protokollhoz.
   Használhat szöveget, képet és hangot. Állítsa össze a tesztet rögzített
   vagy véletlenszerűen kiválasztott kérdésekből. Adja meg a célcsoportokat,
   a sikerességi küszöböt, az elérhetőséget és a visszajelzési szabályokat.
   Ellenőrizze az előnézetet, majd tegye közzé a tesztet.
2. Hozzon létre egy aktív tanúsítványt, például **Rétfelmérői minősítés**
   néven. Válassza ki a szükséges teszteket, és adja meg az érvényességi
   időt. Ha több tesztet ír elő, a résztvevő mindegyik sikeres teljesítése
   után kapja meg a tanúsítványt.
3. Kérjen meg egy felmérőt, hogy a profiljában nyissa meg a Tudástesztet,
   és töltse ki a közzétett tesztet. Sikeres teszt után ugyanott láthatja
   az eredményét és a tanúsítvány állapotát. Adminisztrátorként az
   eredmények nézetében ellenőrizheti a kiadott tanúsítványt.

5. A kampány létrehozása és a feladatok kiosztása
=================================================

1. Adja meg a kampány időszakát, időzónáját, osztályozási ágait, résztvevői
   csoportjait és koordinátorait. A kampány beállításaiban válassza ki az
   előírt tanúsítványt. A kampány időszakán belül hozzon létre egy
   **Tavaszi** és egy **Nyári** fordulót. Egy kampány fordulói a
   határidőpontokban sem fedhetik egymást. A feladatok létrehozása előtt
   ellenőrizze a dátumokat, mert az első feladat után már rögzülnek.
2. Hozzon létre feladatsablont. Minden bizonyítékforráshoz adja meg a
   mintavételi egység mezőjét és az oda író közzétett űrlapokat. A protokoll
   alapján állítsa be a kötelező forrásokat és az ellenőrzéseket, például
   a lista minimális időtartamát, a mintaterülettől mért távolságot vagy a
   kötelező fényképet. Új sablonverzió esetén a meglévő feladatok az eredeti
   verzióhoz kapcsolódnak.
3. A hierarchiában válassza ki az egységeket vagy ágakat, a fordulót és a
   sablont. Ellenőrizze a feladatok előnézetét, majd alkalmazza. Egy
   fogalomhoz fordulónként egy feladat tartozhat. A feladat megőrzi a
   létrehozáskor rögzített célgeometriát az ellenőrzéshez.
4. Ossza ki a feladatot jogosult felmérőnek, vagy nyissa meg a jelentkezést.
   Egyedi jelentkezéskor feladatonként lehet jelentkezni. Egy ágcsomag az
   adott ág egy fordulójának nyitott, még ki nem osztott feladatait fogja
   össze. A koordinátor jóváhagyja a jelentkezést, vagy közvetlenül
   hozzárendel egy jogosult résztvevőt. Csoportos kiosztás előtt ellenőrizze
   a kijelölést.

A kampányban előírt tanúsítványoknak jelentkezéskor és kiosztáskor
érvényesnek kell lenniük. A már kiosztott feladat a tanúsítvány lejárta
vagy visszavonása után is beküldhető.

6. Szinkronizálás és terepi adatgyűjtés
=======================================

1. Felmérőként a profiljából nyissa meg a kiosztott feladatot. Ellenőrizze
   az egységet, a fordulót és az űrlapokat. A feladat webes hivatkozása
   előre kitölti a mintavételi egység mezőjét. A mobilalkalmazásban ugyanazt
   a projektet és fiókot használja, majd internetkapcsolattal szinkronizálja
   a projektet és frissítse a kapcsolt űrlapot. Ha szükséges, tartsa
   lenyomva az űrlap nevét a frissítéshez.
2. A mobil térképen keresse a hozzárendelt alakzatokat az állandó mintavételi
   helyek között. Az alakzatok az űrlap helymegadási térképén is megjelenhetnek.
   Ha a réteg rejtett, kapcsolja be az állandó mintavételi helyek
   megjelenítését. A réteg mutatja, hol van az egység. Megfigyeléskor válassza
   ki az űrlapon a megfelelő egységet, és külön rögzítse a protokoll szerinti
   pozíciót vagy geometriát.
3. A kapcsolt űrlapon az Osztályozásból érkező egységlista és a beállított
   szülőmezők csak a jogosult kiosztások egységeit és azok fölérendelt
   elemeit kínálják. Ez a webes és a mobilos mezőválasztásra is vonatkozik.
   Egy kapcsolt űrlapon ezért üres lehet az egységlista, amíg nincs
   kiosztott feladata. Több kiosztás esetén a feladat adatai alapján válasszon.
4. A megfigyelési dátum a fordulóba essen. Indítsa és fejezze be a
   megfigyelési listát a protokoll szerint, és rögzítse az előírt útvonalakat
   vagy fényképeket. Töltse fel a rekordokat és a csatolmányokat. Ezután
   nyissa meg a feladatot, adja meg az eredményt és az esetleges magyarázatot,
   majd küldje be ellenőrzésre. A feltöltés és a feladat beküldése két lépés.

A feladat az egységhez éppen hozzárendelt projektgeometriákhoz ad hozzáférést,
amíg a kiosztás jogosult. Újrakiosztáskor vagy lezáráskor a feladatból eredő
megosztás megszűnik. Kézi megosztás vagy egy másik feladat révén a geometria
továbbra is látható lehet. Szinkronizálja újra az eszközt a térképi adatok
frissítéséhez.

A választási szűrő csak a felmérési sablonhoz kifejezetten kapcsolt űrlapokra
vonatkozik. A szokásos űrlap- és adatjogosultságok érvényesek. A klasszikus
webes űrlap megfelelő ``obm_geometry`` mezőjében listából is kiválasztható
az alakzat, ha használható feltöltéshez.

7. Az adatok ellenőrzése és a feladat lezárása
==============================================

A háttérfeldolgozó a mintavételi egység, a fordulóba eső megfigyelési dátum
és az aktuális felelős alapján keresi meg a rekordokat. A sablon ellenőrzéseihez
felhasználja a megfigyelési listák metaadatait, valamint a kapcsolt
útvonalakat és fájlokat. Az ellenőrzési felületen tekintse át az eredményeket
és a térképet. Ha a kampány közben módosult az egység geometriája, a feladat
létrehozásakor rögzített célgeometria eltérhet az aktuális alakzattól.

Fogadja el a feladatot, vagy indoklással küldje vissza. A megközelíthetetlen
mintavételi helyhez magyarázatot lehet beküldeni, és a koordinátor elfogadhatja
a felmérés elmaradását. Eltérés elfogadásakor rögzítse az indokot. Várja meg a
háttérfeldolgozó visszaigazolását. A lefedettségi térképen és listában
megkeresheti a feladat nélküli egységeket és az ellenőrzésre váró munkát.

A kampány megnyitása előtt
==========================

Próbáljon végig egy feladatot résztvevői fiókkal. Ellenőrizze a tanúsítvány
követelményét, a kiosztást, a mintavételi helyek térképi rétegét és az űrlap
egységlistáját. Töltsön fel egy megfigyelési listát, és győződjön meg róla,
hogy a háttérfeldolgozó megtalálta a feladat ellenőrzésekor.

* **Az alakzat hiányzik a mobil térképről.** Ellenőrizze a fogalomhoz rendelt
  geometriát és a felmérő tényleges feltöltési jogát a Geometriakezelőben.
  Frissítse a projektet az eszközön, és ellenőrizze a térképréteget.
* **Az űrlap nem kínál egységeket.** Ellenőrizze, hogy a kapcsolt közzétett
  űrlap aktív, a megfelelő céltáblába ír, az egységmező az Osztályozást
  használja, és a résztvevőnek van jogosult feladata.
* **Hiányzik a feladat bizonyítéka.** Ellenőrizze a feltöltő fiókját, az
  egységet, a megfigyelési dátumot, a listaazonosítót és a feltöltés
  sikerességét. Az adatok vagy a beállítás javítása után kérjen új
  ellenőrzést a feladat felületén.
