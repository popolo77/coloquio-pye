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
