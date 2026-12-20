# Stavědlo Drozďák – rozcestník odkazů

Jednoduchá statická stránka pro [drozdak.cz](https://drozdak.cz), která slouží jako rozcestník (obdoba Linktree)
pro Stavědlo Drozďák – malou zahradní železnici pro radost v Bohutíně na Vysoké Peci (okres Příbram).

Stránka odkazuje na:

- [Kontrolní pult železnice](https://stavedlo.drozdak.cz/)
- [Facebook](https://www.facebook.com/stavedlo.drozdak)
- [Instagram](https://www.instagram.com/stavedlo.drozdak/)

## Soubory

| Soubor        | Účel                                                                        |
|---------------|-----------------------------------------------------------------------------|
| `index.html`  | Celá stránka včetně stylů a animovaného návěstidla (inline SVG). Bez JavaScriptu a externích závislostí. |
| `favicon.svg` | Ikona webu.                                                                 |
| `_headers`    | Bezpečnostní HTTP hlavičky pro Cloudflare Pages.                            |

## Úpravy

### Přidání nebo změna odkazu

V `index.html` najdi seznam `<ul class="links">`. Každý odkaz je jeden blok `<li>…</li>`.
Pro nový odkaz zkopíruj existující blok a uprav:

- `href` – cílovou adresu,
- text v `<span class="label">` a podtitulek v `<span class="sub">`,
- `style="--accent: …"` – barvu proužku na levé straně tlačítka,
- `<svg>` – ikonu (24 × 24).

Odkazy mimo drozdak.cz mají `target="_blank" rel="noopener"`, aby se otevřely v nové záložce.

### Návěstidlo

Mechanické jednoramenné vjezdové návěstidlo je nakreslené přímo v `index.html` jako SVG (`<svg class="semaphore">`).
Rameno se každých 8 s střídá mezi polohami *Stůj* (vodorovně, červené světlo) a *Volno* (45° vzhůru, zelené světlo).
Časování je v CSS animacích `@keyframes arm` a `@keyframes glow`. Uživatelům s vypnutými animacemi
se zobrazí návěstidlo staticky v poloze *Volno*.

### Vláček

Dole po kolejích (`<div class="line">`) projíždí střídavě oběma směry malý parní vláček se dvěma vagony a kouřem
z komína, nakreslený jako SVG (`<svg class="train">`). Každý průjezd trvá asi 7 s, mezi průjezdy je ~19 s klid
(celý cyklus tam a zpět 52 s, první průjezd 2 s po načtení). Při jízdě zpět se vláček zrcadlově otočí,
aby lokomotiva jela vpředu. Délku cyklu a průjezdu upravíš v `.train { animation: … }` a `@keyframes train`.
Uživatelům s vypnutými animacemi se vláček nezobrazí.

### Bezpečnostní hlavičky

`_headers` obsahuje mimo jiné Content-Security-Policy, která povoluje jen inline styly a obrázky z vlastní domény
a **nepovoluje žádné skripty**. Pokud do stránky přidáš JavaScript, externí font nebo obrázek z jiné domény,
je potřeba CSP upravit, jinak se nenačte.

## Náhled

Stačí otevřít `index.html` v prohlížeči. Hlavičky z `_headers` se ale uplatní jen na Cloudflare Pages.

## Nasazení na Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages**.
2. Buď připoj Git repozitář, nebo zvol **Upload assets** a nahraj `index.html`, `favicon.svg` a `_headers`.
3. Při napojení na Git:
   - **Framework preset:** None
   - **Build command:** *(prázdné)*
   - **Build output directory:** `/`
4. V **Custom domains** přidej `drozdak.cz` (případně i `www.drozdak.cz`).

Složky `.idea/` a `.venv/` jsou v `.gitignore`, takže se do repozitáře ani na web nedostanou.
Soubor `README.md` bude při nasazení z Gitu dostupný i na `https://drozdak.cz/README.md`; nic citlivého neobsahuje.
