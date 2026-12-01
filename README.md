# Seattle Building Energy Forecast

**English** · [Español](#es)

Annual energy use intensity of Seattle buildings. Applied project for EYP3407 Applied Topics in Statistics (statistical learning), Pontificia Universidad Católica de Chile, second semester 2026, case 04.

**Team:** Juan Pablo Cuevas, Cristóbal Honorato, Michelle Houngbo, Maximiliano León. Originally developed in the team repository [JuanPabloCuevas/Proyecto-EYP3407-Grupo-4](https://github.com/JuanPabloCuevas/Proyecto-EYP3407-Grupo-4).

How well can the annual energy use intensity (EUI, kBtu/ft²) of a known building be forecast using only the information available two years earlier? We compared a lasso, a GAM and a random forest against a persistence baseline (the building's EUI in year t − 2), using time-based validation windows for 2019, 2020 and 2021 and a single held-out test on 2023 and 2024. The report is in `informe.pdf` (in Spanish), and its executable source is `informe.Rmd`.

## How to run

From the repository root, with the data in `datos/`:

```
Rscript --vanilla analisis.R
```

That single command reads the data, builds the analysis dataset and the splits, fits and evaluates the models, writes tables, predictions and figures to `resultados/`, and renders `informe.pdf` from `informe.Rmd`. There are no manual steps. In the recorded run below it took 4.2 minutes.

To regenerate only the report after a full run, without refitting the models:

```
Rscript --vanilla R/05_informe.R
```

## Environment

Tested with:

- R 4.3.3 on Ubuntu 24.04.5 LTS, 4 cores; the models use one core.
- R packages: dplyr 1.1.4, glmnet 4.1-8, mgcv 1.9-1, ranger 0.16.0, rmarkdown 2.25 and knitr 1.45. The full list is in `resultados/sessionInfo.txt`.
- pandoc 3.1.3 and TeX Live 2023 (pdflatex).

Minimum requirements: R 4.1 or later (the code uses the `|>` operator; on Windows, R 4.2 or later is recommended because it works in UTF-8) and dplyr 1.1.0 or later. `analisis.R` checks at startup that the packages and pandoc are available, and stops with a message if anything is missing.

Installing the R packages:

```r
install.packages(c("dplyr", "glmnet", "mgcv", "ranger", "rmarkdown", "knitr"))
```

- **pandoc 2.0 or later:** ships with RStudio and with Quarto. If you run from a terminal without them, install it from <https://pandoc.org/installing.html> or point the `RSTUDIO_PANDOC` environment variable to its folder.
- **LaTeX, for the PDF:** the simplest option is TinyTeX, with `install.packages("tinytex")` and then `tinytex::install_tinytex()`; with TinyTeX, missing LaTeX packages are installed automatically when compiling. On Ubuntu or Debian, `sudo apt install texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended texlive-lang-spanish lmodern` also works. Without LaTeX, the report is rendered as HTML and the run says so.

## Data

- **File:** `caso04_seattle_edificios.zip`, a copy prepared for the course on 12 October 2026. It contains `datos.csv` (34,699 building–year records from 2015 to 2024, 46 columns), `diccionario.csv` (data dictionary) and `LEEME.txt` (readme).
- **Source:** City of Seattle, Office of Sustainability and Environment, *Building Energy Benchmarking Data, 2015-Present* (*Seattle Building Energy Benchmarking* program), Seattle open data portal (data.seattle.gov), dataset `teqw-tu6e`. `datos/LEEME.txt` records the portal API query used to prepare the copy.
- **How to get it:** the `caso04_seattle_edificios.zip` package is downloaded from the course's Canvas site (case 04 materials). Its three files, unedited, are already in `datos/` in this repository (https://github.com/Maximiliano-Leon/seattle-building-energy-forecast/tree/main/datos), so cloning the repository is enough and nothing else needs to be downloaded. If you start from the original .zip, unzip it into `datos/`, where the three files end up with no subfolders:

  ```
  unzip caso04_seattle_edificios.zip -d datos/
  ```

- **Preserved copy:** `datos/` contains the unedited copy used during development (12 MB). md5 checksums to verify it:

  | File | md5 |
  |---|---|
  | `caso04_seattle_edificios.zip` | `2e3b55048c45e614c42b93ba0371ee05` |
  | `datos/datos.csv` | `bc623281c6ad5a50017d5f0d8e2a3b1a` |
  | `datos/diccionario.csv` | `85278960e492d18f1f80214d6bdbf8ab` |
  | `datos/LEEME.txt` | `9f3665ec76174e8e955d1cc177d659bd` |

- **Reuse terms:** public domain. The dataset's metadata on the portal (<https://data.seattle.gov/api/views/teqw-tu6e.json>, the same query recorded in `LEEME.txt`) state `"licenseId" : "PUBLIC_DOMAIN"` and attribute the data to the Office of Sustainability and Environment; they were checked on 9 November 2026. That is why `datos/` can be published in the repository, crediting that office.

## Structure

```
README.md              this file
analisis.R             entry point
R/01_base.R            analysis dataset, recording-error rule, windows and baseline
R/02_modelos.R         lasso, GAM and forest on the development windows; tuning and selection
R/03_prueba.R          final fit and single evaluation on 2023-2024, with building resampling
R/04_diagnostico.R     error analysis (type, use, size, history, extremes), sensitivity analyses S1 and S2,
                       rule check, figures 3 and 4
R/05_informe.R         figures 1 and 2; audits of columns, floor areas, identifiers, joins and
                       categories; description of the response; run time and report
informe.Rmd            executable source of the report
plantilla/             adapted UC report template (style.cls, pandoc template and logos)
informe.pdf            rendered report (in Spanish)
CONGELADO.md           decisions frozen before opening the test set, and change log
verificacion/fuga.R    information-leakage test (optional; analisis.R does not run it)
datos/                 files from the case package
resultados/            tables, predictions and figures (regenerated on each run)
presentacion.pdf       presentation slides, laid out in Canva with numbers and figures from resultados/
```

## Reproducibility controls

- **Seeds:** 3407 in `analisis.R`, in each forest (`seed = 3407`), in the building resampling (2,000 replicates) and in the sample for sensitivity analysis S2. The leakage test uses 99 to perturb the data.
- **Splits:** the rules are in `R/01_base.R` and `R/02_modelos.R`. The development windows train on targets up to t − 2 and validate on 2019, 2020 and 2021; the final fit uses the 2017–2021 targets and is evaluated only once, on 2023 and 2024.
- **Predictions:** `resultados/predicciones_desarrollo.csv` (baseline), `resultados/predicciones_elegidas.csv` (the configuration chosen for each model family during development) and `resultados/predicciones_prueba.csv`. All metrics can be recomputed from them.
- **Locale:** `analisis.R` sets `LC_COLLATE = C`, because the alphabetical order of the categories determines the lasso's reference category.
- **Freezing:** `CONGELADO.md` records, with dates and md5 checksums of the code, the decisions made before opening the test set and every later change.

## Run from a clean copy

- **Date:** 9 November 2026, 02:38 UTC.
- **Copy:** a new folder with `analisis.R`, `R/`, `informe.Rmd`, `CONGELADO.md`, `README.md`, `.gitignore` and `verificacion/fuga.R`, plus `datos/` freshly unzipped from `caso04_seattle_edificios.zip` (md5 checksums match the table above). It did not contain `resultados/` or `informe.pdf`.
- **Environment:** R 4.3.3 on Ubuntu 24.04.5 LTS, 4 cores, with the packages already installed. This is the same machine the analysis was developed on, not a different computer.
- **Command:** `Rscript --vanilla analisis.R`
- **Result:** finished with no errors or warnings in 4.2 minutes and produced `informe.pdf` (19 pages) and 75 files in `resultados/`. Compared with the previous run, on 8 November, 68 of its 71 files were byte-for-byte identical, including all tables and predictions; Figure 4 changed (it was made smaller), as did the seconds in `tiempos_busqueda.csv` and `tiempo_ejecucion.csv`. The four new files are `diag_prueba_uso.csv`, `auditoria_complementaria.csv`, `uniones.csv` and `categorias_entrenamiento_final.csv`.
- **Leakage test:** `Rscript --vanilla verificacion/fuga.R` in the same copy, on 9 November 2026 at 02:44 UTC; it took 10.9 minutes. After perturbing the EUI and building uses for the years after each cutoff, the predictions of the 35 configurations and of the baseline in 2019–2021, and those of the five procedures in 2023–2024, were identical; the ones that did use perturbed years changed. Details are in `verificacion/resultado_fuga.txt`.
- **Team run on another computer (assignment brief, section 6.3):** 9 November 2026, 16:15–16:25 (Chile time), by Juan Pablo Cuevas.
  - *Environment:* Windows 11 x64 (build 26200), 12 cores; R 4.5.3 with dplyr 1.2.1, glmnet 5.2, mgcv 1.9-5, ranger 0.18.0, rmarkdown 2.32 and knitr 1.52; pandoc 3.13 and TinyTeX (TeX Live 2025). Packages were installed with `install.packages()` and pandoc with `winget`.
  - *Copy:* a new folder outside the repository with `analisis.R`, `R/`, `informe.Rmd`, `CONGELADO.md`, `README.md`, `.gitignore`, `verificacion/` and `datos/` (md5 of `datos.csv` matching the table above), without `resultados/` or `informe.pdf`.
  - *Command:* `Rscript --vanilla analisis.R`
  - *Result:* finished with no errors or warnings in 9.8 minutes and produced `informe.pdf` and `resultados/`. Compared with the repository's results, the baseline, the lasso (coefficients, metrics and predictions) and the forest were identical; the GAM differs by at most 2.3 × 10⁻¹⁰ kBtu/ft², attributable to the mgcv version. No number in the report changes.

## Contributions

- **Maximiliano León.** I coordinated and developed, with AI assistance, the final analysis that was submitted: the code for every stage (audit, analysis dataset, time-based validation, models, test and sensitivity analyses), the log of frozen decisions and the report. I defined the requirements from the assignment brief and the rubric, and reviewed and approved each stage. I compared the final version with Cristóbal's and Juan Pablo's progress to decide what to incorporate. I compiled the report, checked the presentation against it and prepared the repository.
- **Juan Pablo Cuevas.** I created the repository. I developed, with AI assistance, a parallel and independent analysis, with a decision log grounded in the course sessions: reading and sealing the test set, audit and descriptive analysis, analysis dataset with time windows, and comparison of lasso/ridge, GAM and forest. I presented it to the team in an internal procedure-review report. With that analysis I cross-checked the final version: it replicates the sample construction, the recording-error rule and the development conclusion, and quantifies the effect of those errors on the MAE and on the one-standard-error rule. I helped write the final report, ran the reproduction test on another computer (Windows 11) and prepared the presentation.
- **Cristóbal Honorato.** I carried out the initial audit and preparation of the data: selection of the 19 variables, analysis of missing data and of recording errors in the response, and description of the sample. I also proposed the analysis dataset with predictors lagged to t − 2 and the time-based validation splits, which served as input and as a cross-check for the final version.
- **Michelle Houngbo.** I reviewed and validated the sensitivity analyses, and helped write the report and create the presentation.

## AI use statement

Each team member states the tool, dates, purpose, parts affected and checks performed (assignment brief, section 6.4).

**Maximiliano León**

- **Tool:** Claude (Anthropic), Claude Opus 5.5 and Fable 5.2 models, 6–11 November 2026.
- **Purpose and parts affected:** writing and debugging the code for the final analysis (`analisis.R` and `R/01`–`05`), checking the validation design and the models against the assignment brief and the rubric, and reviewing compliance with the brief, the group's changes and the presentation. It affects all of the code, the results it produces and the text of the report.
- **Checks:** I reviewed and approved each section before moving on to the next. The analysis was run in full from a clean copy with identical results, was reproduced on another computer (identical up to machine rounding) and passed the leakage test. The report computes its numbers from `resultados/` and, when compiled, checks 50 statements in the text against the results. References were checked one by one. No personal data was uploaded; the data are public.

**Juan Pablo Cuevas**

- **Tool:** Claude (Anthropic), Claude Opus 5.5 model, 7–10 November 2026.
- **Purpose and parts affected:** programming and debugging the parallel analysis (not included in the final code), writing the decision log and the internal review report, comparing that analysis with the final report, guiding the reproduction test on Windows, and helping write the final report and design the presentation. In the submission, it affects the record of that test in this file, the sections of the report I contributed to and the slides.
- **Checks:** each decision was checked against the course sessions before implementing it. The parallel analysis was run in full and reached the same counts as the final one (24,654 target rows, 16,657 for development, 7,399 for testing) and the same 9 recording errors. In the reproduction test, 23 result files were compared with those in the repository: they match, except for differences of 10⁻¹⁰ in the GAM. The numbers in the presentation come from `resultados/`. No personal data was uploaded; the data are public.

**Cristóbal Honorato**

- **Tool:** Claude (Anthropic), Claude Opus 5.5 model, 6–10 November 2026.
- **Purpose and parts affected:** understanding the assignment brief and the time-based validation design; proposing R code for the data audit, the handling of missing values and recording errors, the construction of the analysis dataset with a t − 2 lag, and the time-based splits.
- **Checks:** each decision was checked against the brief and the course sessions (S02, S03, S12, S23–S25). The code was run in R and its output matched independent calculations (34,699 records, 3,823 buildings, 0 duplicates, 1,414 missing responses, sample construction table), and the two-year gap was verified in every split. During the process, a use of test values in a descriptive analysis was detected and corrected. No personal data was uploaded; the data are public.

**Michelle Houngbo**

- **Tool:** ChatGPT (OpenAI), GPT-6 Luna model, 6–10 November 2026.
- **Purpose and parts affected:** initial explanations and summaries to guide the preparation of the report's appendix. It was not used to generate code or results.
- **Checks:** I checked the explanations against the course sessions and the brief before using them. The text and tables in the appendix come from `resultados/`, and I checked them against those files. No personal data was uploaded; the data are public.

---

<a id="es"></a>

# Intensidad energética anual de edificios de Seattle

[English](#seattle-building-energy-forecast) · **Español**

EYP3407 Tópicos Aplicados en Estadística · Segundo semestre 2026 · Proyecto aplicado, caso 04.

**Integrantes:** Juan Pablo Cuevas, Cristóbal Honorato, Michelle Houngbo, Maximiliano León. Desarrollado originalmente en el repositorio del equipo [JuanPabloCuevas/Proyecto-EYP3407-Grupo-4](https://github.com/JuanPabloCuevas/Proyecto-EYP3407-Grupo-4).

¿Qué tan bien se anticipa la intensidad energética anual (EUI, kBtu/pie²) de un edificio conocido con la información disponible hasta dos años antes? Comparamos un lasso, un GAM y un bosque aleatorio con la persistencia de la EUI de a − 2, en ventanas temporales que validan 2019, 2020 y 2021, y en una prueba única en 2023 y 2024. El informe está en `informe.pdf`, y su fuente ejecutable, en `informe.Rmd`.

## Ejecución

Desde la raíz del repositorio, con los datos en `datos/`:

```
Rscript --vanilla analisis.R
```

Ese único comando lee los datos, construye la base analítica y las particiones, ajusta y evalúa los modelos, escribe tablas, predicciones y figuras en `resultados/` y genera `informe.pdf` desde `informe.Rmd`. No hay pasos manuales. En la prueba registrada abajo tardó 4,2 minutos.

Para regenerar solo el informe después de una corrida completa, sin reajustar modelos:

```
Rscript --vanilla R/05_informe.R
```

## Entorno

Versión probada:

- R 4.3.3 en Ubuntu 24.04.5 LTS, con 4 núcleos; los modelos usan un núcleo.
- Paquetes de R: dplyr 1.1.4, glmnet 4.1-8, mgcv 1.9-1, ranger 0.16.0, rmarkdown 2.25 y knitr 1.45. La lista completa queda en `resultados/sessionInfo.txt`.
- pandoc 3.1.3 y TeX Live 2023 (pdflatex).

Requisitos mínimos: R 4.1 o posterior (el código usa el operador `|>`; en Windows conviene R 4.2 o posterior, que trabaja en UTF-8) y dplyr 1.1.0 o posterior. `analisis.R` comprueba al inicio que estén los paquetes y pandoc, y se detiene con un mensaje si falta algo.

Instalación de los paquetes de R:

```r
install.packages(c("dplyr", "glmnet", "mgcv", "ranger", "rmarkdown", "knitr"))
```

- **pandoc 2.0 o posterior:** viene con RStudio y con Quarto. Si se ejecuta desde una terminal sin ellos, instálelo desde <https://pandoc.org/installing.html> o indique su carpeta en la variable de entorno `RSTUDIO_PANDOC`.
- **LaTeX, para el PDF:** lo más simple es TinyTeX, con `install.packages("tinytex")` y luego `tinytex::install_tinytex()`; con TinyTeX, los paquetes de LaTeX que falten se instalan solos al compilar. En Ubuntu o Debian también sirve `sudo apt install texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended texlive-lang-spanish lmodern`. Sin LaTeX, el informe se genera en HTML y la ejecución lo avisa.

## Datos

- **Archivo:** `caso04_seattle_edificios.zip`, copia preparada para el curso el 12 de octubre de 2026. Contiene `datos.csv` (34 699 registros edificio–año de 2015 a 2024, 46 columnas), `diccionario.csv` y `LEEME.txt`.
- **Fuente:** City of Seattle, Office of Sustainability and Environment, *Building Energy Benchmarking Data, 2015-Present* (programa *Seattle Building Energy Benchmarking*), portal de datos abiertos de Seattle (data.seattle.gov), conjunto `teqw-tu6e`. `datos/LEEME.txt` registra la consulta a la API del portal con que se preparó la copia.
- **Cómo obtenerlo:** el paquete `caso04_seattle_edificios.zip` se descarga desde el Canvas del curso (material del caso 04). Sus tres archivos, sin editar, ya están en `datos/` de este repositorio (https://github.com/Maximiliano-Leon/seattle-building-energy-forecast/tree/main/datos), por lo que al clonar el repositorio o descomprimir la copia de entrega no hace falta descargar nada más. Si se parte del .zip original, se descomprime en `datos/`, donde quedan los tres archivos sin subcarpetas:

  ```
  unzip caso04_seattle_edificios.zip -d datos/
  ```

- **Copia conservada:** `datos/` contiene la copia usada durante el desarrollo, sin editar (12 MB). Huellas md5 para comprobarla:

  | Archivo | md5 |
  |---|---|
  | `caso04_seattle_edificios.zip` | `2e3b55048c45e614c42b93ba0371ee05` |
  | `datos/datos.csv` | `bc623281c6ad5a50017d5f0d8e2a3b1a` |
  | `datos/diccionario.csv` | `85278960e492d18f1f80214d6bdbf8ab` |
  | `datos/LEEME.txt` | `9f3665ec76174e8e955d1cc177d659bd` |

- **Condiciones de reutilización:** dominio público. Los metadatos del conjunto en el portal (<https://data.seattle.gov/api/views/teqw-tu6e.json>, la misma consulta que registra `LEEME.txt`) indican `"licenseId" : "PUBLIC_DOMAIN"` y atribuyen los datos a la Office of Sustainability and Environment; se consultaron el 9 de noviembre de 2026. Por eso `datos/` puede publicarse en el repositorio, citando a esa oficina.

## Estructura

```
README.md              este archivo
analisis.R             punto de entrada
R/01_base.R            base analítica, regla de errores de registro, ventanas y referencia
R/02_modelos.R         lasso, GAM y bosque en las ventanas de desarrollo; búsqueda y selección
R/03_prueba.R          ajuste final y evaluación única en 2023-2024, con remuestreo de edificios
R/04_diagnostico.R     análisis de errores (tipo, uso, tamaño, historia, extremos), sensibilidades S1 y S2,
                       control de la regla, figuras 3 y 4
R/05_informe.R         figuras 1 y 2; auditorías de columnas, superficies, identificadores, uniones y
                       categorías; descripción de la respuesta; tiempo de ejecución e informe
informe.Rmd            fuente ejecutable del informe
plantilla/              plantilla de informes UC adaptada (style.cls, plantilla de pandoc y logos)
informe.pdf            informe generado
CONGELADO.md           decisiones congeladas antes de abrir la prueba y registro de cambios
verificacion/fuga.R    prueba de fuga de información (opcional; analisis.R no la ejecuta)
datos/                 archivos del paquete del caso
resultados/            tablas, predicciones y figuras (se regeneran)
presentacion.pdf       diapositivas de la presentación, diagramadas en Canva con cifras y figuras de resultados/
```

## Control de ejecución

- **Semillas:** 3407 en `analisis.R`, en cada bosque (`seed = 3407`), en el remuestreo de edificios (2000 réplicas) y en la muestra de la sensibilidad S2. La prueba de fuga usa 99 para alterar los datos.
- **Particiones:** las reglas están en `R/01_base.R` y `R/02_modelos.R`. Las ventanas de desarrollo entrenan con objetivos hasta a − 2 y validan 2019, 2020 y 2021; el ajuste final usa los objetivos 2017-2021 y se evalúa una sola vez en 2023 y 2024.
- **Predicciones:** `resultados/predicciones_desarrollo.csv` (referencia), `resultados/predicciones_elegidas.csv` (configuración elegida de cada familia en desarrollo) y `resultados/predicciones_prueba.csv`. Con ellas se recalculan todas las métricas.
- **Idioma del equipo:** `analisis.R` fija `LC_COLLATE = C`, porque el orden alfabético de las categorías define la categoría base del lasso.
- **Congelamiento:** `CONGELADO.md` registra, con fecha y huellas md5 del código, las decisiones tomadas antes de abrir la prueba y cada cambio posterior.

## Prueba desde una copia limpia

- **Fecha:** 9 de noviembre de 2026, 02:38 UTC.
- **Copia:** una carpeta nueva con `analisis.R`, `R/`, `informe.Rmd`, `CONGELADO.md`, `README.md`, `.gitignore` y `verificacion/fuga.R`, más `datos/` recién descomprimido de `caso04_seattle_edificios.zip` (las huellas md5 coinciden con la tabla de arriba). No contenía `resultados/` ni `informe.pdf`.
- **Entorno:** R 4.3.3 en Ubuntu 24.04.5 LTS, 4 núcleos, con los paquetes ya instalados. Es el mismo equipo en que se desarrolló el análisis, no un computador distinto.
- **Comando:** `Rscript --vanilla analisis.R`
- **Resultado:** terminó sin errores ni advertencias en 4,2 minutos y generó `informe.pdf` (19 páginas) y 75 archivos en `resultados/`. Frente a la corrida anterior, del 8 de noviembre, 68 de sus 71 archivos quedaron idénticos byte a byte, entre ellos todas las tablas y predicciones; cambiaron la Figura 4, que se achicó, y los segundos de `tiempos_busqueda.csv` y `tiempo_ejecucion.csv`. Los cuatro archivos nuevos son `diag_prueba_uso.csv`, `auditoria_complementaria.csv`, `uniones.csv` y `categorias_entrenamiento_final.csv`.
- **Prueba de fuga:** `Rscript --vanilla verificacion/fuga.R` en la misma copia, el 9 de noviembre de 2026 a las 02:44 UTC; tardó 10,9 minutos. Al alterar la EUI y los usos de los años posteriores a cada corte, las predicciones de las 35 configuraciones y de la referencia en 2019–2021, y las de los cinco procedimientos en 2023–2024, quedaron idénticas; las que sí usaban años alterados cambiaron. El detalle queda en `verificacion/resultado_fuga.txt`.
- **Prueba del equipo en otro computador (enunciado 6.3):** 9 de noviembre de 2026, 16:15–16:25 (hora de Chile), por Juan Pablo Cuevas.
  - *Entorno:* Windows 11 x64 (build 26200), 12 núcleos; R 4.5.3 con dplyr 1.2.1, glmnet 5.2, mgcv 1.9-5, ranger 0.18.0, rmarkdown 2.32 y knitr 1.52; pandoc 3.13 y TinyTeX (TeX Live 2025). Los paquetes se instalaron con `install.packages()` y pandoc con `winget`.
  - *Copia:* carpeta nueva fuera del repositorio con `analisis.R`, `R/`, `informe.Rmd`, `CONGELADO.md`, `README.md`, `.gitignore`, `verificacion/` y `datos/` (md5 de `datos.csv` igual al de la tabla de arriba), sin `resultados/` ni `informe.pdf`.
  - *Comando:* `Rscript --vanilla analisis.R`
  - *Resultado:* terminó sin errores ni advertencias en 9,8 minutos y generó `informe.pdf` y `resultados/`. Frente a los resultados del repositorio, la referencia, el lasso (coeficientes, métricas y predicciones) y el bosque salieron idénticos; el GAM difiere como máximo en 2,3 × 10⁻¹⁰ kBtu/pie², atribuible a la versión de mgcv. Ninguna cifra del informe cambia.

## Contribuciones

- **Maximiliano León.** Coordiné y desarrollé con apoyo de IA el análisis final que se entrega: el código de todas las etapas (auditoría, base analítica, validación temporal, modelos, prueba y sensibilidades), el registro de decisiones congeladas y el informe. Definí los requisitos a partir del enunciado y la rúbrica, revisé y aprobé cada etapa. Contrasté la versión final con los avances de Cristóbal y Juan Pablo para decidir qué incorporar. Compilé el informe, revisé la presentación contra él y preparé el repositorio.
- **Juan Pablo Cuevas.** Creé el repositorio. Desarrollé con apoyo de IA un análisis paralelo e independiente, con un registro de decisiones fundamentado en las sesiones del curso: lectura y sellado de la prueba, auditoría y análisis descriptivo, base analítica con ventanas temporales, y comparación de lasso/ridge, GAM y bosque. Lo presenté al equipo en un informe interno de revisión del procedimiento. Con ese análisis contrasté la versión final: replica la construcción de la muestra, la regla de errores de registro y la conclusión de desarrollo, y cuantifica el efecto de esos errores sobre el MAE y la regla de un error estándar. Colaboré en la redacción del informe final, realicé la prueba de reproducción en otro computador (Windows 11) y elaboré la presentación.
- **Cristóbal Honorato.** Realicé la auditoría y preparación inicial de los datos: selección de las 19 variables, análisis de datos faltantes y de errores de registro en la respuesta, y descripción de la muestra. Además, propuse la base analítica con predictores desfasados a a − 2 y las particiones temporales de validación, que sirvieron de insumo y contraste para la versión final.
- **Michelle Houngbo.** Revisé y validé las sensibilidades del análisis, colaboré en la redacción del informe y en la creación de la presentación.

## Declaración de uso de IA

Cada integrante declara la herramienta, las fechas, el propósito, las partes afectadas y las comprobaciones realizadas (enunciado 6.4).

**Maximiliano León**

- **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5 y Fable 5.2, del 6 al 11 de noviembre de 2026.
- **Propósito y partes afectadas:** escribir y depurar el código del análisis final (`analisis.R` y `R/01`–`05`), comprobar el diseño de validación y los modelos a partir del enunciado y la rúbrica, y revisar el cumplimiento del enunciado, los cambios del grupo y la presentación. Afecta a todo el código, a los resultados que este genera y al texto del informe.
- **Comprobaciones:** revisé y autoricé cada sección antes de avanzar a la siguiente. El análisis se ejecutó completo desde una copia limpia con resultados idénticos, se reprodujo en otro computador (iguales salvo redondeo de máquina) y pasó la prueba de fuga. El informe calcula sus cifras desde `resultados/` y, al compilarse, comprueba 50 afirmaciones del texto contra los resultados. Las referencias se revisaron una por una. No se cargaron datos personales; los datos son públicos.

**Juan Pablo Cuevas**

- **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, del 7 al 10 de noviembre de 2026.
- **Propósito y partes afectadas:** programar y depurar el análisis paralelo (no incluido en el código final), redactar el registro de decisiones y el informe interno de revisión, comparar ese análisis con el informe final, guiar la prueba de reproducción en Windows, y apoyar la redacción del informe final y el diseño de la presentación. En la entrega afecta al registro de esa prueba en este archivo, a las secciones del informe en que colaboré y a las diapositivas.
- **Comprobaciones:** cada decisión se contrastó con las sesiones del curso antes de implementarla. El análisis paralelo se ejecutó completo y llegó a los mismos conteos que el final (24 654 filas objetivo, 16 657 de desarrollo, 7399 de prueba) y a los mismos 9 errores de registro. En la prueba de reproducción se compararon 23 archivos de resultados con los del repositorio: coinciden, salvo diferencias de 10⁻¹⁰ en el GAM. Las cifras de la presentación provienen de `resultados/`. No se cargaron datos personales; los datos son públicos.

**Cristóbal Honorato**

- **Herramienta:** Claude (Anthropic), modelo Claude Opus 5.5, del 6 al 10 de noviembre de 2026.
- **Propósito y partes afectadas:** comprender el enunciado y el diseño de validación temporal; proponer código en R para la auditoría de los datos, el tratamiento de faltantes y errores de registro, la construcción de la base analítica con desfase a − 2 y las particiones temporales.
- **Comprobaciones:** cada decisión se contrastó con el enunciado y las sesiones del curso (S02, S03, S12, S23–S25). El código se ejecutó en R y sus salidas coincidieron con cálculos independientes (34 699 registros, 3 823 edificios, 0 duplicados, 1 414 respuestas faltantes, tabla de construcción de la muestra), y se verificó la brecha de dos años en todas las particiones. Durante el proceso se detectó y corrigió un uso de valores de prueba en un análisis descriptivo. No se cargaron datos personales; los datos son públicos.

**Michelle Houngbo**

- **Herramienta:** ChatGPT (OpenAI), modelo GPT-6 Luna, del 6 al 10 de noviembre de 2026.
- **Propósito y partes afectadas:** explicaciones iniciales y resúmenes para orientarme en la elaboración del anexo del informe. No se usó para generar código ni resultados.
- **Comprobaciones:** contrasté las explicaciones recibidas con las sesiones del curso y con el enunciado antes de usarlas. El texto y las tablas del anexo provienen de `resultados/` y los revisé contra esos archivos. No se cargaron datos personales; los datos son públicos.
