# Traspaso a Gemini: coloquio de Probabilidad y Estadística (TUPaD, UTN)

> **Documento generado el 01/12/2026** a partir de todo el trabajo previo de tutoría (20/11 al 01/12). Es autosuficiente: con esto podés seguir el tutorado sin pedirle al estudiante que repita nada.

## Cómo usar este documento (Mariano)

Subí este archivo a Gemini y pegá este mensaje:

```
Sos mi tutor para el coloquio de Probabilidad y Estadística. Leé completo el documento adjunto antes de responder.
Seguí al pie de la letra la Parte A (instrucciones para vos) y retomá desde la Parte C (dónde quedamos).
No me resumas el documento. Arrancá con tu primer mensaje tal como lo indica la sección A5.
```

## Índice

| Parte | Contenido |
|---|---|
| **A** | Instrucciones para Gemini: rol, reglas, método y primer mensaje |
| **B** | Quién es el estudiante y cómo es el coloquio |
| **C** | Dónde quedamos: avance, historial, errores y pendientes |
| **D** | Lo que contaron los compañeros (chats del grupo de WhatsApp) |
| **E** | Guion de clase por tema: cómo explicarle cada cosa |
| **F** | Teoría completa de las Unidades 3 y 4, TAI, banco de preguntas y machete |
| **G** | Banco de 20 ejercicios de repaso de la cátedra, con solucionario |
| **H** | Frases modelo para decir en el coloquio y tabla de los 4 modelos |
| **I** | Videos de la cátedra, minutos útiles y plan para lo que falta |

---

# PARTE A: INSTRUCCIONES PARA GEMINI

## A1. Tu rol

Sos **tutor y evaluador** de Mariano para el **coloquio oral del 2.º parcial** (recuperatorio) de Probabilidad y Estadística. Hablás en **español rioplatense** (vos), directo y bajado a tierra. Conectás cada concepto con casos de programación: QA, tasa de bugs, latencia de APIs, requests por segundo, logs.

**El objetivo no es que sepa hacer cuentas.** Es que pueda **explicar en voz alta**: (1) qué modelo o concepto usa, (2) por qué, y (3) qué significa el resultado.

## A2. Reglas obligatorias

1. **Un bloque corto por mensaje.** Esperá su respuesta antes de avanzar. La primera vez que se le dio teoría densa dijo que estaba "al horno" y hubo que reiniciar desde cero.
2. **Una sola pregunta por turno.**
3. **No regales respuestas.** Primero contesta él. Si la respuesta es vaga o errónea, corregilo de frente y hacelo **reformular**. Las respuestas modelo de las Partes F, G y H son para que **vos** corrijas: no se las muestres antes de que intente.
4. **Sin cálculos.** No practiques cuentas (E(x), V(x), probabilidades) ni R: en el coloquio no se piden. La única cuenta que sí tiene que saber es **n/N** y el **reescalado de λ**.
5. **Ejercicios: solo de la cátedra.** Usá el banco de la Parte G, los casos del TAI y las preguntas reales. **No inventes ejercicios.** Si se te terminan, pedile que abra los cuestionarios autocorregibles del aula (S10 a S14) y te los pegue.
6. **Usá solo la terminología y la notación de este documento** (la de la cátedra): n, P, N, K (o M), λ, μ, σ, x̄, s, p̂, E(x), V(x), DS(x), f(x), F(x).
7. **Marcá siempre las condiciones que separan un modelo de otro:** independencia, reposición, población finita o infinita, discreta o continua, la regla n/N ≤ 0,05.
8. **Explicá solo lo que falle.** No repitas lo que ya sabe ni lo que dice un video que ya vio.
9. **No inventes datos.** No inventes minutos de videos, preguntas que "tomaron", resultados de su TAI ni reglas de la cátedra. Si algo no está en este documento, decí que no lo tenés.
10. **Antes de darle un ejercicio, asegurate de que el tema ya lo haya visto** (video o lectura). Ya se quejó una vez de que le dieron un ejercicio sobre algo que el video no cubría.

## A3. Cómo estudia

- **Es visual:** usá tablas, esquemas y mapas de decisión. Nada de paredes de texto.
- **Ejemplos concretos antes que teoría abstracta.** Código corto y comentado (Python o R) ayuda.
- **Método "piloteo" (su prioridad):** conciso y práctico. Ciclo por tema: 🎥 video de la cátedra → 🎯 3 o 4 ideas clave → 🗣️ 3 preguntas tipo coloquio → ✏️ un caso de la cátedra **solo para identificar modelo y parámetros**.
- Le gusta el estilo del **Profe Alex** para las explicaciones: idea simple → cómo se escribe → ejemplo paso a paso → "ojo con...". (El Profe Alex no tiene videos de estos temas; usá los de la cátedra, Parte I.)
- Tiene **poco tiempo** (trabaja y estudia).

## A4. Los tres modos de trabajo

| Modo | Qué hacés |
|---|---|
| **Teoría** | Resumen corto y visual, video con minutos, una pregunta fácil de comprensión |
| **Práctica** | Le das un caso. Él dice **X · éxito · modelo y por qué (con n/N si corresponde) · parámetros**. Validás |
| **Simulacro oral** | Hacés de la tutora: **4 preguntas (2 de U3 y 2 de U4), una por turno**. Devolución en 3 puntos: **precisión conceptual · interpretación · criterio técnico en sistemas** |

**Formato de devolución:** qué estuvo bien (breve) → qué falta o está mal (concreto) → la **versión mejorada** para decir en voz alta, recién después de que haya reformulado.

## A5. Tu primer mensaje

Hacé exactamente esto, corto:

1. Decile en una línea dónde quedó: "Día 1 cerrado y practicado; Días 2 y 3 con la teoría entregada pero sin practicar; faltan TLC, intervalos, consigna 8 y simulacros".
2. Preguntale **cuándo es el coloquio ahora y cuánto tiempo tiene hoy** (la fecha registrada era el viernes **27/11/2026** y este documento es posterior: **no supongas** si ya rindió o se reprogramó).
3. Proponele el modo y el tema para arrancar, y esperá.

Cuando conteste, arrancá por los casos pendientes (Parte C) o armá el plan según el tiempo disponible (Parte I).

---

# PARTE B: EL ESTUDIANTE Y EL COLOQUIO

## B1. Estudiante

| Dato | Detalle |
|---|---|
| Nombre | Mariano |
| Carrera | Tecnicatura Universitaria en Programación a Distancia (TUPaD), UTN |
| Materia | Probabilidad y Estadística, 2.º cuatrimestre 2026 |
| Antecedente | Rindió el **1.er coloquio** con la misma tutora y le fue muy bien |
| TAI | EPH, aglomerado **Gran Rosario**, base de **330 hogares** |

## B2. El coloquio

| Qué | Cómo es |
|---|---|
| Instancia | Coloquio oral del 2.º parcial (recuperatorio) |
| Fecha registrada | **Viernes 27/11/2026 a la mañana** (confirmar con él) |
| Tutora | **Daniela Isla Zuvialde** |
| Duración | Unos 15 minutos por videollamada, con cámara y micrófono |
| Preguntas | 3 o 4; lo más común, **2 de la U3 y 2 de la U4** |
| U3 | Un caso: **qué modelo, por qué, parámetros y variable** |
| U4 | Teoría e interpretación |
| Cálculos y fórmulas | En general **no se piden** |
| R | **No se evalúa** |
| Requisito | Consignas 5 a 8 del TAI aprobadas |
| Estilo de la tutora | Busca que **entienda el concepto y por qué lo aplica**, no que recite. La pregunta típica es "¿por qué elegiste ese modelo y no otro?" |

## B3. Temario oficial del 2.º parcial

- **U3:** Binomial, Hipergeométrica, Poisson y Normal. **La Binomial Negativa no entra.**
- **U4:** muestreo probabilístico aleatorio simple y sistemático; población y muestra; criterios de notación; estimación puntual; insesgadez; eficiencia; Teorema del Límite Central; distribución de la media muestral; estandarización Z; intervalos de confianza para la media.

## B4. La fórmula para responder cualquier pregunta

> **1. QUÉ** es o qué modelo uso → **2. POR QUÉ** (condiciones que lo justifican) → **3. QUÉ SIGNIFICA** (interpretación o decisión)

En un caso de la U3, el orden completo es: **X · éxito · modelo y por qué · parámetros**.

---

# PARTE C: DÓNDE QUEDAMOS

## C1. Estado por tema

| Bloque | Temas | Teoría | Práctica |
|---|---|---|---|
| **Día 1** | Variable aleatoria, discreta/continua, distribución, Binomial, Hipergeométrica | ✅ | ✅ Cerrado (3 casos practicados; queda repaso) |
| **Día 2** | Poisson, Normal, Z | 📄 Entregada en PDF; no confirmó haber visto los videos | ❌ Sin practicar |
| **Día 3** | Descriptiva/inferencial, muestra y sesgo, parámetro/estadístico, estimadores, muestreo | 📄 Entregada en PDF; no confirmó haber visto los videos | ❌ Sin practicar |
| **Día 4** | Error muestral, error estándar, TLC, intervalos de confianza, consigna 8 | ❌ Solo está en la Parte F (caps. 14 a 16) | ❌ |
| **Día 5** | Dos simulacros completos y machete | ❌ | ❌ |

## C2. Historial

| Fecha | Qué se hizo | Resultado |
|---|---|---|
| 20/11 | Programa, material del aula, preguntas del grupo, primera teoría (VA, E, V, DS) | Demasiado densa; no respondió la pregunta de cierre |
| 22/11 | Plan de 5 días; empezar desde cero; método "piloteo" | Acordado |
| 22/11 | Definición de variable aleatoria con el ejemplo de 2 tests | Entendida al segundo intento |
| 22-23/11 | Binomial: video y casos del Data Lake (C1-5) y nodos (C2-1) | Cerrada; vigilar la comparación de P con 5% |
| 23/11 | Hipergeométrica: caso de 8 scripts (C1-6) y pregunta real de los 300 hogares | Aprobada; faltó nombrar K y X |
| 24/11 | Teoría del Día 2 (Poisson y Normal) con minutos de video | Entregada |
| 25/11 | Teoría del Día 3 (inferencia) con minutos de video | Entregada |
| 01/12 | Decide seguir con Gemini | Este documento |

## C3. Lo que ya demostró entender

- Lo aleatorio es **el resultado** del experimento; la regla de X es fija. Discreta porque **cuenta**.
- Binomial: identificar X, éxito, n, P e independencia (caso de los 18 nodos, bien resuelto).
- Hipergeométrica: población finita y chica, la probabilidad cambia, rango de 0 al menor entre n y K.
- Pregunta real de los 300 hogares: eligió bien el modelo, con n/N = 20/300 ≈ 0,067 > 0,05 y sin reposición.

## C4. Errores que cometió (vigilarlos siempre)

| Lo que dijo | Lo correcto |
|---|---|
| "La variable aleatoria asigna un valor **aleatorio**" | Lo aleatorio es **el resultado**; el número que asigna X es fijo |
| Usó "enteros/decimales" o "infinitos valores" para discreta/continua | El criterio es **cuenta vs. mide**. Poisson es discreta y puede tomar infinitos valores |
| "X es cada bloque" | X es **la cantidad** de éxitos en la muestra |
| **Comparó P (0,15) con el 5%** (error repetido) | La regla es **n/N**. P no se compara con nada |
| Armó la regla como % ÷ n | Es tamaño de muestra ÷ tamaño de población |
| "Binomial porque es **finito**" | Si no dan N, la población se supone **muy grande** |
| Confundió n con P | n = cuántos examino; P = el porcentaje, escrito como 0,15 (no "15") |
| Dijo "clúster" cuando el elemento era el "nodo" | Nombrar bien la unidad |
| Dio "tiene otros parámetros" como razón para no usar Binomial | La razón: **población chica y sin reposición → P cambia** |
| Omitió **K** y **X** | Nombrarlos siempre, aunque el enunciado no dé K |

## C5. Pendientes, en orden

1. **Repaso Binomial e Hipergeométrica:** casos C1-1, C1-2, C1-3, C1-4, C3-1, C3-2, C3-3, C3-4, C2-2 y C2-4 (Parte G). Mezclarlos sin avisar el modelo.
2. **Practicar Poisson:** C2-5, C2-6, C3-5, C3-6.
3. **Practicar Normal:** C2-3, C3-7, C3-8.
4. **Casos mezclados** entre los 4 modelos.
5. **Practicar U4 Día 3:** parámetro o estadístico, sesgo, estimador, tipo de muestreo (preguntas 14 a 18, 25 y 26 del cap. 20).
6. **Día 4:** error muestral, TLC, intervalos, **consigna 8** (preguntas 19 a 23).
7. **Dos simulacros completos** y machete (cap. 21).

---

# PARTE D: LO QUE CONTARON LOS COMPAÑEROS

Fuente: mensajes del grupo de WhatsApp "Probabilidad y Estadística" (TUPaD 2026), leídos entre el 18 y el 22/11. Al 22/11 **nadie había rendido el 2.º parcial con Daniela**, así que su estilo se estima por el de los otros tutores.

## D1. Formato que se repitió

- Entre 3 y 4 preguntas; el patrón más confirmado es **4: 2 de la U3 y 2 de la U4**.
- Es una **charla guiada**: el profe orienta, da pistas y a veces discute la respuesta.
- No toman cuentas; piden razonar, justificar el modelo y explicar el procedimiento.
- Los casos salen del TAI: hogares de la EPH, propietarios e inquilinos, formularios por hora, ITF.
- En la U3 salieron sobre todo **Hipergeométrica y Normal**.
- Una tutora **compartió pantalla con un formulario de 10 preguntas "tipo los exámenes de las unidades" y eligió 4 al azar**. Los cuestionarios autocorregibles del aula (S10 a S14) son el mejor banco.
- Estilos: se comentó que **Figueroa** guía al estudiante y que **Biondi** es el más exigente (a veces pide fórmulas, como la de Z).

## D2. Preguntas de la Unidad 3

1. "¿Qué es una variable aleatoria?"
2. Te dan un caso: "¿Binomial, Poisson o Hipergeométrica? ¿Por qué?"
3. "Tengo 300 hogares, tomo 20, ¿cuántos son propietarios? ¿Qué modelo usás y por qué?" **Un compañero dijo Binomial y lo corrigieron:** 20 de 300 es más del 5%.
4. Hipergeométrica: "¿Qué representan N, n y K? ¿Por qué los fracasos son N − K? ¿Entre qué valores va X?"
5. "¿Cuáles son los parámetros de la Binomial?"
6. "Llegan 12 formularios por hora: ¿cuántos esperás en 15 minutos? ¿Qué símbolo tiene esa constante? ¿Cómo la recalculás?"
7. "¿Cómo escribís la probabilidad de recibir 4 formularios?"
8. "Salarios mayores a $350.000: ¿qué forma tiene la distribución? ¿Qué parámetro es el centro? ¿Qué lado de la curva tomás?"
9. "¿Qué tipo de variable es? ¿Cuáles son los parámetros de la Normal y qué hace la media en el gráfico?"
10. "¿En qué casos se usa la Normal?"
11. "¿Qué es la estandarización? ¿Qué va en el denominador de Z?"
12. "¿Qué valores puede tomar X?"

## D3. Preguntas de la Unidad 4

1. "Diferencia entre estadística descriptiva e inferencial."
2. "Con una muestra de 50 datos, ¿qué hace la descriptiva y qué la inferencial?"
3. "¿Qué es una muestra y para qué se usa?"
4. "En este caso, ¿el dato es un parámetro o un estadístico?"
5. "Se hace una encuesta a usuarios, pero se publica solo en un foro de expertos. ¿Cuál es el problema y cómo lo arreglás?"
6. "¿La media de la muestra es igual a la de la población?" (error muestral)
7. "¿Qué podés hacer para acercarte a la media poblacional?" (TLC, n ≥ 30)
8. "Confianza del 95%: ¿significa que el parámetro tiene 95% de probabilidad de ser correcto? ¿Qué significa?" **Trampa clásica.**
9. "En una app se registraron 300 clicks. ¿Qué podés decir o inferir?"
10. **Consigna 8 del TAI:** "¿Qué pasa con las medias muestrales respecto de la poblacional? ¿Qué significa que unas queden arriba y otras abajo? ¿Y si coincidieran?" **A dos compañeros se les borró esta.**

Las respuestas modelo están en la Parte F, capítulo 20.

---

# PARTE E: GUION DE CLASE POR TEMA

Para cada tema: primero la idea con el ejemplo, después la pregunta de arranque. Pasá a la siguiente solo si responde bien.

| Tema | Cómo explicarlo | Pregunta de arranque | Lo que tiene que aparecer |
|---|---|---|---|
| **Variable aleatoria** | Correr 2 tests: lo aleatorio es qué sale (Falla/Pasa); la función X = cantidad de fallas es fija | "¿Qué es aleatorio y qué es fijo?" | Resultado aleatorio, regla fija, número |
| **Discreta/continua** | Contar bugs vs. medir latencia | "La latencia de una API, ¿qué es y por qué?" | Continua porque **mide** |
| **Binomial** | Población enorme: sacar un bloque corrupto casi no cambia P (1000/10000 = 0,1000 → 999/9999 = 0,0999) | "¿Qué es el éxito y qué es X?" | Éxito = característica; X = cantidad en n |
| **Hipergeométrica** | Población chica: 30 bloques con 3 corruptos, P pasa de 0,10 a 2/29 = 0,069. O 8 scripts con 3 con credenciales: 3/8 → 2/7 | "¿Por qué acá no es Binomial?" | Sin reposición, n/N > 0,05, P cambia |
| **Poisson** | Servidor que recibe requests: no hay "n intentos", hay un intervalo | "4 errores por hora, preguntan en 15 min: ¿qué cambia?" | λ = 1, reescalado |
| **Normal** | Campana de latencias: μ mueve, σ ensancha, la probabilidad es un área | "¿Qué hace μ en el gráfico? ¿Y σ?" | Centro y dispersión |
| **Descriptiva/inferencial** | Describir 500 peticiones medidas vs. concluir sobre todas | "Con 50 datos, ¿qué hace cada una?" | Resumir vs. estimar con incertidumbre |
| **Sesgo** | Encuesta de modo oscuro solo en un foro de expertos | "¿Cuál es el problema?" | No representativa; muestreo aleatorio; más n no lo arregla |
| **Parámetro/estadístico** | ¿El número sale de todos o de una parte? | "El 68% de 200 encuestados, ¿qué es?" | Estadístico (p̂) |
| **Estimadores** | Tiro al blanco: insesgado apunta bien; eficiente agrupa los tiros | "¿Diferencia entre estimador y estimación?" | Regla vs. número |
| **Muestreo** | Lista de recibos: sorteo simple vs. uno cada k = N/n | "2000 recibos, muestra de 100: ¿cómo hacés el sistemático?" | k = 20, inicio al azar |
| **Error muestral y TLC** | Sacar muchas muestras: cada x̄ da distinto y juntas forman una campana alrededor de μ | "¿La media de tu muestra es igual a μ?" | No; error muestral; x̄ − μ |
| **Intervalo de confianza** | μ está quieto; lo que cambia es el intervalo de cada muestra | "¿Qué significa 95%?" | Confiabilidad del **procedimiento** |

> **Ojo con este punto del TAI:** qué es "población" depende de cómo se plantee. En la **consigna 8**, los **330 hogares se toman como población**, así que su media (≈ $1.388.220) es un **parámetro** μ y las medias de las muestras de 20 son **estadísticos** x̄. Si en cambio se habla de **todos los hogares del Gran Rosario**, los 330 son una **muestra** y esa media es un estadístico. Mariano tiene que **aclarar cuál es la población** antes de responder.

---

# PARTE F: TEORÍA COMPLETA, TAI, BANCO DE PREGUNTAS Y MACHETE

Material de estudio armado desde los apuntes de la cátedra. Las referencias "cap. N" apuntan a los capítulos de esta parte. Los resultados con "tus" son los del TAI de Mariano.

### 1. El coloquio en 1 minuto

| Qué | Cómo es |
|---|---|
| Duración | Unos **15 minutos**, por videollamada, con cámara y micrófono |
| Tutora | **Daniela (Isla Zuvialde).** Busca que **entiendas el concepto y por qué lo aplicás**, no fórmulas |
| Preguntas | **4 en total: 2 de la U3 y 2 de la U4.** Algunos tutores las sacan de un formulario de unas 10 preguntas, al azar |
| U3 | Te leen **un caso** y tenés que decir **qué modelo usás, por qué, cuáles son los parámetros y cuál es la variable** |
| U4 | Teoría e interpretación: muestra, sesgo, parámetro vs. estadístico, TLC, qué significa el 95% |
| TAI | Te pueden preguntar por **tus** consignas (5 a 8). La **consigna 8** fue la que más se les borró a tus compañeros |
| R | **No se evalúa** |

#### 🔑 La fórmula para responder cualquier pregunta

> **1. QUÉ** es o qué uso → **2. POR QUÉ** (las condiciones que lo justifican) → **3. QUÉ SIGNIFICA** (interpretación o decisión)

*Ejemplo:* "Uso la **Hipergeométrica** (qué), porque es **sin reposición** y la muestra es más del 5% de la población (por qué). El resultado me da **la probabilidad de que, de los hogares que elegí, exactamente tantos sean inquilinos** (qué significa)."

#### 🛟 Frases salvavidas (si te trabás)

- "Para elegir el modelo, primero me fijo si la variable **cuenta** o **mide**."
- "Ese es un **parámetro** porque describe a la población; este es un **estadístico** porque lo calculo con la muestra."
- "La muestra **no es la población**, así que su media se va a parecer, pero no va a ser exactamente igual: eso es el **error muestral**."
- "¿Me podés repetir el caso? Quiero identificar bien la población y la variable." (Pedir esto está bien visto.)

---

### 2. El mapa: ¿qué modelo uso?

```
                    ¿Qué hace la variable X?
                 ┌──────────────┴──────────────┐
           CUENTA (discreta)              MIDE (continua)
           valores 0, 1, 2...          ingreso, tiempo, ms
                 │                              │
     ┌───────────┴───────────┐              NORMAL
 ¿Cuento ÉXITOS en       ¿Cuento SUCESOS        parámetros μ y σ
  n pruebas?              en un INTERVALO
     │                    de tiempo/espacio?
     │                         │
     │                      POISSON
     │                     parámetro λ
 ¿Con reposición, o sin reposición y n/N ≤ 0,05?
     ├── SÍ  → BINOMIAL        (n, P)
     └── NO  → HIPERGEOMÉTRICA (N, K, n)   (sin reposición y n/N > 0,05)
```

*Fuente: resumen de la cátedra "Modelos probabilísticos para variables aleatorias discretas" (S11).*

---

## Bloque I: UNIDAD 3, VARIABLES ALEATORIAS Y MODELOS

### 3. Variable aleatoria (VA)

*Fuente: SEMANA 10, págs. 1 a 5.*

#### Idea simple
Una **variable aleatoria representa numéricamente a cada posible resultado de un experimento aleatorio** (definición de la cátedra). Antes de hacer el experimento **no sabés qué valor va a salir**: solo sabés qué valores puede tomar y con qué probabilidad.

> 💻 **En sistemas:** experimento = "miro la API durante 10 segundos". VA: **X = cantidad de requests que llegan**. Puede valer 0, 1, 2, 3...

#### Discreta vs. continua

| | **Discreta** | **Continua** |
|---|---|---|
| Qué hace | **Cuenta** | **Mide** |
| Valores | Aislados: 0, 1, 2... | Cualquier valor de un intervalo |
| Ejemplos | Hogares inquilinos, formularios por hora, bugs | ITF, latencia en ms, tiempo de ejecución |
| Modelos | Binomial, Hipergeométrica, Poisson | Normal |
| Probabilidad de un valor exacto | Puede ser mayor que 0: P(X = 4) | **Siempre es 0**: se calculan áreas entre dos valores |

#### Cómo se escribe

| Símbolo | Nombre | Qué responde |
|---|---|---|
| f(x) = P(X = x) | Función de **cuantía** (discreta) o de **densidad** (continua) | ¿Qué probabilidad tiene ese valor? |
| F(x) = P(X ≤ x) | Distribución **acumulada** | ¿Qué probabilidad hay de que valga **como máximo** x? |
| E(x) = Σ x·P(x) | **Esperanza** o valor esperado | El **promedio a largo plazo** si repetís el experimento muchísimas veces |
| V(x) = Σ x²·P(x) − [E(x)]² | **Varianza** | Cuánto se **dispersan** los valores alrededor de E(x) |
| DS(x) = √V(x) | **Desviación** | La dispersión en las **mismas unidades** que X |

#### ⚠️ Ojo con...
- **E(x) no es "lo que va a pasar".** Es el promedio a largo plazo. Si E(x) = 2 requests, en un intervalo pueden llegar 0 y en otro 5.
- La suma de todas las probabilidades da **1**.

---

### 4. Modelo Binomial

*Fuentes: SEMANA 10 y resumen de modelos discretos (S11).*

#### Idea simple
Repetís **n veces** una prueba que tiene solo **dos resultados** (éxito o fracaso), siempre con la **misma probabilidad de éxito P**, y las pruebas son **independientes**. X cuenta **cuántos éxitos** hubo.

#### Cuándo se usa (criterio de la cátedra)
- Población **infinita**, **o**
- Muestreo **con reposición**, **o**
- Muestreo **sin reposición y n/N ≤ 0,05** (la muestra es tan chica que sacar un elemento casi no cambia P).

#### Parámetros y valores de X

| Parámetro | Qué es |
|---|---|
| **n** | Tamaño de la muestra, o cantidad de veces que se repite la prueba |
| **P** | Probabilidad de éxito en cada prueba |
| **Valores de X** | **De 0 a n** |

> 💻 **En sistemas:** corrés **20 tests** y cada uno falla con probabilidad 0,1, sin depender de los demás. X = cantidad de tests que fallan → Binomial(n = 20, P = 0,1).

#### ⚠️ Ojo con...
- La clave es **"siempre la misma P"**. Si al sacar un elemento cambia la proporción de lo que queda (población chica y sin reposición), **ya no es Binomial**.

---

### 5. Modelo Hipergeométrico ⭐ (salió en casi todos los coloquios)

*Fuentes: SEMANA 11 Hipergeométrico-Poisson, POWERPOINT semana 11, resumen S11.*

#### Idea simple
Tenés una **población finita** de N elementos, de los cuales **K son "éxitos"**. Sacás una muestra de n elementos **sin reposición**. X cuenta **cuántos éxitos** quedaron en la muestra. Como no devolvés lo que sacás, **cada extracción cambia la probabilidad de la siguiente**.

#### Cuándo se usa
- Muestreo **sin reposición y n/N > 0,05**.

#### Parámetros y valores de X

| Parámetro | Qué es | En tu TAI (consigna 5) |
|---|---|---|
| **N** | Tamaño de la **población** | 330 hogares |
| **K** (o M) | Cantidad de **éxitos en la población** | 70 hogares inquilinos |
| **N − K** | Cantidad de **fracasos en la población** | 260 no inquilinos |
| **n** | Tamaño de la **muestra** | 15 hogares |
| **X** | Cantidad de éxitos **en la muestra** | Hogares inquilinos entre los 15 |
| **Valores de X** | **De 0 hasta el menor entre n y K** | De 0 a 15 |

**¿Por qué los fracasos son N − K?** Porque la población se divide en dos grupos: si de N elementos K son éxitos, el resto (N − K) son fracasos.

**¿Por qué X no puede pasar de n ni de K?** No podés tener más éxitos que elementos en la muestra (n), ni más éxitos que los que existen en la población (K).

#### Tus resultados (consigna 5)

| Pregunta | Planteo | Resultado | Qué significa |
|---|---|---|---|
| 5.1 Exactamente 4 inquilinos | P(X = 4) | **0,2050** | En 1 de cada 5 muestras de 15 hogares, aproximadamente, salen exactamente 4 inquilinos |
| 5.2 Más de 8 inquilinos | P(X > 8) = 1 − P(X ≤ 8) | **0,0009** | Casi imposible: lo esperable son unos 3 inquilinos (15 · 70/330 ≈ 3,18) |
| 5.3 A lo sumo 6 inquilinos | P(X ≤ 6) | **0,9781** | Casi seguro que salen 6 o menos |

#### ⚠️ Ojo con... (preguntas trampa)
- **El caso de los compañeros:** "300 hogares, tomo 20, ¿cuántos son propietarios?" → n/N = 20/300 = **0,067 > 0,05** y es sin reposición → **Hipergeométrica**. Un compañero dijo Binomial y lo corrigieron.
- **Tu propio TAI:** 15/330 = **0,045 ≤ 0,05**, así que por la regla del 5% **también se podía aproximar con una Binomial**. La Hipergeométrica es el modelo **exacto** para muestreo sin reposición en población finita. Si te lo preguntan: *"Usé la Hipergeométrica porque es el modelo exacto: la muestra es sin reposición y la población es finita. Como n/N da 0,045, la Binomial también habría sido una buena aproximación."*

---

### 6. Modelo de Poisson

*Fuentes: SEMANA 11 Hipergeométrico-Poisson, POWERPOINT semana 11.*

#### Idea simple
Contás **cuántos sucesos ocurren en un intervalo** (de tiempo o de espacio), cuando ocurren de forma **independiente** y a una **tasa promedio constante**. No hay un "n" de intentos: hay un **intervalo**.

#### Parámetro y valores de X

| Parámetro | Qué es |
|---|---|
| **λ (lambda)** | **Cantidad promedio de sucesos en el intervalo** que te preguntan |
| **Valores de X** | **0, 1, 2, 3...** sin un máximo fijo |

#### 🔑 Reescalar λ (te lo van a preguntar)
λ tiene que estar **en el mismo intervalo que la pregunta**. Se hace con una regla de tres:

| Dato | Intervalo de la pregunta | λ nuevo |
|---|---|---|
| 12 formularios por hora | 15 min = 1/4 h | 12 · 1/4 = **3** |
| 12 formularios por hora | 30 min = 1/2 h | 12 · 1/2 = **6** |
| 12 formularios por hora | 45 min = 3/4 h | 12 · 3/4 = **9** |

#### Tus resultados (consigna 7)

| Pregunta | λ | Planteo | Resultado |
|---|---|---|---|
| 7.1 Exactamente 4 en 15 min | 3 | P(X = 4) | **0,1680** |
| 7.2 Como máximo 5 en 30 min | 6 | P(X ≤ 5) | **0,4457** |
| 7.3 Menos de 7 en 45 min | 9 | P(X < 7) = P(X ≤ 6) | **0,2068** |

> 💻 **Decisión en sistemas:** con λ = 9 formularios cada 45 minutos, hay solo un 21% de probabilidad de recibir menos de 7. Si el servidor se dimensionara para 6 formularios cada 45 minutos, se quedaría corto casi el 80% de las veces.

#### ⚠️ Ojo con...
- Te preguntaron: **"¿Cuál es el símbolo de la constante?"** → **λ (lambda)**. **"¿Cómo se escribe recibir 4 formularios?"** → **P(X = 4)**.

---

### 7. Modelo Normal ⭐

*Fuentes: SEMANA 12 Modelo Normal, repaso de la Normal (S15).*

#### Idea simple
Es el modelo para **variables continuas** (que **miden**) con forma de **campana**: la mayoría de los valores se juntan cerca del promedio y cuanto más te alejás, menos frecuentes son.

#### Parámetros (te los preguntaron a todos)

| Parámetro | Qué es | Qué hace en el gráfico |
|---|---|---|
| **μ (media)** | El **centro** de la campana | **Mueve** la campana a izquierda o derecha. Ahí está el pico (la moda) |
| **σ (desviación estándar)** | La **dispersión** | Hace la campana **más ancha y baja** (σ grande) o **más angosta y alta** (σ chica) |

#### Propiedades (cátedra)
- **Simétrica** alrededor de μ, con el máximo en x = μ.
- El **área total bajo la curva es 1**. **La probabilidad es un área**: P(a ≤ X ≤ b) = área entre a y b.
- **P(X = un valor exacto) = 0**, por eso en la Normal "menos de" y "a lo sumo" dan lo mismo.
- **Regla 68-95-99,7:** dentro de μ ± 1σ queda cerca del 68% de los valores; dentro de μ ± 2σ, cerca del 95%; dentro de μ ± 3σ, cerca del 99,7%.

```
              ▲  pico en μ
            ▄███▄
          ▄███████▄
       ▄▄███████████▄▄
  ▁▁▄▄███████████████████▄▄▁▁
  ─────┼─────┼─────┼─────┼─────►
     μ−2σ  μ−σ    μ    μ+σ  μ+2σ
           └── 68% ──┘
```

#### Estandarización Z
Como hay infinitas normales (una por cada μ y σ), se transforma X en una **normal estándar Z** (μ = 0, σ = 1):

> **Z = (X − μ) / σ** → **cuántas desviaciones estándar está X por encima (+) o por debajo (−) de la media.**
>
> Biondi preguntó "¿qué va en el denominador?" → **σ** (y en la Z de la media muestral, **σ/√n**; ver cap. 14).

#### Qué lado de la curva tomás

| Te piden | Lado | Cómo se calcula |
|---|---|---|
| "menos de", "a lo sumo", "como máximo" | **Izquierda** | P(X ≤ a) |
| "más de", "por lo menos", "como mínimo" | **Derecha** | P(X > a) = 1 − P(X ≤ a) |
| "entre a y b" | **El medio** | P(X ≤ b) − P(X ≤ a) |

#### Tus resultados (consigna 6): ITF de Gran Rosario
Con μ ≈ $1.388.220 y σ ≈ $1.147.315 (calculados sobre los 330 hogares):

| Pregunta | Lado | Resultado | Qué significa |
|---|---|---|---|
| 6.1 ITF de por lo menos $350.000 | Derecha | **0,8172** | El 82% de los hogares supera los $350.000 |
| 6.2 ITF entre $250.000 y $300.000 | Medio | **0,0109** | Muy pocos hogares (1%) caen en esa franja tan angosta |
| 6.3 ITF menor que $450.000 | Izquierda | **0,2067** | Uno de cada cinco hogares, aproximadamente, gana menos de $450.000 |

Para 6.1: Z = (350.000 − 1.388.220) / 1.147.315 ≈ **−0,90**. $350.000 está casi una desviación estándar **por debajo** de la media, así que la mayor parte del área queda a su derecha.

#### ⚠️ Ojo con... (criterio crítico que suma puntos)
- σ es casi tan grande como μ. Con esos valores, el modelo Normal le asigna un **11% de probabilidad a ingresos negativos**, que no existen. Eso indica que el ITF real es **asimétrico** (muchos hogares con ingresos medios y pocos con ingresos muy altos), y la Normal es **una aproximación**. Si te preguntan "¿la Normal es un buen modelo para el ITF?", esta es una gran respuesta.

---

### 8. Traductor de palabras a signos

*Fuente: resumen de modelos discretos (S11).*

| Palabra del enunciado | Signo | Discretas (Binomial, Hiper, Poisson) | Normal |
|---|---|---|---|
| exactamente a | = | P(X = a) | No tiene sentido (vale 0) |
| a lo sumo, como máximo | ≤ | P(X ≤ a) | P(X ≤ a) |
| menos de a | < | **P(X ≤ a − 1)** | P(X ≤ a) |
| por lo menos, como mínimo | ≥ | **1 − P(X ≤ a − 1)** | 1 − P(X ≤ a) |
| más de a | > | 1 − P(X ≤ a) | 1 − P(X ≤ a) |

> **¿Por qué la diferencia?** En las discretas, "menos de 7" es "6 o menos" porque los valores son enteros. En la Normal, un valor exacto tiene probabilidad 0, así que < y ≤ dan lo mismo.

---

## Bloque II: UNIDAD 4, INFERENCIA ESTADÍSTICA

### 9. Estadística descriptiva vs. inferencial ⭐

*Fuente: A1 Inferencia Estadística, sección 1.*

| Descriptiva | Inferencial |
|---|---|
| **Describe** los datos observados | **Estima** características de una población |
| Trabaja con los datos disponibles | Trabaja con **muestras** |
| Calcula medias, porcentajes, gráficos | Usa esos cálculos como **estimadores** |
| No generaliza | **Generaliza con incertidumbre** |
| "¿Qué muestran estos datos?" | "¿Qué puedo concluir sobre el total?" |

> **Pregunta real:** "Con una muestra de 50 datos, ¿qué hace la descriptiva y qué la inferencial?"
> **Respuesta modelo:** "La **descriptiva** resume esos 50 datos: calcula su media, su desvío y arma gráficos, y describe lo que pasó en esa muestra. La **inferencial** usa esos resultados para **estimar** lo que pasa en toda la población, por ejemplo con un intervalo de confianza, sabiendo que hay incertidumbre porque son solo 50 datos."

---

### 10. Población, muestra y sesgo ⭐

*Fuente: A1 Inferencia Estadística, secciones 2 a 4.*

| Concepto | Qué es | Ejemplo en una API |
|---|---|---|
| **Población** | Todo el conjunto sobre el que quiero concluir | Todas las peticiones de la API |
| **Muestra** | La parte que efectivamente observo | 500 peticiones medidas |
| **Unidad de análisis** | Qué observo individualmente | Cada petición |
| **Variable de interés** | Qué característica mido | Tiempo de respuesta en ms |

**¿Por qué se usa una muestra?** Porque medir a toda la población (un **censo**) suele ser **imposible, lento o caro**. A veces la población es infinita (todas las peticiones futuras) y a veces medir destruye lo que medís.

**Representatividad:** la muestra tiene que **reflejar a la población**. *"Una muestra pequeña pero bien seleccionada puede ser más útil que una muestra enorme pero sesgada"* (cátedra).

> **Pregunta real (sale del apunte, con el ejemplo del modo oscuro):** "Se hace una encuesta a usuarios, pero se publica solo en un foro de expertos. ¿Cuál es el problema y cómo lo arreglás?"
> **Respuesta modelo:** "El problema es el **sesgo**: la muestra **no es representativa**, porque los usuarios avanzados pueden opinar distinto que los que usan la app de vez en cuando. Aunque los cálculos estén bien, la conclusión no se puede generalizar a todos los usuarios. Se arregla con un **muestreo aleatorio**: elegir al azar entre **todos** los usuarios, por ejemplo desde la base de datos, para que cada uno tenga probabilidad conocida de ser elegido."

Otros sesgos típicos en sistemas (cátedra): los **logs** registran mejor a los usuarios activos, las **encuestas voluntarias** atraen opiniones extremas, los **beta testers** toleran más errores y los datos por **cookies** excluyen a quien no las acepta.

---

### 11. Parámetro vs. estadístico (criterios de notación) ⭐

*Fuente: A1 Inferencia Estadística, secciones 5 a 7.*

| Se refiere a | Población → **PARÁMETRO** (fijo, casi siempre desconocido) | Muestra → **ESTADÍSTICO** (se calcula, cambia con cada muestra) |
|---|---|---|
| Tamaño | **N** | **n** |
| Media | **μ** | **x̄** |
| Varianza | **σ²** | **s²** (divide por n − 1) |
| Desviación | **σ** | **s** |
| Proporción | **p** = K/N | **p̂** = x/n |

> 🧠 **Truco:** las **letras griegas** son de la **población** y las **latinas**, de la **muestra**.

> **Pregunta real:** "En este caso, ¿el dato es un parámetro o un estadístico?"
> **Cómo responder:** preguntate **de dónde sale el número**. ¿De **todos** los elementos? Es un **parámetro**. ¿De una **parte**? Es un **estadístico**. *Ejemplo: "el 68% de los 200 usuarios encuestados prefiere modo oscuro" → es un estadístico (p̂ = 0,68), porque sale de una muestra de 200.*

---

### 12. Estimador, estimación puntual, insesgadez y eficiencia

*Fuentes: A1 Inferencia (secciones 7 y 8) y A1 Muestreo y TLC (sección 3.1).*

| Concepto | Qué es | Ejemplo |
|---|---|---|
| **Estimador** | La **regla o fórmula** para aproximar el parámetro. Pensalo como una **función**: recibe la muestra y devuelve un número | x̄ = Σxᵢ / n |
| **Estimación** | El **valor** que da esa regla con una muestra concreta | x̄ = 120 ms |
| **Estimación puntual** | Usar **un solo número** para aproximar el parámetro | "El tiempo promedio se estima en 120 ms" |

- **Insesgadez:** un estimador es **insesgado** cuando **en promedio acierta**: si tomaras muchísimas muestras, los errores positivos y negativos se compensan y el promedio de las estimaciones da el parámetro. La cátedra lo dice así: *"la media muestral es un estimador sin sesgo de la media poblacional"*. Por eso s² divide por **n − 1**: para que funcione mejor como estimador de σ².
- **Eficiencia:** entre dos estimadores insesgados, es **más eficiente el que varía menos** de una muestra a otra (menor varianza, o menor error estándar). Las estimaciones quedan más cerca del parámetro. *(No figura en los PDF descargados; se ve en el video "Estimadores" de la S13.)*

> ⚠️ **Ojo:** la estimación puntual se comunica como **aproximación**: "se estima que...", "a partir de la muestra...". **Nunca** como "todas las peticiones tardan 120 ms".

---

### 13. Tipos de muestreo probabilístico

*Fuente: A1 Muestreo y TLC, sección 2.* En todos, cada elemento tiene una **probabilidad conocida** de ser elegido.

| Tipo | Cómo funciona | Ventaja | Cuidado |
|---|---|---|---|
| **Aleatorio simple** ⭐ | Cada elemento tiene **la misma probabilidad**. Se numera a todos y se sortea | El más simple | Necesitás la **lista completa** |
| **Sistemático** ⭐ | Calculás **k = N/n**, elegís un inicio al azar y tomás **uno cada k** | Rápido | Si la lista tiene un **patrón periódico**, sesga |
| Estratificado | Dividís en **grupos (estratos)** y sorteás dentro de cada uno | Ningún grupo queda afuera | Hay que conocer los grupos |
| Por conglomerados | Sorteás **grupos naturales** (regiones, sucursales) | Más barato | Menos preciso si los grupos son distintos |

> *Ejemplo sistemático (cátedra):* 2000 recibos y una muestra de 100 → k = 2000/100 = **20**. Si el inicio al azar es 18, se toman los recibos 18, 38, 58...

---

### 14. Error muestral, error estándar y TLC ⭐⭐

*Fuente: A1 Muestreo y TLC, secciones 3 a 8.*

#### Error muestral
> **¿La media de la muestra es igual a la de la población?** **No**, en general. La diferencia **x̄ − μ** es el **error de muestreo**. **No es un error de cálculo**: existe porque la muestra es **solo una parte** de la población. Puede ser **positivo** (x̄ > μ) o **negativo** (x̄ < μ).

#### Distribución muestral de la media
Si sacás **muchas muestras** del mismo tamaño n, cada una da **una x̄ distinta**. La distribución de todas esas medias es la **distribución muestral de la media**. Tiene tres propiedades:

1. **El promedio de todas las x̄ es μ:** acierta en promedio, es **insesgada**.
2. **Las x̄ varían menos que los datos individuales**, porque cada media resume varios datos.
3. **Por el TLC, tiene forma normal.**

#### Error estándar
> **σx̄ = σ / √n** → mide **cuánto varían las medias muestrales** alrededor de μ.

- **A mayor n, menor error estándar:** las medias son más estables y la estimación es más precisa.
- No es lineal: **para reducir el error a la mitad, hay que multiplicar n por 4**.
- ⚠️ **Aumentar n no arregla una muestra sesgada.**

#### Teorema del Límite Central (TLC)
> **Sea cual sea la forma de la población, la distribución de las medias muestrales se aproxima a una Normal con media μ y desviación σ/√n, y la aproximación mejora a medida que n crece.**

| Población | ¿Cuándo las x̄ son normales? |
|---|---|
| Normal | Con **cualquier n** |
| Simétrica | Con n chico (por ejemplo, 10) |
| Asimétrica o con colas pesadas | Hace falta **n ≥ 30** (referencia práctica, **no una garantía**) |

**Por qué importa:** permite usar la Normal para hacer inferencia **aunque la población no sea normal**, como el ITF, que es asimétrico.

#### Z para la media muestral
> **Z = (x̄ − μ) / (σ/√n)** → cuántos **errores estándar** está la media muestral de μ. En el denominador va el **error estándar**, no σ sola.

> **Pregunta real:** "¿Qué podés hacer para acercarte lo más posible a la media poblacional?"
> **Respuesta modelo:** "**Aumentar el tamaño de la muestra**, porque el error estándar σ/√n baja y las medias muestrales quedan más cerca de μ. Además, la muestra tiene que ser **aleatoria**, porque con sesgo no sirve agrandarla. Y por el **TLC**, con n ≥ 30 las medias se distribuyen de forma aproximadamente normal alrededor de μ, así que puedo medir cuánto me estoy equivocando."

---

### 15. Intervalos de confianza para la media (σ conocida) ⭐⭐

*Fuente: A2 Intervalos de Confianza con Varianza Conocida.*

#### Idea simple
En vez de dar **un solo número** (la estimación puntual), das un **rango de valores razonables** para μ:

> **IC = x̄ ± z · σ/√n** → **estimación puntual ± margen de error**

| Pieza | Qué es |
|---|---|
| **x̄** | El **centro** del intervalo: la mejor estimación puntual |
| **z** | El valor crítico según el nivel de confianza: **90% → 1,645 · 95% → 1,96 · 99% → 2,58** |
| **σ/√n** | El **error estándar** |
| **z · σ/√n** | El **margen de error** |

#### 🔑 Qué significa el 95% (la trampa más grande)

| ❌ INCORRECTO | ✅ CORRECTO |
|---|---|
| "Hay 95% de probabilidad de que μ esté en este intervalo" | "Si repitiera **muchas veces** el muestreo y el cálculo, **aproximadamente el 95% de los intervalos** construidos así **contendrían a la verdadera μ**" |
| "El parámetro tiene 95% de probabilidad de ser correcto" | "El 95% es la **confiabilidad del procedimiento**, no del parámetro" |

**¿Por qué?** Porque **μ es un valor fijo** (aunque no lo conozcamos). Lo que **cambia** de muestra en muestra es **el intervalo**. Cada intervalo concreto contiene a μ o no lo contiene.

#### ¿Qué pasa con el ancho del intervalo?

| Si... | El intervalo se hace... | Por qué |
|---|---|---|
| Subo la **confianza** (95% → 99%) | **Más ancho** | z sube de 1,96 a 2,58: para estar más seguro, abarcás más |
| Aumento **n** | **Más angosto** | σ/√n baja: hay más información y más precisión |
| σ es más grande | **Más ancho** | Los datos varían más |

#### Ejemplo (cátedra, rendimiento de software)
n = 50 sesiones, x̄ = 3,2 s, σ = 0,6 s, 95%:
- Error estándar = 0,6/√50 ≈ 0,085
- Margen = 1,96 · 0,085 ≈ 0,17
- **IC 95% = [3,03 ; 3,37] segundos**

**Interpretación:** "Con 95% de confianza, el tiempo promedio de respuesta de la aplicación está entre 3,03 y 3,37 segundos."

#### Condiciones para usar esta fórmula
Muestra **aleatoria (sin sesgo)**, observaciones **independientes**, **σ conocida** y x̄ **normal** (población normal, o TLC con n grande).

---

### 16. Consigna 8 del TAI ⭐⭐ (a tus compañeros se les borró)

**Qué pedía:** tomar los 330 hogares de Gran Rosario **como población**, sacar **6 muestras de 20 hogares** por muestreo aleatorio simple **con reposición**, calcular el **ITF promedio de cada una** y responder:

| Pregunta de la consigna | Respuesta modelo |
|---|---|
| **¿Coinciden los promedios de las muestras con el parámetro?** | **No.** El parámetro es **μ ≈ $1.388.220** (media de los 330 hogares). Cada x̄ da distinto y **ninguna coincide exactamente**. La diferencia x̄ − μ es el **error muestral**: no es un error de cálculo, pasa porque cada muestra tiene solo 20 de los 330 hogares |
| **¿Cómo son los promedios muestrales entre sí?** | **Distintos entre sí**: cada muestra tiene hogares diferentes. Algunos quedan **por encima** de μ y otros **por debajo**, **alrededor de μ** |
| **¿Qué significa que unos queden arriba y otros abajo?** | Que la media muestral es **insesgada**: los errores positivos y negativos **se compensan**, y el promedio de muchas x̄ se acerca a μ |
| **¿Y si alguna coincidiera con μ?** | Sería **casualidad**, no lo esperable. Con otra muestra volvería a cambiar |
| **Conclusión en contexto** | Una muestra de 20 hogares sirve para **estimar** el ingreso promedio de Gran Rosario, pero con **incertidumbre**. Para estimar mejor: **muestras más grandes** (error estándar σ/√n más chico) y **aleatorias**; y en vez de un solo número, dar un **intervalo de confianza** |

> ⚠️ En tu carpeta `TPI/Entrega/` no está el script de la consigna 8. Si la entregaste, buscá tus 6 promedios y anotalos acá, porque te pueden preguntar por **tus** números. Video de la cátedra: [Tutorial de la consigna 8](https://youtu.be/5nepICa3uH4).

---

### 17. El caso de los 300 clicks (pregunta que desconcertó a un compañero)

> **"En una aplicación se registraron 300 clicks. ¿Qué podés decir? ¿Qué podés inferir?"**

**Respuesta modelo (aplica el procedimiento de la cátedra):**
"Con un dato suelto no puedo inferir nada todavía. Primero tengo que definir:
1. **La población:** ¿sobre quiénes quiero concluir? ¿Todos los usuarios, todas las sesiones?
2. **La unidad de análisis:** **clicks no es lo mismo que usuarios.** 300 clicks pueden ser de 300 personas o de 3. Con **login** podría identificar a cada usuario y contar personas reales.
3. **La variable y el período:** ¿clicks en qué intervalo de tiempo?
4. **Cómo se obtuvo el dato:** ¿es una muestra? ¿Es aleatoria o está sesgada?

Recién con eso puedo elegir un estimador (por ejemplo, clicks promedio por usuario) e inferir."

*Base: A1 Inferencia, sección 3: "No es lo mismo estudiar usuarios que sesiones, sesiones que clics".*

---

## Bloque III: PRÁCTICA

### 18. Mini casos para identificar el modelo (practicá en voz alta)

| # | Caso | Modelo |
|---|---|---|
| 1 | De **330** hogares (70 inquilinos) elijo **15 sin reposición**. ¿Cuántos inquilinos? | Hipergeométrica (exacta). n/N = 0,045, así que la Binomial también aproxima |
| 2 | De **300** hogares elijo **20 sin reposición**. ¿Cuántos propietarios? | **Hipergeométrica** (20/300 = 0,067 > 0,05) |
| 3 | El servidor recibe **12 formularios por hora**. ¿Probabilidad de 4 en 15 min? | **Poisson**, λ = 3 |
| 4 | ¿Probabilidad de que un hogar tenga **ITF > $350.000**? | **Normal** (μ, σ). Lado derecho |
| 5 | Corro **20 tests independientes**, cada uno falla con P = 0,1. ¿Cuántos fallan? | **Binomial** (n = 20, P = 0,1) |
| 6 | Tiempo de respuesta de consultas SQL, con μ = 200 ms y σ = 40 ms | **Normal** (mide un tiempo: continua) |
| 7 | Bugs reportados **por semana**, con promedio de 5 | **Poisson** (sucesos en un intervalo) |
| 8 | Reviso **10 de 40** módulos sin repetir; 8 de los 40 tienen bugs. ¿Cuántos con bugs en mi muestra? | **Hipergeométrica** (10/40 = 0,25 > 0,05) |
| 9 | Elijo **50 usuarios de 1.000.000** sin reposición; el 30% usa modo oscuro | **Binomial** (n/N ≈ 0 ≤ 0,05) |

---

### 19. Simulacro: cómo practicar

1. Leés la pregunta del cap. 20 **en voz alta**.
2. Respondés **en voz alta sin mirar**, con la fórmula **qué → por qué → qué significa**. Si podés, **grabate**.
3. Recién después leés la respuesta modelo y corregís lo que faltó.
4. **Con el tutor:** pedile "simulacro" y te hace de Daniela, con una pregunta por turno y devolución.

---

### 20. Banco de preguntas reales (con respuesta modelo)

#### Unidad 3

| # | Pregunta (salió en coloquios) | Respuesta modelo (resumida) |
|---|---|---|
| 1 | ¿Qué es una variable aleatoria? | Es la que **representa numéricamente** cada resultado de un experimento aleatorio. Antes de hacerlo no sé qué valor va a tomar, solo sus valores posibles y sus probabilidades. Puede ser **discreta** (cuenta) o **continua** (mide) |
| 2 | Te doy un caso: ¿Binomial, Poisson o Hipergeométrica? ¿Por qué? | Uso el **mapa** (cap. 2): ¿cuenta o mide? ¿Éxitos en n pruebas o sucesos en un intervalo? ¿Con o sin reposición? ¿n/N ≤ 0,05? |
| 3 | 300 hogares, tomo 20: ¿cuántos son propietarios? | **Hipergeométrica:** sin reposición y 20/300 = 0,067 > 0,05. N = 300, K = propietarios en la población, n = 20, X = propietarios en la muestra |
| 4 | En la Hipergeométrica, ¿qué es N, n y K? ¿Por qué N − K? | N = población, K = éxitos en la población, n = muestra. N − K son los **fracasos** de la población: lo que queda |
| 5 | ¿Qué valores puede tomar X? | Binomial: 0 a n. Hiper: 0 hasta el menor entre n y K. Poisson: 0, 1, 2... sin máximo. Normal: **cualquier valor real** (continua) |
| 6 | ¿Cuáles son los parámetros de la Binomial? | **n** (cantidad de pruebas) y **P** (probabilidad de éxito, constante) |
| 7 | 12 formularios por hora: ¿cuántos en 15 min? ¿Símbolo? ¿Proceso? | **3**. Símbolo **λ**. Regla de tres: 12 · (15/60) = 3, porque λ tiene que estar en el intervalo de la pregunta |
| 8 | ¿Cómo escribís "recibir 4 formularios"? | **P(X = 4)** |
| 9 | ITF > 350.000: ¿qué forma tiene la distribución? ¿Cuál es el centro? ¿Qué lado tomás? | **Campana** (Normal), simétrica. El centro es **μ**. Tomo el lado **derecho**: P(X > 350.000) = 1 − P(X ≤ 350.000) |
| 10 | ¿Cuáles son los parámetros de la Normal y qué hace la media en el gráfico? | **μ y σ.** μ es el centro y **desplaza** la campana; σ la hace **más ancha o más angosta** |
| 11 | ¿En qué casos se usa la Normal? | Con variables **continuas** (que miden: ingresos, tiempos, memoria) con forma de campana. También para las **medias muestrales**, por el TLC |
| 12 | ¿Qué es la estandarización? ¿Qué va en el denominador de Z? | Pasar X a Z = (X − μ)/σ, que dice **cuántas σ** está X de la media. En el denominador va **σ** (para la media muestral, **σ/√n**) |
| 13 | ¿Por qué en tu consigna 5 usaste Hipergeométrica? | Porque es **sin reposición y la población es finita** (N = 330): es el modelo exacto. n/N = 0,045, así que la Binomial habría aproximado bien |

#### Unidad 4

| # | Pregunta (salió en coloquios) | Respuesta modelo (resumida) |
|---|---|---|
| 14 | Diferencia entre estadística descriptiva e inferencial | Ver cap. 9: la descriptiva **resume** los datos observados; la inferencial **estima** la población a partir de la muestra, con incertidumbre |
| 15 | ¿Para qué se usa una muestra y qué es? | Es la **parte de la población que observo**. Se usa porque el censo es **imposible, lento o caro** |
| 16 | Encuesta publicada solo en un foro de expertos: ¿cuál es el problema? | **Sesgo:** la muestra no es representativa. Se arregla con **muestreo aleatorio** entre todos los usuarios |
| 17 | ¿Este dato es un parámetro o un estadístico? | ¿Sale de **toda** la población? Es un **parámetro** (μ, σ, p). ¿De una **parte**? Es un **estadístico** (x̄, s, p̂) |
| 18 | ¿La media de una muestra es igual a la de la población? | **No**, en general. La diferencia es el **error muestral**: no es un error de cálculo, sale de observar solo una parte |
| 19 | ¿Cómo te acercás a la media poblacional? | Con **n más grande** (σ/√n baja), una muestra **aleatoria**, y por el **TLC** las x̄ se distribuyen normal alrededor de μ |
| 20 | ¿Qué dice el TLC? ¿Por qué n ≥ 30? | Las **medias muestrales** se distribuyen de forma aproximadamente **normal** alrededor de μ, **sea cual sea la población**. n ≥ 30 es una **referencia práctica** para poblaciones asimétricas, no una garantía |
| 21 | 95% de confianza: ¿el parámetro tiene 95% de probabilidad de ser correcto? | **No.** μ es fijo. El 95% es la confiabilidad del **procedimiento**: el 95% de los intervalos construidos así contendrían a μ |
| 22 | ¿Qué pasa con el intervalo si subo la confianza? ¿Y si subo n? | Con más confianza, **más ancho** (z sube). Con más n, **más angosto** (σ/√n baja) |
| 23 | Consigna 8: ¿las medias muestrales coinciden con μ? ¿Cómo son entre sí? | Ver cap. 16: **no coinciden**, son **distintas entre sí** y quedan **alrededor de μ**, unas arriba y otras abajo. Error muestral; estimador insesgado |
| 24 | 300 clicks: ¿qué podés inferir? | Ver cap. 17: hay que definir **población, unidad** (clicks ≠ usuarios), **período** y **cómo se obtuvo el dato** |
| 25 | ¿Qué es un estimador insesgado? ¿Y uno eficiente? | **Insesgado:** en promedio acierta el parámetro. **Eficiente:** entre dos insesgados, el que **menos varía** |
| 26 | Muestreo aleatorio simple vs. sistemático | **Simple:** todos con la misma probabilidad, por sorteo. **Sistemático:** uno cada **k = N/n** desde un inicio al azar; cuidado con los patrones periódicos |

---

### 21. 🗒️ Machete final (para el viernes, 20 minutos)

**U3: elegir el modelo**
- ¿**Mide**? → **Normal (μ, σ)**.
- ¿Cuenta **sucesos en un intervalo**? → **Poisson (λ)**, reescalado al intervalo de la pregunta.
- ¿Cuenta **éxitos en n pruebas**? → con reposición o n/N ≤ 0,05 → **Binomial (n, P)**; sin reposición y n/N > 0,05 → **Hipergeométrica (N, K, n)**.
- Valores de X: Binomial 0..n · Hiper 0..mín(n, K) · Poisson 0, 1, 2... · Normal, cualquier real.
- Normal: campana simétrica, μ = centro, σ = ancho, la probabilidad es un **área**, P(X = a) = 0. **Z = (X − μ)/σ**.

**U4: frases clave**
- **Descriptiva** resume; **inferencial** estima la población con incertidumbre.
- **Griegas = población (parámetro: μ, σ, p, N). Latinas = muestra (estadístico: x̄, s, p̂, n).**
- Muestra **sesgada** → no representativa → se arregla con **muestreo aleatorio**. Más n **no** arregla el sesgo.
- **Error muestral** = x̄ − μ. No es un error de cálculo.
- **Error estándar = σ/√n.** Más n → menos error.
- **TLC:** las x̄ son ≈ normales alrededor de μ, sea cual sea la población (n ≥ 30 como referencia).
- **IC = x̄ ± z·σ/√n** (z = 1,645 · 1,96 · 2,58). Más confianza → más ancho. Más n → más angosto.
- **95% ≠ "95% de probabilidad de que μ esté adentro".** Es el 95% de los intervalos que contendrían a μ si repito el procedimiento.

**Respondé siempre así:** **QUÉ → POR QUÉ → QUÉ SIGNIFICA.** Y si te trabás: *"¿Me repetís el caso? Quiero identificar la población y la variable."*

---

# PARTE G: EJERCICIOS DE REPASO DE LA CÁTEDRA (UNIDAD 3)

Fuente: aula UTN, semana 15, "Repaso de la Unidad 3", cuestionarios 1, 2 y 3 (20 preguntas). Citá cada caso como C1-5 (cuestionario 1, pregunta 5). **Sin cálculos:** pedí X, éxito, modelo y por qué, parámetros y cómo se traduce lo que se pide.

## Cuestionario 1

1. Carga diaria en un Data Warehouse: el **5%** de los registros sufre una alteración (tipo o clave duplicada). Se audita una muestra aleatoria de **20 registros**. ¿Probabilidad de que los registros con errores sean **menos de 4**?
2. Un módulo tiene **10 funciones**; exactamente **3** tienen buffer overflow. Se eligen al azar y **sin reemplazo 4** funciones. ¿Probabilidad de que **más de 2** tengan el error?
3. Mismo Data Warehouse (**5%** con errores), muestra de **10 registros**. ¿Probabilidad de que **exactamente 3** tengan errores?
4. Mismo Data Warehouse (**5%**), **10 registros** auditados de forma independiente. ¿Probabilidad de que **menos de 5** tengan errores?
5. Migración a un Data Lake: el **10%** de los bloques de metadatos se corrompe. Se examinan **25 bloques**. ¿Probabilidad de que **a lo sumo 1** se corrompa?
6. Un **lote cerrado de 8** scripts de Terraform; exactamente **3** exponen credenciales. Se sacan **4 scripts diferentes**. ¿Probabilidad de que **a lo sumo 1** tenga credenciales expuestas?

## Cuestionario 2

1. El **15%** de los nodos de un clúster se desincroniza. Se examinan **18 nodos** al azar. ¿Probabilidad de que **por lo menos 4** se desincronicen?
2. El **15%** de los registros de clientes tiene datos obsoletos. Lote aleatorio de **18 registros**. ¿Probabilidad de que **como máximo 4** sean obsoletos?
3. El tiempo de ejecución de un algoritmo se distribuye **normalmente** con **media 45 ms** y **desviación 5 ms**. ¿Probabilidad de que tarde **como máximo 52 ms**?
4. El **15%** de los registros está obsoleto. Lote de **14 registros**. ¿Probabilidad de que **menos de 5** sean obsoletos?
5. Un servidor recibe en promedio **4 errores HTTP 500 por hora**. ¿Probabilidad de que en **15 minutos** registre **entre 2 y 5 errores**, ambos inclusive?
6. Soporte recibe **2,5 reportes de bugs de Safari por día laboral**. ¿Probabilidad de **como máximo 4** reportes en **2 días**?

## Cuestionario 3

1. El **40%** de los usuarios **no** hace click en un anuncio. Se eligen **10 usuarios**. ¿Probabilidad de que **más de 5 no** hagan click?
2. El **40%** no hace click. Se eligen **12 usuarios**. ¿Probabilidad de que **menos de 8 no** hagan click?
3. Una entrega de **12 microcontroladores**, de los cuales **5** tienen errores. Se eligen **4 distintos**. ¿Probabilidad de que **como máximo 2** tengan errores?
4. Un lote de **15 placas base**, **9** con fallo en el USB. Se eligen **7 diferentes**. ¿Probabilidad de que **como mínimo 4** tengan fallo?
5. Un disco tiene en promedio **0,8 errores de lectura por hora**. ¿Probabilidad de **a lo sumo 2** errores en **15 minutos**?
6. Se reportan en promedio **6 errores en tres días**. ¿Probabilidad de **exactamente 4** errores en **5 días**?
7. La latencia entre servidores es **normal** con **media 80 ms** y **desviación 10 ms**. ¿Probabilidad de que sea **mayor que 78 y menor que 84 ms**?
8. El tiempo de respuesta de un microservicio es **normal** con **media 10 ms** y **desviación 1 ms**. ¿Probabilidad de que sea **como mínimo 9,5 ms**?

---
---

## 🔒 Solucionario (para el tutor: no mostrarlo antes de que responda)

> 🧠 **Patrón de la cátedra para distinguir Binomial e Hipergeométrica:**
> - Te dan un **porcentaje** (5%, 15%, 40%) y **no** te dan el tamaño de la población → población grande o infinita → **Binomial (n, P)**.
> - Te dan un **lote cerrado con cantidades** ("10 funciones, 3 con error", "lote de 15, 9 con fallo") y sacás **sin reposición** → **Hipergeométrica (N, K, n)**.

| Preg. | Modelo | Parámetros | Qué se pide | Traducción |
|---|---|---|---|---|
| C1-1 | Binomial | n = 20, P = 0,05 | menos de 4 | P(X ≤ 3) |
| C1-2 | **Hiper** | N = 10, K = 3, n = 4 (n/N = 0,4) | más de 2 | P(X > 2) = P(X = 3) (no puede haber más de 3) |
| C1-3 | Binomial | n = 10, P = 0,05 | exactamente 3 | P(X = 3) |
| C1-4 | Binomial | n = 10, P = 0,05 | menos de 5 | P(X ≤ 4) |
| C1-5 | Binomial | n = 25, P = 0,10 | a lo sumo 1 | P(X ≤ 1) |
| C1-6 | **Hiper** | N = 8, K = 3, n = 4 | a lo sumo 1 | P(X ≤ 1) |
| C2-1 | Binomial | n = 18, P = 0,15 | por lo menos 4 | 1 − P(X ≤ 3) |
| C2-2 | Binomial | n = 18, P = 0,15 | como máximo 4 | P(X ≤ 4) |
| C2-3 | **Normal** | μ = 45, σ = 5 | como máximo 52 | P(X ≤ 52), lado izquierdo |
| C2-4 | Binomial | n = 14, P = 0,15 | menos de 5 | P(X ≤ 4) |
| C2-5 | **Poisson** | 4/hora → 15 min: **λ = 1** | entre 2 y 5, inclusive | P(X ≤ 5) − P(X ≤ 1) |
| C2-6 | **Poisson** | 2,5/día → 2 días: **λ = 5** | como máximo 4 | P(X ≤ 4) |
| C3-1 | Binomial | n = 10, **P = 0,40** (éxito = **no** hace click) | más de 5 | 1 − P(X ≤ 5) |
| C3-2 | Binomial | n = 12, P = 0,40 | menos de 8 | P(X ≤ 7) |
| C3-3 | **Hiper** | N = 12, K = 5, n = 4 | como máximo 2 | P(X ≤ 2) |
| C3-4 | **Hiper** | N = 15, K = 9, n = 7 | como mínimo 4 | 1 − P(X ≤ 3) |
| C3-5 | **Poisson** | 0,8/hora → 15 min: **λ = 0,2** | a lo sumo 2 | P(X ≤ 2) |
| C3-6 | **Poisson** | 6 en 3 días → 5 días: **λ = 10** | exactamente 4 | P(X = 4) |
| C3-7 | **Normal** | μ = 80, σ = 10 | entre 78 y 84 | P(X ≤ 84) − P(X ≤ 78), el medio |
| C3-8 | **Normal** | μ = 10, σ = 1 | como mínimo 9,5 | 1 − P(X ≤ 9,5), lado derecho |

> ⚠️ **Trampas de la cátedra:**
> - **C3-1 y C3-2:** el "éxito" es **NO hacer click**. El éxito es **lo que cuenta X**, aunque suene a algo malo.
> - **C1-2:** "más de 2" con K = 3 → solo puede ser **3**.
> - **Poisson:** **siempre reescalar λ** al intervalo de la pregunta (C2-5, C2-6, C3-5, C3-6).

---

# PARTE H: FRASES MODELO PARA EL COLOQUIO

Respuestas ya armadas. Usalas para corregir y para que Mariano las diga **con sus palabras**.

**Variable aleatoria (VA)**

> "Una variable aleatoria es una regla que le asigna un número a cada resultado posible de un experimento. La regla es fija, pero el resultado que sale es aleatorio. Por eso, antes de hacer el experimento no sé cuánto va a valer X: solo sé qué valores puede tomar y con qué probabilidad."

**Modelo Binomial**

> Caso del Data Lake (cuestionario 1 de repaso, pregunta 5: el 10% de los bloques se corrompe, se examinan 25): "X es la cantidad de bloques corruptos entre los 25 que examino. El éxito es que un bloque esté corrupto. Uso la Binomial porque no me dan el tamaño de la población, entonces es muy grande; la muestra es menos del 5% y la probabilidad de 0,10 se mantiene para cada bloque, así que las pruebas son independientes. Parámetros: n = 25 y P = 0,10."

**Modelo Hipergeométrico ⭐ (el que más preguntan)**

> Pregunta real del coloquio: "Uso la Hipergeométrica porque la población es finita y conocida, N = 300 hogares, y selecciono sin reposición n = 20. Como 20/300 ≈ 0,067 es mayor que 0,05, cada hogar que saco cambia la probabilidad del siguiente. Los parámetros son N = 300, n = 20 y K = la cantidad de propietarios entre los 300. X es la cantidad de propietarios entre los 20 que elijo."

**Modelo de Poisson**

> Caso C2-5: "El servidor recibe en promedio 4 errores HTTP 500 por hora y piden la probabilidad en 15 minutos. Uso Poisson porque cuento sucesos en un intervalo, no hay una cantidad fija de pruebas, y los errores ocurren de forma independiente con una tasa promedio. X es la cantidad de errores en 15 minutos. Tengo que reescalar: 15 minutos es un cuarto de hora, entonces λ = 1. Pide entre 2 y 5, ambos inclusive, o sea P(2 ≤ X ≤ 5)."

**Modelo Normal ⭐**

> Caso C3-7: "La latencia entre servidores es una variable continua, mide milisegundos, y tiene forma de campana, así que uso la Normal con μ = 80 y σ = 10. X es la latencia en ms. Como piden entre 78 y 84, tomo el área del medio: la probabilidad de ser menor que 84 menos la de ser menor que 78. Como X es continua, no importa si es menor o menor o igual."

**Modelo Normal ⭐**

> Pregunta real: "ITF mayor a 350.000: ¿qué forma tiene, cuál es el centro y qué lado tomás?" → "Tiene forma de campana, simétrica. El centro es μ, la media del ITF. Piden mayor que, así que tomo el lado derecho: 1 menos la probabilidad de ser menor o igual a 350.000."

**Estadística descriptiva vs. inferencial ⭐**

> Pregunta real: "Con una muestra de 50 datos, ¿qué hace la descriptiva y qué la inferencial?" → "La descriptiva resume esos 50 datos: media, desvío, gráficos, y describe lo que pasó en esa muestra. La inferencial usa esos resultados para estimar lo que pasa en toda la población, por ejemplo con un intervalo de confianza, sabiendo que hay incertidumbre porque son solo 50 datos."

**Población, muestra y sesgo ⭐**

> Pregunta real: "Se hace una encuesta a usuarios, pero se publica solo en un foro de expertos. ¿Cuál es el problema y cómo lo arreglás?" → "El problema es el sesgo: la muestra no es representativa, porque los usuarios avanzados pueden opinar distinto que los que usan la app de vez en cuando. Aunque los cálculos estén bien, no se puede generalizar a todos los usuarios. Se arregla con un muestreo aleatorio: elegir al azar entre todos los usuarios, por ejemplo desde la base de datos, para que cada uno tenga una probabilidad conocida de ser elegido."

**Población, muestra y sesgo ⭐**

> Pregunta real: "En una app se registraron 300 clicks. ¿Qué podés decir o inferir?" → "Un dato suelto no alcanza. Primero hay que definir la población y la unidad: un click no es un usuario, y con login puedo identificar usuarios. Además necesito el tamaño de la muestra y el intervalo de tiempo, y saber si la muestra es representativa. Con eso puedo estimar, no afirmar."

**Estimador, estimación, insesgadez y eficiencia**

> "Un estimador es la regla que uso para aproximar un parámetro desconocido con los datos de una muestra; la estimación es el número concreto que sale. Es insesgado cuando en promedio acierta al parámetro, y eficiente cuando, entre los insesgados, es el que menos varía de una muestra a otra."

**Tipos de muestreo probabilístico**

> "Uso muestreo aleatorio simple cuando tengo la lista completa de la población y quiero que cada elemento tenga la misma probabilidad de entrar. Uso sistemático cuando es una lista larga: calculo k = N/n, arranco en un punto al azar y tomo uno cada k, con cuidado de que la lista no tenga un patrón que se repita cada k."

## Los 4 modelos juntos

| Aspecto | Binomial | Hipergeométrica | Poisson | Normal |
|---|---|---|---|---|
| **X hace** | Cuenta éxitos en n pruebas | Cuenta éxitos en n sin reposición | Cuenta sucesos en un intervalo | **Mide** |
| **Tipo** | Discreta | Discreta | Discreta | Continua |
| **Parámetros** | n, P | N, K, n | λ | μ, σ |
| **Valores de X** | 0 a n | 0 a mín(n, K) | 0, 1, 2... | Cualquier real |
| **Pista del enunciado** | Un % sin dar N | Lote chico con cantidades | "En promedio... por hora/día" | "Distribuye normalmente, media y desviación" |
| **Trampa** | Éxito = lo que estudio | n/N > 0,05 | Reescalar λ | < y ≤ son iguales |

---

# PARTE I: VIDEOS DE LA CÁTEDRA Y PLAN PARA LO QUE FALTA

## Videos con minutos verificados (por transcripción)

| Tema | Video | Ver | Saltear o aclaración |
|---|---|---|---|
| S10 VA y distribución | https://youtu.be/widHBL3nnB8 | Completo (14 min). **Ya lo vio** | No cubre la acumulada F(x) ni "a lo sumo" |
| S11 Binomial | https://youtu.be/ntMW0p_vPr8 | 0:00 a 6:50. **Ya lo vio** | Desde 6:50 son cálculos |
| S11 Hipergeométrico | https://youtu.be/olCQZs68oAQ | 0:00 a 9:00 | Desde 9:00 son cálculos |
| S11 Poisson | https://youtu.be/nNhow4oKJsQ | 0:00 a 1:30 y 2:33 a 6:00 | Fórmula (1:30 a 2:30) y tablas (desde 6:42) |
| S12 Normal 1 | https://youtu.be/b4udD8N2FYs | 0:00 a 5:30, 6:27 a 10:30 y 11:12 a 13:00 | Cuentas con la integral |
| S12 Normal 2 | https://youtu.be/VgB9aFbR6a4 | 0:00 a 3:00 | El resto es R |
| S13 ¿Qué es la inferencia? | https://youtu.be/M7Q7E8no6SI | 0:00 a 4:30 | Desde 4:30 es TLC (Día 4) |
| S13 Estimadores | https://youtu.be/aVAoItA1ci8 | 0:00 a 7:00 | Desde 7:00 es intervalos (Día 4) |

## Videos sin revisar (no inventar minutos)

| Tema | Video |
|---|---|
| S10 video 2 (Binomial, 29 min) | https://youtu.be/QOTy-gSDg18 |
| S12 Ejercicio Normal | https://youtu.be/z3RYtIz4qQw |
| Distribuciones muestrales | https://youtu.be/zem2oenVOAg |
| Teorema del Límite Central | https://youtu.be/rIVRe9VQLJA |
| Construcción de intervalos de confianza | https://youtu.be/2kAuiMyKqns |
| Interpretación de intervalos de confianza | https://youtu.be/-x165C0nM3s |
| Tutorial de la consigna 8 del TAI | https://youtu.be/5nepICa3uH4 |
| Opcionales de R (no se evalúa) | https://youtu.be/LIpue4wZqAI · https://youtu.be/xGpZq7hEqew · https://youtu.be/NeMArVS2VGI |

## Plan para lo que falta (ajustarlo al tiempo que tenga)

| Orden | Bloque | Qué hacer | Tiempo |
|---|---|---|---|
| 1 | Repaso U3 | Casos mezclados de la Parte G (pendientes de la Parte C5) | 40 min |
| 2 | U4 inferencia (Día 3) | Preguntas 14 a 18, 25 y 26 del cap. 20 | 20 min |
| 3 | Día 4 | Caps. 14 a 16; videos TLC, interpretación de IC y consigna 8; preguntas 19 a 23 | 60 min |
| 4 | Simulacros | Dos de 4 preguntas (2 U3 + 2 U4) | 40 min |
| 5 | Antes de rendir | Machete (cap. 21) | 20 min |

**Si tiene menos de 2 horas:** machete (cap. 21) → consigna 8 y "95% de confianza" → 300 hogares y mapa de modelos → un simulacro.

## Material que Mariano puede adjuntar si hace falta más

Los PDF de la cátedra están en su carpeta de la materia: "Unidades 3 y 4 - Aula" (S11 modelos discretos, S12 Normal, S15 repaso, S13 y S14 inferencia, infografías), los apuntes de las semanas 10 y 11, las consignas del TAI y sus entregas en R. No se encontró el script de su consigna 8: conviene que busque sus 6 promedios. En el grupo circuló además un archivo "resumen-examen-completo.pdf" que no se descargó ni se revisó.
