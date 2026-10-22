## Kötelezők
| Oldalcím              | Terjedelem | Tervezett oldalak | Megjegyzés |
|-----------------------|------------|-------------------|------------|
| Címlap                | 1 oldal    | 1.                | -          |
| Tartalomjegyzék       | 1 oldal    | 2.                | -          |
| Feladatkiírás         | 1 oldal    | 3.                | -          |
| Hallgatói nyilatkozat | 1 oldal    | 4.                | -          |
| Összefoglaló          | 1 oldal    | 5.                | -          |
| Abstract              | 1 oldal    | 6.                | -          |

..., bármi ami még kötelező, erre számolok még 2 oldalt. Ha kimaradna oldal innen, akkor van bőven lehetőség megtölteni.

## Tartalom
| Oldalcím                      | Terjedelem | Tervezett oldalak | Megjegyzés |
|-------------------------------|------------|-------------------|------------|
| Bevezetés                     | 2 oldal    | 9-10.             | Motiváció, Problémakör pontosítása, Saját tapasztalataim esetleg |
| Szakirodalmi háttér           | 7 oldal    | 11-17.            | Tesztelési alapfogalmak amik megjelennek az alkalmazásban (pl. regresszió, javításellenőrzés, stb.), Tudáskezelés (nem a belső súlyait változtatja meg a modellnek, hanem kb. nudge arra vonatkozóan, hogy mit hol talál, stb.), Többágenses működés miértje |
| Technológiai háttér           | 3 oldal    | 18-20.            | Használt technológiák (Loopback4, Angular, mise, stb.), eszközök (VSCode, Docker, stb.), azok miértje. |
| Követelmények és rendszerterv | 7 oldal    | 20-27.            | Rendszerről diagrammok, Auth flow, db séma, aktivitásdiagram egy teljes tesztelési feladatról, jogosultságkezelési modell, kliens wireframe-k (Figma-ból), magyarázatok, döntések mögötti miértek |
| Megvalósítás                  | 8 oldal    | 28-35.            | Session kezelés (Brute force ellen a rate limiter, itt esetleg még ha majd belefér lehetne device registration), Jogosultságkezelés, GitHub app, Workerek, AI (prompt, ReAct, kontextus, validáció, stb. Itt meg kell jelennie a prompt magyarázatban, hogy mi miért van benne.), Tudáskezelés, multi-agent tesztelés, Kliensek és dashboardok |
| Tesztelés és értékelés        | 6 oldal    | 36-41.            | Alkalmazás CI-je (GitHub actions), QA-je (unit, integration, acceptance, e2e automatizált tesztjei), Mérési terv (hogyan teszteltem manuálisan az alkalmazást), Összehasonlítás a mabl-lel (itt ki kell emelni hogy free trial a mabl), Esettanulmány (egy külön teszt Github repository-ban le szeretném tesztelni direkt hibás illetve jól működő teszt oldalakkal. Itt fontos, hogy nem fogok külön demó alkalmazást csinálni a tesztre, hanem csak ebben a repository-ban fogom felvenni az issue-kat és ráirányítom egy teszt oldalra (pl. https://academybugs.com), bár ha marad idő, akár beleférhet egy saját teszt oldal.), Korlátok, hibák, esetleges megoldások (mert van valamilyen szinten) |
| Összegzés                     | 1 oldal    | 42.               | Következtetések (pl. valamely esetekben nem tesz hozzá a tudásbázis a teszteléshez), Kompromisszumok, Továbbfejlesztési lehetőségek |
| Irodalomjegyzék               | 2 oldal    | 43-44.            | Felhasznált irodalom, rfc-k, best practice-k |
| Telepítés/egyéb               | 1 oldal    | 45.               | Repo link, futtatási feltételek (postgre, redis, stb.), környezeti változók how-to, futtatási minta, deployment link |

## Részletes lebontás terv
- [ ] **2. Szakirodalmi háttér (7 oldal)**
A felhasznált szakirodalmat folyamatosan gyűjteni kell.

- [x] **3. Technológiai Háttér (3 oldal)**
  - [x] **3.1 Szerveroldali alkalmazás**
  - [x] **3.2 Adattárolás**
  - [x] **3.3 Feladatvégrehajtás, böngészőautomatizáció és AI-kapcsolat**
  - [x] **3.4 Kliensek és GitHub Integráció**
  - [x] **3.5 Fejlesztést támogató eszközök**

- [ ] **4. Követelmények és Rendszerterv** (7 oldal)
  - [x] **4.1 Követelmények és rendszerhatárok**
    - [x] **4.1.1 Felhasználói célok és funkcionális követelmények** -> Kik a célcsoport, és mire használják (mik az "elvárásaik")
    - [x] **4.1.2 Minőségi követelmények és korlátok** -> Mik az én "elvárásaim", jogosultságkezelés, LLM kezelési elvárások (bizonytalanság, szolgáltatói kiesés kezelése, stb.), korlátozhatóság (egy workspace max 3 workert futtathat), stb.
  - [x] **4.2 A rendszer fő egységei és külső kapcsolatai** -> Webes, mobilos kliens, api, db-k, LLM provider, GitHub, workerek. Ábrán szépen, de itt még csak az lenne felsorolva, hogy mik vesznek részt, felületesen, rendszer határokkal (github külső dolog, felhasználó külső dolog, maga a rendszer pedig egy téglalapban lenne).
  - [x] **4.3 A tesztelési feladatok életútja**
    - [x] **4.3.1 Indítás, sorba állítás és végrehajtás** -> honnan indulhat egy tesztelési feladat, hogyan kerül "igény"-ből "teljesített" státuszba
    - [x] **4.3.2 Megfigyelés, lezárás és utófeldolgozás** -> mit és mikor lát ebből a felhasználó, mikor van vége, milyen utólagos feladatok vannak (problémák jelzése, felhasználói jóváhagyás esetén github issue, eredmények átkerülése github-ra)
  - [x] **4.4 Hitelesítés és munkamenetek** -> Teljes authentikációs flow, szekvenciadiagrammal, kinek és mikor milyen feladata van. Majd magának a munkamenetnek az életútja, mikor ér véget, stb.
  - [x] **4.5 Jogosultságkezelési modell** -> Mely erőforrás kié, ennek az a célja, hogy bemutassa felületesen, hogy a végén kinek mihez van joga és mire.
  - [x] **4.6 Adatmodell és tudáskezelés**
    - [x] **4.6.1 Az adatmodell felépítése és kapcsolatai** -> ER-diagram, adjon betekintést a rendszer főbb entitásaiba, és azok kapcsolataiba
    - [x] **4.6.2 A tudás életciklusa és a párhuzamos módosítás** -> Mi számít tudásnak, mikor elavult egy tudás, milyen tudásokat különböztet meg a rendszer (patch és konkrét tudás), hogyan kezeli a rendszer a párhuzamos módosítás problémáját, illetve a tudásfoszlányokat hogyan köti össze
  - [x] **4.7 Kliensek felületi terve** -> wireframe-k, futáskövetés, eredménykövetés, navigáció, navigációs elemek célja (pl. runs -> összes futás, még elvégzett futás is, workers -> pillanatnyi elfoglaltsága a workereknek, mit csinálnak éppen. bár ugyanannak tűnik, mégis mi a különbség és miért kell külön)

- [ ] **5. Megvalósítás** (8 oldal, bár ez nagyon szűk, benne van még a +5 oldal)
  - [x] **5.1 Hitelesítés és munkamenet-kezelés**
  - [x] **5.2 Jogosultságkezelés**
  - [x] **5.3 GitHub integráció**
  - [x] **5.4 Tesztfutások végrehajtása és követése**
  - [x] **5.5 Az AI-agent működése**
  - [x] **5.6 A környezetspecifikus tudásbázis**
  - [x] **5.7 Többágenses és időzített tesztelés**
  - [x] **5.8 A webes és mobilos kliens**

- [ ] **6. Tesztelés és értékelés (6 oldal)**
  - [ ] **6.1 Az alkalmazás működésének ellenőrzése** -> mit és hogyan teszteltem, mikre kiterjedően kapott automatizált teszteket


## Heti lebontás
### 7. hét -> 4. hét
Itt be kell hozni a lemaradást.
- [ ] 3. fejezet teljes egészében -> 3 oldal
- [ ] 4.1, 4.2, 4.3, 4.4, 4.7 -> 5 oldal
- [ ] 5.1 -> 1 oldal

Összesen 8 oldal.

Utána 4. heti implementáció tervezési, majd implementációs teendők, majd:
- [ ] 5.3 -> 1 oldal

- [ ] 4.6.1 -> elkezdeni
- [ ] 5.8 -> elkezdeni

### 8. hét -> 5. hét
Itt a jogosultságkezelést meg kell csinálni, majd:
- [ ] 4.5 -> 1 oldal
- [ ] 5.2, 5.4 -> 2 oldal

- [ ] 4.6.1 -> kiegészíteni
- [ ] 5.8 -> kiegészíteni

- **2. folyamatosan**

összesen 3 oldal, teljesen 12 oldal.

### 9. hét -> 6. hét
- [ ] 5.3 -> 1 oldal, itt mivel bekerül a GitHub felé vissza kommunikáció
- [ ] 5.5 -> PR fix verifikációs változtatások

- [ ] 4.6 -> kiegészíteni
- [ ] 5.8 -> kiegészíteni
- [ ] 5.5
- [ ] 5.6

- **2. folyamatosan**

### 10. hét -> 7. hét
- [ ] 4.6 -> kiegészíteni
- [ ] 5.8 -> kiegészíteni
- [ ] 5.5
- [ ] 5.6

- **2. folyamatosan**

### 11. hét -> 8. hét
- [ ] 5.7 -> többágenses együttműködés
- [ ] 5.3 -> nem biztos, hogy kell még GitHub integrációról írni, de iderakom

- Bevezetés, Összefoglaló, Abstract -> erre a hétre kevés van, így ezeket ide rakom
- Telepítés/egyéb

- **2. folyamatosan**

### 12. hét -> 9., 10. hét (ezeket egybe kell, kicsik)
- [ ] 6
- [ ] 2 befejezése

Itt kb végezni, a 13. hétre nem tervezek, meg szeretném hagyni arra az esetre, ha csúszna valami.


