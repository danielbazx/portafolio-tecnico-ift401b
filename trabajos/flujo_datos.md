INFORME · PRUEBAS DE FLUJO DE DATOS
IFT 401 B · Diseño de pruebas, control de calidad y mantenimiento
Equipo: Daniel Cadena, Gabriel Vasquez, Gonzalo Cardenas

Hipótesis inicial: Creemos que la variable descuento en la línea 7 (descuento = descuento + 5) causa el total negativo al sumar un monto fijo de $5 sin verificar un tope, permitiendo que descuento supere a subtotal + envio en el cálculo de total en la línea 10.

1. Clasificación def/uso: 19/19 correctas
2. Pares du (descuento, envio): 11/11 correctos

3. Suite de pruebas (4 casos) · ramas 6/6 · todos-los-usos 16/16
  Caso 1: subtotal=100, cupon="PROMO10", es_vip=True → total=85.00 · camino 1-2-3-4-5-6-7-8-9-10-11
  Caso 2: subtotal=20, cupon="", es_vip=False → total=23.00 · camino 1-2-3-4-6-8-10-11
  Caso 3: subtotal=1, cupon="", es_vip=True → total=-1.00 · camino 1-2-3-4-6-7-8-10-11
  Caso 4: subtotal=20, cupon="PROMO10", es_vip=False → total=21.00 · camino 1-2-3-4-5-6-8-10-11
  Pares sin cubrir: ninguno
  Violación de la regla: sí, caso 3

4. Debrief
¿Por qué ramas no basta?: Con la suite inicial quedaban sin cubrir 3 de los 16 pares du, todos pertenecientes a la variable descuento: descuento@3→7, descuento@5→8 y descuento@5→10. La cobertura de ramas no basta porque solo exige ejecutar las salidas verdadera y falsa de cada decisión de forma independiente, lo cual se logra con dos casos extremos (todo verdadero en el caso 1 y todo falso en el caso 2). Sin embargo, las pruebas de flujo de datos analizan el viaje de cada valor desde su definición hasta sus usos por caminos libres de definición, y los tres pares faltantes requieren combinaciones mixtas de las decisiones L4 (cupón válido) y L6 (es_vip): por ejemplo, para que el valor definido en la línea 3 llegue a la línea 7 sin ser sobrescrito («matado») en la línea 5, L4 debe ser falsa y L6 verdadera; y para que el valor definido en la línea 5 llegue a las líneas 8 y 10 sin ser matado en la línea 7, L4 debe ser verdadera y L6 falsa.
Casos mínimos: Necesitamos 4 casos de prueba en total para alcanzar 16/16 en el criterio todos-los-usos (los 2 casos iniciales más 2 casos adicionales). No es posible quitar ninguno de los cuatro sin perder cobertura, porque cada caso ejerce una de las cuatro combinaciones posibles de las decisiones L4 y L6 y cubre al menos un par du exclusivo de descuento: el caso 1 (L4=V, L6=V) cubre descuento@5→7 (además de envio@9→10 y subtotal@1→5); el caso 2 (L4=F, L6=F) cubre descuento@3→8 y descuento@3→10; el caso 3 (L4=F, L6=V) cubre descuento@3→7; y el caso 4 (L4=V, L6=F) cubre descuento@5→8 y descuento@5→10. Al ser cada combinación indispensable para preservar un camino libre de definición distinto, 4 casos es el mínimo necesario.
Total negativo: Sí, encontramos el total negativo con el caso 3: subtotal=1, cupon="", es_vip=True, que produce un total de -1.00 (1 - 5 + 3 = -1) y viola la regla de negocio (para subtotal ≥ 0, total debe ser ≥ 0). El defecto viaja a través del par du descuento@7→10, donde el incremento fijo de $5 definido en la línea 7 llega sin tope al cálculo de total en la línea 10 (y en este caso además se combina con descuento@3→7 y envio@2→10). Cabe destacar que este hallazgo no se debió únicamente a cumplir 16/16 en todos-los-usos: el criterio de flujo de datos selecciona caminos, no valores numéricos. Si hubiéramos usado un subtotal mayor (por ejemplo, 20) en ese mismo camino, habríamos cubierto igualmente todos los 16 pares du sin detectar el fallo; fue necesario elegir un valor límite bajo (subtotal < 2) para exponer el defecto.
Contraste con la hipótesis: Sí, acertamos tanto la variable como la línea. En nuestra hipótesis inicial señalamos que la variable descuento en la línea 7 (descuento = descuento + 5) era la causa del total negativo al sumar un descuento fijo de $5 sin validar un tope máximo, lo que permite que descuento supere a subtotal + envio al calcular total en la línea 10. El análisis de flujo de datos y la ejecución en el laboratorio confirmaron exactamente ese mecanismo: el par du descuento@7→10 transporta un descuento mayor que el monto disponible cuando el cliente es VIP y el subtotal es pequeño (menor que 2 sin cupón, o menor que 2.22 con PROMO10), generando un total negativo.
