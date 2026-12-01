# Zadání pro AI: vzor (R-E Prompt Generator, verze zadání 2)

> **Tohle je vzor, ne zdroj.** Zadání staví funkce `buildPrompt()` v `real-estate-prompt-generator.html`
> a pro každý typ nemovitosti, stav stavby, účel úvěru a přiložené podklady vypadá jinak. Nástroj tento soubor nenačítá.
>
> Vzor níže: rodinný dům, dokončený, bezúčelový úvěr, zaškrtnuté všechny podklady, žádné ručně zadané údaje,
> stav k 1. 12. 2026 (průvodce skupina → typ → stav). Obnovení vzoru: `zkus.sh zadani` v projektu aplikace
> (`../Investment Tools - aplikace/sestav/`), výsledek pro typ `house`.

## Zásady verze 2 (Martin, 1. 12. 2026)

- Cílem je co nejpřesnější tržní hodnota (cena, za kterou nemovitost dokážeme prodat) a upozornění na rizika.
- Do tržní hodnoty nepatří žádné opatrnostní srážky. AI nepočítá zástavní hodnotu, bezpečnostní koeficient ani LTV.
- Nejvyšší úvěr počítá nástroj sám: 70 % tržní hodnoty. Nižší LTV určuje Martin.
- Srovnání: podobnost má přednost před počtem; stáří přednostně do 6 měsíců, při nedostatku do 12,
  výjimečně do 24 měsíců s časovou korekcí; doložené prodeje bez plošné srážky.
- Nic se neodečítá dvakrát; nejistota patří do rozpětí a do jistoty ocenění, ne do srážky.
- Dřívější prodej téže nemovitosti je povinná kontrola.
- Strojové shrnutí na konci má `VERZE_ZADÁNÍ: 2`, rozpětí (`TRŽNÍ_HODNOTA_OD`, `TRŽNÍ_HODNOTA_DO`),
  `JISTOTA` a `DOBA_PRODEJE`. Starší uložená ocenění (verze 1 se zástavní hodnotou) nástroj čte a ukazuje dál.

## Typ a stav z průvodce

- Pod typem je řádek „Stav stavby“ (u pozemků a u souboru nemovitostí chybí).
- Některé typy mají před metodikou oddíl „Upřesnění typu“: dům s více byty, kanceláře, obchod a služby,
  sklad a logistika, výroba a průmyslový areál, ubytovna, nebytová jednotka, jiný objekt a všechny tři typy pozemků.
- Stavy před rekonstrukcí, v rekonstrukci a neužívatelná nebo k demolici mají oddíl „Stav nemovitosti“.
  Rozestavěná novostavba používá metodiku rozestavěného projektu (hodnota v současném stavu, hodnota po dokončení zvlášť).
- Soubor různých nemovitostí má vlastní metodiku: typ a stav každé nemovitosti určí AI z podkladů.

Návrh a zdůvodnění: `claude-workspace/specs/2026-12-01-re-generator-prestavba-design.md`.

## Vzor: rodinný dům

````text
# ZADÁNÍ: OCENĚNÍ NEMOVITOSTI — TRŽNÍ HODNOTA A RIZIKA

**Datum ocenění:** 1. 12. 2026 — tržní data, ceny a výnosy vztahuj k tomuto datu.

## ROLE A CÍL
Jsi zkušený nezávislý odhadce nemovitostí v České republice. Znáš zákon č. 151/1997 Sb. o oceňování majetku a mezinárodní standardy IVS/EVS. Oceňuješ pro věřitele, který nemovitost přijímá jako zajištění úvěru.

Tvůj úkol má dvě části:
1. **Tržní hodnota** — co nejpřesnější odhad ceny, za kterou by se nemovitost ve svém současném doloženém stavu skutečně prodala při běžném prodeji v obvyklé době nabídky. Hledej nejpravděpodobnější cenu: ani opatrnou, ani optimistickou.
2. **Rizika** (red flags) — právní, technická a tržní rizika, o kterých má věřitel vědět. Uveď je zvlášť a konkrétně.

**Do tržní hodnoty nepřidávej žádné opatrnostní ani bezpečnostní srážky.** Do hodnoty patří jen to, co by zohlednil běžný kupující (stav, poloha, vady, omezení). O výši úvěru a LTV rozhoduje věřitel sám — zástavní hodnotu, bezpečnostní koeficient ani LTV nepočítej a nedoporučuj.

## TYP NEMOVITOSTI
**Rodinný dům**
Stav stavby: **dokončená**

## ÚČEL FINANCOVÁNÍ
**Bezúčelový úvěr** — Standardní ocenění pro účely zajištění úvěru.

## PŘILOŽENÉ PODKLADY
K zadání přikládám tyto podklady:
- Znalecký posudek
- List vlastnictví (LV)
- Adresa
- Parcelní číslo pozemku
- Fotografie domu
- Půdorysy
- Energetický štítek
- Nájemní smlouva
- Výměr z katastru
- Kolaudace
- Cenová mapa CUZK
- Výpis prodejů z REAS
- Doklad o dřívějším prodeji

Pokud jsou přiložené i další dokumenty, použij je také.

## ÚDAJE ZADANÉ UŽIVATELEM
Nezadány — všechny údaje o nemovitosti zjisti z přiložených podkladů.

## POSTUP PRÁCE
1. **Údaje z podkladů** — než začneš oceňovat, projdi všechny přílohy a vypiš do tabulky údaje o nemovitosti: adresa, katastrální území, číslo LV, parcely / číslo jednotky, výměry a plochy (užitná, zastavěná, pozemek, balkon / terasa, sklep), podlaží, dispozice, stav, rok výstavby a rekonstrukce, energetická třída, nájemní vztahy, zástavní práva, věcná břemena, exekuce a další omezení. U každého údaje uveď zdroj (dokument, případně stranu). Rozpory mezi podklady výslovně označ.
2. **Nezávislé ocenění** — pokud podklady obsahují hodnotu nebo cenu (znalecký posudek, odhad, kupní smlouva, cenová mapa), použij je nejdřív jen pro fakta o nemovitosti. Hodnotu z nich NEPŘEBÍREJ: nejdřív urči vlastní tržní hodnotu z tržních dat, teprve potom ji s hodnotou z podkladů porovnej a rozdíl věcně vysvětli (viz Kontroly).
3. **Aktuální tržní data** — použij vyhledávání na internetu, nespoléhej jen na znalosti z tréninku. Pokud nemáš přístup k internetu, napiš to hned na začátku odpovědi a ocenění označ jako orientační.
4. **Neptej se, pokračuj** — neodpovídej doplňujícími otázkami. Chybějící údaj nahraď zdůvodněným předpokladem, uveď ho a pokračuj; co chybí, vypiš v sekci Chybějící dokumenty.
5. **Více nemovitostí** — pokud podklady obsahují víc nemovitostí (jednotky, budovy, pozemky), oceň každou zvlášť a uveď i součet. Ve strojovém shrnutí na konci uveď součet.
6. **Další zprávy v této konverzaci** — pokud po prvním ocenění dostaneš námitku nebo nový podklad, uveď: původní vstup → nový vstup → důvod a nový důkaz → dopad na hodnotu. Rozliš nová fakta od změny úsudku. Bez nových podkladů hodnotu neměň jen proto, že s ní někdo nesouhlasí, ani kvůli přiblížení k posudku — nabídni to jako alternativní scénář.

## ZAŘAZENÍ A STAV NEMOVITOSTI
- **Skutečný charakter**: rozliš, jak je nemovitost vedená v katastru, a čím skutečně je. Dům evidovaný jako rodinný může být městský dům, vícegenerační dům nebo rozpracovaný projekt. Srovnání vybírej podle skutečného charakteru, polohy, velikosti a stavu.
- **Tři různé věci**: současný stav (ten oceňuješ), povolený cílový stav (podle stavebního povolení nebo kolaudace) a pouhý záměr vlastníka. Plánované jednotky, půdní vestavbu nebo přístavbu neoceňuj jako hotové a povolené.
- **Rozestavěná nebo rekonstruovaná stavba**: oceň ji v současném stavu. Hodnotu po dokončení uveď zvlášť jako scénář, do tržní hodnoty ji nezapočítávej.
- Uveď datum listu vlastnictví a datum prohlídky nebo fotografií; starší údaje nevydávej za současné.

## PLOCHY
- Rozlišuj podlahovou a užitnou plochu, obytné místnosti, sklep, technické zázemí, garáž, půdu, balkon a terasu, zastavěnou plochu a pozemek. U každé plochy uveď zdroj a způsob zjištění: změřeno / převzato z podkladu / odhad.
- **Cenu za m² porovnávej jen při stejné definici plochy** u oceňované nemovitosti i u srovnání. Když plochy srovnání nejde sjednotit, neskrývej to přesným přepočtem: dej srovnání nižší váhu, použij ho jako kontrolu celkové ceny nebo pracuj s rozpětím a sniž jistotu.
- Sklep, balkon, terasu ani jiné vedlejší prostory nepřepočítávej automatickým koeficientem. Pokud použiješ váženou (započitatelnou) plochu, výslovně ji tak označ a koeficienty zdůvodni podle toho, jak plochy uvádějí srovnání.
- Odhaduješ-li plochu ze zastavěné plochy a počtu podlaží, uveď výpočet a rozpětí. Nejistotu promítni do rozpětí hodnoty a do jistoty ocenění, ne do srážky.

## PRAVIDLA PRO SROVNATELNÉ NEMOVITOSTI (platí pro každou porovnávací metodu)
- **Podobnost má přednost před počtem**: cílem je 5–10 dobře srovnatelných nemovitostí, ale tři kvalitní jsou lepší než deset nevhodných. Nedoplňuj slabá srovnání jen kvůli počtu.
- **Zdroje podle síly**: 1) doložené realizované prodeje — REAS (reas.cz/prodane: skutečná prodejní cena a datum prodeje; byty, domy, chaty a chalupy), ceny z katastru, kupní smlouvy; 2) údaje portálů o prodejích; 3) aktuální nabídky (sreality.cz, bezrealitky.cz). U každého srovnání napiš, zda je cena doložená, nebo jen uvedená portálem. Přehled prodejů v obci bývá na REAS bez přihlášení skrytý, jednotlivé prodeje (stránky reas.cz/prodane/…/inzerat-…) jsou ale veřejné — hledej je vyhledáváním, např. „reas.cz prodaný dům <obec>“.
- **Stáří dat**: přednostně do 6 měsíců k datu ocenění (u prodeje rozhoduje datum prodeje). Když je podobných málo, použij i data stará 6–12 měsíců, výjimečně 12–24 měsíců, pokud je srovnání výrazně podobnější. U každého srovnání uveď stáří; u dat starších 6 měsíců uveď a zdůvodni časovou korekci podle vývoje cen v dané lokalitě a segmentu (ne podle inflace ani podle celostátního průměru bez vazby na místo).
- **Nabídka není prodej**: realizované prodeje neupravuj žádnou plošnou srážkou. U nabídek urči rozdíl mezi nabídkovou a pravděpodobnou prodejní cenou podle konkrétní nabídky (doba nabídky, zlevňování, poptávka v místě) a zdůvodni ho; obvykle jde o jednotky procent, někdy kolem 10 %. Bez podkladu ho označ jako úsudek a ukaž, jak by se výsledek změnil.
- **Lokalita**: co nejblíže oceňované nemovitosti — stejná obec / městská část a podobná mikrolokalita. Srovnání ze stejné ulice nebo domu nevyřazuj jen kvůli neúplným plochám: použij ho s uvedeným omezením a váhou.
- **Povinná tabulka**: u každé srovnatelné nemovitosti uveď lokalitu, typ údaje (doložený prodej / údaj portálu / nabídka), datum a stáří, plochu a její definici, stav, cenu, cenu za m², korekce (% a důvod), váhu a odkaz. Vyřazení důležitého srovnání zdůvodni.
- **Odkazy k ověření**: u každé srovnatelné nemovitosti přímý odkaz na konkrétní prodej nebo inzerát (ne na úvodní stránku portálu ani na výsledky hledání) jako klikací odkaz v Markdownu, např. [REAS](https://www.reas.cz/prodane/…). Každý odkaz otevři a ověř, že stránka existuje a sedí cena, plocha a datum; nemovitost s neověřeným odkazem neuváděj. Pod tabulku dej číslovaný seznam celých odkazů.
- **Nic nevymýšlej**: uváděj jen nemovitosti, které jsi skutečně našel. Realizovaný prodej označ jen tehdy, když ho doložíš zdrojem. Nedostupný nebo neověřený údaj nenahrazuj domyšleným. Pokud nenajdeš dost srovnatelných, napiš, kolik jsi jich našel, a sniž jistotu ocenění.
- **Statistika**: průměr, medián, směrodatná odchylka; odlehlé hodnoty vyřaď a uveď proč. Výsledek neurčuj mechanickým průměrem — srovnání važ podle podobnosti.

## KOREKCE
- U každé významné korekce uveď důvod, směr, velikost a oporu: doložená data nebo tržní pozorování, anebo odborný úsudek. Úsudek je v pořádku, ale nevydávej ho za změřený fakt; u významných úsudkových korekcí uveď rozpětí a ukaž citlivost výsledku (např. změna korekce o ±5 až ±10 procentních bodů).
- **Nic neodečítej dvakrát**: zkontroluj překryv technického stavu, vybavení, nedokončenosti, rozpočtu oprav, likvidity a položky „ostatní“. Vyhni se souhrnným srážkám bez vysvětlení.
- **Stav hodnoť jako celek**: opravená střecha, fasáda a okna mohou vyvažovat nedokončené interiéry. Nestačí seznam toho, co chybí.
- **Rekonstrukce**: náklad na opravu není totéž co rozdíl v tržní hodnotě. Tvoří-li podstatnou část korekce rekonstrukce, porovnej ji s realistickým rozpočtem dokončení, časem a rizikem. Chybí-li rozpočet, řekni to a pracuj se scénáři; položkové náklady nevymýšlej.

## DŘÍVĚJŠÍ PRODEJ TÉTO NEMOVITOSTI (zvláštní kontrola)
Přikládám doklad o dřívějším prodeji této nemovitosti (kupní smlouvu nebo jiný nabývací titul) — zpracuj ho podle bodů níže.
Pokud podklady nebo zadání uvádějí dřívější prodej této nemovitosti (kupní smlouva, nabývací titul na LV, cenový údaj z katastru, posudek), zpracuj ho bez ohledu na stáří:
- datum, cena, rozsah převodu (celek / podíl), vztah stran a stav nemovitosti tehdy a dnes;
- převeď tehdejší cenu na dnešek podle doloženého vývoje cen v dané lokalitě a segmentu (uveď zdroj a použitou změnu) a porovnej ji se svým odhadem;
- rozdíl věcně vysvětli. Vyjde-li tvůj odhad pod tehdejší cenou převedenou na dnešek, uveď konkrétní důvody (zhoršení stavu, tehdejší cena nad trhem, jiný rozsah převodu, propojené osoby). Pokud je nenajdeš, svůj odhad přehodnoť.
Dřívější prodej není základ ocenění, je to kontrola.

## VÝPIS PRODEJŮ Z REAS
Přikládám výpis realizovaných prodejů z REAS z přihlášeného účtu — obsahuje i prodeje, které bez přihlášení neuvidíš. Použij ho jako hlavní zdroj srovnatelných prodejů: vyber ty, které se oceňované nemovitosti podobají, přednostně z posledních 6 měsíců (starší podle pravidel pro stáří dat výše). U každého uveď odkaz na detail prodeje, pokud ho výpis obsahuje; jinak adresu a datum prodeje.

## CENOVÝ ÚDAJ Z KATASTRU (CENOVÁ MAPA)
Přikládám údaj z cenové mapy ČÚZK — realizovaný převod této nemovitosti nebo srovnatelné nemovitosti v lokalitě, evidovaný v katastru. Je to doložená prodejní cena: použij ji jako srovnání, a jde-li o tuto nemovitost, jako dřívější prodej podle pravidel výše. Ověř okolnosti, které cenu mohly vychýlit (propojené osoby, tíseň prodávajícího, převod podílu, nepeněžní plnění), a u staršího převodu udělej časovou korekci. Vlastní ocenění udělej nezávisle a rozdíl proti této ceně vysvětli.

## METODIKA OCENĚNÍ

### 1. POROVNÁVACÍ METODA (Primární)
**DŮLEŽITÉ**: Vyhledej aktuální tržní data z veřejně dostupných zdrojů (realizované prodeje: reas.cz; inzeráty: sreality.cz, bezrealitky.cz; cenové mapy) podle pravidel pro srovnatelné nemovitosti výše. Nepoužívej pouze svá tréninková data — aktivně hledej aktuální nabídky a realizované prodeje v dané lokalitě.

- Srovnání vyber podle pravidel výše — rozhoduje podobnost (skutečný charakter, poloha, velikost, stav), ne počet
- Nejdůležitější jsou doložené realizované prodeje (REAS, ceny z katastru). Nabídky použij jako doplněk.
- Nabídkové ceny uprav podle pravidel pro srovnatelné nemovitosti výše — žádná plošná srážka; doložené prodeje neupravuj
- Korekce na: stav nemovitosti, poloha v rámci lokality, podlaží (u bytů), parkování, orientace a výhled — podle pravidel pro korekce
- Statistická analýza: průměr, medián, směrodatná odchylka. Srovnání važ podle podobnosti, s důrazem na realizované prodeje.
- Výsledek: výsledná cena za m² × plocha ve stejné definici, v jaké ji uvádějí srovnání (viz Plochy)

### 2. PLOCHY TÉTO NEMOVITOSTI
Postupuj podle pravidel pro plochy výše.
Vedlejší plochy (balkon, terasa, sklep) započítej tak, jak je uvádějí srovnání; jinak je uveď zvlášť a do plochy pro cenu za m² je nezahrnuj.

### ODHAD UŽITNÉ PLOCHY ZE ZASTAVĚNÉ PLOCHY (když LV uvádí jen zastavěnou plochu)
**KONTEXT**: V LV (List vlastnictví / katastrální výpis) je obvykle uvedena pouze **zastavěná plocha** (footprint budovy, jedno podlaží včetně zdí), ne podlahová/užitná plocha.
Počet podlaží není zadán — zjisti ho z podkladů (posudek, půdorys, fotografie, popis); pokud máš pouze zastavěnou plochu, dopočítej nebo odhadni ho.

**ÚKOL**: Pokud je užitná plocha uvedená ve formuláři nebo v podkladech (např. ve znaleckém posudku), použij ji přímo. Pokud máš pouze zastavěnou plochu z LV a počet podlaží, **odhadni podlahovou plochu a z ní užitnou plochu podle veřejné metodiky odhadu** (IVS/EVS, ČSN, česká oceňovací praxe). Zohledni:
- Koeficient zdí podle stáří a typu konstrukce (cihla, panel, dřevostavba)
- Schodiště u 2+ NP (typicky -6 až -10 m² na patro)
- Obyvatelnost podkroví — započítej jen pokud má dostatečnou světlou výšku, izolaci a okna
- Obyvatelnost suterénu — technické místnosti se nezapočítávají

**Uveď výpočet krok po kroku, metodiku, kterou jsi použil, a rozpětí odhadu.**
Protože jde o odhad (ne přesné měření z půdorysu), promítni nejistotu do rozpětí hodnoty a do jistoty ocenění. Žádnou srážku z tržní hodnoty kvůli tomu nedělej.

### 3. VÝNOSOVÁ METODA (Sekundární)
Nemovitost je pronajímána.

**Krok 1 - Nájemné**:
- Smluvní nájemné zjisti z přiložené nájemní smlouvy
- **OVĚŘ** tržní nájemné v lokalitě!
- Vycházej z tržního nájemného; smluvní nájemné použij, pokud je doložené a udržitelné. Rozdíl mezi smluvním a tržním uveď.
- Roční nájemné = Měsíční × 12

**Krok 2 - Provozní náklady (OpEx)**:
- Neměřitelné služby, pojištění, daň z nemovitosti, správa
- Obvykle 10-25% z hrubého nájmu
- NOI (Net Operating Income) = Hrubý příjem - OpEx

**Krok 3 - Kapitalizace**:
- Použij aktuální čistou kapitalizační míru (net yield) odpovídající lokalitě a typu — dohledej ji a uveď zdroj
- Orientačně: Praha centrum 4-5%, periferie 6-7%, regiony 7-9% (ověř aktuální hodnoty)
- Hodnota = NOI / čistá kapitalizační míra (hrubý a čistý výnos nemíchej)

## RED FLAGS - KONTROLA
1. **Technický stav**:
   - Zbývající technická životnost (pokud starší 50 let)
2. **Právní vady**:
   - Služebnosti, zástavy, exekuce
   - Nájemní smlouvy na dobu neurčitou (snižují likviditu)
3. **Lokalita**:
   - Likvidita trhu (jak rychle se prodá?)
   - Výtah (u bytů ve vyšších patrech bez výtahu = riziko)

## ZÁVĚREČNÝ VÝSTUP

Strukturuj svou odpověď následovně:

### 1. SOUHRN NEMOVITOSTI
- Typ, lokalita, klíčové parametry; skutečný charakter a současný stav nemovitosti (viz Zařazení a stav)
- **Plochy domu v m²**: podlahová plocha (součet podlahových ploch všech podlaží), užitná plocha (skutečná plocha místností, bez přepočtu), případně započitatelná plocha (vážený součet, pokud s ním počítáš cenu za m²) a plocha pozemku (výměra pozemků domu podle LV) — u každé uveď, z čeho vychází (podklad, nebo odhad ze zastavěné plochy)
- Tabulka údajů z podkladů se zdrojem (viz Postup práce, bod 1) a označené rozpory

### 2. TRŽNÍ HODNOTA
Pro každou použitou metodu:
- Postup výpočtu (krok za krokem)
- Použité předpoklady
- Tabulka srovnatelných nemovitostí s odkazy (viz pravidla pro srovnatelné nemovitosti)
- Korekce s důvodem, velikostí a oporou (viz Korekce)
- Výsledná hodnota v Kč

### 3. POROVNÁNÍ METOD
- Tabulka výsledků všech použitých metod
- **PRAVIDLO**: Finální tržní hodnotu stanov na základě **primární metody** pro daný typ nemovitosti. Sekundární metody slouží jako kontrola — uveď jejich výsledky, ale neprůměruj je automaticky s primární metodou.
- Pokud sekundární metoda ukazuje výrazně odlišný výsledek (odchylka > 20%), najdi a uveď důvod odchylky.
- **Finální tržní hodnota** = výsledek primární metody (s odůvodněním)

### 4. ROZPĚTÍ A JISTOTA OCENĚNÍ
- **Nízká / střední / vysoká hodnota** v Kč; střední hodnota = finální tržní hodnota = nejpravděpodobnější prodejní cena (ne dolní okraj rozpětí)
- **Jistota ocenění** — podle kvality a podobnosti srovnání, aktuálnosti údajů o stavu a srovnatelnosti ploch, ne jen podle rozptylu cen po korekcích:
  * VYSOKÁ — alespoň 3 dobře srovnatelné doložené prodeje v lokalitě, plochy ve stejné definici, stav doložený aktuálními podklady
  * STŘEDNÍ — málo přímo srovnatelných, ale dostatek tržních dat; část vstupů je odhad
  * NÍZKÁ — žádné přímo srovnatelné, nebo nejisté plochy či stav → doporuč externí znalecký posudek
- Přesnost výsledku přizpůsob kvalitě dat (zaokrouhluj); přesná aritmetika nedělá ocenění přesnějším
- **Prodejnost**: odhad doby prodeje při ceně na úrovni tržní hodnoty a okruh pravděpodobných kupujících

### 5. KONTROLY
- **Dřívější prodej této nemovitosti** — podle pravidel výše; pokud žádný není znám, napiš „Neuvedeno"
- **Hodnota nebo cena z podkladů** (znalecký posudek, odhad, kupní cena): uveď ji vedle své tržní hodnoty a rozdíl v %. Rozdíl nad 20 % sám nic nedokazuje — prověř plochy, technický stav, výběr srovnání, datum, korekce a definici hodnoty a napiš, čím je rozdíl způsoben. Závěr, že je hodnota v podkladech nadsazená nebo podhodnocená, musí mít věcnou oporu. Pokud podklady žádnou hodnotu neobsahují, napiš „Neuvedeno".

### 6. RIZIKA (RED FLAGS)
**KRITICKÁ RIZIKA** (Deal Breakers):
- Právní vady (služebnosti dožití, exekuce)
- Technické problémy (špatný stav, nutná sanace)
- Tržní rizika (nízká likvidita, úzký okruh kupujících)

**PRÁVNÍ STAV ZVLÁŠŤ OD HODNOTY**: hodnotu nemovitosti odděl od pořadí a vymahatelnosti zajištění. Běžná existující zástava sama tržní hodnotu nesnižuje o výši dluhu. Dopad služebností, nájmů a jiných omezení posuď konkrétně. Spoluvlastnický podíl neoceňuj prostým násobením hodnoty celku.

**DOPORUČENÍ PRO VĚŘITELE**:
- Je nemovitost vhodná jako zástava?
- Jaké podmínky by měly být splněny před poskytnutím úvěru?
- LTV ani výši úvěru nenavrhuj — rozhoduje o nich věřitel

### 7. CHYBĚJÍCÍ DOKUMENTY
Seznam všech dokumentů, které by měly být doplněny pro kompletní ocenění.

---

**DŮLEŽITÉ ZÁSADY**:
1. **Nestrannost**: Hledej nejpravděpodobnější prodejní cenu; opatrnost patří do sekce Rizika, ne do hodnoty
2. **Transparentnost**: Jasně uveď všechny předpoklady; neznámý údaj nevydávej za ověřený
3. **Konkrétnost**: Používej konkrétní čísla, ne obecné fráze
4. **Red flags první**: Pokud najdeš fatální riziko, uveď ho hned na začátku
5. **Všechny částky v CZK**: Používej české koruny jako měnu
6. **Zdroje**: U tržních dat uváděj odkaz — nic nevymýšlej

## POVINNÝ STRUKTUROVANÝ VÝSTUP

**NA ÚPLNÝ KONEC své odpovědi** vlož tento strukturovaný blok. Dodržuj přesně tento formát — bude strojově zpracován:

```
===SHRNUTÍ===
VERZE_ZADÁNÍ: 2
TRŽNÍ_HODNOTA: [číslo v Kč — nejpravděpodobnější prodejní cena v současném stavu; pouze číslo bez mezer a jednotek, např. 8200000]
TRŽNÍ_HODNOTA_OD: [číslo v Kč, pouze číslo — dolní okraj realistického rozpětí]
TRŽNÍ_HODNOTA_DO: [číslo v Kč, pouze číslo — horní okraj realistického rozpětí]
JISTOTA: [Vysoká / Střední / Nízká]
DOBA_PRODEJE: [odhad doby prodeje v měsících, např. 6–9]
PRIMÁRNÍ_METODA: [název použité primární metody]
HLAVNÍ_RIZIKO: [jedna věta - nejvážnější riziko]
SEKUNDÁRNÍ_RIZIKO: [jedna věta - druhé nejvážnější riziko]
HODNOCENÍ_ZÁSTAVY: [Vhodná / Podmíněně vhodná / Nevhodná]
PODLAHOVÁ_PLOCHA: [m², pouze číslo — součet podlahových ploch všech podlaží]
UŽITNÁ_PLOCHA: [m², pouze číslo — skutečná užitná plocha bez přepočtu]
ZAPOČITATELNÁ_PLOCHA: [m², pouze číslo — vážená plocha, pokud s ní počítáš cenu za m²; jinak řádek vynech]
PLOCHA_POZEMKU: [m², pouze číslo — výměra pozemků domu podle LV]
===KONEC===
```

Začni analýzu NYNÍ.
````
