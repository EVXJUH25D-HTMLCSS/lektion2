---
author: Lektion 2 - Fortsättning HTML & CSS
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 2

God morgon!

## Dagens agenda

1. Frågor och repetition
2. Avancerade selectors
3. Display och position egenskaper
4. Formulär, tabeller
5. Övning med handledning

---

# Vad är selectors?

CSS selectors används för att "välja" HTML-element som du vill styla.

```css
/* Selector som väljer alla p-element */
p {
    color: blue;
}
```

**Grundläggande selectors:**
- Element selector: `p`, `h1`, `div`
- Klass selector: `.min-klass`
- ID selector: `#mitt-id`
- Universal selector: `*`

---

# Avancerade selectors

Avancerade selectors ger oss mer precision och kontroll:

- **Descendant** (`.parent .descendant {}`)
- **Child** (`.parent > .child {}`)
- **General sibling** (`.element ~ .elements-after`)
- **Adjacent sibling** (`.element + .next-element`)
- **Pseudo class** (`.element:hover`)
- **Pseudo element** (`.element::after`)

---

# Descendant Selector

Väljer alla element som är barn (på vilken nivå som helst) till ett förälder-element.

```css
.parent .descendant {
    color: red;
}
```

**HTML exempel:**
```html
<div class="parent">
    <p class="descendant">Detta väljs</p>
    <div>
        <p class="descendant">Detta väljs också</p>
    </div>
</div>
```

**Användning:** När du vill styla alla element av en typ inom en container.

---

# Child Selector

Väljer endast direkta barn till ett element (första nivån).

```css
.parent > .child {
    color: blue;
}
```

**HTML exempel:**
```html
<div class="parent">
    <p class="child">Detta väljs</p>
    <div>
        <p class="child">Detta väljs INTE</p>
    </div>
</div>
```

**Skillnad från descendant:** Endast direkta barn påverkas, inte "barnbarn".

---

# General Sibling Selector

Väljer alla syskon-element som kommer efter ett specifikt element.

```css
h2 ~ p {
    font-style: italic;
}
```

**HTML exempel:**
```html
<h2>Rubrik</h2>
<p>Detta väljs</p>
<div>Något annat</div>
<p>Detta väljs också</p>
```

**Användning:** För att styla innehåll som kommer efter en viss typ av element.

---

# Adjacent Sibling Selector

Väljer endast det element som kommer direkt efter ett annat element.

```css
h2 + p {
    font-weight: bold;
}
```

**HTML exempel:**
```html
<h2>Rubrik</h2>
<p>Endast detta väljs</p>
<p>Detta väljs INTE</p>
```

**Användning:** Perfekt för att styla första stycket efter en rubrik.

---

# Pseudo Classes - Interaktion

Pseudo classes väljer element baserat på deras tillstånd eller position.

**Vanliga interaktions pseudo classes:**
```css
a:hover { color: red; }        /* När man hovrar */
a:active { color: green; }     /* När man klickar */
a:visited { color: purple; }   /* Besökta länkar */
input:focus { border: 2px solid blue; } /* Fokuserat input */
button:disabled { opacity: 0.5; } /* Inaktiverade knappar */
```

---

# Pseudo Classes - Strukturella

Väljer element baserat på deras position i dokumentet.

```css
li:first-child { font-weight: bold; }    /* Första barn */
li:last-child { margin-bottom: 0; }      /* Sista barn */
li:nth-child(2) { color: red; }          /* Andra barnet */
li:nth-child(odd) { background: #f0f0f0; } /* Ojämna barn */
li:nth-child(even) { background: white; }  /* Jämna barn */
p:not(.special) { color: gray; }         /* Alla p UTOM .special */
```

---

# Pseudo Elements

Pseudo elements skapar "virtuella" element som inte finns i HTML:en.

```css
p::before {
    content: "→ ";
    color: blue;
}

p::after {
    content: " ←";
    color: red;
}

p::first-line {
    font-weight: bold;
}

p::first-letter {
    font-size: 2em;
    float: left;
}
```

**Vanliga användningar:** Dekorativa element, ikoner, drop caps.

---

# Kombination av Selectors

Du kan kombinera olika typer av selectors för mer precision:

```css
/* Klass + pseudo class */
.button:hover {
    background: blue;
}

/* Element + child + pseudo class */
nav > ul > li:first-child {
    margin-left: 0;
}

/* Attribut + pseudo element */
a[href^="https"]::after {
    content: " 🔗";
}
```

---

# Attribut Selectors

Väljer element baserat på deras attribut:

```css
/* Har attributet */
input[required] { border: 2px solid red; }

/* Exakt värde */
input[type="email"] { background: lightblue; }

/* Börjar med */
a[href^="https"] { color: green; }

/* Slutar med */
a[href$=".pdf"] { color: red; }

/* Innehåller */
img[alt*="logo"] { border: 1px solid black; }
```

---

# Praktiska Exempel - Navigation

```css
/* Grundläggande navigation styling */
nav ul {
    list-style: none;
    padding: 0;
}

nav ul li {
    display: inline-block;
}

/* Första länken får inte margin */
nav ul li:first-child a {
    margin-left: 0;
}

/* Hover effekt på länkar */
nav ul li a:hover {
    background: #f0f0f0;
    text-decoration: underline;
}

/* Aktiv sida */
nav ul li a.active {
    font-weight: bold;
    color: #333;
}
```

---

# Praktiska Exempel - Formulär

```css
/* Alla input fält */
input[type="text"], 
input[type="email"], 
textarea {
    border: 1px solid #ccc;
    padding: 8px;
}

/* Fokuserade fält */
input:focus, textarea:focus {
    border-color: #007cba;
    outline: none;
}

/* Obligatoriska fält */
input[required] {
    border-left: 3px solid #ff6b6b;
}

/* Label för obligatoriska fält */
label[for]:has(+ input[required])::after {
    content: " *";
    color: red;
}
```

---

# Position egenskapen

Bestämmer hur ett element positioneras.

- `static` - default, följer förälder och påverkas inte av `left` m.m
- `relative` - följer förälder och kan påverkas av `left` m.m
- `absolute` - ignorerar hierarki och kan påverkas av `left` m.m
- `fixed` - ignorerar hierarki, relativ till 'viewport' och kan påverkas av `left` m.m
- `sticky` - <https://css-tricks.com/position-sticky-2/>

---

# Display egenskapen

- Välj mellan `block`, `inline` och fler
- Bestämmer hur layout skall hanteras för barn-elementen.

- `inline` - default, fortsätter på samma rad, kan inte applicera `width` eller `height`
- `inline-block` - samma som inline men accepterar `width` och `height`
- `block` - börjar på ny rad och tar upp hela raden, accepterar `width` och `height`
- `grid` - applicerar grid regler på barn
- `flex` - applicerar flexbox regler på barn
- `none` - elementet visas inte alls
