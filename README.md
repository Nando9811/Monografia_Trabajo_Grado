# Monografía — Trabajo de Grado

Código fuente en **LaTeX** de la monografía del trabajo de grado sobre una aplicación móvil con retroalimentación háptica y sonora orientada a la reducción de la nomofobia en jóvenes adultos.

---

## Contenido

- [Estructura del proyecto](#estructura-del-proyecto)
- [Compilación](#compilación)
- [Estado del documento](#estado-del-documento)
- [Historial de versiones](#historial-de-versiones)

---

## Estructura del proyecto

```text
Monografia/
├── Monografia.tex          # Documento principal (preámbulo y orden de capítulos)
├── Bibliografia.bib        # Referencias en formato BibTeX (estilo IEEE)
├── capitulos/
│   ├── portada.tex
│   ├── subportada.tex
│   ├── agradecimientos.tex
│   ├── abstract.tex
│   ├── resumen.tex
│   ├── introduccion.tex
│   └── rev_literatura.tex
└── imagenes/
    └── LogoUniCauca.png
```

## Compilación

Se recomienda usar `latexmk`, que ejecuta automáticamente `pdflatex` y `bibtex` las veces necesarias:

```bash
latexmk -pdf Monografia.tex
```

Para eliminar los archivos auxiliares:

```bash
latexmk -c
```

## Estado del documento

| Sección | Estado |
| :--- | :---: |
| Portada y subportada | ✅ Completo |
| Agradecimientos, Abstract y Resumen | ⏳ Pendiente |
| Capítulo 1 — Introducción | ✅ Completo |
| Capítulo 2 — Revisión de Literatura y Trabajos Relacionados | ⏳ Pendiente |
| Capítulo 3 — Diseño y Desarrollo de la Aplicación Móvil | ⏳ Pendiente |
| Capítulo 4 — Implementación | ⏳ Pendiente |
| Capítulo 5 — Validación y Análisis de Resultados | ⏳ Pendiente |
| Conclusiones | ⏳ Pendiente |
| Bibliografía | ✅ Configurada |

---

## Historial de versiones

### V 0.0.4 — Revisión del Capítulo 1 y ajustes de estructura

#### Estructura del documento

- Las **Conclusiones** dejan de ser un capítulo numerado; se presentan como sección sin número (`\chapter*`) e incluida en el índice.
- Se agrega la **Bibliografía** al índice general.
- Las páginas preliminares (portada, subportada, agradecimientos, abstract, resumen e índice) se numeran en **romanos**; la numeración arábiga inicia en la Introducción.
- Se renombra la etiqueta del Capítulo 3 de `cap:diseño_desarrollo` a `cap:diseno_desarrollo` (sin caracteres especiales).

#### Corrección de advertencias de compilación

- Se ajusta `\headheight` a `14.5pt`, eliminando las advertencias de `fancyhdr`.
- Se corrige el identificador de página duplicado (`page.1`) generado por la portada y la subportada.
- Se eliminan los saltos de línea `\\` en la metodología, que generaban advertencias `Underfull \hbox`.
- Se elimina la redefinición de la tabla de contenido dentro del capítulo (ya definida en el preámbulo).

#### Capítulo 1 — Introducción

**Citas y fuentes**

- La prevalencia de nomofobia (30 %–50 %) se atribuye únicamente a `LeonMejia2021`.
- `Hampton2025` se usa solo para respaldar la respuesta del usuario ante las vibraciones; el vacío de soluciones se remite a la revisión de literatura (Capítulo 2).
- Se corrige la descripción de `Lemola2015` (no usa mediciones objetivas).
- «Investigaciones recientes» pasa a «Investigaciones previas» para `Andrews2015`.
- Las citas múltiples se unifican en un solo `\cite{A, B}`.

**Redacción**

- Se corrige la errata «a\cite» y la frase incompleta sobre la calidad de vida.
- Se unifica en un solo párrafo la relación entre uso nocturno y sueño, que estaba repetida.
- Se elimina la metáfora de la «telaraña invisible» y se ajustan afirmaciones fuertes («innovadora», «confirman», «salud mental»).
- El párrafo inicial del capítulo ahora menciona la pregunta de investigación y los aportes.
- La estructura del documento indica **cinco capítulos** y menciona las conclusiones.
- Se elimina el comentario pendiente `¡IMPORTANTE LLENAR!`.

**Metodología**

- Se unen las fases «Desarrollo iterativo» e «Implementación» en **Desarrollo e implementación iterativa** (la metodología pasa de 9 a 8 fases).
- Se diferencian las dos aplicaciones del NMP-Q:
  - **Fase 1:** caracterización diagnóstica de una muestra amplia de jóvenes adultos.
  - **Fase 6:** pre-test y post-test aplicados desde la App a los usuarios de la intervención.
- Se precisa que el enfoque es la *reducción* de la nomofobia en *jóvenes adultos*.

**Gamificación** (sin modificar los objetivos)

- Se menciona en el planteamiento del problema como apoyo a la motivación y la adherencia.
- Se incluye como requisito en la fase de definición de requisitos.
- Se agrega un párrafo en los aportes que describe la estrategia: avatar con estado de ánimo, puntos e insignias, personalización, desbloqueo de avatares y dificultad semanal progresiva.

### V 0.0.3 — Correcciones al Capítulo 1: Introducción

- Correcciones mínimas de sintaxis.

### V 0.0.2 — Adición del Capítulo 1: Introducción

- Se añade el **Capítulo 1: Introducción**.
- Se añade la bibliografía, basada en el anteproyecto.
- Corrección de algunas partes del documento.

### V 0.0.1 — Base de la monografía

- Se crean la mayoría de archivos y contenidos de la monografía.
- Se añaden la portada y la subportada.
