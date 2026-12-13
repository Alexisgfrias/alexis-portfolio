# Guía Paso a Paso (\$0 USD): WordPress + ACF + Automatización Make → Google Sheets (`SOMA Corporate Wellness`)

Este proyecto cubre dos requisitos técnicos que pocos candidatos saben demostrar en entrevistas: **Campos Personalizados en WordPress (`ACF`)** y **Automatización de formularios con Webhooks (`Make` → `Google Sheets`)**.

## Parte 1: Campos Personalizados con ACF Gratis en WordPress (LocalWP)
1. En **WP Admin → Plugins → Añadir nuevo**, busca e instala **`Secure Custom Fields`** o **`Advanced Custom Fields (ACF)`** (gratis).
2. Ve a **ACF → Tipos de contenido (Post Types) → Añadir nuevo** y crea el tipo `Programas Clínicos` (`programas`).
3. Ve a **ACF → Grupos de campos → Añadir nuevo** (`Ficha de Programa B2B`) con 3 campos:
   * `categoria_clinica` (*Texto*, ej. *Diagnostics / Neuroscience*)
   * `duracion_cohorte` (*Texto*, ej. *4-week structured cohort*)
   * `incluido_en_tier` (*Selección*: Growth / Enterprise)
4. Toma una captura de pantalla de tu grupo de campos ACF y de tus 4 programas cargados para demostrar manejo real de WordPress corporativo.

## Parte 2: Conecta el Formulario a Google Sheets Gratis en 4 Minutos (Make.com)
1. Crea cuenta gratuita en https://www.make.com (1,000 operaciones/mes gratis, sin tarjeta).
2. Crea un nuevo escenario (**Create a new scenario**):
   * **Módulo 1:** **Webhooks → Custom webhook** → haz clic en **Add**, ponle nombre `SOMA Leads` y copia la URL `https://hook.us1.make.com/...`.
   * **Módulo 2:** **Google Sheets → Add a Row** → conecta tu hoja de Google con columnas `Nombre`, `Empresa`, `Email`, `Proyeccion_ROI`.
3. En tu sitio WordPress (con **Fluent Forms** gratis o el formulario JS de `SOMA`), pega la URL del Webhook de Make para que cada prospecto B2B con su cálculo de ROI caiga automáticamente en Google Sheets y dispare un correo de confirmación.
