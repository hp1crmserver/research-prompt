# Research Prompt Studio (v1.5)

Dashboard visual interactivo en un solo archivo (`index.html`) para diseñar, estructurar y optimizar prompts de investigación, análisis y redacción humana para cualquier motor de IA (**ChatGPT, Claude, Gemini, Perplexity**, etc.).

Optimizado para desplegarse directamente en **GitHub Pages** sin dependencias de compilación.

---

## Características Principales

- **Objetivo & Estructura**: Configuración de tema, acción requerida (*Analizar, Sintetizar, Contrastar, Redactar*), formato de documento enriquecido (11+ formatos), formato de entrega (*TXT/Markdown, DOC/DOCX, PDF, IMAGEN/Infografía*), audiencia, tono y variante regional.
- **Redacción Humana (Anti-Cliché)**: Directivas explícitas para eliminar clichés de IA, forzar variación en la longitud de oraciones (*burstiness*), voz activa, calidez humana, restricciones de formato y palabras prohibidas personalizadas.
- **Loop Iterativo, Detalle & Evidencia**: Control deslizante de profundidad (desde *Vista general* hasta *Análisis académico riguroso*), loop interno de autocrítica (*verificación de hechos, análisis de brechas y evaluación multiperspectiva*) y trazabilidad de evidencia (*URLs directas, etiquetas de confianza, matriz de sesgos/contradicciones, citas APA/IEEE*).
- **Vista Previa en Vivo**: Síntesis instantánea del prompt con contador de caracteres y palabras.
- **Exportación & Portabilidad**: Copia al portapapeles, exportación en `.TXT`, `.MD`, `.JSON` (configuración + prompt), descarga de `README.md` y Favicon `.SVG`, e importación de configuraciones previas en JSON.
- **Tema Adaptativo**: Selector **Light / Dark / System** persistente y diseño 100% responsive.

---

## Historial de Versiones

### v1.5 (Actual)
- Renombrada la aplicación a **Research Prompt Studio v1.5**.
- Optimización responsive completa (móvil, tablet y escritorio) y preparación para **GitHub Pages** (single-file `index.html`).
- Favicon SVG integrado vía Data URI y exportable desde el menú de descargas.
- Selector de tema de 3 estados: **Light / Dark / System**.
- Modal interactivo para visualizar, copiar y descargar `README.md`.
- Exportación añadida a **Markdown (`.md`)** junto a TXT y JSON.
- Ampliación de formatos de documento y campo de **Restricciones de formato**.

### v1.0
- Agregada variable **Formato de entrega** (`TXT`, `DOC/DOCX`, `PDF`, `IMAGEN`).
- Enriquecida la variable **Formato de documento** con más opciones profesionales.
- Agregada variable multiselección **Acción requerida** (*Analizar, Sintetizar, Contrastar, Redactar*).
- Agregada variable **Petición de Evidencia o Trazabilidad** (*URLs directas, Etiquetas de certidumbre, Matriz de sesgos/contradicciones, Citas APA/IEEE*).

### v0.0 Beta
- Lanzamiento inicial de **Prompt Studio Pro (Beta v0.0)**.
- Panel lateral dividido en pestañas (*Objetivo*, *Redacción*, *Loop & Detalle*) con vista previa en vivo.
- Directivas anti-robóticas básicas, slider de profundidad y loop interno de autocrítica.
- Exportación e importación en `JSON` y `TXT`.

---

## Despliegue en GitHub Pages

1. Sube `index.html` y `README.md` a la raíz de tu repositorio en GitHub.
2. Ve a **Settings → Pages**.
3. En **Branch**, selecciona `main` y carpeta `/ (root)`, luego pulsa **Save**.
4. Tu instancia estará disponible en `https://<tu-usuario>.github.io/<tu-repositorio>/`.

---

## Licencia

MIT License — Libre para usar, modificar y compartir.