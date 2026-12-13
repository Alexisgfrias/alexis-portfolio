# Guía Paso a Paso (Desde Cero y \$0 USD): Arma `KŌRA Longevity Clinic` en Webflow CMS

Esta guía te enseña a construir tu primer proyecto real en **Webflow** usando la cuenta gratuita (*Starter Plan*, \$0 USD) para obtener dos armas ganadoras en tu entrevista:
1. Tu URL publicada real en Webflow: `https://kora-longevity.webflow.io`
2. Tu **Read-Only Link** (para que el reclutador técnico inspeccione tus clases limpias *Client-First* y tus colecciones CMS por dentro).

---

## Paso 1: Crea tu cuenta gratuita y tu primer proyecto (2 min)
1. Entra a https://webflow.com → **Get started — it's free**.
2. En el Dashboard haz clic en **+ New site** → **Blank site** → nombre: `KORA Longevity Clinic`.

## Paso 2: Carga las Tipografías y Variables de Diseño (`ui-ux-pro-max`) (3 min)
1. En la barra lateral izquierda abre el ícono de **Variables** (los 3 deslizadores) y crea estas 5 variables de color:
   * `bg-alabaster`: `#FAFAF9`
   * `bg-stone`: `#F3F0EA`
   * `ink-obsidian`: `#1C1917`
   * `accent-bronze`: `#A16207`
   * `bronze-light`: `#D4A359`
2. En **Site Settings → Fonts → Google Fonts**, agrega **`Playfair Display`** (`400, 500, 400 Italic`) y **`Inter`** (`300, 400, 500, 600`).

## Paso 3: Sube las Imágenes Optimizadas con Nano Banana
1. En Webflow Designer abre el panel **Assets** (ícono de imagen a la izquierda) y sube los 3 archivos ligeros (`<120 KB`) desde `portfolio-wellness/assets/images/`:
   * `kora-hero-sanctuary.jpg`
   * `kora-recovery-suite.jpg`
   * `kora-biomarker-lab.jpg`

## Paso 4: Crea tus 2 Colecciones de Webflow CMS (Lo que más evalúan en entrevistas)
El plan gratis de Webflow te da **2 páginas estáticas** + **hasta 20 Colecciones CMS (50 ítems)** — y cada ítem CMS genera su propia página dinámica gratis:
1. Abre el panel **CMS** (ícono de cilindro/base de datos a la izquierda) → **+ Create new collection**:
   * **Colección 1: `Protocols`**
     * Campos: `Name` (ya viene), `Category` (*Option*: Diagnostics / Cellular & IV / Neuro & Recovery), `Duration` (*Plain Text*, ej. `180 min`), `Summary` (*Plain Text*), `Clinical Lead` (*Plain Text*).
     * Carga los 6 protocolos de `projects/kora-longevity-clinic/index.html` (*Executive Baseline MRI*, *Mitochondrial NAD+*, *Hyperbaric Oxygen*, etc.).
   * **Colección 2: `Physicians`**
     * Campos: `Name`, `Credentials` (*Plain Text*), `Portrait` (*Image*), `Bio` (*Plain Text*).
     * Carga los 3 médicos del comité (*Dr. Henrik Lindqvist*, *Dr. Nadia Al-Mansoor*, *Dr. Marcus Vance*).

## Paso 5: Estructura Limpia con Clases *Client-First*
En Webflow, cada sección sigue exactamente esta jerarquía de 3 cajas (`Div Block` con teclado `Ctrl+E` → escribe `div`):
1. `section_hero` (o `section_protocols`) → controla color de fondo y `padding-top / padding-bottom: 96px`.
2. `padding-global` → `padding-left: 32px; padding-right: 32px`.
3. `container-large` → `max-width: 1240px; margin-left: auto; margin-right: auto`.

> **Atajo Pro (\$0 USD):** En la sección de Protocolos arrastra un bloque **`Collection List`**, conéctalo a tu colección **`Protocols`**, ponle `Display: Grid (3 columns, gap 22px)` y vincula el título y resumen de la tarjeta al CMS. ¡Con 1 sola tarjeta diseñada se dibujan los 6 protocolos automáticamente!

## Paso 6: Publica y obtén tu Read-Only Link
1. Arriba a la derecha haz clic en **Publish** → selecciona `kora-longevity.webflow.io` → **Publish to selected domains**.
2. Al lado de Publish haz clic en **Share** → activa **Share read-only link** → copia ese enlace. ¡Pégalo en la ficha técnica de KŌRA dentro de tu Portafolio Hub para demostrar dominio real de Webflow!
