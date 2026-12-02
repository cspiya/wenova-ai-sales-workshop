# Munkanapló: WEN-1226: kiadási kapu és főpróba-lista

> **Utólagos rekonstrukció.** Ez a napló nem a munka közben készült. 2026-12-02-én állította össze egy agent a WEN-1532 jegy keretében, kizárólag az alábbi forrásokból: a WEN-1226 Linear-jegy leírása és kommentje; a `git log --all` jegyre hivatkozó commitjai; a [#18](https://github.com/cspiya/wenova-ai-sales-workshop/pull/18) pull request leírása, kommentje és CI-ellenőrzései; valamint a [`2026-11-19-kiadasi-kapu.md`](2026-11-19-kiadasi-kapu.md) jegyzőkönyv. Ahol a források nem adnak adatot, ott „nincs adat a forrásokban” áll. Az időpontok helyi idők (CET).

| Mező | Érték |
|---|---|
| Jegy | [WEN-1226](https://linear.app/wenova/issue/WEN-1226) (szülő: WEN-1220) |
| Ág | `cspiya/wen-1226-6-kiadasi-kapu-es-foproba-a-releasecheck` |
| Méret és módszer | közepes; a készítő agent ellenőrzést, telepítési próbát és jegyzőkönyvet készített. Független review a forrásokban nem szerepel |
| Indította | a WEN-1220 szülőjegy alfeladataként (a létrehozó szerepéről nincs adat a forrásokban), a jegy létrehozása 2026-11-18 23:28 |
| Állapot | kész (Done 2026-11-19 04:17). A `release:check` tudatosan nyitva maradt, 54 ponttal |

## Kérés

A tananyag kiadási kapujának zárása vagy tudatos nyitva hagyása a workshop előtt: élő kapcsolatpróba blokkonként, a 03-as blokk AI brain-forrásának újrapróbája, döntés a hangügynök-labor demó futtatási módjáról, tulajdonosi döntés a LATE20 kuponról és a demó JS kivételéről, a `npm run release:check` állapota bizonyítékokkal, a merge-elt távoli ágak takarítása. Elfogadás: kitöltött próbalista és döntésnapló; a `release:check` átmegy, vagy minden hibája tudatosan nyitott, tulajdonosi jóváhagyással.

## Lépések

| # | Dátum | Session | Lépés | Eredmény |
|---|---|---|---|---|
| 1 | 2026-11-19 03:58–04:07 | Claude Code session `session_01YaXeW2MwNpqXLjK6o2tEfg` (commit trailer) | A közzétett oldal ellenőrzése névtelen HTTP-kérésekkel a `453456d` revízión; `npm run check`, `npm test`, `npm run release:check` | Hallgatói oldalak 17/17 válasz 200, egy 404-es külső link (H-1), a záró előadáson nincs sáv (H-2); `release:check` kilépési kód 1, 54 nyitott pont |
| 2 | 2026-11-19 04:00–04:10 | 1. kísérlet `cfe46963-…`, 2. kísérlet `7f3c3476-…` (a próbaprofil sessionjei, jegyzőkönyv) | Telepítési próba elkülönített Claude Code-profilban a közzétett futtatókönyvből | Az 1. és 2. kísérletet a próba saját engedélybeállítása állította meg (tesztbeállítási hiba) |
| 3 | 2026-11-19 04:08 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | A jegyzőkönyv és a főpróba-lista: `597c41c` | `authoring/qa/reports/2026-11-19-kiadasi-kapu.md` |
| 4 | 2026-11-19 04:10 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | A második kísérlet rögzítése tesztbeállítási hibaként: `dca5d26` | Jegyzőkönyv frissítve |
| 5 | 2026-11-19 | nincs adat a forrásokban | 3. telepítési kísérlet Windows Claude Code-ban | Sikeres, 62,7 s; az első indítás felmérése 116,5 s. Nem ellenőrzött: a plugin verziója |
| 6 | 2026-11-19 04:15 | `session_01YaXeW2MwNpqXLjK6o2tEfg` | A H-1 javítása (privát repóra mutató link kikerült az 1. modulból), jegyzőkönyv véglegesítése: `6c8d611` | A H-2 nem hiba: a vetített diákon szándékosan nincs sáv |
| 7 | 2026-11-19 04:15–04:17 | `session_01YaXeW2MwNpqXLjK6o2tEfg` (a `9b761c0` merge commit trailere); a merge-utasítást a `6b54de9a-930a-42b7-9d1f-9232f717e5aa` session rögzítette | [#18](https://github.com/cspiya/wenova-ai-sales-workshop/pull/18) megnyitása és squash merge (`9b761c0`) | `Merge-basis: instruction` trailer, forrás a jegy; CI zöld |

## Döntések

| Azonosító | Dátum | Döntés | Döntéshozó típusa és szerepköre | Indoklás | Alapja | Leváltja | Forrás |
|---|---|---|---|---|---|---|---|
| nincs azonosító (merge-utasítás) | 2026-11-19 | A #18 merge-elhető („#18 mehet”) | ember (tulajdonos) | nincs adat a forrásokban | nincs | nincs | a tulajdonos utasítása, jegykomment `758ec68f` (a merge commit `Decision-source` mezője is a WEN-1226 jegy), az agent rögzítette a `6b54de9a-930a-42b7-9d1f-9232f717e5aa` sessionből |

A jegy leírásában kért tulajdonosi döntések (LATE20 kupon, demó JS kivétel, hangdemó futtatási módja) a WEN-1220 jegyen születtek (WEN-1220/D2, D3, D4); a jegyzőkönyv 3. szakasza összesíti őket, ezért itt nem kapnak új azonosítót.

Megfigyelt változások, nem rögzített döntésként: a lecke- és modulállapotot, valamint a `release-approval.md` fájlt a készítő nem módosította, mert emberi főpróba és jóváhagyás nem történt (jegyzőkönyv, 4. szakasz).

## Review körök

Független review: nincs adat a forrásokban. A #18 leírása sem említ ilyet.

Automatikus GitHub-review: a Codex review-eszköz a `6c8d611` revízión megállapítás nélkül zárt.

## Félreértések és javítások

| # | Mikor, hol | Szándék | Mi történt | Ki vette észre | Ok | Javítás | Tanulság |
|---|---|---|---|---|---|---|---|
| C1 | 2026-11-19 04:00–04:02, 1. kísérlet | Telepítési próba tiszta profilon | A szűk engedélylista elutasította a `cp -R` másolást; 68,6 s után üres mappa | nincs adat a forrásokban | folyamathiba (`process failure`) | Új mappában 2. kísérlet | A próbakörnyezet engedélyeit a résztvevői környezethez kell igazítani |
| C2 | 2026-11-19 04:09–04:10, 2. kísérlet | Ugyanez | A próbához hozzáadott `Bash(claude:*)` tiltás miatt az összetett letöltő parancs elutasítást kapott; 31,3 s | nincs adat a forrásokban | folyamathiba (`process failure`) | Rögzítés tesztbeállítási hibaként (`dca5d26`), majd a 3. kísérlet sikeres | Ugyanez |

## Tesztek

| Teszt | Eredmény |
|---|---|
| `npm run check` | PASS, 26 HTML-oldal, 1616 helyi hivatkozás, 20 lecke (a jegyzőkönyv előtt és után is) |
| `npm test` | 32/32 |
| `npm run release:check` | kilépési kód 1: a technikai kapu PASS, 54 nyitott pont (modul- és leckeállapot, jóváhagyás, T1–T5, R1–R8, P1–P4, REHEARSAL bizonyíték) |
| Közzétett oldal | 163/163 fájl bájtra azonos az `origin/main` ággal; külső linkek 38-ból 37 jó |
| Telepítési próba | 3. kísérlet sikeres, 62,7 s |
| Content quality gate (CI) | pass a #18 két futásában |
| Eltérés | A futás Node.js 26 alatt történt, a `package.json` Node.js 24-et ír elő |
| Nem ellenőrzött | Cowork és Claude Desktop, macOS, connector-belépések, partner-connectorok, hang- és videódemó, vetítés és mobilnézet, a helyszíni hálózat |

## Tanulságok

- A kiadási kapu a jegy elfogadási feltétele szerint tudatosan nyitva maradhat, ha minden nyitott pont dokumentált. Ez itt teljesült, a tulajdonosi jóváhagyás a merge-utasításon túl a forrásokban nem szerepel.

## Javasolt feladatok

| # | Forrás | Súlyosság | Javaslat | Triázs döntés |
|---|---|---|---|---|
| T1 | Tesztek | MAJOR | A főpróba-lista kitöltött eredményének és a `release:check` lezárásának rögzítése, ha a workshop után még releváns | nyitott |
| T2 | Kérés | MINOR | A merge-elt távoli ágak takarítása: a jegy kérte, de 2026-12-02-én a merge-elt munkaágak még megvannak az `origin` alatt | nyitott |
