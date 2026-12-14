# Prompt para VS Code Copilot: CV Web Estilo Editorial Zara

Crea una página web de Currículum Vitae (CV) tipo portfolio editorial de una sola página usando **HTML5, CSS3 moderno (Grid y Flexbox) y JavaScript vanilla mínimo**.

El diseño debe replicar estrictamente la estética minimalista, de catálogo de moda y *lookbook* de la web de **Zara** (sección *Mujer / Nuevo*), adaptado a un perfil ejecutivo de Marketing Integrado, Publicidad y E-commerce.

---

## 1. Reglas Estrictas de Diseño (Estética Zara)

### Paleta de Colores y Geometría
- **Fondo:** `#FFFFFF` (blanco puro).
- **Texto principal:** `#000000` (negro absoluto).
- **Texto secundario / metadatos:** `#757575` (gris neutro).
- **Líneas divisoras:** Ultra finas de `1px solid #000000` o `1px solid #E5E5E5`.
- **Geometría:** Cero sombras (`box-shadow: none`), cero degradados y cero bordes redondeados (`border-radius: 0px` en absolutamente todos los elementos, imágenes, botones y etiquetas).

### Tipografía
- **Familia:** `'Helvetica Neue', Helvetica, Arial, sans-serif`.
- **Logotipo / Cabecera principal (`JIAYU JIANG`):** Tipografía grande, ligeramente condensada, peso ligero/regular, en MAYÚSCULAS, imitando la cabecera editorial de Zara.
- **Títulos de sección, navegación y etiquetas:** En MAYÚSCULAS, tamaño pequeño (`10px` - `12px`), peso regular y un interletraje amplio (`letter-spacing: 0.15em`).
- **Cuerpo de texto:** Muy limpio, tamaño `12px` - `13px`, interlineado amplio (`line-height: 1.65`) y mucho espacio negativo (*whitespace*) alrededor.

---

## 2. Estructura y Layout (Estilo Catálogo / Ficha Técnica)

1. **Navegación Superior Fija (`sticky`):**
   - Fondo blanco translúcido (`rgba(255, 255, 255, 0.95)`), sin sombra.
   - Izquierda: Logotipo `JIAYU JIANG`.
   - Derecha: Enlaces minimalistas en `11px` mayúsculas: `PERFIL`, `EXPERIENCIA`, `CAMPAÑAS DESTACADAS`, `FORMACIÓN`, `CONTACTO`.

2. **Sección Hero (Asimétrica estilo Lookbook):**
   - Diseño en 2 columnas asimétricas con amplios márgenes laterales.
   - Columna izquierda: Contenedor para fotografía de retrato editorial en blanco y negro (`aspect-ratio: 3/4`, con un placeholder elegante si no hay imagen aún).
   - Columna derecha: Titular en mayúsculas (`MARKETING INTEGRADO | PUBLICIDAD | COMERCIO ELECTRÓNICO`), ubicación (`JEREZ, ESPAÑA`) y los 4 puntos clave del perfil profesional presentados con numeración editorial limpia (`01.`, `02.`, `03.`, `04.`).

3. **Sección Campañas Destacadas (Cuadrícula estilo E-commerce Zara):**
   - Grid de 3 columnas con espaciado amplio (`gap: 32px`), presentando los logros principales del CV como si fueran piezas de una colección:
     - **01 / KNORR CAIXIANXIANG (UNILEVER):** +15M RMB en ventas y #1 en categoría (43.000 cajas en Meicai Hangzhou).
     - **02 / PIZZA HUT × DOUYIN (BYTEDANCE):** +100M visualizaciones, +28.000 vídeos y 15-20 KOLs en campaña omnicanal.
     - **03 / KNORR WEIJIXIAN (UNILEVER):** +3.000 cajas vendidas en los primeros 20 días de lanzamiento B2B.
   - Cada tarjeta debe tener un contenedor visual minimalista (`aspect-ratio: 3/4` con tipografía grande de impacto o espacio para imagen), título en `11px` mayúsculas y subtítulo de métricas en gris `#757575`.

4. **Sección Experiencia Profesional (Estilo Ficha Técnica):**
   - Lista vertical separada por líneas horizontales de `1px solid #E5E5E5`.
   - Formato de cabecera por puesto: `REF. [FECHAS] — [PUESTO] — [EMPRESA]` en mayúsculas y tracking amplio.
   - Incluir toda la trayectoria:
     - **11/2020 - 07/2024:** Responsable de Operaciones de E-commerce | Unilever (China) Co., Ltd.
     - **08/2016 - 05/2018:** Directora de Proyectos Publicitarios | ByteDance (Pekín) Technology Co., Ltd.
     - **03/2016 - 07/2016:** Especialista de Marketing | Shanghai Wanyixuan Business Consulting Co., Ltd.
     - **03/2015 - 03/2016:** Ejecutiva de Cuentas de Publicidad | Modern Media Group.

5. **Sección Formación, Idiomas y Voluntariado (Tabla Minimalista):**
   - Diseño en 2 columnas limpias divididas por bordes finos:
     - **Columna Izquierda (Formación Académica):** Máster en Dirección Turística (Universidad de Cádiz, 10/2026 - Actualidad), Máster en Comunicación (Universitat Pompeu Fabra, 2019 - 2020), Grado en Inglés (Shanghai University of Sport, 2011 - 2015).
     - **Columna Derecha (Idiomas & Actividades):** Chino (Nativo), Inglés (C1 / TEM-8), Español (B2) + Voluntariado en NBA Global Games Shanghai y Consejo de Estudiantes.

6. **Footer Minimalista:**
   - Datos de contacto centrados en mayúsculas (`+34 642 786 520` | `JIANGJIAYU9@GMAIL.COM` | `JEREZ, ESPAÑA`).
   - Un botón rectangular sin relleno, con borde negro `1px solid #000000`, texto `DESCARGAR CV (PDF)` que ejecute `window.print()`, acompañado de una hoja de estilos `@media print` optimizada para que al imprimir o guardar como PDF mantenga la estética limpia en una o dos páginas.

---

## 3. Interactividad y Entregables
- Añade un efecto *hover* sutil en las tarjetas de campañas (ligero zoom `scale(1.02)` con transición suave de `0.6s`) y scroll suave entre secciones.
- Genera los archivos `index.html` y `styles.css` separados, limpios, responsivos (adaptados a móvil y escritorio) y bien comentados.
