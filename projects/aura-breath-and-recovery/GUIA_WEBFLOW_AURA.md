# Guía Paso a Paso (Webflow CMS + Tabs \$0 USD): Arma `AURA Breath & Recovery`

Este 6.º y último proyecto completa tus **3 sitios Webflow** demostrando dos componentes nativos que los reclutadores prueban siempre en Webflow: **Tabs accesibles de Membresías** y **Horarios dinámicos con Webflow CMS**.

## Paso 1: Crea tu Colección CMS `Classes` en Webflow Starter
1. Como tu primera cuenta Webflow Starter ya tiene 2 sitios (`KŌRA` y `VERDE Puro`), crea una **segunda cuenta gratuita Webflow Starter (\$0 USD)** para `AURA Breath & Recovery`.
2. Crea una Colección CMS llamada **`Classes`** con estos campos:
   * `Name` (ej. *Morning Contrast Circuit*)
   * `Day` (*Option*: MON / TUE / WED / THU / FRI)
   * `Start Time` (*Plain Text*, ej. `06:30`)
   * `Guide` (*Plain Text*, ej. *with Sofia Reyes*)
   * `Duration` (*Plain Text*, ej. `90 MIN`)
   * `Spots` (*Plain Text*, ej. `7 SPOTS LEFT`)

## Paso 2: Horario de 7 Días usando Webflow **Tabs** + **Collection Lists**
1. Arrastra el componente nativo **`Tabs`** de Webflow (Add Elements `A` → *Components → Tabs*).
2. Crea 5 pestañas (`MON 14` a `FRI 18`). Dentro de cada *Tab Pane*, coloca una **`Collection List`** conectada a `Classes` con un **Filter: `Day equals MON`** (o el día correspondiente).
3. Repite el mismo componente nativo **`Tabs`** para las 3 pestañas de precios (**Memberships** · **Class Packs** · **Private Suites**). Webflow genera automáticamente accesibilidad por teclado (`role="tablist"`, `aria-selected`) sin una sola línea de código.

## Paso 3: Publica en `aura-recovery.webflow.io`
Publica gratis y pega tu **Read-Only Link** en tu Portafolio Hub.
