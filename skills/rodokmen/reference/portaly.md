# Portály archívov a ako z nich získať matričné snímky

Matriky a pramene pre predkov zo **Slovenska, Česka a strednej Európy** sú dostupné online prostredníctvom špecializovaných archívnych portálov a databáz.

---

## 1. Slovensko – cirkevné a štátne matriky, sčítania ľudu

Pre rodokmeň zo Slovenska (Horné Uhorsko pred rokom 1918) je situácia špecifická a v mnohých ohľadoch veľmi priaznivá vďaka rozsiahlej digitalizácii:

### A. Cirkevné matriky do roku 1895 (FamilySearch)
- **Kde sú:** Cirkevné matriky (rímskokatolícke, gréckokatolícke, evanjelické a.v., reformované/kalvínske a židovské) zo všetkých slovenských farností do cca roku 1895/1900 boli v 90. rokoch na mikrofilmoch kompletne zdigitalizované Genealogickou spoločnosťou Utahu (FamilySearch).
- **Kolekcia:** *Slovakia Church and Synagogue Books, 1592–1935* (Slovensko, cirkevné a synagógové knihy).
- **Veľká výhoda:** Zbierka je **veľmi detailne indexovaná**! Na rozdiel od väčšiny českých archívov je možné na FamilySearch fulltextovo vyhľadávať podľa mena, priezviska, roku narodenia a lokality.
- **Prístup:** Vyžaduje bezplatné prihlásenie na [familysearch.org](https://www.familysearch.org). Používateľ si vytvorí bezplatný účet, v ktorom si prezerá indexy a záznamy.
- **Ako čítať záznamy:**
  - Jazyky zápisov na Slovensku: do cca 40. rokov 19. storočia prevažne **latinčina** (zriedkavejšie nemčina alebo biblická čeština v evanjelických matrikách), od polovice 19. storočia a najmä po rakúsko-uhorskom vyrovnaní (1867) **maďarčina**, po roku 1918 **slovenčina**.
  - Priezviská: Priezviská môžu byť zapísané maďarským pravopisom (napr. Dvorský ako *Dvorszkij* / *Dvorszky*, Jurčák ako *Jurcsák*, Kováč ako *Kovács*).
  - Krstné mená: latinsky (*Joannes*, *Stephanus*, *Georgius*, *Maria*), maďarsky (*János*, *István*, *György*).
- **Prezeranie celých kníh (Catalog):**
  - Ak záznam nie je v indexe, choďte cez *Search → Catalog → Place: Slovakia, [Názov stolice / okresu / farnosti]* (napr. *Slovakia, Šariš, Bardejov*), alebo cez *Keywords: Farský úrad <obec>* (napr. *Farský úrad Bardejov*). Tu sú k dispozícii celé nasnímané matričné knihy záber po zábere.
  - Cirkevné knihy na Slovensku na FamilySearch spravidla končia rokom **1895** (keď začala štátna matrika).
  - Dobrovoľnícke indexy sú často neúplné – pri neúspechu listujte priamo v knihe príslušnej farnosti.
- **Uloženie snímky v plnom rozlíšení do medzipamäte (`cache.py`):**
  - Z prihláseného prehliadača (Playwright) možno snímku uložiť v plnom rozlíšení:
    `python -I -X utf8 tools/cache.py uloz pracovni/fs.json pracovni/fs.jpg --nahled pracovni/nahled.jpg`
  - Snímka sa v medzipamäti uloží pod svojím ARK kódom a ďalšie výrezy už nevyžadujú prehliadač.
  - Náhradný postup: stiahnutie tlačidlom *Download* do `~/Downloads` a presun do `pracovni/`.

### B. Sčítanie ľudu 1869 (Slovakia Census 1869)
- Zbierka na FamilySearch: *Slovakia Census, 1869*.
- Pokrýva celé rodiny a domácnosti v roku 1869 (meno, vek, rodinný vzťah, náboženstvo, povolanie, gramotnosť, zvieratá a majetok).
- Mimoriadne cenné na zachytenie štruktúry rodiny a potvrdenie generácie prastarých rodičov.

### C. Civilné (štátne) matriky po 1. 10. 1895
- V Uhorsku bola 1. októbra 1895 zavedená štátna matrika.
- Zápisy z rokov 1895–1906+ sú postupne odovzdávané do pracovísk Štátnych archívov SR (Štátny archív v Prešove, Košiciach, Levoči, Banskej Bystrici, Bytči, Nitre, Bratislave).
- Záznamy mladšie ako 100 rokov (narodenia), 75 rokov (sobáše) a 30 rokov (úmrtia) sa nachádzajú na miestnych matričných úradoch miest a obcí. Do nich má prístup len priamy príbuzný (na základe žiadosti a preukázania príbuzenstva).

### D. Cintoríny a náhrobky na Slovensku
- Pre 20. a 21. storočie existujú online databázy s fotografiami hrobov a menami:
  - **cintoriny.sk** – celoslovenský portál evidencie hrobových miest.
  - **virtualnycintorin.sk** – podrobné mapy cintorínov vrátane stoviek obcí a miest.

### E. Pozemkové knihy a urbáre
- **Urbár Márie Terézie (1767):** pre slovenské obce dostupný na maďarskom portáli `hungaricana.hu` (databáza *Urbáre a súpisy poddanských povinností*).
- Staršie pozemkové knihy a súdne písomnosti spravujú príslušné pracoviská Štátneho archívu SR.

---

## 2. Česko – portály krajských štátnych archívov

Matriky v ČR sú online u ôsmich štátnych oblastných archívov podľa toho, **kde predkovia žili**:

| Archív | Oblasť | Portál s matrikami | Stav v skille |
|---|---|---|---|
| SOA Zámrsk | východné Čechy (Hradecký a Pardubický kraj) | ARON – aron.vychodoceskearchivy.cz | **áno – hotové nástroje** |
| SOA Praha | stredné Čechy | eBadatelna – ebadatelna.soapraha.cz | **iba v prehliadači** – medzipamäť `cache.py` (archivársky nástroj od 2. 11. 2026 zakazuje robots.txt) |
| SOA Plzeň | západné Čechy | Porta fontium – portafontium.eu | **áno – nástroj `portafontium.py`** (s medzipamäťou) |
| SOA Třeboň | južné Čechy | digi.ceskearchivy.cz | **iba v prehliadači** – archív nástroj od 2. 11. 2026 odmieta (HTTP 403) |
| SOA Litoměřice | severné Čechy | Digitální badatelna – digi.soalitomerice.cz | **čiastočne – `soal_zoomify.py`** (knihu nájdi v prehliadači) |
| AHMP | hl. m. Praha | katalog.ahmp.cz (Pragapublica) | **áno – `ahmp_search.sh`, `ahmp_scan.py`** |
| MZA Brno | južná Morava, časť Vysočiny | Acta Publica – www.mza.cz/actapublica | **iba v prehliadači** – snímka obrazovky priblíženého zápisu |
| ZA Opava | severná Morava a Sliezsko, Olomoucko | Digitální badatelna – digi.archives.cz/da/ | **len v prehliadači, najlepšie Playwright** – celá snímka z dlaždíc, ktoré načíta prehliadač (postup nižšie; CAPTCHU rieši používateľ) |
| Národní archiv | židovské matriky (HBMa), pražské policajné prihlášky 1850–1914 | VadeMeCum NA – vademecum.nacr.cz; digi.nacr.cz/prihlasky2 | prihlášky **áno – `policie_prihlasky.py`** |

### Zdieľaná medzipamäť snímok – `tools/cache.py`
Portály často opakovane sťahujú rovnaké dáta. Na úsporu siete a ochranu pred zablokovaním slúži zdieľaná medzipamäť na disku:
- Umiestnenie: `~/.cache/rodokmen_snimky/` (na Windows `%LOCALAPPDATA%\rodokmen_snimky`).
- Limit veľkosti: 5 GB s automatickým uvoľňovaním najstarších súborov (LRU).
- Kontrola pred stiahnutím / otvorením:
  `python -I -X utf8 tools/cache.py najdi <url_alebo_kluc> [--nahled pracovni/nahled.jpg]`
- Uloženie do medzipamäte:
  `python -I -X utf8 tools/cache.py uloz <subor_alebo_json> [--url <url>] [--nahled pracovni/nahled.jpg]`
- Výrez priamo z medzipamäte bez sťahovania:
  `python -I -X utf8 tools/cache.py orez <url_alebo_kluc> x0,y0,x1,y1 pracovni/vyrez.jpg`
- Štatistika využitia: `python -I -X utf8 tools/cache.py stats`.

### ARON (SOA Zámrsk) – hotové nástroje
- **Hľadanie zväzkov:** `python -I -X utf8 tools/aron_search.py "Holice"` → riadky `apu_id | signatura, roky | druh, obce`.
- **Informácie o zväzku:** `python -I -X utf8 tools/aron_img.py <apu_id> info` → názov a počet snímok.
- **Stiahnutie snímky:** `python -I -X utf8 tools/aron_img.py <apu_id> <snímka> 1 pracovni/holice_n_57.jpg`
  (úroveň 1 = polovičné rozlíšenie; 0 = plné rozlíšenie na čítanie a výrez).
  Výrez priamo v plnom rozlíšení: `… <snímka> 0 pracovni/detail.jpg 0.0,0.4,1.0,0.7`.
  Nástroj stiahne celý sken jednou požiadavkou (ako tlačidlo „Stiahnuť“ v ARONe cez referencedfiles) a zmenšenie aj výrez robí z disku; dlaždice slúžia len ako záloha pri zlyhaní celého skenu.
- **Trvalý odkaz:** `python -I -X utf8 tools/aron_img.py <apu_id> link <snímka>`.
- **Zväzok do dát:** `python -I -X utf8 tools/aron_img.py <apu_id> svazek`.

### SOA Praha (eBadatelna, soapraha.cz) – iba v prehliadači s medzipamäťou
- **Od novembra 2026 archív obmedzuje aj automatizovanú prevádzku** (oznámenie na úvodnej stránke: „automatizované bezpečnostní opatření a limity“). Čítanie v prehliadači tempom človeka ďalej funguje. Ak narazíš na stránku s obmedzením, „Forbidden“ alebo snímku, ktorá sa nenačíta, skonči: `python -I -X utf8 tools/slusne.py zastav ebadatelna.soapraha.cz "obmedzenie v prehliadači"` a čítanie odovzdaj používateľovi.
- Od 2. 11. 2026 archív zakazuje robotické sťahovanie cez robots.txt.
- **Postup čítania a ukladania:**
  1. Zisti, či už snímku nemáš na disku:
     `python -I -X utf8 tools/cache.py najdi <adresa_snimky> --nahled pracovni/nahled.jpg`
     Ak existuje, prehliadač vôbec neotváraj a čítaj z náhľadu!
  2. Ak snímka nie je v medzipamäti, otvor adresu v prehliadači (Playwright / Claude in Chrome / ručne). Po načtení ulož cez evaluate do JSON a naimportuj:
     `python -I -X utf8 tools/cache.py uloz pracovni/ebad.json --nahled pracovni/nahled.jpg`
  3. Pre výrez z uloženej snímky bez siete použi:
     `python -I -X utf8 tools/ebadatelna.py snimek <matrikaId> <snimok> pracovni/x.jpg [nahled] [x0,y0,x1,y1]`

### SOA Plzeň (Porta fontium, portafontium.eu) – `tools/portafontium.py`
- **Obec → knihy:** `python -I -X utf8 tools/portafontium.py obec "<obec>"` → všetky knihy s obcou v popise, zoskupené podľa fary a zoradené podľa rokov (kniha | obce | roky a druhy | popis). Zobrazuje aj prechod obce medzi farami a civilné matriky okresných úradov.
- `python -I -X utf8 tools/portafontium.py fara <fara>` → zoznam kníh farnosti. Rovnomenné fary majú príponu okresu (`plana-ps`, `radnice-ro`) – správnu adresu ukáže `obec`.
- `python -I -X utf8 tools/portafontium.py info <kniha>` → počet snímok, roky, obce a rozvrhnutie strán.
- `python -I -X utf8 tools/portafontium.py snimek <kniha> <cislo> pracovni/x.jpg` → stiahnutie snímky (automaticky cachované cez `cache.py`).
- Výrez: `python -I -X utf8 tools/portafontium.py snimek <kniha> <cislo> pracovni/x.jpg 0,0,1,1`.
- **Tempo:** portál vyžaduje 10 s medzi dopytmi (robots.txt „Crawl-delay: 10“) – brzda `slusne.py` to dodržiava automaticky.
- **Gruntovné knihy a urbáre** (záložka Úřední knihy, adresa `…/amtsbuch/<archív>/<fond>/<kniha>`, aj okresné archívy kraja –
  Klatovy, Domažlice, Tachov…): `info`, `snimek`, `link` a `svazek` berú aj takúto knihu – celú adresu alebo
  `soap-kt/am-kolinec/k05` (kľúč `pf_soap-kt_am-kolinec_k05`). Knihu nájdi v prehliadači: Vyhledávání → Úřední knihy
  (Místo = obec, Typ knihy = pozemková kniha). Nikdy ich nečítaj zo snímky okna prehliadača – stiahni snímku nástrojom
  a čítaj po pruhoch (`matriky.md` → Keď sa zápis nedarí prečítať).

### SOA Třeboň (digi.ceskearchivy.cz) – iba v prehliadači
- Od 2. 11. 2026 archív odmieta nástroj (HTTP 403). Matriky čítaj v prehliadači (Playwright alebo používateľ).
- Stránka Zoomify je v rámci `ram_obsah`.
- Pozor: každé zobrazenie sťahuje dlaždice znova, preto si na zobrazenej strane prečítaj a ulož všetko potrebné pred prechodom ďalej. Dodržuj tempo 5–10 s medzi stránkami.

### MZA Brno (Acta Publica, mza.cz/actapublica) – iba v prehliadači
- Od 2. 11. 2026 MZA blokuje sťahovacie skripty (ochrana Altcha, jednorazové tokeny dlaždíc).
- Skriptom je povolené **iba hľadanie kníh**:
  `python -I -X utf8 tools/slusne.py curl -s "https://www.mza.cz/actapublica/matrika/hledani?typ=obec&search_by_obec=<obec>&page=<n>"`
  (limit brzdy 1 dotaz za 4 s).
- Zobrazenie matrík a snímky rob výhradne v prehliadači: listuj v otvorenej relácii (`viewer.goToPage(n-1)`), návrat späť ide z cache prehliadača. Tempo u MZA aspoň **15 s** medzi snímkami (každé priblíženie sťahuje nové dlaždice), len stránky, ktoré naozaj čítaš.
- **Limit: počítaj len s 10–15 snímkami denne.** Limit je na IP adresu (zdieľaný v sieti) a počíta aj priblíženie. Pred začiatkom si s používateľom vyber len potrebné snímky.
- **Prehliadač: Playwright / Chrome** (uloží snímku do súboru). **Vstavaný prehliadač Claude desktop pre MZA nepoužívaj** – podľa hlásení používateľov dostáva na snímky 403 aj po dni pauzy, zatiaľ čo bežný prehliadač prejde. Bez Playwrightu nech používateľ otvorí snímku vo svojom prehliadači a pošle snímky obrazovky sám (celá dvojstrana na orientáciu, potom priblížený zápis – koliesko myši, macOS Cmd+Shift+4, Windows Win+Shift+S) a ulož ich do `pracovni/`.
- **Blokácia snímok (403/429):** stránka aj overenie prejdú, ale snímka zostane biela a dlaždice vracajú 403 alebo 429. **Nie je to pomalé načítanie – okamžite prestaň**, neskúšaj znova a povedz to používateľovi. MZA počíta za dlhšiu dobu; pauza aspoň celý deň, potom skús najviac jednu snímku. **Inú sieť, VPN ani mobilné dáta po blokácii nikdy** – stopka platí pre archív, nepre pripojenie.
- Dlaždica vracajúca **410** není blokácia – vypršal token v adrese; stačí znova otvoriť rovnakú adresu snímky (`?image=…jp2`).
- Trvalý odkaz = adresa v prohlížeči `…/matrika/detail/<id>?image=<soubor>.jp2` (soubor končí číslem snímku × 10: snímek 16 → `…-00160.jp2`). Svazek do `svazky.json` přes `zapis.py` (Ostatní portály, krok 4).
- **Pozor:** Doména `actapublica.eu` nepatrí archívu MZA a je zablokovaná. Používaj výhradne `www.mza.cz/actapublica`. Keď MZA nejde otvoriť vôbec od začiatku (typicky cez VPN), nech používateľ skúsi VPN vypnúť – po blokácii nie.

### AHMP Praha – do 30. 11. 2026 `tools/ahmp_search.sh`, `tools/ahmp_scan.py`, potom len v prehliadači (Chrome)
- **Starý katalóg `katalog.ahmp.cz` archív 30. 11. 2026 ukončuje** (nástroje potom skončia hláškou). Dovtedy:
  - `bash tools/ahmp_search.sh "Smíchov"` → zoznam zväzkov.
  - `python -I -X utf8 tools/ahmp_scan.py <XID> <snimok> pracovni/x.jpg [1] [x0,y0,x1,y1]`.
  - Trvalý odkaz: `https://katalog.ahmp.cz/pragapublica/permalink?xid=<XID>&scan=<N>`.
- **Nový Archívny katalóg `https://digi.ahmp.cz/pragapublica/`** – rovnaký softvér ako ZA Opava (platí tamojší postup a pasce: `showZoomifySeparate`, tlačidlo „Uložiť obrázok“ nefunguje). Nástroje nepúšťa (`robots.txt` „Disallow: /“, ochrana proti robotom). Čítaj zo snímky obrazovky priblíženého zápisu, celý snímok zloží `cache.py z-chromu` (dlaždice z `digi-images.ahmp.cz` drží Chrome len **1 hodinu** – skladaj hneď po prejdení stránky). Správnu farnosť nájdeš podľa zoznamov na https://www.ahmp.cz/index.html?mid=75.

### SOA Litoměřice – `tools/soal_zoomify.py`
- Digitálna bádateľňa vyžaduje počiatočné overenie v prehliadači.
- Zisti celú adresu obrázka z network trafficu (`https://images.soalitomerice.cz/.../ImageProperties.xml`).
- Snímku stiahni nástrojom: `python -I -X utf8 tools/soal_zoomify.py "<cela_adresa>" 0 pracovni/x.jpg`.
- Pozor: po cca 100 požiadavkách portál blokuje na 30 minút.

### ZA Opava – len v prehliadači (Chrome)
- Portál `https://digi.archives.cz/da/` má ochranu proti robotom (Radware) a **od novembra 2026 nepúšťa nástroje ani k obrázkom** (`robots.txt` „Disallow: /“, `images.archives.cz` vracia skriptom 403/404) – `soal_zoomify.py`, `curl` ani WebFetch nepoužívaj, brzda ich zastaví.
- **Podmienky archívu:** úvodná stránka bádateľne uvádza, že aplikácia nie je určená na automatizované prezeranie a vyťažovanie dát softvérovými nástrojmi. Vysvetli to používateľovi a nechaj rozhodnúť jeho; keď nesúhlasí, použi inú cestu (FamilySearch, alebo číta používateľ sám).
- **Prehliadač: Chrome** (Playwright od novembra 2026 Radware odhalí a po CAPTCHA sa overenie točí donekonečna; vstavaný prehliadač archív odmietne hneď). Čítaj zo **snímky obrazovky priblíženého zápisu** (predvolene), celý snímok voliteľne z medzipamäte prehliadača cez `cache.py z-chromu "<adresa showZoomifySeparate…>" <Z.imagePath> <W>x<H> pracovni/x.jpg --nahled pracovni/nahled.jpg` (dlaždice načítané pri prechádzaní stránky v Chrome drží Chrome 10 hodín na disku).
- **Pozor na blokovanie:** pauza aspoň 5 s medzi stránkami, žiadne `fetch` na stránke, žiadne slučky. Denný limit je zhruba **50 snímok** (hlásenia používateľov bývajú aj nižšie, 20–40 snímok za 2–3 dni – po prvom odmietnutí skonči: `python -I -X utf8 tools/slusne.py zastav digi.archives.cz "denny limit"`). „Server Exception“ hneď po CAPTCHA nie je limit – znova otvor stránku alebo zatvor a znova otvor kartu.
- **To isté na FamilySearch:** matriky ZA Opava (*Czech Republic, Church Books, 1552–1981*) a pozemkové knihy (*Land Records, 1450–1889*) sú na FamilySearch v plnom rozlíšení a bez CAPTCHY (vždy porovnaj stránku s archívom, čísla snímok sa líšia).

### Pražské policajné prihlášky 1850–1914 (Národní archiv) – `tools/policie_prihlasky.py`
- Prihlášky pražských rodín (otec, matka, deti, dátumy a miesta narodenia, sobáš, bydliská).
- Hľadanie: `python -I -X utf8 tools/policie_prihlasky.py Kolar [Jan] [1850] [1870]`.
- Stiahnutie karty: `python -I -X utf8 tools/policie_prihlasky.py karta <poradie> pracovni/karta.jpg Kolar [Jan] [1850] [1870]`.

---

## 3. Ostatné krajiny a staršie pramene

- **Rakúsko a Nemecko:** Portál **Matricula Online** (`data.matricula-online.eu`) – rímskokatolícke a evanjelické matriky Viedne, Dolného Rakúska, Burgenlandu a Bavorska bez poplatku a bez prihlásenia (`tools/matricula_dl.sh`).
- **Poľsko:** Portál **Geneteka** (`geneteka.genealodzy.pl`) – dobrovoľnícke indexy narodení, sobášov a úmrtí po vojvodstvách a farnostiach. Dodržuj pravidlo „linkujeme, nesťahujeme masovo“. Podrobnosti k zahraničným prameňom: `metodika.md`.
- **Gruntové (pozemkové) knihy:** prevody domov z otca na syna; online časť: SOA Plzeň takmer všetko, SOA Praha časť, **SOA Třeboň** pozemkové knihy veľkostatkov (len v prehliadači: stránka obce → „Pozemkové knihy“, hľadaj aj u sídla panstva), **ZA Opava** urbáre a pozemkové knihy v Digitálnej bádateľni. Časť kníh z Třebone a Opavy je aj na FamilySearch (*Czech Republic, Land Records, 1450–1889*).

---

## 4. Noviny a ročenky – `tools/anno.py`, `tools/kramerius.py`
- **ANNO** (Historické noviny Rakúska a Uhorska 1700–1950, Österreichische Nationalbibliothek):
  `python -I -X utf8 tools/anno.py "priezvisko" 1880 1900`
- **Vojaci 1. svetovej vojny – zoznamy strát (ANNO):**
  `python -I -X utf8 tools/anno.py '"Priezvisko Meno"' 1914 1919 3 --snip --ztraty`
  Hľadá v rakúsko-uhorských zoznamoch strát (`vll` Verlustliste, register `vlv`, ranení `nvv`). Záznam uvádza: hodnosť, pluk, stotina, **domovská obec, ročník**, zranený / zajatý / padlý.
- **Kramerius** (NK ČR / SNK – digitalizované periodiká a monografie):
  `python -I -X utf8 tools/kramerius.py hladaj "priezvisko"`
- Vhodné pre úradníkov, dôstojníkov, učiteľov, remeselníkov a mešťanov.

---

## 5. Mapy stabilného katastra a indikačné skice
- Na `ags.cuzk.gov.cz/archiv` vyhľadajte katastrálne územie, kliknite do mapy → „Indikační skici“ → ID rastru (napr. `HRA235018400`, dá ho aj tlačidlo `#btn_skicic` v okne obce).
- Skica sa dá otvoriť priamo: `https://ags.cuzk.gov.cz/archiv/openmap.html?typ=skicic&idrastru=<ID>` (načítava sa cca 20 s).
- **Ostrý výrez dediny (lepší než snímka obrazovky):** stránka kreslí skicu volaním `…/archiv_nespojene_skici/ImageServer/exportImage` (pri otlačku obdobná služba) s `bbox` v S-JTSK a `size` v pixeloch. V prehliadači (JavaScript) zober poslednú takú adresu z `performance.getEntriesByType('resource')`, prepočítaj `bbox` na výrez dediny (`x = x0 + (x1 − x0) · px / W`, `y = y1 − (y1 − y0) · py / H`), nastav `size` na šírku 2000–4000 px v rovnakom pomere strán (server pustí najviac 15000 × 4100) a obrázok stiahni cez `fetch` na stránke (`URL.createObjectURL(blob)` → `<a download="skica_obec.jpg">`). Token v adrese nevypisuj. Len výrezy obcí pre rodinu, žiadne hromadné sťahovanie listov.
- **Čítanie:** v budove je **červené číslo popisné** a **čierne číslo stavebnej parcely** (pozemkové parcely majú čísla červené); zámena prečíta celú dedinu naopak. Pri pochybnosti over na pár domoch: vrstva pozemkového katastra (`archiv_spojene_pk`) s adresnými bodmi RÚIAN ukáže, na ktorej parcele stojí dnešné súpisné číslo. „N° 35 Priezvisko“ pri pozemku = patrí k domu č.p. 35. Žltá stavba je drevená, ružová/červená murovaná.
- Na web daj výrez so zakrúžkovaným domom predkov (u rodiny majú staré mapy veľký úspech).

---

## 6. Postup zápisu do projektu
1. Snímku stiahnuť alebo zosnímať do `pracovni/` (alebo načítať cez `cache.py`).
2. Zväzok zapísať do `data/svazky.json` cez nástroj (zapíš JSON do `pracovni/svazek.json` a spusti `python -I -X utf8 tools/zapis.py svazky <kluc> pracovni/svazek.json`; ručne neupravuj):
   ```json
   {
     "archiv": "Štátny archív v Prešove / FamilySearch",
     "portal": "familysearch.org",
     "svazek": "Bardejov, rímskokatolícka matrika krstov 1880–1900",
     "popis": "Rímskokatolícky farský úrad Bardejov",
     "url": "https://www.familysearch.org/ark:/61903/..."
   }
   ```
3. Zápis do `data/zaznamy.json` pomocou `tools/zapis.py`.
4. Výrez zápisu: `python -I -X utf8 tools/vyrez.py pracovni/<stranka>.jpg <kluc> "x0,y0,x1,y1"`.
5. Rámček čítaného riadku: `python -I -X utf8 tools/ramecek.py <kluc> "x0,y0,x1,y1"`.
6. Prepis a preklad do `data/prepisy.json` pomocou `tools/zapis.py`.
7. Doplnenie údajov osoby do `data/osoby.py` (odkaz `r` na zápis pridaj príkazom `python -I -X utf8 tools/zapis.py odkaz <osoba> <kluc>`).
