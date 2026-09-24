## Authentikáció és Session kezelés
Az alkalmazás identity providere GitHub OAuth lesz. Az OAuth flow szerveroldalon kerül kezelésre: a kliensek a /api/sessions/login végpont meghívásával kezdeményezhetnek bejelentkezést, ezt követően az api fogja végezni a GitHub felé történő átirányítást és az OAuth callback feldolgozását.

Sikeres authentikáció után az alkalmazás saját, opaque azonosítóval rendelkező szerveroldali sessiont fog létrehozni. A sessionök elsődlegesen redisben érhetők el a gyors hozzáférés érdekében, tartós reprezentációjuk azonban a postgre adatábzisban lesz elérhető, így redis kiesése esetén az authentikációs rendszer degradált módban tovább működhet.

A webes kliens a session azonosítót HttpOnly, Secure és SameSite=Lax attribútumokkal rendelkező cookie-ban fogja megkapni. A kliens indulásakor a /api/sessions/me bootstrap endpoint segítségével tudja majd lekérdezni az aktuálisan authentikált felhasználót és a hozzá kapcsolódó session kontextust.

A mobil kliens esetében ugyanez az opaque session azonosító használható lesz bearer credentialként. A kliens az azonosítót az operációs rendszer által biztosított biztonságos credential storage-ban fogja tárolni, majd az API kérések során az Authorization headerben fogja továbbítani. A szerveroldali session modell így a webes és mobil kliens esetében közös maradhat, csak a credential továbbításának módja tér el.

## Listázás, pagináció, fuzzy search
Az api a listázó/view endpointokon a paginációhoz keyset pagination-t fog használni a skálázhatóság (idővel a tábla mérete növekszik, a `limit + offset` kombináció ideje nagyban függ a tábla méretétől, míg a keyset esetében tábla mérettől "független" a kiszolgálási ideje a lekérdezésnek) és performancia miatt. A cursorokat redis-ben fogja az alkalmazás tárolni rövid (30-60 sec) TTL-lel, melynek a kulcsát (uuid-val lesz azonosítva) megkapja a kliens.
Ez azt jelenti, hogy egy endpoint tipikusan az alábbi query paramétereket fogja fogadni:
- `limit`: hány rekordot adjon vissza az api, opcionális, default értékkel (pl. 25)
- `search`: fuzzy search értéke, opcionális
- `filter`: kategóriákra szűrés, pl. filter=reproduced&filter=ok -> filter=[reproduced, ok], opcionális
- `cursor`: a cursor azonosítója, ezt minden kérésnél megkapja a kliens, opcionális

A fuzzy search `pg_trgm` alapú kereséssel, GIN (gin_trgm_ops) indexek használatával kerül megvalósításra.

