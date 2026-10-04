## Áttekintés

Az alkalmazás authentikációhoz GitHub Oauth-ot fog használni identity provider-ként, azaz a GitHub mondja meg, hogy a login flow-ban azonosított felhasználó pontosan mely felhasználónak felel meg.
Ez azt jelenti, hogy az alkalmazásnak nem kell jelszavakat tárolnia, illetve egyéb érzékeny adatokat, csak le kell tudnia fordítani a GitHub felhasználókat a saját felhasználó reprezentációra. Emellett számos olyan adatot sem szükséges külön bekérni a felhasználótól, amely a GitHubon keresztül rendelkezésre áll, például avatar, e-mail stb.

A teljes OAuth login flow-t az api vezényli le. A kliensnek kizárólag a /api/sessions/login végpont meghívásával kell elindítania a folyamatot. A GitHub OAuth callback bármely kliens esetében ugyanarra a szerveroldali /api/sessions/callback végpontra mutat, így a GitHubbal történő kommunikáció, a kapott authorization code feldolgozása és a felhasználó azonosítása teljes egészében a szerver felelőssége.

Sikeres authentikáció után a szerver egy egyszer használható exchange code-dal visszairányítja a felhasználót az eredeti klienshez. A kliens ezt beváltva kapja meg a sessiont (webes kliens esetén cookie-ként, mobil kliens esetén pedig tokenként).

Az aktív sessionöket a szerver Redisben tárolja, Postgre fallback-kel, SHA-256 hashelt session token tárolással.

## Feladatok

### Session Infra
- `SessionStoreService` -> A session-ök/session-ökhöz kapcsolódó entitások (session, transaction, exchange code) CRUD műveleteit végző service
- `SessionService` -> A SessionStoreService-re támaszkodik, az efölé húzott üzleti logikával

A `SessionStoreService` csak a CRUD műveleteket szolgáltatja Redis + Postgre fallback-kel.
A `SessionService` feladatai:
- 256 bites random session token generálása
- session token SHA-256 hash-elése
- session létrehozása / lekérése / invalidálása
- session lifecycle és expiration kezelése
- session tokenből UserProfile feloldása
- Oauth Transation-ök kezelése

### OAuth Transaction
A login flow ideiglenes állapotának reprezentációja és tárolása rövid TTL-lel:
- state
- PKCE code_verifier
- kliens típusa (web / mobile)
- kliens redirect URI
- létrehozás / lejárat

A redirect URI kizárólag előre engedélyezett érték lehet!

### Login endpoint
- `SessionController` -> login endpoint, `GET /api/sessions/login?client={web/mobile}` (web fallback-kel)

A `GET /api/sessions/login` feladatai:
- state generálás
- PKCE code_verifier + code_challenge generálás
- OAuth transaction ideiglenes mentése rövid TTL-lel
- redirect GitHubra

### Oauth callback
- `SessionController` -> `/api/sessions/callback`

Feladatai:
- GitHub által visszaadott state validálása
- OAuth transaction betöltése és egyszeri felhasználása
- GitHub authorization code beváltása a korábban generált PKCE code_verifier segítségével
- GitHub user lekérése
- GitHub user feloldása belső userre / szükség esetén user létrehozása
- egyszer használható, rövid TTL-es exchange code generálása
- exchange adatok ideiglenes tárolása
- redirect az OAuth transactionben tárolt kliens redirect URI-ra az exchange code-dal

### Exchange végpont
- `SessionController` -> `POST /api/sessions/exchange`

Feladatai:
- exchange code validálása
- exchange code egyszeri felhasználása
- session létrehozása
- web kliens esetén session token átadása HttpOnly, Secure cookie-ban
- mobil kliens esetén session token visszaadása a response bodyban

### Authentication Strategy
- `SessionStrategy` -> `UserProfile` előállítása a belső felhasználó reprezentációból, amely szintúgy lementésre kerül a `SessionStore` által, hogy ne kelljen mindig előállítani DB műveletekkel
- web esetén session token kiolvasása cookie-ból
- mobil esetén session token kiolvasása Authorization: Bearer headerből
- token SHA-256 hash-elése
- session feloldása SessionService segítségével
- UserProfile előállítása a sessionben cache-elt belső felhasználó-reprezentációból

A UserProfile a session részeként kerül tárolásra, cache hit esetén nincs DB round trip!

### Session API-k
- `GET /api/sessions/me` -> Kliens Bootstrap
- `POST /api/sessions/logout` -> aktuális session invalidálqása

### Session lifecycle
- pl. 30-60 perc idle timeout
- pl. 12 óra absolute timeout
- sliding expiration
- lejárt session automatikus Redis TTL-lel törlődjön

### E2E tesztelés
- sikeres login
- hibás state
- lejárt Oauth state
- hibás callback
- érvényes session
- lejárt session
- manipulált Cookie/session token
- logout

### Alap kliens
- `Continue with GitHub` gomb, kattintásra elindul a login flow
- sikeres authentikáció esetén kiíródik a képernyőre a `/api/sessions/me` response-a