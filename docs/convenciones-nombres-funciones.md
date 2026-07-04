# Convenciones de nomenclatura de funciones y parámetros

Este documento formaliza las convenciones de nomenclatura que el proyecto Trazo sigue de forma consistente en su API pública. Su propósito es que cualquier contribuidor nuevo pueda nombrar funciones y parámetros de manera coherente con el resto del código, sin tener que inferir las reglas implícitas leyendo otros archivos.

Para las convenciones de estilo de código general (indentación, longitud de línea, formato de comentarios) ver `docs/estandares-codigo.md`. Este documento cubre exclusivamente el **nombrado de la API pública**.

---

## 1. Idioma

**El español es el idioma oficial para todos los nombres de la API pública** de Trazo: nombres de funciones, parámetros, campos del resultado, y mensajes de error.

```js
// ✅ Correcto
function biseccion({ f, a, b, tolerancia, maxIter }) { ... }
export function exportarJSON(resultado, metadatos) { ... }
export function validarFuncion(fn) { ... }

// ❌ Incorrecto
function bisection({ fn, start, end, tolerance, maxIterations }) { ... }
```

### Excepciones documentadas

Las siguientes funciones usan inglés por razones históricas o de convención matemática establecida. Son excepciones explícitas — no son el modelo a seguir para código nuevo:

| Función | Ubicación | Razón |
|---|---|---|
| `linearInterpolation` | `src/interpolacion/linear.js` | Código legado anterior a la adopción del español |
| `polyEval` | `src/interpolacion/polyEval.js` | Abreviatura matemática internacional |
| `derivative` | `src/integracion/derivative.js` | Código legado |
| `det2x2`, `det3x3` | `src/lineales/determinant.js` | Abreviatura matemática, nombres muy cortos |
| `metodHeun`, `metodoPuntoMedio` | `src/edo/runge_kutta_2.js` | Nombres propios (Heun es un apellido) |

> 👉 Todo código nuevo debe usar español. Si hay duda sobre cómo traducir un término técnico, consultar primero si ya existe un precedente en el proyecto (por ejemplo, `tolerancia` para *tolerance*, `maxIter` para *maxIterations*).

---

## 2. Formato de nombres: `camelCase`

Todas las funciones y parámetros usan `camelCase` — primera letra en minúscula, cada palabra siguiente comienza en mayúscula, sin guiones ni guiones bajos:

```js
// ✅ Correcto
function regresionLineal(xs, ys) { ... }
function gaussSeidel({ A, b, tolerancia, maxIter }) { ... }
function crearResultado({ resultado, iteraciones, convergio, mensaje, meta }) { ... }

// ❌ Incorrecto
function regresion_lineal(xs, ys) { ... }
function GaussSeidel({ A, b, Tolerancia, MaxIter }) { ... }
```

Los nombres de archivos usan `kebab-case` (por ejemplo `gauss-seidel.js`, `newton-raphson.js`), pero el nombre de la función exportada dentro del archivo usa `camelCase` (`gaussSeidel`, `newtonRaphson`). La relación entre ambos es consistente: el nombre del archivo en `kebab-case` corresponde al nombre de la función en `camelCase`.

---

## 3. Prefijos de función por rol

El proyecto usa prefijos de verbo que comunican inmediatamente el rol de una función. Seguir esta convención facilita la búsqueda y hace predecible el nombre de una función antes de haberla visto.

### `validar-`

Funciones que comprueban que un argumento cumple una condición y lanzan un error si no:

```js
// src/core/validaciones.js
export function validarFuncion(fn) { ... }
export function validarNumero(n) { ... }
export function validarIntervalo(a, b) { ... }
export function validarMatrizCuadrada(matriz) { ... }

// src/utils/validaciones.js
function validarTolerancia(tol) { ... }
function validarIteraciones(maxIter) { ... }
function validarVector(vector, dimension) { ... }
```

Las funciones `validar-` no devuelven un valor — su contrato es "lanzar error o no hacer nada".

### `exportar-`

Funciones que convierten datos a un formato externo (JSON, CSV, archivo):

```js
// src/io/exportar_json.js
export function exportarJSON(resultado, metadatos) { ... }
export function exportarJSONArchivo(resultado, metadatos, ruta) { ... }

// src/io/exportar_csv.js
export function exportarCSV(tabla, opciones) { ... }
export function exportarCSVArchivo(tabla, ruta, opciones) { ... }
```

### `calcular-`

Funciones que realizan un cómputo auxiliar y devuelven un valor numérico, sin seguir el contrato completo de `crearResultado`:

```js
// src/utils/math.js
function calcularErrorRelativo(valorActual, valorAnterior) { ... }
```

### Sin prefijo (nombres de método numérico)

Los métodos numéricos principales no llevan prefijo — se nombran directamente por el método matemático:

```js
biseccion(...)       // no calcularBiseccion(...)
gaussSeidel(...)     // no resolverGaussSeidel(...)
lagrange(...)        // no interpolarLagrange(...)
euler(...)           // no resolverEuler(...)
```

---

## 4. Parámetros estándar en métodos iterativos

Todos los métodos que realizan un proceso iterativo (métodos de raíces, sistemas lineales iterativos, EDO) usan exactamente los mismos nombres y valores por defecto para sus parámetros de control. Esta uniformidad permite que el usuario no tenga que memorizar nombres distintos para cada método.

### Nombres canónicos

| Parámetro | Tipo | Valor por defecto | Significado |
|---|---|---|---|
| `tolerancia` | `number` | `1e-6` | Criterio de parada: el método converge cuando el error cae por debajo de este valor |
| `maxIter` | `number` | `100` | Número máximo de iteraciones permitidas antes de declarar no convergencia |

### Evidencia en el código

```js
// src/no-lineales/biseccion.js
function biseccion({ f, a, b, tolerancia = 1e-6, maxIter = 100 })

// src/no-lineales/newton-raphson.js
function newtonRaphson({ f, df, x0, tolerancia = 1e-6, maxIter = 100 })

// src/no-lineales/secante.js
function secante({ f, x0, x1, tolerancia = 1e-6, maxIter = 100 })

// src/no-lineales/punto-fijo.js
function puntoFijo({ g, x0, tolerancia = 1e-6, maxIter = 100 })

// src/no-lineales/muller.js
function muller({ f, x0, x1, x2, tolerancia = 1e-6, maxIter = 100 })

// src/lineales/jacobi.js
function jacobi({ A, b, x0, tolerancia = 1e-6, maxIter = 100 })

// src/lineales/gauss-seidel.js
function gaussSeidel({ A, b, tolerancia = 1e-6, maxIter = 100 })
```

> 👉 **Regla**: cualquier método iterativo nuevo debe usar exactamente `tolerancia` (no `tol`, no `epsilon`, no `precision`) y `maxIter` (no `maxIteraciones`, no `nMax`, no `iterations`). Los valores por defecto deben ser `1e-6` y `100` respectivamente, salvo que haya una razón matemática específica para usar otro valor.

---

## 5. Parámetros de funciones matemáticas

Para los métodos que reciben una función matemática como argumento, el nombre del parámetro varía según el tipo de método:

| Parámetro | Contexto de uso |
|---|---|
| `f` | Función a evaluar en cualquier método (raíces, integración, EDO) |
| `df` | Derivada de `f` (exclusivo de Newton-Raphson) |
| `g` | Función de iteración en punto fijo (`x = g(x)`) |

```js
biseccion({ f, a, b })           // f es la función cuya raíz se busca
newtonRaphson({ f, df, x0 })     // f y su derivada df
puntoFijo({ g, x0 })             // g es la función de iteración
euler({ f, x0, y0, h, xFinal }) // f es f(x, y) en la EDO y' = f(x, y)
```

---

## 6. Parámetros de intervalo y dominio

Para métodos que operan sobre un intervalo `[a, b]`:

| Parámetro | Significado |
|---|---|
| `a` | Extremo izquierdo (inferior) del intervalo |
| `b` | Extremo derecho (superior) del intervalo |
| `x` | Punto de evaluación o aproximación inicial |
| `x0` | Punto inicial para métodos iterativos de un solo punto |
| `x0, x1` | Dos puntos iniciales (secante) |
| `x0, x1, x2` | Tres puntos iniciales (Müller) |

Para métodos de interpolación:

| Parámetro | Significado |
|---|---|
| `puntos` | Array de pares `[[x0, y0], [x1, y1], ...]` |
| `x` | Valor de la variable independiente donde se interpola |

Para sistemas lineales:

| Parámetro | Significado |
|---|---|
| `A` | Matriz de coeficientes (mayúscula, por convención matemática) |
| `b` | Vector de términos independientes |

---

## 7. Inconsistencias actuales en el proyecto

El código del proyecto tiene algunas inconsistencias respecto a las convenciones descritas en este documento. Se listan aquí para que los contribuidores las conozcan y no las repliquen en código nuevo:

| Inconsistencia | Archivo | Estado |
|---|---|---|
| Parámetros posicionales en lugar de objeto | `src/diferencias/diferencia_centrada.js`, `src/edo/runge_kutta_2.js`, `src/integracion/trapezoidal.js`, `src/integracion/simpson_compuesto.js` | Legado — no replicar |
| Nombres en inglés en funciones públicas | `linearInterpolation`, `polyEval`, `derivative`, `det2x2` | Legado — no replicar |
| `falsaPosicion` sin valores por defecto para `tolerancia`/`maxIter` | `src/no-lineales/falsa-posicion.js` | Inconsistencia pendiente de corregir |
| Duplicado `gauss-seidel.js` / `gauss_seidel.js` | `src/lineales/` | Dos implementaciones del mismo método con nombres distintos |
| `punto_fijo.js` con parámetros posicionales vs `punto-fijo.js` con objeto | `src/no-lineales/` | Dos versiones, la posicional es legado |

> 👉 Ver `docs/arquitectura-decisiones.md` (ADR-001 y ADR-005) para el contexto histórico de estas inconsistencias.
