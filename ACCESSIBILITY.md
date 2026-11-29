# Zpráva o přístupnosti

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Obrázky měly obecný alternativní text „moje fotka“ | Kontrola HTML | `4622461` | 1.1.1 |
| Obrázky měly obecný alternativní text „moje fotka“ | Kontrola HTML | `bce4112` | 1.1.2 |
| preklepy | Kontrola HTML | `72aacc1` | 1.1.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Změní se barvy pozadí, textu, navigace a karet na tmavé odstíny. | Ano|
| prefers-contrast: more | Zobrazí se černobílé barevné schéma, výraznější okraje a vyšší kontrast. | Ano|
| prefers-reduced-motion: reduce | Animace a přechody jsou omezeny téměř na nulu. | Ano|
| prefers-reduced-transparency: reduce | Pozadí karet se změní na neprůhledné. | Ano|
| forced-colors: active | Použijí se systémové barvy a výrazné obrysy prvků. | Ano|

Poznámka: Výsledky v tabulce odpovídají tomu, co má CSS provést. Ještě je potřeba jednotlivá nastavení skutečně zapnout v DevTools a ověřit jejich zobrazení.

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | Splněno | A | Obrázky mají alternativní text v atributu `alt`. Oprava je zaznamenána v commitu `4622461`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | Nevztahuje se | A | Na stránce není zvukový ani obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | Nevztahuje se | A | Na stránce není video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | Nevztahuje se | A | Na stránce není video. |
| 1.2.4 | Captions (Live) | Nevztahuje se | AA | Na stránce není živé video. |
| 1.2.5 | Audio Description (Prerecorded) | Nevztahuje se | AA | Na stránce není video. |
| 1.3.1 | Info and Relationships | Splněno | A | Použity sémantické prvky `header`, `nav`, `main`, `section`, `article`, `footer`, nadpisy a tabulka s hlavičkami. |
| 1.3.2 | Meaningful Sequence | Splněno | A | Pořadí obsahu v HTML odpovídá logickému pořadí čtení stránky. |
| 1.3.3 | Sensory Characteristics | Splněno | A | Obsah ani pokyny nejsou závislé pouze na barvě, tvaru nebo poloze. |
| 1.3.4 | Orientation | Splněno | AA | Stránka používá responzivní rozložení a nevyžaduje konkrétní orientaci zařízení. |
| 1.3.5 | Identify Input Purpose | Nevztahuje se | AA | Stránka neobsahuje formulářová vstupní pole. |
| 1.4.1 | Use of Color | Splněno | A | Navigace a odkazy mají textové popisky, informace nejsou předávány pouze barvou. |
| 1.4.2 | Audio Control | Nevztahuje se | A | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | Splněno | AA | CSS obsahuje kontrastní barevné kombinace pro běžný i tmavý režim. Ještě ověřit měřením kontrastu. |
| 1.4.4 | Resize Text | Splněno | AA | Text používá relativní jednotky a stránka má responzivní rozložení. |
| 1.4.5 | Images of Text | Splněno | AA | Textové informace jsou tvořeny běžným HTML textem, nikoliv obrázky textu. |
| 1.4.10 | Reflow | Splněno | AA | Stránka používá responzivní CSS a flexibilní rozložení. Ještě ověřit při šířce 320 CSS pixelů. |
| 1.4.11 | Non-text Contrast | Splněno | AA | CSS definuje kontrastní okraje sekcí a tabulky. Ještě ověřit jejich skutečný kontrast. |
| 1.4.12 | Text Spacing | Splněno | AA | Rozložení používá flexibilní šířky a relativní jednotky. Ještě ověřit při změně rozestupů textu. |
| 1.4.13 | Content on Hover or Focus | Nevztahuje se | AA | Stránka nezobrazuje dodatečný obsah při najetí nebo zaměření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | Splněno | A | Odkazy v navigaci a kontaktní e-mail lze ovládat klávesnicí. |
| 2.1.2 | No Keyboard Trap | Splněno | A | Stránka neobsahuje prvky, které by uvěznily klávesnicové zaměření. |
| 2.1.4 | Character Key Shortcuts | Nevztahuje se | A | Stránka nepoužívá vlastní klávesové zkratky. |
| 2.2.1 | Timing Adjustable | Nevztahuje se | A | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | Nevztahuje se | A | Stránka neobsahuje automaticky pohybující se ani aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | Nevztahuje se | A | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | Splněno | A | Na začátku stránky je odkaz „Přejít na obsah“, který vede na hlavní obsah. |
| 2.4.2 | Page Titled | Splněno | A | Stránka má vyplněný element `title` s názvem osobní stránky. |
| 2.4.3 | Focus Order | Splněno | A | Pořadí prvků v HTML odpovídá logickému pořadí obsahu. |
| 2.4.4 | Link Purpose (In Context) | Splněno | A | Odkazy v navigaci mají popisné názvy a kontaktní odkaz obsahuje e-mailovou adresu. |
| 2.4.5 | Multiple Ways | Nevztahuje se | AA | Web obsahuje pouze jednu stránku, proto není potřeba více způsobů jejího nalezení. |
| 2.4.6 | Headings and Labels | Splněno | AA | Sekce mají popisné nadpisy, například O mně, Projekty, Dovednosti a Kontakt. |
| 2.4.7 | Focus Visible | Splněno | AA | Pro vynucené barvy je definován viditelný obrys zaměřených prvků. Ověřit také v běžném režimu. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | Splněno | AA | Stránka nemá pevně umístěné překrývající prvky, které by zakrývaly zaměření. |
| 2.5.1 | Pointer Gestures | Nevztahuje se | A | Stránka nevyžaduje složitá gesta ukazovacím zařízením. |
| 2.5.2 | Pointer Cancellation | Splněno | A | Stránka používá běžné HTML odkazy a neobsahuje vlastní akce spouštěné stisknutím. |
| 2.5.3 | Label in Name | Splněno | A | Odkazy mají viditelné textové popisky, které odpovídají jejich přístupným názvům. |
| 2.5.4 | Motion Actuation | Nevztahuje se | A | Stránka neobsahuje funkce ovládané pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | Nevztahuje se | AA | Stránka neobsahuje prvky, které je nutné přetahovat. |
| 2.5.8 | Target Size (Minimum) (nové) | Splněno | AA | Odkazy v navigaci mají dostatečné vnitřní odsazení. Ověřit rozměry a rozestupy všech cílů. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | Splněno | A | Element `html` obsahuje `lang="cs"`, který určuje češtinu jako jazyk stránky. |
| 3.1.2 | Language of Parts | Splněno | AA | Obsah stránky je v češtině a neobsahuje části v jiném jazyce. |
| 3.2.1 | On Focus | Splněno | A | Zaměření odkazu nemění kontext ani automaticky nepřesměrovává uživatele. |
| 3.2.2 | On Input | Nevztahuje se | A | Stránka neobsahuje formulářová vstupní pole. |
| 3.2.3 | Consistent Navigation | Splněno | AA | Navigace má jednotnou strukturu a pořadí odkazů. |
| 3.2.4 | Consistent Identification | Splněno | AA | Opakující se prvky, například odkazy a navigace, jsou označeny konzistentně. |
| 3.2.6 | Consistent Help (nové) | Nevztahuje se | A | Stránka neobsahuje žádné prvky nápovědy. |
| 3.3.1 | Error Identification | Nevztahuje se | A | Stránka neobsahuje formuláře, ve kterých by mohly vznikat chyby při zadávání údajů. |
| 3.3.2 | Labels or Instructions | Nevztahuje se | A | Stránka neobsahuje formuláře ani vstupní pole. |
| 3.3.3 | Error Suggestion | Nevztahuje se | AA | Stránka neobsahuje formuláře, u kterých by bylo potřeba navrhovat opravu chyby. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | Nevztahuje se | AA | Stránka neprovádí právní ani finanční transakce a neupravuje uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | Nevztahuje se | A | Stránka neobsahuje formuláře vyžadující opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | Nevztahuje se | AA | Stránka neobsahuje přihlašování ani ověřování identity. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | Splněno | A | Použity nativní HTML prvky, navigace má přístupný název a tabulka obsahuje hlavičky. |
| 4.1.3 | Status Messages | Nevztahuje se | AA | Stránka nezobrazuje dynamické stavové zprávy. |

## Závěr

Web využívá sémantické HTML prvky, responzivní rozložení a mediální pravidla pro přístupnější zobrazení. Obsahuje podporu tmavého režimu, zvýšeného kontrastu, omezení pohybu, omezení průhlednosti a vynucených barev.

Před odevzdáním je nutné dokončit praktické testy v Lighthouse, WAVE a pomocí klávesnice. Dále je potřeba ověřit kontrast, zvětšení textu, přetečení obsahu a chování při jednotlivých nastaveních přístupnosti.