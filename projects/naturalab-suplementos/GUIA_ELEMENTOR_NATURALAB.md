# Guía Paso a Paso (Desde Cero y \$0 USD): Arma `NaturaLab Adaptógenos` en WordPress + Elementor Free

Este proyecto existe para que **domines Elementor** (el constructor visual más pedido por agencias de marketing en México y LatAm) sin gastar un solo peso en licencias Pro, combinando contenedores Flexbox de **Elementor Free** con bloques **HTML/CSS/JS propio**.

---

## Paso 1: Clona tu Blueprint en LocalWP (30 segundos)
1. En **LocalWP** haz clic en **`+`** → **Create from a Blueprint** → elige el Blueprint que guardaste con *Lumina Derma* (o crea un sitio nuevo llamado `NaturaLab Suplementos`).
2. Entra a **WP Admin → Plugins → Añadir nuevo** → busca **`Elementor Website Builder`** → **Instalar** y **Activar**.
3. Instala y activa el tema gratuito **`Hello Elementor`** (el tema más limpio y veloz para Elementor).

## Paso 2: Configura los Colores y Fuentes Globales (`ui-ux-pro-max`) (3 min)
1. Crea una página `Inicio` → haz clic en el botón azul **Editar con Elementor**.
2. Arriba a la izquierda haz clic en el ícono de **Ajustes del sitio (≡ → Ajustes del sitio)**:
   * **Colores Globales:**
     * Primario: `#0B3B2C` (Bosque Profundo)
     * Secundario: `#059669` (Esmeralda)
     * Texto: `#374151`
     * Acento: `#EA580C` (Terracota Clínica)
   * **Fuentes Globales:**
     * Encabezados: **`Rubik`** (`600`)
     * Texto de cuerpo: **`Nunito Sans`** (`400, 600`)

## Paso 3: Estructura Rápida con Contenedores Flexbox (Elementor Free)
En Elementor moderno ya no se usan "Secciones" viejas; usa siempre **Contenedores (Flexbox)**:
1. **Hero:** Contenedor de 1 columna centrado (`fondo #F5F3EE`) → Encabezado `H1` + Texto + Botón pill (`border-radius: 100px`) + Imagen `naturalab-hero-lineup.jpg` (generada con Nano Banana).
2. **Colección Verde Bosque:** Contenedor con fondo `#0B3B2C` y `border-radius: 28px`, adentro un Contenedor Grid de **4 columnas** con tarjetas fondo `#ECFDF5` (`border-radius: 22px`).
3. **Truco Senior para destacar en la entrevista (Widget `HTML` gratuito de Elementor):**
   * Arrastra el widget gratuito **`HTML`** de Elementor para incrustar:
     1. El **Visualizador Interactivo de Dosis Clínicas ("Argumento Visual")** con matriz de puntos en JS puro.
     2. La **Tabla Comparativa de Biodisponibilidad en HTML/CSS puro** (sin instalar plugins pesados de tablas que arruinan PageSpeed).
4. Exporta el sitio con **Simply Static** o publica la versión optimizada en Cloudflare Pages (`95+ PageSpeed`) y toma captura de tu lienzo de **Elementor** para tu portafolio.
