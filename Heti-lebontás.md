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

### Elfogadási kritériumok
- Egy GitHub pull requestből komment segítségével elindítható egy fix verification futás
- A rendszer képes összegyűjteni és strukturált kontextussá alakítani a PR leírását, változtatásait és a kapcsolódó issue információit
- A kinyert kontextus perzisztálva van és később visszanézhető
- A fix verifier agent a PR preview környezeten képes ellenőrizni, hogy a linkelt issue-ban leírt hiba továbbra is reprodukálható-e
- A futás végén strukturált fix verification verdict keletkezik
- Az eredmény és a releváns indoklás automatikusan visszakerül a megfelelő GitHub pull requestbe
- Egy pull requesthez tartozó verification futások, kontextusok és eredmények kliensen visszanézhetők

# Mérföldkő
Itt már kvázi vállalható az alkalmazás.

# 6. hét
A hatodik héten kerül be a "self-teaching effect". Itt már egy-egy környezetről az agentnek saját, mélyebb tudást kell tudnia kialakítani, amely minden futás után gyarapodhat/korrigálódhat.

- Environment knowledge modell -> Ebben többfajta "tudás" lesz
- Knowledge patch modell
- Korábbi futásokból származó tapasztalatok perzisztálása
- Tudáselemekhez confidence és verifikációs információ tárolása
- Releváns environment knowledge visszakeresése agent futás előtt és közben
- Environment knowledge UI megjelenítés

### Elfogadási kritériumok

- Az agent képes egy futás során új environment specifikus tudáselemeket, tudáselem patcheket létrehozni
- A létrehozott tudás későbbi futások során visszakereshető és felhasználható
- Egy tudáselemhez tárolható annak forrása, megbízhatósága és utolsó ellenőrzésének ideje
- Kliensen visszanézhető, hogy milyen tudást tárol az alkalmazás adott environmentről

# 7. hét
A hetedik hét annak a problémáját kell megoldja, hogy hogyan lesz az agentek tudásbázisa összhangban egy environment tényleges állapotával.
Itt felmerülnek az alábbi problémák:
- Egy PR-t ellenőriz a rendszer, de nem biztos hogy bekerül végül master-be a PR
- Bekerülhet olyan PR, amit nem nézett meg agent
- A telepített környezeteknek általában idő kell, mire egy-egy PR hatása megjelenik rajtuk, ebben a holtidőben minden patchet úgy kezelni, hogy az releváns, zavaró lehet az agentnek, esetleg ajánlhat inkonzisztens állapotot a tudás bázisba

Jelenleg a legjobb megoldás ami eszembe jutott, az az, hogy minden futó agent megkapja a lehetségesen releváns tudás patch-eket (például route alapján, ha mondjuk neki a /profile/settings alatt kell valamit tesztelnie, akkor megkapja az összes olyan patchet, ami ezen a route-on keletkezett), és azt is vissza kell adnia, hogy melyek azok a patchek, amik beemelhetők a tudásbázisba.
Ez jó, de bizonyos patchek így kimaradhatnak, mert pl. sokáig nem jön PR arra a route-ra, amire vontakozik a patch. Ezt az általános teszteléses fázis fogja megoldani, ez a hét még ezzel a problémával nem fog foglalkozni, csak opportunisztikus validációval fog foglalkozni.

- Knowledge patch relevancia meghatározása futási kontextus alapján
- Releváns, még nem megerősített patchek átadása az agentnek
- Patch verifikációs eredmény visszaadása az agent futás eredményében
- Patch státusz és lifecycle kialakítása
- Megerősített patchek beemelése az environment knowledge-be
- Cáfolt vagy bizonytalan patchek kezelése
- Patch és knowledge változások auditálása / historizálása
- Knowledge patch-ek és azok állapotának UI megjelenítése

### Elfogadási kritériumok
- Egy agent futás csak a számára releváns, még nem megerősített knowledge patcheket kapja meg
- Az agent képes jelezni, ha a futás során olyan állapotot figyelt meg, amely egy knowledge patchet megerősít vagy cáfol
- A patch verifikáció eredménye perzisztálva van és visszakövethető
- Egy megerősített patch kontrolláltan beemelhető az aktív environment knowledge-be
- Egy cáfolt vagy bizonytalan patch nem módosítja automatikusan az aktív tudásbázist
- A knowledge patch-ek lifecycle-ja és forrása később visszanézhető
- A kliensen látható, hogy mely patchek várnak megerősítésre, melyek kerültek elfogadásra, illetve melyeket cáfolták

# 8. hét
A nyolcadik hét fókusza az általános tesztelés, régi patchek opportunisztikus elemzése és az új hibák jelzése. Itt már nem csak reprodukció és fix ellenőrzést kell tudnia a rendszernek, hanem bizonyos hibákat magától kell tudnia jelezni.
Mivel feltételezhetően ezeket arra az időszakra fogja a felhasználó időzíteni (bár ezt UI-ban jelezni kell majd, hogy érdemes estére/inaktív órákra időzíteni) amikor épp mindegyik worker szabad, így itt már lehet egy subagent + orchestrator struktúrában gondolkodni, ahol egy orchestrator szerepű agent osztja szét a subagentek között a feladatokat (pl. 1. subagent teszteli az "A" menüpontot, 2. subagent a "B" menüpontot, stb.).

- Environmentre beállítható időzítések általános tesztre
- Orchestrator + subagent struktúra kialakítása
- Talált issue-k kigyűjtése
  - Issue candidate-eket tudnak a subagentek gyűjteni, ezeket az orchestrator visszaellenőrzi, hogy tényleg valid-e
- Subagenteknek a releváns tudás patchek kiosztása, verifikációja
- Eredmények perzisztálása
- Issue UI interface -> A kliensen látható lesz, hogy talált valamit a rendszer, ezt ha a felhasználó jóváhagyja, akkor GitHub-ra felkerül az issue

### Elfogadási kritériumok
- Egy environmenthez beállítható ismétlődő általános tesztelési időzítés
- Az időzített futás automatikusan elindul a beállított időpontban
- Az orchestrator agent képes a tesztelendő területeket több subagent között felosztani
- A subagentek egymástól függetlenül képesek végrehajtani a rájuk kiosztott tesztelési feladatokat
- A subagentek képesek potenciális hibákat issue candidate-ként rögzíteni
- Az orchestrator képes a subagentek által talált issue candidate-eket visszaellenőrizni és kiszűrni a nem megerősíthető találatokat
- A subagentek számára releváns, korábban nem megerősített knowledge patchek kioszthatók és a futás során verifikálhatók
- A teljes futás, a subagent feladatok, a talált issue candidate-ek és a patch verifikációs eredmények perzisztálva vannak
- A kliensen visszanézhető egy általános tesztelési futás eredménye és az abból származó issue candidate-ek
- Egy megerősített issue candidate felhasználói jóváhagyás után GitHub issue-ként létrehozható

# 9. hét
A kilencedik hét fókusza a rendszer kiértékelése, megbízhatóságának vizsgálata és a fontosabb mérési eredmények összegyűjtése. A cél az lenne, hogy az alkalmazás érthető magyarázatot tudjon adni az ismereteiből vizuálisan, illetve hogy a felhasználó egy agent-től tudjon kérdezni a miértekről.

- Assistant -> tool call-lal, restrictálva
- Dashboardok metrikákhoz (naponta frissülő)
- AI insight (ugyanaz az Assistant) generálása egy-egy dashboard-hoz (pl. "Azért csökkent az agentek pontossága, mert az xy UI elem szerepe nem egyértelmű")
- Insight-ból issue (visszatérő problémákra, mint pl. a fenti példa)

### Elfogadási kritériumok
- A rendszer képes a futásokból származó főbb teljesítmény- és minőségi metrikákat aggregálni és megjeleníteni
- A dashboardok naponta frissülő aggregált adatokból dolgoznak
- A felhasználó természetes nyelven kérdezhet az Assistanttól a rendszer működéséről, futásairól és metrikáiról
- Az Assistant kizárólag előre definiált és korlátozott toolokon keresztül fér hozzá az alkalmazás adataihoz
- Az Assistant képes több futásból és metrikából származó információk összekapcsolására és értelmezésére
- Egy dashboardhoz az Assistant képes releváns AI insightot generálni
- Az AI insightokhoz visszakövethetők azok a metrikák, futások vagy események, amelyek alapján a következtetés született
- Az Assistant bizonytalan esetben nem állít feltételezett okot tényként
- Egy visszatérő problémát leíró insightból felhasználói jóváhagyással GitHub issue hozható létre
- A létrehozott issue tartalmazza a problémához kapcsolódó releváns kontextust és bizonyítékokat

# 10. hét

A tizedik hét fókusza a rendszer stabilizálása, kiértékelése. Ezen a ponton már nem kerülnek be új fő funkciók.

- Teljes rendszer end-to-end tesztelése
- Hibák és flaky flow-k javítása
- Demo környezet és az alkalmazás futtatása saját magán, illetve az önlaboromon

### Elfogadási kritériumok

- A fő user flow-k stabilan és reprodukálhatóan működnek
- Nincs ismert kritikus hiba
- A tipikus failure case-ek kontrolláltan kezelhetők
- Az alkalmazás eredményei kimutathatók éles környezeteken
