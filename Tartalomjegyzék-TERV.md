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