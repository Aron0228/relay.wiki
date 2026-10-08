## Frameworkok/technológiák
- API: Loopback4
- DB: PostgreSQL, Redis
- Web kliens: Angular
- Mobil kliens: Flutter
- AI: Ollama (de bármilyen open ai api is jó)

- Authentikáció: GitHub Oauth, szerveroldali session
- Authorizáció: AWS IAM szerű szabályrendszer
- Worker: BullMQ + Redis

## Áttekintés
Az alkalmazás célja megvalósítani egy olyan keretrendzsert, mely segít webes alkalmazások fejlesztése közbeni tesztelésekkel, legyen szó általános tesztről, issue-k/hibajegyek/bejelentések reprodukciójáról, illetve PR-ek teszteléséről.
Ehhez engine-ként/motorként az app Playwright-ot és AI-t használ, így szinte teljesen autonóm módon tudja tesztelni a rendszereket, azaz nem szükséges a felhasználók részéről komolyabb beavatkozás/különösebb telepítés, mivel a cél egy olyan rendszer kiépítése, amely könnyen integrálható.

Az app két fajta klienssel szolgál, webes és mobilos, melyek mindegyike teljes értékű, azaz egyik platform se korlátozza a használhatóságot (ugyanazok a feature-ök találhatók meg mindkettőben).

## Domainek

```mermaid
flowchart TB

    AUTH["Auth / Workspace"]
    GITHUB["GitHub Integration"]
    EXEC["Execution / Workers"]
    KNOWLEDGE["Environment Knowledge"]
    AUTO["Autonomous Testing"]
    ANALYTICS["Analytics / Assistant"]

    AUTH --> GITHUB
    GITHUB --> EXEC

    KNOWLEDGE <-->|"knowledge feedback loop"| EXEC

    EXEC --> AUTO
    AUTO --> ANALYTICS
    EXEC --> ANALYTICS
    KNOWLEDGE --> ANALYTICS
```

### Auth/Workspace
Az Auth/Workspace domain felelős a felhasználók authentikációjáért és authorizációjáért.

Ezen domain feladatai:
- GitHub Oauth authentikációs folyamatok lebonyolítása
- Bejelentkezett felhasználók session-jeinek kezelése
- Workspace tagság (csak annak a workspace-nek az adatait olvashatja/írhatja, melynek tagja) ellenőrzése
- Workspace-n belüli szerepkörök (admin és member) és azok képességeinek ellenőrzése
Az admin felhasználók kezelhetik csak a workspace beállításait, azaz:
- Mikor futnak az általános tesztek
- Workspace képe/avatar-ja, neve
- Workspace tagjainak kezelése (meghívó küldése, workspace tag eltávolítása, workspace tag szerepkörének állítása)
A member felhasználók jogai (pl. futások megtekintése, issue-k megtekintése, stb.) átruházódnak az adminokra, azaz az adminok ugyanazokat végezhetik a workspace-ben a fentieken kívül mint a member-ek.

### GitHub Integration
A GitHub Integration domén célja a GitHub-bal való oda-vissza kommunikáció biztosítása. Ez biztosítja az alkalmazás repository-khoz való kapcsolódását, a GitHub-on történő események feldolgozását, a tesztelési folyamatok GitHub-ról történő kezdeményezését, valamint a futások eredményeinek GitHub-ra történő visszajuttatását.

Feladatai:
- Repository-k nyílvántartása, melyekben az alkalmazás (GitHub app) telepítve lett
- A GitHub App installation-ök és a hozzájuk tartozó repository-k összerendelése workspace-ekkel
- GitHub webhook események fogadása, validálása, deduplikálása és feldolgozása
- Issue-khoz és PR-ekhez kapcsolódó adatok és események szinkronizálása
- Issue-k és PR-ek tartalmának lekérése azon futások számára, melyek igénylik
- Issue-khoz és PR-ekhez kapcsolódó tesztfutások indításának támogatása (GitHub komment)
- Futási eredmények és reprodukciós lépések visszajuttatása a repository-ba (issue vagy PR komment)
- Issue-k nyitása a repository-ban a talált hibákról ha a felhasználó jóváhagyta azt

### Execution/Workers
Ezen domén célja az alkalmazásban a worker-ek kezelése, a feladatok/taskok worker-ekhez való hozzárendelése, valamint az AI és az általa használt Playwright interface összeköttetése.

Ezen domain feladatai:
- Végrehajtandó taskok nyilvántartása és sorba állítása (FIFO)
- Szabad worker kapacitás kezelése és taskok workerhez rendelése
- Worker lifecycle és állapotok kezelése
- Izolált browser session-ök létrehozása és kontrollált lezárása
- Egységes Playwright interface biztosítása a browser vezérléséhez
- AI tool call-ok végrehajtása (teszt szkriptekkel először imitálni kell ezt, azaz képesnek kell lennie teszt szkripteket futtatni)
- Aktív futások kontrollált megszakításának támogatása
- Futások eseményeinek valós idejű továbbítása és perzisztálása
- Worker és browser állapotok megfigyelhetőségének biztosítása
- Browser sessionök videójának streamelése és későbbi visszanézhetőségének biztosítása
- Futások során keletkező artifactok kezelése (képek, videók, stb.)
- Párhuzamos futások és rendelkezésre álló worker kapacitás kezelése

### Autonomous Testing
Ennek a domain-nek a feladata az AI és a Plawright interface-szel felszerelt worker összeköttetése.
Az 

- AI provier-rel való kommunikáció és annak feldolgozásának biztosítása
- Az agent és a worker kapcsolatának biztosítása
- Agentic loop kezelése és limitálása
- Az agent számára szükséges kontextus összeállítása
- Issue reprodukciós folyamatok kezelése
- Reprodukciós eredmények és minimális reprodukciós lépések meghatározása
- Reprodukciós eredmények critic agenttel történő visszaellenőrzése
- PR fix verification folyamatok kezelése
- PR-ekhez kapcsolódó tesztelési kontextus összeállítása
- Az environment specifikus tudás átadása az agentnek
- Releváns knowledge patchek opportunisztikus ellenőrzésének kiadása az agentnek
- Általános autonóm tesztelési folyamatok kezelése
- Orchestrator és subagent alapú tesztelés biztosítása
- Potenciális hibák issue candidate-ként jelőlése, visszaellenőrzése
- A futások strukturált eredményének és verdictjének előállítása

### Environment Knowledge
A domain feladata az egyes tesztkörnyezetekről megszerzett tudás kezelése és annak a tesztelés során történő felhasználásának biztosítása. Célja, hogy az agenteknek ne kelljen minden futás során nulláról megismerniük az adott alkalmazást, hanem felhasználhassák a korábbi futások során megszerzett és elfogadott ismereteket.

Ezen domain feladatai:
- Environment-ekhez tartozó tudás nyilvántartása
- Különböző típusú tudáselemek kezelése
- Korábbi futások során megszerzett tapasztalatok perzisztálása
- Tudáselemek forrásának, megbízhatóságának és utolsó ellenőrzési idejének nyilvántartása
- Knowledge patchek kezelése
- Knowledge patchek életútjának és állapotának kezelése
- Futási kontextus alapján releváns tudáselemek és knowledge patchek visszakeresése
- Megerősített knowledge patchek kontrollált beemelése az aktív environment knowledge-be
- Cáfolt vagy bizonytalan knowledge patchek kezelése
- Knowledge és knowledge patch változások auditálása

### Analytics/Assistant
Ezen domén célja esődlegesen az alkalmazás ismereteinek/adatainak felhasználóbarát reprezentációja dashboard-ok és egy asszisztens segítségével.

Ezen domain feladatai:
- Futásokból származó teljesítmény- és minőségi metrikák összegyűjtése és aggregálása
- Dashboardokhoz szükséges aggregált adatok előállítása
- A rendszer és az autonóm tesztelési folyamatok megbízhatóságának mérhetővé tétele
- Metrikák és trendek kezelése
- Természetes nyelven megfogalmazott kéréseket kiszolgáló AI asszisztens biztosítása
- Az Assistant számára kontrollált, read-only, authorizált toolok biztosítása
- Futások, verdict-ek, metrikák és environment knowledge összekapcsolása az Assistant számára
- Dashboardokhoz és metrikákhoz kapcsolódó AI insightok generálása a könnyebb értelmezéshez
- AI insightok mögötti bizonyítékok és forrásadatok visszakövethetőségének biztosítása
- Visszatérő vagy rendszerszintű problémák felismerésének támogatása
- Insightokból felhasználói jóváhagyással GitHub issue létrehozásának kezdeményezése

## Authentikáció és Session kezelés
Az alkalmazás identity providere GitHub OAuth lesz. Az OAuth flow szerveroldalon kerül kezelésre: a kliensek a /api/sessions/login végpont meghívásával kezdeményezhetnek bejelentkezést, ezt követően az api fogja végezni a GitHub felé történő átirányítást és az OAuth callback feldolgozását.

Sikeres authentikáció után az alkalmazás saját, opaque azonosítóval rendelkező szerveroldali sessiont fog létrehozni. A sessionök elsődlegesen redisben érhetők el a gyors hozzáférés érdekében, tartós reprezentációjuk azonban a postgre adatábzisban lesz elérhető, így redis kiesése esetén az authentikációs rendszer degradált módban tovább működhet.

A webes kliens a session azonosítót HttpOnly, Secure és SameSite=Lax attribútumokkal rendelkező cookie-ban fogja megkapni. A kliens indulásakor a /api/sessions/me bootstrap endpoint segítségével tudja majd lekérdezni az aktuálisan authentikált felhasználót és a hozzá kapcsolódó session kontextust.

A mobil kliens esetében ugyanez az opaque session azonosító használható lesz bearer credentialként. A kliens az azonosítót az operációs rendszer által biztosított biztonságos credential storage-ban fogja tárolni, majd az API kérések során az Authorization headerben fogja továbbítani. A szerveroldali session modell így a webes és mobil kliens esetében közös maradhat, csak a credential továbbításának módja tér el.

## Authorizáció/Jogosultságkezelés
Az alkalmazás AWS IAM-hoz hasonló, policy alapú authorizációs modellt/architektúrát használ. A jogosultságok nem közvetlenül az API endpointokhoz vagy a felhasználói szerepkörök nevéhez kötődnek, hanem az elvégezni kívánt művelet (action) és az érintett erőforrás (resource) alapján kerülnek kiértékelésre.

## Listázás, pagináció, fuzzy search
Az api a listázó/view endpointokon a paginációhoz keyset pagination-t fog használni a skálázhatóság (idővel a tábla mérete növekszik, a `limit + offset` kombináció ideje nagyban függ a tábla méretétől, míg a keyset esetében tábla mérettől "független" a kiszolgálási ideje a lekérdezésnek) és performancia miatt. A cursorokat redis-ben fogja az alkalmazás tárolni rövid (30-60 sec) TTL-lel, melynek a kulcsát (uuid-val lesz azonosítva) megkapja a kliens.
Ez azt jelenti, hogy egy endpoint tipikusan az alábbi query paramétereket fogja fogadni:
- `limit`: hány rekordot adjon vissza az api, opcionális, default értékkel (pl. 25)
- `search`: fuzzy search értéke, opcionális
- `filter`: kategóriákra szűrés, pl. filter=reproduced&filter=ok -> filter=[reproduced, ok], opcionális
- `cursor`: a cursor azonosítója, ezt minden kérésnél megkapja a kliens, opcionális

A fuzzy search `pg_trgm` alapú kereséssel, GIN (gin_trgm_ops) indexek használatával kerül megvalósításra.

