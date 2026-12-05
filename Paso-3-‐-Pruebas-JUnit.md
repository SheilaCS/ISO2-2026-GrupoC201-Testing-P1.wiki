# Paso 3 — Implementación de las pruebas en JUnit

## Trabajo realizado

**Responsables:** Mateo Bretaño, Juan Manuel Ferrero y Tomás Rodríguez.

En este paso hemos implementado las pruebas del Problema 1, que calcula el coste de una estancia en un aparcamiento. Hemos seguido el diseño del Paso 2 elaborado por Yasmine Hamzat y Miriam Gómez.

Partimos de una primera tanda de pruebas y la ampliamos con los casos de equivalencia, valores límite, each use, pairwise, decisiones y MC/DC recogidos en el documento.

Utilizamos JUnit para implementar las pruebas, Surefire para ejecutarlas y JaCoCo para obtener la cobertura.

## Organización de las pruebas

Las clases están en `src/test/java`, dentro de los paquetes `dominio` e `interfaz`. Los datos de la alternativa PICT se encuentran en `src/test/resources/tarifa_pairwise.csv`.

| Clase | Ejecuciones | Contenido |
|---|---:|---|
| `CalculoCosteTest` | 18 | Costes de referencia, minuto empezado, bloque gratuito y excepciones |
| `TarifaPairwiseTest` | 51 | Combinaciones del constructor obtenidas con PICT |
| `InterfazTest` | 5 | Escenarios generales de interfaz, dependencias y método main |
| `TarifaIpoPairwiseTest` | 49 | Matriz IPO del constructor de Tarifa |
| `EstanciaPairwiseTest` | 36 | Combinaciones de entrada y salida |
| `CalculoCostePairwiseTest` | 49 | Duraciones con las tres tarifas y estancia nula |
| `InterfazPairwiseTest` | 36 | Escenarios de ejecución y lectura de fechas |
| `EstanciaMinutosTest` | 10 | Duraciones y redondeo por minuto empezado |
| `TarifaEachUseTest` | 7 | Combinaciones each use del constructor |
| `LecturaInterfazTest` | 14 | Respuestas de continuación y lectura de líneas |
| **Total** | **275** | |

Algunos escenarios aparecen en más de un conjunto porque sirven para comprobar distintos criterios del diseño. Por eso distinguimos entre el número de ejecuciones y el número de situaciones diferentes.

## Aplicación del diseño del Paso 2

### Clases de equivalencia y valores límite

Hemos utilizado los valores y los identificadores definidos en el documento del Paso 2.

| Elemento | Casos comprobados |
|---|---|
| Fechas de la estancia | Fechas nulas, salida anterior, igual o posterior a la entrada |
| Fechas especiales | Cambio de año y año bisiesto |
| Duración | Minutos exactos y fracciones, incluido un nanosegundo |
| Coste | Fronteras de los minutos gratuitos, del tope y de los bloques de 24 horas |
| Minutos gratuitos | Valores negativos, cero, positivos y extremos de `long` |
| Precio y tope | Valores nulos, negativos, cero y positivos |
| Lectura de fechas | Textos válidos, formatos incorrectos y fechas inexistentes |
| Continuación | Respuestas afirmativas, negativas, incorrectas y vacías |
| Lectura de líneas | Líneas normales, vacías y fin de entrada |

Los resultados esperados se indican en las tablas de los tests. En cada caso comprobamos el coste, los datos de la instancia, la excepción o los mensajes que correspondan.

### Each use

Hemos relacionado los valores del conjunto each use con las clases que los ejecutan.

| Unidad | Pruebas que la cubren |
|---|---|
| Constructor de Estancia | `EstanciaPairwiseTest`, incluidos los nueve casos seleccionados en each use |
| Minutos empezados | `EstanciaMinutosTest`, M1–M10 |
| Constructor de Tarifa | `TarifaEachUseTest`, siete combinaciones |
| Cálculo del coste | `CalculoCostePairwiseTest`, incluidas las combinaciones each use del documento |
| Ejecución de la interfaz | `InterfazPairwiseTest`, incluidos los escenarios each use |
| Lectura de fechas | `InterfazPairwiseTest`, X1–X11 con las etiquetas Entrada y Salida |
| Respuestas de continuación | `LecturaInterfazTest`, Q1–Q9 |
| Lectura de líneas | `LecturaInterfazTest`, L1–L5 |

Los 74 casos del conjunto each use quedan representados dentro de estas pruebas. Varios se comparten con el conjunto pairwise.

### Pairwise

En el constructor de Tarifa hemos implementado la matriz IPO de 49 casos. También conservamos los 51 casos generados con PICT que aparecen en el diseño como alternativa.

En los métodos con dos factores ejecutamos todas las combinaciones seleccionadas. En los de un factor utilizamos los mismos valores que en each use.

| Unidad | Combinaciones | Ejecuciones |
|---|---|---:|
| Constructor de Estancia | Cuatro entradas × nueve salidas | 36 |
| Constructor de Tarifa | Matriz IPO de precio, tope y minutos gratuitos | 49 |
| Cálculo del coste | Dieciséis duraciones × tres tarifas, más estancia nula | 49 |
| Ejecución de la interfaz | C1–C3 con R1–R4, más C4 y C5 | 14 |
| Lectura de fechas | Once textos × dos etiquetas | 22 |
| Minutos empezados | M1–M10 | 10 |
| Respuestas de continuación | Q1–Q9 | 9 |
| Lectura de líneas | L1–L5 | 5 |
| **Conjunto pairwise del diseño** | | **194** |

La matriz IPO cubre los 133 pares del constructor de Tarifa: 49 pares precio-tope, 42 precio-minutos y 42 tope-minutos.

En las combinaciones no válidas comprobamos el rechazo. En `TarifaIpoPairwiseTest` comprobamos además si el mensaje corresponde a minutos, precio o tope, respetando el orden de validación del constructor.

### Cobertura de decisiones

Hemos utilizado los identificadores D1–D17 del Paso 2 para relacionar las decisiones con los casos que comprueban sus resultados.

| Decisión | Casos representativos |
|---|---|
| D1 — Fechas nulas | E1-S1 / E1-S5 |
| D2 — Salida anterior | E1-S2 / E1-S5 |
| D3 — Fracción de minuto | M8 / M7 |
| D4 — Minutos gratuitos negativos | G2-P2-T2 / G5-P6-T6 |
| D5 — Precio no válido | G5-P3-T3 / G5-P6-T6 |
| D6 — Tope no válido | G5-P5-T1 / G5-P6-T6 |
| D7 — Estancia nula | N0 / TA con duración 0 |
| D8 — Estancia dentro del periodo gratuito | TA con duración 0 / TA con duración 31 |
| D9 — Bucle de bloques | Entrada y salida del bucle con TA y duración 31 |
| D10 — Bloque con minutos de pago | TA con duración 31 / TC con duración 1839 |
| D11 — Continuar calculando | C2-R1 / C1-R2 |
| D12 — Fin de entrada | C4 / C1-R2 |
| D13 — Estancia incorrecta | C2-R1 / C1-R2 |
| D14 — Formato de fecha incorrecto | C3-R3 / C1-R2 |
| D15 — Respuesta afirmativa | C2-R1 / C1-R2 |
| D16 — Respuesta negativa | C1-R2 / C3-R3 |
| D17 — Lectura sin más líneas | L3 / L1 |

Para comprobar la rama falsa de D10 utilizamos una tarifa con 1500 minutos gratuitos. Así se recorre un bloque que queda completamente dentro del periodo gratuito.

### MC/DC

Para las decisiones compuestas seguimos el criterio de MC/DC con enmascaramiento explicado en el Paso 2. Java evalúa las condiciones con cortocircuito, por lo que algunas no llegan a evaluarse cuando la primera ya determina el resultado.

| Decisión | Ambas condiciones falsas | Primera condición verdadera | Segunda condición verdadera |
|---|---|---|---|
| D1 — entrada nula o salida nula | E1-S5 | E4-S5 | E1-S1 |
| D5 — precio nulo o no positivo | G5-P6-T6 | G5-P1-T5 | G5-P3-T3 |
| D6 — tope nulo o no positivo | G5-P6-T6 | G5-P5-T1 | G3-P7-T3 |

Estos casos están incluidos en las pruebas de Estancia, Tarifa each use y Tarifa IPO.

Para las decisiones de una sola condición utilizamos los casos de cobertura de decisiones. La comprobación de MC/DC se apoya en esta correspondencia con los tests; el porcentaje de ramas de JaCoCo es una evidencia complementaria.

## Ejecución y resultados

Hemos ejecutado las pruebas desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

| Ejecuciones | Fallos | Errores | Omitidas | Construcción |
|---:|---:|---:|---:|---|
| **275** | **0** | **0** | **0** | **BUILD SUCCESS** |

<img width="1047" height="527" alt="Resultados de la ejecución de las pruebas y construcción con Maven" src="https://github.com/user-attachments/assets/7015e807-8397-4c9a-87a0-bde807d257b2" />

## Cobertura con JaCoCo

| Parte | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas |
|---|---:|---:|---:|
| Dominio | 55/55 | 100 % | 26/26 — 100 % |
| Interfaz | 57/58 | 98,3 % | 8/8 — 100 % |
| **Proyecto completo** | **112/113** | **99,1 %** | **34/34 — 100 %** |

La cobertura obtenida supera el mínimo del 80 % de líneas exigido e incluye los métodos de la lógica de negocio.

### Informe general

<img width="1467" height="268" alt="Cobertura general del proyecto P1: 112 de 113 líneas y 34 de 34 ramas" src="https://github.com/user-attachments/assets/fb7f7152-3411-4100-a372-0ae36babc565" />

### Lógica de dominio

<img width="1402" height="372" alt="Cobertura del dominio: 55 de 55 líneas y 26 de 26 ramas" src="https://github.com/user-attachments/assets/fae09abf-4403-4327-ae80-00ee241af0dc" />

El informe JaCoCo se genera en `target/site/jacoco/index.html` y los resultados detallados de Surefire en `target/surefire-reports`.

## Decisiones de implementación

Hemos mantenido las pruebas iniciales y organizado las ampliaciones en clases separadas para identificar los conjuntos del diseño.

Utilizamos pruebas parametrizadas con los identificadores del Paso 2, fechas fijas y resultados esperados definidos en las tablas. Los importes se comparan mediante `BigDecimal`, respetando la escala de dos decimales en los costes.

Para comprobar la interfaz hemos utilizado entradas simuladas y recogido por separado los mensajes y los errores. Los métodos privados se prueban a través del flujo público de `ejecutar()`.

La ampliación se ha realizado sobre las pruebas, manteniendo el código de producción.

## Trazabilidad

| Trabajo | Rama o referencia | PR |
|---|---|---|
| Implementación del programa — Paso 1 | `feature/p1-aparcamiento` | [#1](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/pull/1) |
| Incorporación de los archivos de datos del diseño | `docs/paso-2` | [#2](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/pull/2) |
| Primera tanda de pruebas: 74 ejecuciones | `hotfix/testing-p1` | [#3](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/pull/3) |
| Ampliación conforme al diseño: 201 ejecuciones adicionales | `hotfix/p1-pairwise-mateo` | [#4](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/pull/4) |

El diseño utilizado corresponde al apartado **«Problema 1 — Paso 2. Yasmine y Miriam»** del documento compartido `TrabajoTeórico2.docx`.

Los archivos de apoyo están disponibles en:

- [Modelo de valores de Tarifa](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/blob/develop/docs/tarifa.txt).
- [Combinaciones obtenidas con PICT](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/blob/develop/docs/tarifa_pairwise.txt).

Las PR #3 y #4 están fusionadas en `develop`. La integración de la ampliación queda recogida en el commit [`db3d48d`](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/commit/db3d48d).

El código integrado puede consultarse en:

- [Pruebas del dominio](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/tree/db3d48d/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio).
- [Pruebas de la interfaz](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/tree/db3d48d/src/test/java/es/uclm/esi/iso2/aparcamiento/interfaz).
- [Datos de prueba](https://github.com/SheilaCS/ISO2-2026-GrupoC201-Testing-P1/tree/db3d48d/src/test/resources).

## Uso de IA

Hemos utilizado IA para preparar las clases de pruebas.
