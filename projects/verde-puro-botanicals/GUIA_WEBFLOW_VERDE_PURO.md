# Guía Paso a Paso (Webflow Starter \$0 USD): Arma `VERDE Puro Botanicals`

Este proyecto demuestra en tu entrevista el dominio de **Webflow Interactions (Scroll Sticky Stacking)** y **SEO On-Page con Datos Estructurados (`FAQPage`)** bajo dirección de arte *Nature Distilled*.

## Paso 1: Variables y Fuentes en Webflow (3 min)
1. En tu proyecto gratuito de **Webflow Starter** crea las variables de color exactas de `verde-puro-botanicals/MASTER.md`:
   * `bg-cream`: `#F5F0E1`
   * `bg-card`: `#FCF9F2`
   * `olive-deep`: `#3F4F22`
   * `terracotta`: `#A85536`
   * `hairline-sand`: `#D4C4A8`
2. Agrega desde Google Fonts: **`Cormorant`** (`300, 400, 300 Italic`) y **`Montserrat`** (`400, 500, 600`).

## Paso 2: Cómo hacer las Tarjetas *Sticky* Apilables (`El ritual, en tres.`) en Webflow sin escribir código
Este es uno de los trucos más pedidos en entrevistas de Webflow y solo requiere **2 propiedades CSS visuales**:
1. Crea un contenedor padre `ritual_stack` con `Display: Flex (Vertical)` y `Gap: 36px` (muy importante: asegúrate de que ningún ancestro tenga `Overflow: Hidden`, usa `Overflow: Clip` si necesitas recortar).
2. A cada una de las 3 tarjetas (`ritual_card`) aplícale:
   * `Position: Sticky`
   * Tarjeta 1: `Top: 96px` · Tarjeta 2: `Top: 118px` · Tarjeta 3: `Top: 140px`.
3. Al hacer scroll en Preview, las tarjetas 2 y 3 se deslizarán suavemente cubriendo a la anterior como en una publicación editorial de lujo.

## Paso 3: Bloque Translúcido sobre Agua (`Primero el agua. Luego la botánica.`)
1. Coloca una sección `Position: Relative` con la imagen `verde-water-ripples.jpg` en `Position: Absolute (Full)` + `Fit: Cover`.
2. Adentro coloca la tarjeta `water_glass_card` con fondo `rgba(252, 249, 242, 0.78)` y en el panel de efectos de Webflow añade **Backdrop Filter → Blur: `20px`**.

## Paso 4: Publica y comparte el Read-Only Link
Publica en `verde-puro.webflow.io` y enlaza tu **Read-Only Link** en tu Portafolio Hub.
