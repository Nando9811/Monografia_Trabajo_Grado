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
├── Anexos.tex              # Documento de anexos, independiente de la monografía
├── Bibliografia.bib        # Referencias citadas (estilo IEEE)
├── BibliografiaRetirada.bib # Referencias retiradas; no se compila
├── capitulos/
│   ├── portada.tex
│   ├── subportada.tex
│   ├── agradecimientos.tex
│   ├── abstract.tex
│   ├── resumen.tex
│   ├── introduccion.tex
│   └── rev_literatura.tex
├── anexos/
│   └── anexoA_mapeo.tex    # Anexo A: protocolo del mapeo sistemático
├── tablas/                 # Una tabla por archivo, incluidas con \input
├── figuras/                # Figuras en TikZ, incluidas con \input
└── imagenes/
    └── LogoUniCauca.png
```

## Compilación

Se recomienda usar `latexmk`, que ejecuta automáticamente `pdflatex` y `bibtex` las veces necesarias:

```bash
latexmk -pdf Monografia.tex
```

Los anexos se compilan por separado y generan `Anexos.pdf`:

```bash
latexmk -pdf Anexos.tex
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
| Capítulo 2 — Revisión de Literatura y Trabajos Relacionados | ✅ Primera versión |
| Capítulo 3 — Diseño y Desarrollo de la Aplicación Móvil | ⏳ Pendiente |
| Capítulo 4 — Implementación | ⏳ Pendiente |
| Capítulo 5 — Validación y Análisis de Resultados | ⏳ Pendiente |
| Conclusiones | ⏳ Pendiente |
| Bibliografía | ✅ Configurada |
| Anexo A — Protocolo del mapeo sistemático (`Anexos.pdf`) | ✅ Primera versión |

> **Extensión objetivo:** entre 90 y 110 páginas. Versión actual: 49 páginas (sin anexos).
>
> **Referencias:** máximo 50 en toda la monografía. Versión actual: 39.

---

## Historial de versiones

### V 0.0.7 — Base psicológica del Capítulo 2 y correcciones

#### Nueva sección 2.1.5 — Enfoque conductual y cognitivo-conductual

- **Condicionamiento operante y refuerzo (Skinner, 1953):** el refuerzo intermitente explica la revisión repetida del celular; la app usa refuerzo positivo y nunca resta puntos.
- **Formación de hábitos (James, 1890; Maltz, 1960; Lally et al., 2010):** James explica el hábito; la cifra de 21 días proviene de Maltz (no de James); la evidencia de Lally muestra una mediana de 66 días (18–254) y que una omisión aislada no interrumpe el hábito. Se usa para justificar las metas graduales y el día de excepción semanal en las rachas.
- **Terapia cognitivo-conductual (Hofmann et al., 2012; Jebanesy y Vasantha, 2024):** la app retoma el registro conductual, la reflexión sobre el propio comportamiento y la aproximación gradual a la desconexión, sin ser una terapia.
- La antigua 2.1.5 pasa a ser **2.1.6 Modelos de diseño persuasivo**; la gamificación (2.1.8) se conecta con el refuerzo de Skinner.
- La tabla de hallazgos → decisiones de diseño gana dos filas (refuerzo positivo y formación de hábitos).

#### Referencias (de 42 a 39)

- Se agregan 5: `Skinner1953`, `James1890`, `Maltz1960`, `Lally2010` y `Hofmann2012`.
- Se retiran 8 por redundancia: `Billieux2015`, `EXELMANS201693`, `ColderCarras2024`, `Schneider2018`, `Brewster1993`, `Deterding2011`, `Hiniker2016` (MyTime) y `AiniBukhoriBakar2021`. Pasan a `BibliografiaRetirada.bib`.
- La tabla de trabajos relacionados pasa de 18 a 16 trabajos.
- **Enlaces:** se corrige el de Yildirim y Correia (2015), que apuntaba a otro artículo (PII correcto: S0747563215001806), y todas las referencias tienen ahora su enlace (las que no lo tenían usan `https://doi.org/<DOI>`).

#### Correcciones pendientes del Capítulo 2

- **E1:** se cita con su título real, *A Nudge-Based Intervention to Reduce Problematic Smartphone Use* (en el texto, en las tablas y en el anexo).
- **Selección de 24 a 12 estudios:** se justifica como selección intencionada según su utilidad para el diseño, con cuatro criterios (C1–C4), y se reconoce como limitación. En el Anexo A cada referencia no analizada indica su criterio.
- **Bloqueo:** se aclara que la app no bloquea el dispositivo; solo informa al usuario e invita a hacer una pausa.
- **Numeración:** tablas y figuras se numeran por capítulo (Tabla 2.1, Figura 2.1).
- **Término:** el nivel más alto del NMP-Q es «grave» en todo el documento.
- **Duración del uso de la app:** como aún no está definido cuánto tiempo se usará la app para recoger datos, se retiran las frases que daban por hecho un periodo fijo (introducción, fases 5 y 6 de la metodología, y sección 2.1.5). Ahora se indica que la duración se establecerá en la etapa de validación, y la sección 2.1.5 ya no toma las tres semanas como referencia para el proyecto.

### V 0.0.6 — Depuración de referencias y anexos independientes

#### Referencias (de 65 a 42 citadas)

- Se fija un **máximo de 50 referencias** para toda la monografía; se dejan 42 para tener margen en los capítulos 3 a 5.
- Se retiran 23 citas de menor aporte o redundantes: `MontagWalla2016`, `Lemola2015`, `ELHAI2020105962`, `LEPP2014343`, `Silver2019`, `ijerph17020580`, `Ali31122024`, `Aslani2025`, `King2013`, `RoqueHernandez2022`, `Kheirinejad2023`, `Ru2025`, `VandenAbeele2021`, `Hoggan2008`, `Pielot2014`, `Hamari2014`, `KoYangLee2015` (NUGU), `FoulonneauCalvaryVillain2016` (TILT), `LoechtefeldBoehmerGanev2013` (AppDetox) y los sitios web de Forest, Bienestar digital, Tiempo de uso y one sec.
- Los sitios web de las aplicaciones comerciales pasan a **notas al pie**, que no cuentan como referencias.
- La tabla de trabajos relacionados pasa de 21 a 18 trabajos (se quitan NUGU, TILT y AppDetox).
- `Bibliografia.bib` queda solo con las 42 referencias citadas; las 27 entradas que no se citan (incluidas las que venían del anteproyecto) se mueven a `BibliografiaRetirada.bib`.

#### Anexos como documento independiente

- Se crea `Anexos.tex`, que genera `Anexos.pdf` con portada, índice y su propia lista de referencias.
- El Anexo A se mueve a `anexos/anexoA_mapeo.tex`; sus tablas siguen en `tablas/`.
- `Monografia.tex` ya no incluye anexos, y el capítulo 2 remite al «Anexo A, documento de anexos».

### V 0.0.5 — Redacción del Capítulo 2: Revisión de Literatura

#### Capítulo 2 (≈ 24 páginas)

- **2.1 Marco teórico:** uso problemático del smartphone, nomofobia, medición con el NMP-Q, bienestar digital y autorregulación, modelos de cambio de comportamiento (Fogg, *nudges*, *mindfulness*), retroalimentación háptica y sonora, y gamificación.
- **2.2 Metodología de la revisión:** objetivo y preguntas del mapeo (RQG, RQ1–RQ3), fuentes y resultado de la selección (44 candidatas → 24 incluidas → 12 estudios primarios E1–E12).
- **2.3 Trabajos relacionados:** agrupados en intervenciones psicoeducativas, monitoreo y autorregulación, persuasión y *nudges*, *mindfulness*, gamificación y contexto educativo.
- **2.4 Aplicaciones comerciales:** Forest, Bienestar digital (Android), Tiempo de uso (iOS), one sec y Flipd.
- **2.5 Análisis de resultados del mapeo:** respuesta a RQ1, RQ2 y RQ3 y patrón funcional de intervención.
- **2.6 Brecha identificada y aporte del proyecto:** relación entre los hallazgos y las decisiones de diseño.

#### Tablas y figuras nuevas

| Archivo | Contenido |
| :--- | :--- |
| `tablas/tablaDimensionesNMPQ.tex` | Dimensiones y niveles del NMP-Q |
| `tablas/tablaTrabajosRelacionados.tex` | Resumen de los trabajos relacionados (amplía la tabla del anteproyecto con E1–E12) |
| `tablas/tablaAppsComerciales.tex` | Comparación de funcionalidades de las aplicaciones comerciales |
| `tablas/tablaCategoriasMapeo.tex` | Categorías de intervención del mapeo |
| `tablas/tablaFrecuenciaMapeo.tex` | Presencia relativa de estrategias y funcionalidades |
| `tablas/tablaHallazgosDiseno.tex` | Hallazgos de la revisión → decisiones de diseño |
| `tablas/tablaArticulosCandidatos.tex` | Las 44 referencias candidatas y su decisión (Anexo A) |
| `tablas/tablaExtraccionEstudios.tex` | Ficha de extracción de E1–E12 (Anexo A) |
| `figuras/flujoSeleccionMapeo.tex` | Diagrama del proceso de selección de estudios |
| `figuras/patronIntervencion.tex` | Patrón funcional de intervención en cinco etapas |

#### Anexos

- Se crea el **Anexo A — Protocolo del mapeo sistemático** (`capitulos/anexos.tex`): fuentes y palabras clave, criterios de selección, preguntas de extracción, lista de referencias candidatas y ficha de extracción.
- Los anexos se ubican después de la bibliografía y se nombran «Anexo» en lugar de «Apéndice».

#### Bibliografía

- Se agregan **38 referencias** (69 en total), verificadas con su DOI: estudios E1–E12, fuentes del marco teórico y sitios oficiales de las aplicaciones comerciales.

#### Ajustes en `Monografia.tex`

- Se cargan las bibliotecas de TikZ `positioning` y `arrows.meta` para las figuras.
- Se define el tipo de columna `L{ancho}` (texto alineado a la izquierda) para evitar avisos `Underfull` en tablas con columnas angostas.
- Se agrega `\appendix` con el archivo de anexos.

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
