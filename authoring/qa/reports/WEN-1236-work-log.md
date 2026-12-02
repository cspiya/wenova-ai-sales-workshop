# Munkanapló: WEN-1236: sorkizárt folyószöveg a workshop weboldalán, projektszabályként

> **Utólagos rekonstrukció.** Ez a napló nem a munka közben készült. 2026-12-02-én állította össze egy agent a WEN-1532 jegy keretében, kizárólag az alábbi forrásokból: a WEN-1236 Linear-jegy leírása (kommentje nincs); a `c65343f` és `453456d` commit; a [#17](https://github.com/cspiya/wenova-ai-sales-workshop/pull/17) pull request leírása, kommentje és CI-ellenőrzései. Ahol a források nem adnak adatot, ott „nincs adat a forrásokban” áll. Az időpontok helyi idők (CET).

| Mező | Érték |
|---|---|
| Jegy | [WEN-1236](https://linear.app/wenova/issue/WEN-1236) (szülő: WEN-1220) |
| Ág | `cspiya/wen-1236-sorkizart-folyoszoveg-a-workshop-weboldalan` |
| Méret és módszer | kicsi: egy commit, egy session |
| Indította | tulajdonos, a jegy létrehozása 2026-11-19 03:51 |
| Állapot | kész (Done 2026-11-19 03:55) |

## Kérés

A tulajdonos döntése szerint a workshop weboldalán mindenhol sorkizárt a folyószöveg, magyar elválasztással, és ez a repó szabálykönyvébe kerül, nem memóriába. Kimarad: cím, táblázat, kód, prompt, navigáció, gomb, rövid címke, vetített dia. Elfogadás: a szabály az `AGENTS.md` fájlban szerepel, az ellenőrző kapu elbukik, ha a stílus kikerül, a hallgatói és az oktatói oldalak mobilon és asztalon olvashatók.

## Lépések

| # | Dátum | Session | Lépés | Eredmény |
|---|---|---|---|---|
| 1 | 2026-11-19 03:51 | `6b54de9a-930a-42b7-9d1f-9232f717e5aa` (a jegy leírása szerint) | A tulajdonosi döntés rögzítése jegyként | WEN-1236 |
| 2 | 2026-11-19 03:53 | Claude Code session `session_01YaXeW2MwNpqXLjK6o2tEfg` (commit trailer) | Közös stílus a `materials/assets/notebook.css` fájlban, szabály az `AGENTS.md` és az `authoring/README.md` fájlban, teszt a `render.test.cjs` fájlban: `c65343f` | 5 módosított fájl |
| 3 | 2026-11-19 03:53–03:55 | nincs adat a forrásokban | [#17](https://github.com/cspiya/wenova-ai-sales-workshop/pull/17) megnyitása és squash merge (`453456d`) | CI zöld |

## Döntések

| Azonosító | Dátum | Döntés | Döntéshozó típusa és szerepköre | Indoklás | Alapja | Leváltja | Forrás |
|---|---|---|---|---|---|---|---|
| nincs azonosító | 2026-11-19 | A weboldal folyószövege mindenhol sorkizárt, és ez projektszabály | ember (tulajdonos) | A jegy szó szerint idézi a tulajdonos kérését | nincs | nincs | a jegy leírása, az agent rögzítette a `6b54de9a-930a-42b7-9d1f-9232f717e5aa` sessionből |

Megfigyelt változás, nem rögzített döntésként: a #17 a kivételek közé az idővonalat is felvette, amely a jegy listájában nem szerepel.

A #17 merge-ére vonatkozó tulajdonosi utasítás vagy döntésazonosító: nincs adat a forrásokban. A merge commit nem tartalmaz `Merge-basis` trailert. A WEN-1220/D14 (a nyitott munkák sorrendben a `main` ágra kerülhetnek) lehetett az alapja, de ezt egyik forrás sem mondja ki.

## Review körök

Független review nem futott (a #17 leírása szerint).

Automatikus GitHub-review: a Codex review-eszköz a `c65343f` revízión megállapítás nélkül zárt.

## Félreértések és javítások

Nincs adat a forrásokban.

## Tesztek

| Teszt | Eredmény |
|---|---|
| `npm run check` | PASS (a #17 leírása) |
| `npm test` | 32/32 (a #17 leírása) |
| Böngészős nézet | Asztali és keskeny nézetben három oldal képe megnézve (a #17 leírása); a képek nincsenek megőrizve |
| Content quality gate (CI) | pass a #17 két futásában |

## Tanulságok

- Nincs adat a forrásokban.

## Javasolt feladatok

| # | Forrás | Súlyosság | Javaslat | Triázs döntés |
|---|---|---|---|---|
| T1 | Döntések | MINOR | A #17 merge-alapjának utólagos tisztázása (melyik tulajdonosi utasítás vagy állandó felhatalmazás alapján került a `main` ágra) | nyitott |
