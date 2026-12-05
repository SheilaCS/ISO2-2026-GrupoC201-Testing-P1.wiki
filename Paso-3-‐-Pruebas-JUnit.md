# Paso 3 — Implementación de las pruebas en JUnit

## Trabajo realizado

**Equipo responsable:** Mateo Bretaño, Juan Manuel Ferrero y Tomás Rodríguez.

Hemos implementado las pruebas del Problema 1, cálculo del coste de un aparcamiento, tomando como referencia el diseño del Paso 2 elaborado por Yasmine Hamzat y Miriam Gómez.

Se conserva la primera tanda de pruebas y se incorporan los conjuntos del diseño teórico. No se modifica el código de producción.

Las pruebas utilizan JUnit, Maven Surefire y JaCoCo.

## Organización de las pruebas

Las clases se encuentran en `src/test/java`, separadas en los paquetes `dominio` e `interfaz`. El fichero `tarifa_pairwise.csv` se encuentra en `src/test/resources`.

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

Las 275 ejecuciones incluyen conjuntos que comparten escenarios. El total no representa 275 situaciones distintas.

## Correspondencia con el diseño del Paso 2

### Clases de equivalencia y valores límite

Se comprueban:

- Fechas nulas, salida anterior, igual o posterior a la entrada.
- Fechas en distintos años y en año bisiesto.
- Minutos exactos y fracciones de minuto, incluido un nanosegundo.
- Fronteras de los minutos gratuitos, del tope y de los bloques de 24 horas.
- Tarifas con minutos gratuitos negativos, cero, positivos y extremos de long.
- Precios y topes nulos, negativos, cero y positivos.
- Fechas de texto válidas, incorrectas e inexistentes.
- Respuestas de continuación válidas, incorrectas y vacías.
- Líneas normales, vacías y fin de entrada.

Los valores y sus identificadores proceden del documento del Paso 2.

### Each use

El criterio each use queda cubierto por las pruebas que ejecutan los valores seleccionados en el diseño:

| Unidad | Correspondencia |
|---|---|
| Constructor de Estancia | `EstanciaPairwiseTest`, incluidos los nueve casos seleccionados en each use |
| Minutos empezados | `EstanciaMinutosTest`, M1–M10 |
| Constructor de Tarifa | `TarifaEachUseTest`, siete combinaciones |
| Cálculo del coste | `CalculoCostePairwiseTest`, que incluye las combinaciones each use del documento |
| Ejecución de la interfaz | `InterfazPairwiseTest`, incluidos los escenarios each use |
| Lectura de fechas | `InterfazPairwiseTest`, X1–X11 con Entrada y Salida |
| Respuestas de continuación | `LecturaInterfazTest`, Q1–Q9 |
| Lectura de líneas | `LecturaInterfazTest`, L1–L5 |

Los 74 casos del conjunto each use del documento están representados dentro de estos conjuntos. No se añaden otras 74 ejecuciones independientes.

### Pairwise

| Unidad | Factores y criterio | Ejecuciones |
|---|---|---:|
| Constructor de Estancia | Cuatro entradas × nueve salidas | 36 |
| Constructor de Tarifa | IPO sobre precio, tope y minutos gratuitos | 49 |
| Cálculo del coste | Dieciséis duraciones × tres tarifas, más estancia nula | 49 |
| Ejecución de la interfaz | Doce combinaciones C1–C3/R1–R4, más C4 y C5 | 14 |
| Lectura de fechas | Once textos × dos etiquetas | 22 |
| Minutos empezados | Un factor: coincide con each use | 10 |
| Respuestas de continuación | Un factor: coincide con each use | 9 |
| Lectura de líneas | Un factor: coincide con each use | 5 |
| **Conjunto pairwise del diseño** | | **194** |

También se conservan los 51 casos PICT del constructor como alternativa a la matriz IPO de 49 casos.

En los métodos con dos factores se ejecutan todas las combinaciones seleccionadas. En los de un factor se ejecutan los mismos valores que en each use.

### Cobertura de decisiones

Los casos del diseño permiten comprobar ambos resultados de las decisiones D1–D17.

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

Los identificadores corresponden a los definidos en el Paso 2.

### MC/DC

Se sigue el criterio de MC/DC con enmascaramiento descrito en el documento para las condiciones con cortocircuito.

| Decisión | Ambas condiciones falsas | Primera condición verdadera | Segunda condición verdadera |
|---|---|---|---|
| D1 — entrada nula o salida nula | E1-S5 | E4-S5 | E1-S1 |
| D5 — precio nulo o no positivo | G5-P6-T6 | G5-P1-T5 | G5-P3-T3 |
| D6 — tope nulo o no positivo | G5-P6-T6 | G5-P5-T1 | G3-P7-T3 |

Estos casos están incluidos en las pruebas de Estancia, Tarifa each use y Tarifa IPO.

Según el análisis del Paso 2, las demás decisiones tienen una sola condición y se comprueban mediante los casos de decisiones anteriores.

El porcentaje de ramas de JaCoCo se utiliza como evidencia complementaria; por sí solo no demuestra MC/DC.

## Ejecución y resultados

Desde la raíz del proyecto:

```bash
mvn clean verify
```

| Ejecuciones | Fallos | Errores | Omitidas | Construcción |
|---:|---:|---:|---:|---|
| **275** | **0** | **0** | **0** | **BUILD SUCCESS** |

[Insertar captura del resumen de las 275 pruebas y BUILD SUCCESS]

## Cobertura con JaCoCo

| Parte | Líneas cubiertas | Cobertura de líneas | Ramas cubiertas |
|---|---:|---:|---:|
| Dominio | 55/55 | 100 % | 26/26 — 100 % |
| Interfaz | 57/58 | 98,3 % | 8/8 — 100 % |
| **Proyecto completo** | **112/113** | **99,1 %** | **34/34 — 100 %** |

Se supera el mínimo del 80 % de cobertura de líneas exigido, incluyendo los métodos de la lógica de negocio.

### Informe general

[Insertar captura de JaCoCo del proyecto completo]

### Lógica de dominio

[Insertar captura de JaCoCo del paquete dominio]

El informe se genera localmente en:

`target/site/jacoco/index.html`

Los resultados detallados de Surefire se generan en:

`target/surefire-reports`

No es necesario versionar la carpeta `target`; los informes se regeneran con Maven.

## Decisiones de implementación

- Conservamos las pruebas iniciales que siguen siendo válidas.
- Añadimos clases separadas para mantener identificables los conjuntos del diseño.
- Utilizamos pruebas parametrizadas para relacionar los identificadores del Word con sus ejecuciones.
- Los resultados esperados se fijan en las tablas de los tests, sin calcularlos llamando al método probado.
- Las fechas de prueba son fijas y no dependen de la fecha actual.
- Los importes se comparan mediante BigDecimal con la escala correspondiente.
- La interfaz se prueba mediante entradas simuladas y recogiendo los mensajes y errores.
- Los métodos privados de la interfaz se comprueban a través de `ejecutar()`.
- No modificamos el código de producción para aumentar la cobertura.

## Trazabilidad

- **Diseño:** documento del Paso 2 de Yasmine y Miriam, apartado del Problema 1.
- **Rama inicial de pruebas:** `hotfix/testing-p1`.
- **Rama de ampliación:** `hotfix/p1-pairwise-mateo`.
- **PR de la primera tanda:** [Insertar enlace]
- **PR de la ampliación:** [Insertar enlace]

La revisión, los checks y la integración se acreditan mediante el historial de las PR.

## Uso de IA

Hemos utilizado IA como apoyo para revisar el diseño y preparar las clases de pruebas.

Mateo ha incorporado la ampliación y ejecutado las pruebas junto con las existentes, comprobando `mvn clean verify` y los informes JaCoCo.
