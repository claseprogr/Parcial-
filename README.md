# Calculadora PERT — Ruta Crítica y Probabilidad

Aplicación web (un solo archivo, sin instalar nada) para resolver problemas de
**PERT probabilístico** tal como se piden en clase:

- Calcula automáticamente para cada actividad: tiempo esperado **t̄ = (a + 4m + b) / 6**,
  desviación estándar **σ = (b − a) / 6** y varianza **V = σ²**.
- Hace el paso adelante / paso atrás (ES, EF, LS, LF) y obtiene la **holgura**.
- Encuentra la **ruta crítica** (o varias). Si hay más de una, usa la de **mayor varianza** (criterio conservador).
- Dibuja el **diagrama de red** y resalta el camino crítico.
- Resuelve las **dos preguntas** mostrando la **interpolación en la tabla normal N(0,1)** paso a paso:
  1. **Probabilidad** de entregar en un tiempo objetivo *x*.
  2. **Tiempo a solicitar** para un nivel de **confianza %** dado, con el desglose en
     días / horas / minutos / segundos.

> El tiempo objetivo y el **% de confianza** son **editables** (es lo que cambia el profesor).
> Al cambiarlos, los resultados se recalculan al instante.

## Cómo usarla

Solo necesitas el archivo **`index.html`**.

1. Llena la tabla con las actividades: nombre, predecesoras (ej. `D,E`) y los tiempos `a`, `m`, `b`.
2. Elige la unidad (**Horas** o **Días**). Si eliges Días, indica cuántas **horas laborales por día** (por defecto 8).
3. Pulsa **▶ Calcular todo**.
4. Escribe el tiempo objetivo de la Pregunta 1 y el % de confianza de la Pregunta 2.

Trae cargados dos ejemplos verificados con el tablero de clase:

| Ejemplo | Unidad | Duración | Ruta crítica | Pregunta 1 | Pregunta 2 |
|---|---|---|---|---|---|
| **1** | horas | 19 h | A‑D‑H‑J | P(x=21) = **99.29 %** | 87.5 % → **19.93936 h** = 19 h 56 min 21.7 s |
| **2** | días | 25 d | A‑I‑K‑N‑P y B‑H‑G‑K‑N‑P (σ=√129/6) | P(x=27) = **85.46 %** | 94 % → **27.94357 d** = 27 d 7 h 32 min 54.74 s |

## Abrir en tu computador

Haz doble clic en `index.html` y se abre en cualquier navegador. No requiere internet ni instalación.

## Publicar gratis en GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube **`index.html`** (y este `README.md`).
2. Ve a **Settings → Pages**.
3. En *Source* elige la rama `main` y la carpeta `/ (root)`. Guarda.
4. En unos minutos tu app quedará publicada en:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

## Fórmulas usadas

| Concepto | Fórmula |
|---|---|
| Tiempo esperado | t̄ = (a + 4m + b) / 6 |
| Desviación estándar | σ = (b − a) / 6 |
| Varianza | V = σ² |
| σ del proyecto | σ_proy = √( Σ V de la ruta crítica ) |
| Estandarización | z = (x − t̄_proy) / σ_proy |
| Tiempo a solicitar | x = t̄_proy + z · σ_proy |

La interpolación de probabilidades es **lineal** entre los dos valores contiguos de la tabla
acumulada inferior N(0,1) (4 decimales), exactamente como se hace a mano en clase.

---

Hecho para resolver talleres de PERT. Cambia los datos de la tabla y vuelve a calcular cuantas veces necesites.
