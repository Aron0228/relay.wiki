A lebontás 10 hétre van tervezve, hogy maradjon idő bőven.

# 1. hét
Ezen a héten a repo inicializáció lesz fókuszban, app-ok inicializálása, adatbázis kapcsolat, az Oauth flow implementálása és a GitHub app integrációja.

- [ ] Repo inicializálása (api - Loopback4, web-client - Angular, mobile-client - Flutter)
- [ ] Adatbázis kapcsolat (db-migrate és a postgres loopback datasource)
- [ ] Alap CI (lint + test)
- [ ] Vitest setup (loopback mocha-t használ alapból, de én jobban szeretem a Vitest-et)
- [ ] Oauth flow projekt (ki lesz bontva egy projektben, alap UI a webes és a mobilos kliensnek)
- [ ] GitHub App Integration projekt (ki lesz bontva egy projektben)

### Elfogadási kritériumok
- Be lehet jelentkezni a webes és a mobilos kliensen keresztül
- Authentikációval védett teszt endpointot meg tud szólítani bejelentkezés után mindkét kliens
- Bejelentkezett felhasználó ki tud jelentkezni
- Az API tud fogadni és deduplikálni GitHub webhookokat

# 2. hét
A második hét fókusza a Playwright interface kialakítása, teszt szkriptekkel. Ezen az interface-n keresztül fogja tudni az AI agent tesztelni majd a későbbiekben a teszt site-okat.

- [ ] Playwright interface
- [ ] Worker infrastruktúra kialakítása
- [ ] Teszt szkriptek futtatásának támogatása
- [ ] Perzisztált eseménynapló a worker adott futásának eseményeiről
- [ ] Worker folyamat leállítása
- [ ] Streaming és visszanézhető videó mentés a worker session-ökről
- [ ] UI megjelenítés: worker állapotok (foglalt, szabad), worker megfigyelés

### Elfogadási kritériumok:
- Előre definiált Playwright teszt szkriptek worker környezetben futtathatók
- A worker képes új böngésző session indítására és annak kontrollált lezárására
- Egy aktív worker futás megszakítható
- A futás során keletkező fontosabb események perzisztált eseménynaplóban visszanézhetők
- A worker session videója futás közben streamelhető, a lezárt futás videója pedig később visszanézhető
- A webes kliensen látható a workerek aktuális állapota
- Egy aktív worker futása a webes kliensből megfigyelhető
- Hibás vagy megszakított futás esetén a worker állapota konzisztens marad és új feladat fogadására alkalmassá válik

# 3. hét
A harmadik héten kerül be az AI a folyamatba. A döntéshozatalok, véleményformálás, stb. már teljesen az AI agent-re lesz bízva.

- [ ] AI kommunikációs interface OpenAI API kompatibilis providerrel (Ollama a fő, de a cél, hogy bármilyen OpenAI API provider ráköthető legyen)
- [ ] System Prompt
- [ ] Agentic Loop, tool-okkal, hard cappel
- [ ] AI activity / reasoning summary streaming
- [ ] Eredmények perzisztálása, verdict
- [ ] UI megjelenítés

### Elfogadási kritériumok:
- Az AI kommunikációs réteg OpenAI API-kompatibilis provideren keresztül használható
- Az agent egy megadott cél és kontextus alapján önállóan képes döntéseket hozni és a rendelkezésére álló toolokat használni
- Az agent a 2. héten kialakított Playwright interface-en keresztül képes a browser worker vezérlésére
- Az agentic loop előre meghatározott futási limitekkel rendelkezik, és ezek elérésekor kontrolláltan befejeződik
- Az agent tool-hívásai, eredményei és a futás fontosabb döntési eseményei valós időben követhetők
- Az agent futásának eseményei és végső eredménye perzisztálva vannak
- A futás végén strukturált verdict és hozzá tartozó eredmény keletkezik
- Klienseken egy aktív agent futás megfigyelhető, egy korábbi futás pedig visszanézhető

# 4. hét
A negyedik hét fókusza a GitHub-bal való összeköttetés, azon belül is az autonóm bug reprodukció, tehát az issue-kkal való összeköttetés és az eredmény visszaírása GitHub-ra.

- Konkurencia kezelés (FIFO fogja a workerek feladatait kiadni, ütemezni)
- Új task felvétele GitHub kommenttel (pl. relay run)
- Reproduction workflow (system prompt)
- Újraellenőrzés a minimális lépések meghatározásához
- Critic agent flow ("do these steps ..., does this issue come up?")
- GitHub kommetben visszajelzés az eredményekről (repro steps, esetleg videó?)
- Issue UI megjelenítés

### Elfogadási kritériumok
- Egy GitHub issue-ból komment segítségével elindítható egy teszt
- Az agent az issue tartalmát és a megadott tesztkörnyezetet felhasználva önállóan megpróbálja reprodukálni a hibát
- A futás végén strukturált verdict keletkezik
- Sikeres reprodukció esetén ember által követhető reprodukciós lépések készülnek
- A teszt eredménye automatikusan visszakerül a megfelelő GitHub issue-ba
- Egy GitHub issue-hoz tartozó futások és azok eredményei a webes kliensen visszanézhetők

# 5. hét
Az ötödik hét fókusza a PR fixek verifikálása. Itt már az agentnek fel kell tudnia építeni egy kontextust a PR változtatásai, leírása és linkelt issue-ja alapján, és döntenie kell, hogy a kapott PR preview konténeren a linkelt hiba megoldódott-e.

- Új task felvétele PR komment alapján
- GitHub kontextus gyűjtéshez interface
- Kontextus gyűjtő agent (system prompt)
- Kinyert kontextusok perzisztálása
- Fix verifier agent
- Eredmények mentése, visszajelzés GitHub-ra
- PR UI megjelenítés

# 6. hét
- Egy GitHub pull requestből komment segítségével elindítható egy fix verification futás
- A rendszer képes összegyűjteni és strukturált kontextussá alakítani a PR leírását, változtatásait és a kapcsolódó issue információit
- A kinyert kontextus perzisztálva van és később visszanézhető
- A fix verifier agent a PR preview környezeten képes ellenőrizni, hogy a linkelt issue-ban leírt hiba továbbra is reprodukálható-e
- A futás végén strukturált fix verification verdict keletkezik
- Az eredmény és a releváns indoklás automatikusan visszakerül a megfelelő GitHub pull requestbe
- Egy pull requesthez tartozó verification futások, kontextusok és eredmények kliensen visszanézhetők
