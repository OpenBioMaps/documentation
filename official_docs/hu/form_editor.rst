Űrlapok kitöltése és rekordok böngészése
****************************************

Engedélyezze a ``form_editor`` projektmodult, és adjon hozzáférést a felhasználóknak
és az adminisztrátoroknak is. A modul beállításaiban válassza ki a kínált,
közzétett API-űrlapokat. A feltöltési oldalon nyissa meg a megfelelő űrlap
melletti űrlapszerkesztő-hivatkozást, vagy nyissa meg a felületet a profiljából.
Itt kitöltheti az űrlapokat és böngészheti a beküldött rekordjait.

Az adminisztrátorok kapcsolt űrlapokat is beállíthatnak, akár egyetlen
kapcsolt sorra korlátozva őket. A rekordböngésző a beállított szűrőkkel
kapcsolt sorok és JSON-elemek szerint is kereshet. Egy listaszűrőből kereséssel
választhatók ki az értékek. Egy JSON-elemszűrő ugyanazon az elemen több
számszerű összehasonlítást is ellenőrizhet. A JSON-mezőkhöz a
``project_forms_data.json_schema`` Supervisor-frissítés és a JSON-mezőket
támogató Project API-verzió szükséges.

Az űrlappiszkozatok mentéséhez futtassa a projektenkénti **form_drafts table**
Supervisor-frissítést, és használjon piszkozatokat támogató Project API-verziót.
