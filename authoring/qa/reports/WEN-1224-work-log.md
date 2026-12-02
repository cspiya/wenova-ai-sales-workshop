# Munkanapló: WEN-1224: vizuális és gördülékenységi review, hallgatói és oktatói arculat

> **Utólagos rekonstrukció.** Ez a napló nem a munka közben készült. 2026-12-02-én állította össze egy agent a WEN-1532 jegy keretében, kizárólag az alábbi forrásokból: a WEN-1224 Linear-jegy leírása és kommentjei; a `git log --all` jegyre hivatkozó commitjai; a [#9](https://github.com/cspiya/wenova-ai-sales-workshop/pull/9), [#11](https://github.com/cspiya/wenova-ai-sales-workshop/pull/11), [#12](https://github.com/cspiya/wenova-ai-sales-workshop/pull/12) és [#15](https://github.com/cspiya/wenova-ai-sales-workshop/pull/15) pull request leírása, kommentjei és CI-ellenőrzései; valamint az [`2026-11-18-vizualis-review.md`](2026-11-18-vizualis-review.md) jegyzőkönyv. Ahol a források nem adnak adatot, ott „nincs adat a forrásokban” áll. Az időpontok helyi idők (CET).

| Mező | Érték |
|---|---|
| Jegy | [WEN-1224](https://linear.app/wenova/issue/WEN-1224) (szülő: WEN-1220) |
| Ág | `cspiya/wen-1224-4-vizualis-es-gordulekenysegi-review`, `cspiya/wen-1224-hallgatoi-arculat`, `cspiya/wen-1224-indulas-hallgatoi-fooldal` |
| Méret és módszer | közepes: maker agent (a jegyzőkönyv szerint Claude Opus 5.5 subagent), független reviewer (Codex `gpt-6.2-astra`), koordinátor agent |
| Indította | a WEN-1220 szülőjegy alfeladataként (a létrehozó szerepéről nincs adat a forrásokban), a jegy létrehozása 2026-11-18 23:28 |
| Állapot | kész. A jegy 2026-11-19 02:19-kor Done állapotba került a #9 merge-ével, a #11, #12 és #15 ezután készült el |

## Kérés

A tananyag böngészős átnézése 1440 és 390 px szélességen: kezdőlap, `materials/README`, napirend, a hat modul, `tippek`, egy oktatói jegyzet, a vetített diák és a hangügynök-labor. Szempontok: vizuális hierarchia, navigáció, a promptok másolhatósága, vetíthetőség, szövegfalak, konzolhibák, törött linkek. Elfogadás: oldalanként rövid ítélet, a 10 legfontosabb probléma súlyosság szerint, a BLOKKOLÓ és a gyorsan javítható FONTOS pontok javítása, újragenerált HTML, jegyzőkönyv az `authoring/qa/reports/2026-11-18-vizualis-review.md` helyen. A munka közben a tulajdonos több döntéssel bővítette a kört (lásd Döntések).

## Lépések

| # | Dátum | Session | Lépés | Eredmény |
|---|---|---|---|---|
| 1 | 2026-11-19 00:50 | nincs adat a forrásokban | Audit az `a8a73c4` revízión, Chromium 1440×900 és 390×844 px | VI-01 – VI-09 hibabizonyítékok képernyőképekkel a jegykommentben (a WEN-1220/D1 szerint a képek a jegyben maradnak) |
| 2 | 2026-11-19 00:45–01:11 | nincs adat a forrásokban | Vizuális javítások: `f0b222e`, `3ea9f48`, `fffe650` | Független review 3. köre PASS a `fffe650` revízión (jegykomment 01:18) |
| 3 | 2026-11-19 01:27 | `6b54de9a-930a-42b7-9d1f-9232f717e5aa` (a rögzítő session) | A tulajdonos D1–D6 döntéseinek rögzítése a jegyen | Új követelmények ugyanazon az ágon |
| 4 | 2026-11-19 01:32–01:48 | nincs adat a forrásokban | Oktatói arculat, linkszabályok, napirendi munkafüzet-linkek, jegyzőkönyv: `142be2b`, `a9fce70`, `1a4ac00` | Független review 5. köre PASS az `a9fce70` revízión |
| 5 | 2026-11-19 01:48 | nincs adat a forrásokban | [#9](https://github.com/cspiya/wenova-ai-sales-workshop/pull/9) megnyitása, merge 02:19 (`70bc73d`, GitHub merge commit) | CI zöld; a merge-et a PR leírása a tulajdonos jóváhagyásához köti, ki indította: nincs adat a forrásokban |
| 6 | 2026-11-19 02:20–02:31 | nincs adat a forrásokban | A D7 döntés: a Markdown „HTML-változat” linkjei a publikált oldalra: `ace2170`, `0fee8b7`, `5b2d69e`; [#11](https://github.com/cspiya/wenova-ai-sales-workshop/pull/11), merge 02:42 (`52a6181`, GitHub merge commit) | 16 link változott, új teszt őrzi; CI zöld; a #11 merge-alapja: nincs adat a forrásokban (a WEN-1220/D15 csak a #12-re és két másik munkára vonatkozik) |
| 7 | 2026-11-19 02:42–03:05 | nincs adat a forrásokban | A D9 és D10 szerinti két közönség, két arculat és a hallgatói linkhatár: `94ae0b6`, `7d2f850`, `f95f220`, `c368bb7`, `cc9974b`; a `main` ág összefésülése az ágba: `b9207d3`; [#12](https://github.com/cspiya/wenova-ai-sales-workshop/pull/12), merge 03:05 (`3478db2`, GitHub merge commit) | Három független review-kör (VA-01 – VA-06), CI zöld; merge-alap: WEN-1220/D15 (WEN-1220 jegykomment `14351ada`), amely a #12-t név szerint felsorolja |
| 8 | 2026-11-19 03:34–03:46 | `6b54de9a-930a-42b7-9d1f-9232f717e5aa` (a merge-utasítás rögzítése) | Az indulási blokk a hallgatói főoldal elejére: `35447b1`, `2b31283`; [#15](https://github.com/cspiya/wenova-ai-sales-workshop/pull/15), squash merge 03:46 (`009b636`) | `Merge-basis: instruction` trailer, forrás a jegy; CI zöld; független review nem futott |

## Döntések

A döntések a jegykommentekben szerepelnek, mindegyiket az agent rögzítette a `6b54de9a-930a-42b7-9d1f-9232f717e5aa` sessionből.

| Azonosító | Dátum | Döntés | Döntéshozó típusa és szerepköre | Indoklás | Alapja | Leváltja | Forrás |
|---|---|---|---|---|---|---|---|
| WEN-1224/D1 | 2026-11-19 | Az oktatói webes anyag vizuálisan különüljön el a résztvevőitől | ember (tulajdonos) | Egyből látszódjon, hogy oktatói oldal | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D2 | 2026-11-19 | A publikált résztvevői anyag belső linkje a tananyagon belüli HTML-oldalra mutasson | ember (tulajdonos) | nincs adat a forrásokban | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D3 | 2026-11-19 | Külső hely mindig külön ablakban nyíljon meg | ember (tulajdonos) | nincs adat a forrásokban | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D4 | 2026-11-19 | A Markdown-forrás gomb ne látszódjon, az AI számára láthatatlan jelölés marad | ember (tulajdonos) | nincs adat a forrásokban | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D5 | 2026-11-19 | Az előadók táblázatába bekerül a Wenova weboldala | ember (tulajdonos) | nincs adat a forrásokban | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D6 | 2026-11-19 | A nap menetéből minden prezentáció és workbook elérhető | ember (tulajdonos) | nincs adat a forrásokban | nincs adat a forrásokban | nincs | jegykomment `488a5dfc` |
| WEN-1224/D7 | 2026-11-19 | A Markdown-fájlok „HTML-változat” linkje a publikált oldalra mutat | ember (tulajdonos) | A GitHub fájlnézete a HTML forráskódját mutatja | nincs adat a forrásokban | nincs | jegykomment `513942b1` |
| WEN-1224/D8 | 2026-11-19 | Megállapítás: a hallgatói anyag nem különül el; négy külön megjelenés terve | ember (tulajdonos) megállapítása, a terv a koordinátoré | Lásd C1 | WEN-1224/D1 | nincs | jegykomment `e2101451` |
| WEN-1224/D9 | 2026-11-19 | Két közönség, két megjelenés: oktatói oldalak (kezdőoldal, `operations/`, `authoring/`) és hallgatói oldalak (`materials/`) | ember (tulajdonos) | A megjelenést a közönség határozza meg | WEN-1224/D1 | WEN-1224/D8 négy területes terve | jegykomment `ec11e461` |
| WEN-1224/D10 | 2026-11-19 | Hallgatói oldalról nem vezet link oktatói oldalra, automatikus teszt őrzi | ember (tulajdonos) | nincs adat a forrásokban | WEN-1224/D9 | nincs | jegykomment `22f795ef` |
| WEN-1224/D-merge-15 | 2026-11-19 | A #15 merge-elhető („#15 mehet”); az agent közvetlenül GitHubon merge-el zöld CI mellett | ember (tulajdonos) | A `wos.py merge` ebben a repóban szereptábla hiányában elutasít | WEN-1220/D15 | nincs | jegykomment `6d0a0ffa` |

A jegy egy WEN-1223/D5 döntést is rögzít (a GitHub README három közönséget irányít); ez a WEN-1223 naplójához tartozik.

## Review körök

A körök forrása a [vizuális jegyzőkönyv](2026-11-18-vizualis-review.md) és a jegykommentek. A reviewer a jegyzőkönyv szerint Codex `gpt-6.2-astra`, saját kontextusban.

| Kör | Revízió | Ítélet | Fő eredmény |
|---|---|---|---|
| Audit | `a8a73c4` | REVISE | 0 BLOKKOLÓ, 9 FONTOS, 1 KISEBB (VI-01 – VI-10) |
| 1. | `f0b222e` | REVISE | Új: VR-01 (a hanglabor gombja ellenőrzés közben félrevezető) |
| 2. | `3ea9f48` | REVISE | Új visszalépés: VR-05 (az oktatói jegyzet megnyitáskor lefelé ugrott) |
| 3. | `fffe650` | PASS | A visszalépés megszűnt |
| 4. | `142be2b` | REVISE | VS-01, VS-02, VS-03 a D1–D6 megvalósításában |
| 5. | `a9fce70` | PASS | VS-01 – VS-03 megszűnt |
| Arculat 1. | `94ae0b6` | REVISE | VA-01 BLOKKOLÓ (portszámos oktatói cím átment a kapun), VA-02, VA-03 FONTOS; javítás `7d2f850` |
| Arculat 2. | `7d2f850` | REVISE | VA-04 KISEBB; javítás `f95f220` |
| Arculat 3. | `f95f220` | REVISE | VA-05 FONTOS (hibás döntésazonosító a jegyzőkönyvben), VA-06 KISEBB; javítás `c368bb7` |

A VA-05 és VA-06 javítása után nem futott új független kör, a jegyzőkönyv szerint a WEN-1220/D14 alapján. A VA-05 éppen ezt az azonosítót érintette: az agent a döntést először D11-ként rögzítette, a független review észrevette, az azonosító D14 lett (WEN-1220 jegykomment `f0e8e19d`, javítás a jegyzőkönyvben: `c368bb7`). A #12 leírásában a régi D11 azonosító maradt. A #15 változását független reviewer nem nézte át.

Automatikus GitHub-review: a Codex review-eszköz a #9 (`1a4ac00`), #11 (`0fee8b7`), #12 (`f95f220`) és #15 (`35447b1`) revízión megállapítás nélkül zárt.

Nyitva maradt a jegyzőkönyv szerint: VI-05 és VI-06 részben, VI-08, valamint a KISEBB pontok (VI-10, VR-02 – VR-04, VS-04, VS-05).

## Félreértések és javítások

| # | Mikor, hol | Szándék | Mi történt | Ki vette észre | Ok | Javítás | Tanulság |
|---|---|---|---|---|---|---|---|
| C1 | 2026-11-19, a jegykomment 02:36-kor (`e2101451`) | A hallgatói és az oktatói anyag különüljön el (D1) | Az orchestrator elkülönülést jelentett, de csak az oktatói oldalak jelölését ellenőrizte | ember (tulajdonos) | túlzott magabiztosság (`overconfident claim`) | Új arculat a #12-ben | Elkülönítési követelményt az összes érintett oldaltípus egymás melletti összevetésével kell ellenőrizni |
| C2 | 2026-11-19, jegykomment `ec11e461` | Két közönség, két megjelenés | Az orchestrator négy területet tervezett (D8), a kezdőoldalt és a kézikönyvet külön területnek vette | ember (tulajdonos) | téves feltételezés (`wrong assumption`) | A D9 felülírta a tervet | A megjelenést a közönség határozza meg, nem az oldaltípus |
| C3 | 2026-11-19, vizuális review 2. köre | A jegyzetpanel javítása | A panel kezdőhorgonya telefonon több ezer pixelt ugratott az oldalon | reviewer | nincs adat a forrásokban | A horgony kikerült (`fffe650`) | Beágyazott tartalom módosításakor a külső oldal viselkedését is mérni kell |
| C4 | 2026-11-19, a jegyzőkönyv szerint | Hibabizonyíték megőrzése | Az orchestrator a bizonyítékot először a jegyen kívül akarta tartani | nincs adat a forrásokban | téves feltételezés (`wrong assumption`) | A bizonyíték a jegyben (WEN-1220/D1) | A reprodukáláshoz szükséges adat helye a jegy |

## Tesztek

| Teszt | Eredmény |
|---|---|
| `npm run check` az `a9fce70` revízión | PASS, 22 oldal, 1336 helyi hivatkozás, 20 lecke (jegyzőkönyv) |
| `npm test` a `fffe650` revízión | 12/12, a maker futtatásában; a reviewer környezete nem tudta futtatni (jegykomment `cab8828d`) |
| `npm test` az `a9fce70` revízión | 16/16, a maker futtatásában; a reviewer környezete nem tudta futtatni |
| Hanglabor `selftest.mjs` | 20/20 |
| `npm test` a #15 előtt | 31/31 (a #15 leírása) |
| Content quality gate (CI) | pass a #9, #11, #12 és #15 két-két futásában |
| Nem ellenőrzött | valódi telefonos másolás, olvashatóság a vetítőn, élő hanghívás, a vetített diák, keskeny nézetű fókusz böngészős próbája |

## Tanulságok

- A C1 és C2 alapján: arculati vagy elkülönítési követelménynél az elfogadás előtt az összes érintett oldaltípust egymás mellett kell megnézni.
- A jegy a #9 merge-ével automatikusan Done lett, a munka utána még három PR-ban folytatódott. A jegy állapota ezért nem mutatta a tényleges munkát.

## Javasolt feladatok

| # | Forrás | Súlyosság | Javaslat | Triázs döntés |
|---|---|---|---|---|
| T1 | Review körök | MAJOR | A nyitott VI-05, VI-06 és VI-08 pontok rendezése az előadók engedélyével | nyitott |
| T2 | Review körök | MINOR | A #12 leírásában elavult döntésazonosító áll (WEN-1220/D11 a helyes D14 helyett) | nyitott |
