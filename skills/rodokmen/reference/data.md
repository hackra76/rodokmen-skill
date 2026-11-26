# Formát dát projektu

Všetky dáta sú v `data/`. Web sa z nich generuje (`npm run data`), nikdy needituj `web/src/data/site.json` ručne.
Po zmenách spusti `python -I -X utf8 tools/kontrola.py`. Ukážku vyplnených dát má `SKILL_DIR/template/ukazka/`.
Položky do JSON súborov pridávaj a meň cez `python -I -X utf8 tools/zapis.py` (zachová formát súboru, pozri SKILL.md).

## `osoby.py` – predkovia
Kekulého čísla: 1 = východisková osoba, otec osoby n = 2n, matka = 2n+1.
| číslo | kto |
|---|---|
| 1 | východisková osoba (u ženy `sex="F"`) |
| 2, 3 | otec, matka |
| 4–7 | starí rodičia (4, 5 otcovi rodičia; 6, 7 matkini) |
| 8–15 | prastarí rodičia = **8 rodov** (`LINES`) |
| 16–31, 32–63 … | každá ďalšia generácia dvojnásobok |

Otec predka 22 je 44, matka 45; dieťa predka 45 je 22 (45 // 2). Muži majú párne čísla.

```python
P = {
 8: dict(n="Jan Novák", y="1890–1944", st="doc",
         f=["* 14. 2. 1890 Holice súp. č. 112", "kováč", "× 20. 6. 1919 Holice Josefa Pokorná", "† 1944 Holice"],
         r=["holice_krest_jan_novak_1890", "holice_snatek_jan_novak_josefa_pokorna_1919"],
         note="Prečo neistota / rozpor / odkiaľ údaj"),
 9: dict(n="Josefa Pokorná", y="* 1895", st="doc", f=[...], r=[...]),
 33: dict(n="otec neuvedený", st="unk", f=[], note="Nemanželský syn; otec v matrike nie je."),
}
```
- `n` meno (ženy rodným priezviskom), `y` roky pre prehľady (`"* 1895"`, `"1890–1944"`, `"asi 1720–1785"`, `"1680 – pred 1740"`,
  `"† 1940"` keď poznáme len úmrtie; nič nevieme → `""`).
- `f` fakty: začínajú `*` (narodenie), `×` (sobáš), `†` (úmrtie) alebo sú voľný text (remeslo, bydlisko).
  Názvy obcí vo faktoch používa mapa (`mista.json` → `re`).
  Sobáš menuje partnera (`× 1919 Holice Josefa Pokorná`); `kontrola.py` hlási, keď žiadny sobáš nemenuje osobu
  na susednom čísle (manžel 2k, manželka 2k+1, aj cez `SAME`). Pri `doc` hlási `č.`, ktoré nie je v žiadnom citovanom
  zápise (`shrnuti`, prepis) ako číslo domu (`č. 23`, `čp. 23`, `No 23`, `N. 23`, `[Dům] 23`, `z Ostřetína 23`; dátum, vek ani
  číslo zápisu, strany či snímky neplatia); číslo prevzaté odinakiaľ označ vo fakte zdrojom: `* 1862 Ostřetín č. 23 (podľa stromu)`.
- `ged`, `uid` – ID osoby v pôvodnom strome (GEDCOM z MyHeritage…) a jeho `_UID`; dopĺňa `ged_import.py`
  (`--osoby`, `--ged-id`) alebo `zapis.py ged`, ručne ich nemeň.
- `r` kľúče zápisov zo `zaznamy.json`; pridávaj ich cez `python -I -X utf8 tools/zapis.py odkaz <číslo> <kľúč> [<kľúč> …]` (u `SIDE`
  miesto čísla časť mena) – nástroj zachová zvyšok súboru a overí, že zápis existuje. `st` pozri `matriky.md`: `doc` prečítané v matrike, `prob` pravdepodobné,
  `fam` od rodiny (aj strom, ktorý si rodina vedie sama, napr. GEDCOM z jej MyHeritage), `mh` cudzí strom z internetu, `unk`.
- `LINES = {8: ("Novákovci", "Kováči z Holíc…"), …}` – len čísla 8–15; názov rodu = priezvisko v množnom čísle.
- `SIDE` – súrodenci a ďalší príbuzní: `dict(k=<číslo predka>, n="Josef Novák (1865–1920)", t="text", r=[kľúče])`.
- `ISSUES` – dvojice `("Otázka", "Vyriešené: … / Hypotéza: … / Otvorené: …")` → stránka „Čo hľadáme“ (vyriešené sa skryjú).
  Ide na web – nepíš sem citlivé veci (príčiny úmrtia, rodinné spory) bez súhlasu.
- `HYPOTEZY` – `dict(rod=8, nadpis="…", text="…", polozky=[("meno", "text")], zaznamy=[kľúče])` → stránka rodu.
- `SAME = {350: 140}` – predok, ktorý je v rodokmeni dvakrát (alias → hlavné číslo; alias v `P` môže mať `f=["TÁ ISTÁ OSOBA ako 140"]`).

## `zaznamy.json` – zápisy
```json
[{"klic": "holice_krest_jan_novak_1890", "svazek": "1a0b2337", "snimek": 57, "druh": "N",
  "datum": "14. 2. 1890", "nazev": "Krst Jána Nováka",
  "shrnuti": "Ján, syn Václava Nováka, kováča v Holiciach súp. č. 112, a Barbory rod. Malej z Ostřetína.",
  "odkaz": "https://aron.vychodoceskearchivy.cz/apu/…/dao/…/file/…"}]
```
- `klic`: malé písmená bez diakritiky, `obec_druh_kto_rok` (druh: krest, snatek, umrti, index, scitani…). Je to aj názov obrázka.
- `druh`: N, O, Z, I (index/register), S (sčítanie), J (iný prameň).
- `datum` formátovaný s bodkami („14. 2. 1890“, „3/1867“, „1797“) – web podľa neho radí.

## `svazky.json`
`{"1a0b2337": {"archiv": "SOA Zámrsk – Sbírka matrik…", "portal": "ARON", "svazek": "N Holice 1880–1900, sign. …",
"popis": "obce", "url": "odkaz na zväzok"}}` – pri portáli ARON zapisuje `aron_img.py <apu> svazek`.

## `prepisy.json`
`{"<klic>": {"orig": "[Dátum] 14. februára 1890\n[Dom] 112\n[Otec] …", "cs": "Slovenský preklad celou vetou…"}}`
- `orig` verný prepis po stĺpcoch, `[Názov stĺpca]` v hranatých zátvorkách, neisté „(?)“, nečitateľné „[…]“, skratky ponechať.
- `cs` zrozumiteľný preklad pre rodinu; vysvetli staré pojmy (želiar, podruh, bíreš, domkár).

## `zvyrazneni.json`
`{"<klic>": {"boxes": [[x0, y0, x1, y1]], "status": "ok", "note": ""}}` – zlomky šírky/výšky obrázka `vyrezy/<klic>.jpg`.
Zapisuje `ramecek.py`. Rámček má obopnúť celý čítaný zápis (nie len meno).

## `mista.json`
`{"Holice": {"re": "Holic", "dotaz": "Holice, Slovensko", "lat": 48.066, "lon": 17.986}}` – `re` je regulárny výraz hľadaný
vo faktoch osôb (kmeň slova, aby sedelo skloňovanie: „Holic“ nájde Holice aj v Holiciach). Spravuje `mista.py`.
Pozor na kolízie. Hypotéza: `"hypoteza": true, "rod": 8`. Keď OpenStreetMap obec nenájde, skús tretí parameter – dotaz:
`mista.py pridej "Žár" "Žár" "Žár, okres..."` alebo dotaz s väčšou obcou či okresom. Pri **viacznačných názvoch** (Podolie, Lúka, Vieska) over okres a zadaj dotaz so susednou obcou.
Miestopis najlepšie pozná rodina – keď si nie si istý, opýtaj sa.
`mista.py` hľadá len sídla a pod zoznamom upozorní, keď našiel niečo iné ako obec (bar, ulicu) alebo keď je nový bod
viac ako 50 km od všetkých ostatných miest projektu (najskôr iná obec rovnakého mena). Kontrola mapy (`kontrola.py`) pri
predkoch bez obce vypíše v hranatých zátvorkách slová z faktov, ktoré vyzerajú ako obec. Keď je obec v `mista.json`,
len ju výraz `re` nezachytí v skloňovanom tvare („v Přesece“ × `Přesek`) – uprav výraz (`Přese?[kc]`).

## `dokumenty.json` – rodinné fotky a dokumenty na webe
`[{"img": "foto_svadba_1919", "popis": "Svadba Jána a Josefy, Holice 1919.", "osoby": [8, 9]}]` – `popis` je na webe
vidieť ako popisku, vyplň ho (rovnako ako `t` u bočných príbuzných).
Obrázok ulož cez `vyrez.py dokumenty/<sken>.jpg foto_svadba_1919` (vznikne `vyrezy/` aj `zdroje/`).

## `web.json` – nastavenie webu
Pozri `web.md`.

## Markdown poznámky
- `research_log.md` – tabuľka `| # | dátum | zdroj | rozsah | hľadané | výsledok | citácia |`, nové riadky na koniec, aj negatívne.
  Web ju zobrazuje ako „Výskumný denník“.
- `zajimavosti.md` – `## Nadpis` + text, odkazy `[Meno](/osoba/<slug>/)`.
- `pribeh.md` – „Príbeh <hlavného rodu>“: frontmatter `title`, `lead` + kapitoly `##`; keď súbor neexistuje,
  položka menu sa skryje. Ako písať: `pribehy.md`.
- Poznámky pre agenta v marcdowne píš ako `<!-- … -->` – na web nejdú.
- `archivni_dotazy.md`, `udaje_od_rodiny.md` – voľný text.

## Odkazy na osoby (slug)
Slug = meno bez diakritiky + rok, napr. `jan-novak-1890`; pri kolízii pridá číslo osoby. Presné slugy po `npm run data`
v `web/src/data/site.json` (`people`). Pri premenovaní osoby sa slug zmení – oprav odkazy v textoch.

## Import rodinného stromu (Fáza 1)
- **GEDCOM** (`.ged`, export z MyHeritage/Geni/FamilySearch): `python -I -X utf8 tools/ged_import.py dokumenty/strom.ged "Meno Priezvisko"`
  vypíše predkov s číslami, všetky udalosti a poznámky a **front zápisov** (najmladšia známa udalosť pri každom predkovi,
  a či je už v archíve). `--osoby` vytvorí kostru pre `osoby.py`. Poznámky v strome bývajú plné rodinných historiek –
  prečítaj ich a vyťaž do `udaje_od_rodiny.md`.
- **Väzba na pôvodný strom** (pre neskoršie zlúčenie s MyHeritage): kostra z `--osoby` má pri každej osobe `ged="@I…@"`
  (ID v strome) a `uid` (`_UID`) – **nemaž ich**, ani pri úpravách osoby. Pôvodný `.ged` nechaj v `dokumenty/` a do
  `data/STAV.md` zapíš jeho názov a dátum stiahnutia. Projekt, ktorý strom importoval skôr (bez `ged`):
  `python -I -X utf8 tools/ged_import.py dokumenty/strom.ged "Východisková osoba" --ged-id` – rovnaké číslo = rovnaká osoba, nástroj
  overí meno (aj priezvisko po sobáši z „provd.“ / „vyd.“) a rok narodenia (±1). Zhody zapíš pridaním `--zapisat`; nezhody ukáž
  používateľovi (iná osoba v strome, alebo len iný pravopis?) a potvrdené zapíš `python -I -X utf8 tools/zapis.py ged <číslo> <@I…@> [<uid>]`.
  Novo zistení predkovia `ged` nemajú – to je v poriadku, pri zlúčení budú nové osoby (`kontrola.py` ich vypíše ako informáciu).
- Starší strom z **Brother's Keeper** (kódovanie ANSI a slovenské/české dátumy „SRPEN 1945“ nástroj prevedie sám): miesta tam bývajú
  v 6. páde („Táboře“) – do `osoby.py` ich prepíš do 1. pádu. Koreňom takého stromu často nie je používateľ, ale jeho
  deti (oba rody) – východiskovú osobu preto vyber menom.
- **Záloha stromu z MyHeritage** (ZIP so súborom `<strom>.ftb` a priečinkom `Photos/` – databáza, nie GEDCOM): rozbaľ do
  vlastného priečinka v `dokumenty/` (býva veľká – daj ju do `.gitignore`), potom
  `python -I -X utf8 tools/ftb_export.py <strom.ftb> dokumenty/strom.ged "Meno Priezvisko" <rok narodenia> pracovni/prima_linie.md <priečinok Photos>`.
  Vznikne GEDCOM pre `ged_import.py` (bez adries, e-mailov a telefónov) a prehľad priamej línie s **pôvodom údajov** – pri každej
  osobe, z ktorých cudzích stromov (Smart Match) či zdrojov jej údaje prišli. Osoba bez cudzej citácie = `fam`, doložená len
  cudzími stromami = `mh`. V prehľade sú aj pripojené skeny (odpisy matrík, parte, domovské listy) – prečítaj ich, bývajú to
  najcennejšie rodinné doklady.
- Údaje zo stromov (aj Smart Match) sú len vodidlo k zápisu – dátum a číslo domu ťa dovedú na stranu, ale **mená vždy
  over v zápise v matrike** (skutočná chyba: „sobáš“ zo Smart Match bol iný pár z rovnakého domu).

## Export do GEDCOM
`python -I -X utf8 tools/ged_export.py` → `pracovni/rodokmen.zip`: `rodokmen.ged` (GEDCOM 5.5.1, UTF-8) a priečinok `media/`
s výrezmi zápisov, rodinnými fotkami a portrétmi (dokument s „portrét“ v názve a jednou osobou je jej hlavná fotka). ZIP sa **rozbalí** (`rodokmen.ged` a `media/` vedle seba) a importuje
sa `.ged` – obrázky si program načíta podľa relatívnych ciest (Gramps áno, **Family Tree Builder nie**). **Pre import
rovno použi `--slozka`**: nástroj zapíše rozbalený priečinok `pracovni/rodokmen/` (s `--koren 3`
`pracovni/rodokmen_koren3/`), ZIP nevznikne a cesty k obrázkom sú **absolútne** – Family Tree Builder ich načíta.
Priečinok pred importom nepresúvaj (po presune export zopakuj). Výrez zápisu je v citácii pri udalosti a so `--slozka`
aj priamo pri osobe (FTB obrázky z citácií zahodí – formulár citácie pole pre obrázok nemá). So `--slozka` je navyše
zdrojom jeden zápis (titul „zápis, zväzok, snímka“, archív zväzku) s výrezom – FTB ho ukáže v „Zdrojoch fotografií“;
bez `--slozka` je zdrojom zväzok. Súbor v priečinku je UTF-8 s BOM a CRLF – bez BOM FTB zle prečíta cestu
s diakritikou a obrázky nenačíta. Obrázky v priečinku sú v plnom rozlíšení zo `zdroje/` (inak `vyrezy/`),
`--plne-rozliseni` je pri `--slozka` zbytočné. Portrét je v priečinku aj osobnou fotkou FTB (okienko osoby v strome):
dvojica `OBJE` s `_PRIM_CUTOUT`/`_CUTOUT`/`_PARENTRIN`, čísla fotiek `MH:P500001…` a `RIN MH:I<číslo>` pri osobách; `_PHOTO_RIN` a `_FILESIZE` má každý obrázok (inak ich FTB nenačíta).
- **MyHeritage s obrázkami:** len cez desktopový **Family Tree Builder** (zadarmo): export s `--slozka`, File → Import GEDCOM →
  `rodokmen.ged` z toho priečinka (z ručne rozbaleného ZIPu FTB obrázky nenačíta – „Failed to Load Image“) → nový projekt (alebo „Merge into project“), **FTB reštartovať** (obrázky vidno až po reštarte), skontrolovať fotky pri osobách, potom **Sync** – strom aj obrázky sa nahrajú na web. Web MyHeritage prijíma len `.ged` (ZIP odmietne) a obrázky z GEDCOM nenačíta nikdy (súbor obsahuje len odkazy na ne); nahratie len `.ged` na web = strom bez obrázkov, fotky potom len ručne.
  Pre MyHeritage exportuj s **`--cp-v-miste`**: súpisné číslo ide aj do miesta udalosti („Holice čp. 112, okres …“),
  pretože adresu (`ADDR`) pri narodení, sobáši a úmrtí MyHeritage nezobrazí.
- **Gramps:** importovať rozbalený `.ged`.
Voľby: `--bez-obrazku` (len `pracovni/rodokmen.ged`), `--plne-rozliseni` (aj výrezy zo `zdroje/`), `--vystup <subor>`,
`--koren <číslo>` (len táto osoba a jej predkovia, napr. `--koren 3` = maminina strana ako samostatný strom). Existujúci súbor nástroj neprepíše (len s `--prepsat`), do `web/` nezapíše a stráži príponu (`.zip`, s `--bez-obrazku` `.ged`).
- **Súkromie:** žijúci (poznámka „Žijúca…“, bez úmrtia a narodenia v posledných 100 rokoch) a zosnulí pred menej než 30 rokmi zostanú len ako „Žijúca osoba“, resp. „Chránená osoba“ pri zosnulých (väzby bez údajov, fotiek a zápisov).
- **Pred exportom sa vždy spýtaj, či má export obsahovať aj žijúce osoby** (a kam súbor pôjde). Predvolená odpoveď je „nie“; `--zijici` použi len na výslovné „áno“.

### Zlúčenie so stromom na MyHeritage (rozdielový export)
Keď má používateľ vlastný strom na MyHeritage (stiahnutý `dokumenty/strom.ged`) a chce do neho dostať, čo skill zistil, **neposielaj celý export** – vznikol by druhý strom alebo stovky duplicít. Postup cez **Family Tree Builder** (FTB):
1. **Čerstvý GEDCOM z FTB** → uložiť do `dokumenty/` ako `strom_<datum>.ged`. Väzba osôb na strom (`ged` pri osobách): `ged_import.py dokumenty/strom.ged "Východisková osoba" --ged-id --zapisat`; nezhody prejdi s používateľom.
2. `python -I -X utf8 tools/ged_export.py --rozdil dokumenty/strom.ged --slozka --cp-v-miste` → `pracovni/rozdil/` (`rodokmen.ged` + `media/`) a **prehľad `pracovni/rozdil_zmeny.md`**. S `--se-zmenenymi` idú do súboru aj osoby zo stromu s novými zápismi a obrázkami.
3. **Prejdi s používateľom prehľad pred importom**, hlavne „POZOR“ (rozpory dát, nová osoba na mieste existujúcej).
4. Používateľ vo FTB (predom Súbor → Záloha): Import GEDCOM → **Merge into project** → reštart FTB → spojiť kotvy podľa prehľadu (Nástroje → Kontrola duplicít ~40 %, zvyšok ručne) → Sync.
5. Po Sync znova Export GEDCOM z FTB do `dokumenty/` (`strom_<datum>.ged`), znova `--ged-id --zapisat` a do `data/STAV.md` zapísať, ktorý strom platí.
