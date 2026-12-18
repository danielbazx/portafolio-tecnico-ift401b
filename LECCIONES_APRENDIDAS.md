# Lecciones aprendidas · IFT 401 B · Equipo Team Unique

> **Integrantes:** Daniel Cadena, Gonzalo Cárdenas, Gabriel Vásquez  
> Reflexiones individuales basadas en los proyectos, laboratorios y evaluaciones del semestre (unidades 1–4 y eje transversal de IA).

---

## Daniel Cadena

### ¿Qué técnica de prueba te resultó más útil y por qué?
La combinación de **complejidad ciclomática de McCabe con cobertura de ramas y oráculos estrictos (Modelo PIE)**, complementada con **testing basado en riesgos (RBT)**. En el sistema de citas médicas (`mccabe-y-cobertura-de-codigo`), calcular $V(G) = P + 1$ antes de mirar las pruebas me permitió saber con exactitud cuántos caminos independientes había que cubrir (por ejemplo, 5 en la regla de edad y 3 en penalización tardía) y evitar los *tests zombis* que solo tiñen líneas en verde sin verificar el estado real. Por otro lado, cuando el alcance creció —como en la Campaña Navidad de la tienda Brillo (`R1` y el plan de pruebas bajo ISO/IEC/IEEE 29119-3)—, priorizar por probabilidad × impacto nos evitó dispersar esfuerzo en detalles menores y nos llevó directo a los 3 riesgos de puntaje 20 donde estaban los 6 bugs críticos.

### ¿Qué defecto o resultado te sorprendió durante el semestre?
Me sorprendieron dos resultados concretos:
1. En **flujo de datos** y **ejecución simbólica** (`total_pagar`), logramos 100 % de cobertura de ramas e incluso 16/16 pares def-uso (*todos-los-usos*), y aun así el defecto del **total negativo** solo aparecía si elegías un valor numérico en la franja estrecha `subtotal < 2` (o `< 2.22` con `PROMO10`). Ver demostrado que cubrir todos los caminos o pares *du* no garantiza encontrar el fallo si no se analizan los valores límite ni las restricciones de camino ($\pi \land \neg\varphi$) me cambió la forma de evaluar suites de pruebas.
2. En **k6 (R3)**, cambiar una sola variable —el tamaño del pool de conexiones de `POOL=1` a `POOL=4`— hizo caer el `p95` más de veinte veces (de `1.57 s` a `71.02 ms`), cumpliendo de inmediato el SLA de `< 500 ms` con 50 usuarios virtuales, mientras que nuestra predicción teórica con la **ley de Little** (`R ≈ 1.75 s`) había dado prácticamente en el blanco antes de correr una sola petición real.

### ¿Qué harías distinto si empezaran el curso de nuevo?
Definiría los **criterios de aceptación, oráculos y umbrales (thresholds / quality gates)** desde el primer día y en el mismo pipeline de CI/CD, en lugar de dejarlos como documentación separada. En el taller de `STLC` y `PyTest` con GitHub Actions vimos el valor de ejecutar pruebas unitarias en cada *push*, pero si empezara de nuevo integraría desde el inicio la pirámide de pruebas completa, un umbral mínimo de cobertura y verificación de mutantes/valores límite, y automatizaría también una prueba de humo de rendimiento y accesibilidad (WCAG) para que las regresiones se detecten antes de llegar a staging.

### ¿Cómo usaste la IA en el curso y en qué momento decidiste no confiar en ella?
Usé la IA como aceleradora para estructurar documentación Markdown, proponer plantillas de casos de prueba, revisar sintaxis de scripts (Python, k6, Jest) y contrastar explicaciones teóricas. Sin embargo, decidí **no confiar en ella a ciegas** cada vez que se trataba de verificar la lógica real o el oráculo de negocio:
- En la auditoría de McCabe, cuando la IA genera tanto el código como las pruebas, el oráculo se vuelve circular (las pruebas validan lo que el código *hace*, no lo que la especificación *exige*), además de aparecer aserciones débiles (`toBeDefined()`) o casos que omiten fronteras.
- En el análisis de correcciones de `total_pagar`, una salida rápida como `total = max(total, 0)` parece "resolver" la regla superficialmente, pero oculta el síntoma y permite que `descuento > subtotal` corrompa reportes y facturación. Por eso aprendí a auditar siempre la salida de la IA con técnicas formales (valores límite, pares *du*, condiciones de camino y revisión humana), evitando el sesgo de automatización y sin compartir nunca datos reales de usuarios.

---

## Gonzalo Cárdenas

### ¿Qué técnica de prueba te resultó más útil y por qué?
El **modelado combinatorio (pairwise / all-pairs con restricciones)** junto con la **ejecución simbólica**. En el taller de `SmartDrive Motors`, pasar de un espacio exhaustivo de $3^5 = 243$ configuraciones (60.75 horas estimadas) a **15 casos all-pairs** (3.75 horas) con **90/90 pares cubiertos** y 4 *constraints* de negocio formales demostró que se puede ser riguroso sin desperdiciar semanas ejecutando combinaciones redundantes o imposibles. Además, en la sesión de **ejecución simbólica (R2)** entendí el valor de trabajar con restricciones lógicas ($\pi \land \neg\varphi$): en vez de adivinar entradas al azar, formalizar la condición de camino permite demostrar qué ramas son realmente alcanzables, cuáles son imposibles y qué intervalo exacto dispara una violación de regla.

### ¿Qué defecto o resultado te sorprendió durante el semestre?
En el taller de **testing exploratorio (R1)** sobre la tienda Brillo, me sorprendió la gravedad de los defectos que aparecieron al probar **concurrencia y tiempo**, no el flujo feliz: la doble aplicación del cupón `NAVIDAD25` abriendo dos pestañas simultáneas, el doble cobro tras un *timeout* mayor a 15 s en la pasarela API v3 por falta de llave de idempotencia, y el envío de correos promocionales a contactos dados de baja el mismo día por depender de un *batch* nocturno sin alerta ante fallos silenciosos (riesgo LOPDP). También me llamó la atención en la **Licitación QA CoopNova** ver cómo sumar directamente desviaciones estándar exageraba la incertidumbre de `43.0 h` a `88.3 h`: incluso en la estimación de pruebas (PERT) el rigor matemático cambia por completo la decisión del proyecto.

### ¿Qué harías distinto si empezaran el curso de nuevo?
Documentaría mejor los **requisitos ambiguos y las reglas de exclusión/constraints** antes de diseñar los casos de prueba. En Brillo nos encontramos con preguntas sin responder por escrito (como si el mínimo de `$35` para `NAVIDAD25` se evalúa antes o después del IVA 15 % y el envío), y en la ejecución simbólica vimos que una sola precondición faltante (`subtotal >= 0`) cambia qué caminos son factibles. También empezaría a practicar antes con herramientas reales de análisis estático y dinámico (PICT, Z3/CrossHair, OWASP ZAP, Axe), porque ejecutarlas temprano detecta defectos cuando corregirlos cuesta mucho menos (principio de *testing temprano*).

### ¿Cómo usaste la IA en el curso y en qué momento decidiste no confiar en ella?
La utilicé para agilizar lluvias de ideas de escenarios, redactar borradores de *charters* y verificar fórmulas o estructuras de tablas de decisión. El momento claro en el que decidí **no confiar en ella** fue al validar **caminos imposibles, restricciones de negocio y estimaciones**: en ejercicios de ejecución simbólica y flujo de datos la IA puede sonar muy segura al clasificar una variable o un par *du* y aun así equivocarse en el orden correcto (por ejemplo, en `descuento = descuento + 5`, primero ocurre el *uso computacional* a la derecha y luego la *definición* a la izquierda). También desconfío cuando sugiere APIs o soluciones rápidas sin demostrarlas en ejecución real (alucinaciones o deuda técnica oculta). Por eso siempre contrasto su respuesta contra la especificación, el cálculo manual y la evidencia ejecutada.

---

## Gabriel Vásquez

### ¿Qué técnica de prueba te resultó más útil y por qué?
Me resultaron especialmente útiles el **testing exploratorio guiado por charters (SBTM)** y las **pruebas de rendimiento con k6 basadas en SLI/SLO/SLA**. En `R1`, trabajar con sesiones acotadas en tiempo y heurísticas (Función, Operaciones, Tiempo) sobre los riesgos críticos de puntaje 20 nos permitió registrar 12 hallazgos reales —6 bugs reproducibles— en un escenario donde no había una especificación exhaustiva. Y en `R3` con k6, diferenciar claramente entre `checks` (evalúan cada respuesta sin detener la prueba) y `thresholds` (evalúan métricas agregadas y convierten el SLA en un criterio objetivo de aprobado/fallo) hizo que las pruebas de carga (`POOL=1` vs `POOL=4`) y estrés (hasta 200 VUs con 12 errores `503`) fueran completamente reproducibles y defendibles para una decisión de liberación.

### ¿Qué defecto o resultado te sorprendió durante el semestre?
Me sorprendió comprobar en **MercaMóvil (`deber 9 11`)** cómo una matriz completa de `3 × 3 × 2 × 2 = 36` configuraciones móviles se reduce con *pairwise* a **9 configuraciones** manteniendo **37/37 pares cubiertos**, pero a la vez recordar la advertencia empírica del NIST y del banco de preguntas: *pairwise* garantiza interacciones de 2 vías, no de 3 o más vías ni el comportamiento físico real de un emulador frente a un dispositivo. También me sorprendió en **k6** ver cómo `sleep(1)` cambia drásticamente la carga real y cómo el promedio puede engañar frente a la cola de latencia (`p95`/`p99`): en la Corrida A el promedio fue `363.54 ms`, que parecía aceptable, pero el `p95` se disparó a `1.57 s`, tres veces por encima del SLA.

### ¿Qué harías distinto si empezaran el curso de nuevo?
No me quedaría solo con el "pasa/no pasa" de las pruebas funcionales: desde el primer taller incluiría **criterios no funcionales y de seguridad/accesibilidad** (OWASP, WCAG con revisión manual de teclado/lector de pantalla porque herramientas automáticas como Axe no cubren todo, y métricas de confiabilidad/recuperación como RTO y RPO). También llevaría una bitácora de defectos y pruebas *flaky* más ordenada desde el comienzo, aplicando el enfoque **GQM** (*Goal–Question–Metric*) para no caer en métricas vanidosas ni en la ley de Goodhart.

### ¿Cómo usaste la IA en el curso y en qué momento decidiste no confiar en ella?
La IA me ayudó mucho para entender rápidamente configuraciones de herramientas nuevas (como k6, Appium y PyTest en GitHub Actions), comparar conceptos de normas (IEEE 829 vs ISO/IEC/IEEE 29119-3, niveles de TMMi) y dar formato limpio a los informes. Pero decidí **no confiar en ella** cuando había que **interpretar resultados reales de ejecución o tomar una decisión de liberación**: una IA no puede decirte si el `p95` medido en tu laptop representa al servidor de producción (ni detecta por sí sola el sesgo de *coordinated omission* o la competencia por CPU entre k6 y Flask), y tampoco puede sustituir la prueba exploratoria humana frente a errores de negocio, usabilidad o *timeouts* reales de pasarela. La uso como apoyo y copiloto, nunca como juez final de calidad.
