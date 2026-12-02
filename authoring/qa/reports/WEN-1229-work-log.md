# Munkanapló: WEN-1229: nyitó előadás 09:00-ra és előadói jegyzet

> **Utólagos rekonstrukció.** Ez a napló nem a munka közben készült. 2026-12-02-én állította össze egy agent a WEN-1532 jegy keretében, kizárólag az alábbi forrásokból: a WEN-1229 Linear-jegy leírása és kommentjei; a `git log --all` jegyre hivatkozó commitjai; a [#19](https://github.com/cspiya/wenova-ai-sales-workshop/pull/19) pull request leírása, kommentje, review-ja és CI-ellenőrzései; valamint a [`2026-11-19-nyito-eloadas.md`](2026-11-19-nyito-eloadas.md) jegyzőkönyv. Ahol a források nem adnak adatot, ott „nincs adat a forrásokban” áll. Az időpontok helyi idők (CET).

| Mező | Érték |
|---|---|
| Jegy | [WEN-1229](https://linear.app/wenova/issue/WEN-1229) (szülő: WEN-1220) |
| Ág | `cspiya/wen-1229-7-nyito-eloadas-0900-ra-ai-alapok-llm` |
| Méret és módszer | közepes: készítő agent, több független reviewer (Codex és Claude), koordinátor agent |
| Indította | a WEN-1220 szülőjegy alfeladataként (a létrehozó szerepéről nincs adat a forrásokban), a jegy létrehozása 2026-11-19 01:24 |
| Állapot | kész (Done 2026-11-19 04:25). Az utolsó javítási kört független reviewer nem ellenőrizte újra |

## Kérés

A tulajdonos 09:00-kor kezdődő nyitó előadásához diasor: AI dióhéjban, miért most, az algoritmusok (machine learning, deep learning, backpropagation, attention, transformer) mozgó ábrákkal, az LLM működése (token, kontextus, paraméter, prompt), jó promptolás, agentic működés önállóan lejátszódó ábrával. Elfogadás: vetítésre kész 1920×1080-on, a mozgó ábrák maguktól futnak, a 09:00–09:20-as nyitásba illeszkedik előadói jegyzettel, minden szám és történeti állítás forrásolt, független tartalmi és vizuális review.

## Lépések

| # | Dátum | Session | Lépés | Eredmény |
|---|---|---|---|---|
| 1 | 2026-11-19 02:05 | nincs adat a forrásokban | Egyedi diasor, résztvevői forgatókönyv és előadói jegyzet: `9594a04` | 22 dia |
| 2 | 2026-11-19 02:20 | nincs adat a forrásokban | A diasor-review DK-01 – DK-10 megállapításainak javítása: `dad035b` | Diasor r2: PASS |
| 3 | 2026-11-19 02:58–03:01 (jegykommentek) | `6b54de9a-930a-42b7-9d1f-9232f717e5aa` (a rögzítő session) | Tulajdonosi visszajelzés: D1 (szakmai review, diánkénti jegyzet), D2 (a három fogalom újraírása) | Szakértői review a `dad035b` revízión: 6 blokkoló, 11 fontos, 10 kisebb |
| 4 | 2026-11-19 03:35 | nincs adat a forrásokban | Szakmai javítás és teljes előadói jegyzet: `3f38957`; az egyedi előadás kimarad a generált oldalak sávtesztjéből: `6e9dd27` | CR-01 – CR-27 javítva, saját ellenőrzéssel |
| 5 | 2026-11-19 03:43–03:44 (jegykommentek) | `6b54de9a-930a-42b7-9d1f-9232f717e5aa` | Tulajdonosi kérés: D3 (két nagyságrendi dia) és kiegészítése (digitalizált és tanítási adat) | Léptékkutatás; a forrásai a jegyzőkönyv F21–F46 sorai |
| 6 | 2026-11-19 03:50–03:52 | Claude Code session `session_01YaXeW2MwNpqXLjK6o2tEfg` (commit trailer) | `main` összefésülése (`c99a971`), a záróellenőrzés javításai: `7def3e9` | B1, B2, F1–F3, F5, K1–K4 javítva; F4 elutasítva a tulajdonos döntése alapján |
| 7 | 2026-11-19 04:06 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | Léptékdiák: `0158f66` | 24 dia: 22 fő és 2 tartalék; a telefonos állítás hamisnak bizonyult, nem került a diára |
| 8 | 2026-11-19 04:21 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | A független tényellenőrzés javításai: `9a129a9` | T-B1, T-B2, T-F1 – T-F4, T-K1 – T-K3 javítva |
| 9 | 2026-11-19 04:24 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | Az egyedi előadás elfogadása a forgatókönyv alapján: `f379c80` | Az elfogadás módjáról a commit címén túl nincs adat a forrásokban |
| 10 | 2026-11-19 04:24–04:25 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | [#19](https://github.com/cspiya/wenova-ai-sales-workshop/pull/19) megnyitása és squash merge (`1025fde`) | `Merge-basis: instruction` trailer, forrás: WEN-1220 `f0e8e19d` komment; CI zöld |

Az időpontok a commitok szerzői időbélyegei és a jegykommentek időpontjai. Az `0fab75a`, `7342f8c` és `5658e94` commit a `main` ág összefésülése.

## Döntések

A döntések a jegykommentekben szerepelnek. A WEN-1229/D1 – D3 kommentje szerint az agent rögzítette őket a `6b54de9a-930a-42b7-9d1f-9232f717e5aa` sessionből; a WEN-1225/D2 kommentje nem nevez meg rögzítőt vagy sessiont.

| Azonosító | Dátum | Döntés | Döntéshozó típusa és szerepköre | Indoklás | Alapja | Leváltja | Forrás |
|---|---|---|---|---|---|---|---|
| WEN-1225/D2 | 2026-11-19 | Az agentikus rész végére bekerül a munkanapló | ember (tulajdonos) | A félreértésekből tanulunk, és javítjuk a folyamatokat | nincs adat a forrásokban | nincs | WEN-1229 jegykomment `68ad58b9` |
| WEN-1229/D1 | 2026-11-19 | Szakmai review minden diára, diánkénti előadói jegyzet, amely a hallgatói anyagban is elérhető | ember (tulajdonos) | A diasor vizuálisan jó, tartalmilag több helyen kérdéses (például a tokenábra) | nincs | nincs | jegykomment `ec973477` |
| WEN-1229/D2 | 2026-11-19 | A backpropagation, az attention és a transformer diáját érthetően újra kell írni | ember (tulajdonos) | Nem derül ki, melyiknek mi a lényege | nincs | nincs | jegykomment `a0c23e83` |
| WEN-1229/D3 | 2026-11-19 | Két nagyságrendi dia: számítási és tárolási kapacitás, illetve paraméterszám és tanítási adat; kiegészítve a digitalizált és a tanításra használt adattal | ember (tulajdonos) | A nagyságrendi ugrás legyen érzékelhető; a telefonos állítást elsődleges forrásból kell ellenőrizni | nincs | nincs | jegykommentek `57ad29c0`, `1af02c76` |

Megfigyelt változás, nem rögzített döntésként: a záróellenőrzés F4 megállapítását (az előadói jegyzet ne legyen a résztvevői anyagban) a készítő elutasította a WEN-1229/D1 alapján (`7def3e9`, jegyzőkönyv).

## Review körök

A körök forrása a [nyitó előadás jegyzőkönyve](2026-11-19-nyito-eloadas.md) és a jegykommentek.

| Kör | Reviewer | Revízió | Ítélet és fő eredmény |
|---|---|---|---|
| Tartalmi r1 | független Codex-reviewer | nincs adat a forrásokban | REVISE |
| Diasor r1 | független Codex-reviewer | `9594a04` | REVISE, DK-01 – DK-10 |
| Diasor r2 | független Codex-reviewer | `dad035b` | PASS, két kisebb ponttal (DK-11, DK-12) |
| Tulajdonosi ítélet | tulajdonos | `dad035b` után | A tartalom több helyen kérdéses (D1, D2); lásd C1 |
| Szakértői review | független Claude-reviewer | `dad035b` | 6 blokkoló, 11 fontos, 10 kisebb (CR-01 – CR-27); mind javítva, egy sem elutasítva |
| Záróellenőrzés | független reviewer | `6e9dd27` | REVISE: 2 blokkoló, 5 fontos, 4 kisebb; F4 elutasítva, a többi javítva (`7def3e9`) |
| Független tényellenőrzés | független reviewer | `0158f66` | REVISE: 2 blokkoló (T-B1, T-B2), 4 fontos, 3 kisebb; mind javítva (`9a129a9`), egy sem elutasítva |
| Automatikus GitHub-review | Codex review-eszköz | `f379c80` | 1 P1 megállapítás a merge után (04:26): az előadói jegyzet ne a `materials/` alatt legyen. Ez ellentmond a WEN-1229/D1 döntésnek; a megválaszolására nincs adat a forrásokban |

A `9a129a9` javítási körét független reviewer nem ellenőrizte újra; a jegyzőkönyv szerint a tulajdonos legfeljebb még egy kört engedett (WEN-1220/D14).

## Félreértések és javítások

| # | Mikor, hol | Szándék | Mi történt | Ki vette észre | Ok | Javítás | Tanulság |
|---|---|---|---|---|---|---|---|
| C1 | 2026-11-19, jegykomment `ec973477` | Szakmailag helytálló diasor | Két független review PASS ítéletet adott, a hibás tokenábrát mégsem jelezte | ember (tulajdonos) | folyamathiba (`process failure`) | Szakértői review és teljes javítási kör (`3f38957`) | Szakmai ábránál a review valódi példával ellenőrizze az állítást |
| C2 | 2026-11-19, jegykomment `a0c23e83` | A három fogalom érthető magyarázata | A korábbi review az érthetőséget nem a közönség szemével nézte | ember (tulajdonos) | folyamathiba (`process failure`) | A három dia újraírva | Oktatási anyagnál külön szempont, hogy egy nem szakértő el tudja-e mondani a dia alapján a lényeget |
| C3 | 2026-11-19, javítási folt ellenőrzése | Helyes ábrák | A 11. dia csökkentett mozgású záróképe, a tartalomjegyzék és a Transformer-ábra mozgása hibás volt | maga az agent | nincs adat a forrásokban | Javítva a jegyzőkönyv szerint | nincs adat a forrásokban |

## Tesztek

| Teszt | Eredmény |
|---|---|
| `npm test` | 32/32 (jegyzőkönyv) |
| `npm run render`, `npm run check` | A custom deck elfogadására várt (`--accept-custom`); a `f379c80` commit címe szerint az elfogadás megtörtént |
| `check-repository` | 0 hiba |
| Tokenek | `tiktoken 0.14.0`, `o200k_base` kódolással újrafuttatva, a dekódolás visszaadta az eredeti szöveget |
| Böngésző | Chromium 1920×1080, a diák záró- és köztes állapotban; jegyzet és menetrend 1440 és 390 px, nincs kilógás |
| Content quality gate (CI) | pass a #19 két futásában |
| Eltérés | A helyi ellenőrzés Node.js 26-tal futott, a `package.json` Node.js 24-et ír elő |
| Nem ellenőrzött | projektoros próba, valós idejű lejátszás, időmért előadás |

## Tanulságok

- A C1 és C2 alapján: oktatási anyag reviewjában a formai és forgatókönyv-egyezés mellett a szakmai helytállóságot és a közönség általi érthetőséget külön szempontként kell vizsgálni.
- Az automatikus GitHub-review a merge után futott le, ezért a megállapítása nem kerülhetett a merge előtti döntésbe.

## Javasolt feladatok

| # | Forrás | Súlyosság | Javaslat | Triázs döntés |
|---|---|---|---|---|
| T1 | Automatikus GitHub-review | MAJOR | A P1 megállapítás és a WEN-1229/D1 közötti ellentmondás rendezése: vagy az `AGENTS.md` kap kifejezett kivételt a résztvevők által olvasható előadói jegyzetre, vagy a jegyzet átkerül | nyitott |
| T2 | Review körök | MINOR | A `9a129a9` javítási kör független újraellenőrzése, ha az előadás újra használatba kerül | nyitott |
