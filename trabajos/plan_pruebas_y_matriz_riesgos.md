TALLER 9 · TESTING BASADO EN RIESGOS · Campaña Navidad Brillo
Equipo: Team Unique
Integrantes: Daniel Cadena, Gonzalo Cárdenas, Gabriel Vasquez

1. MATRIZ Y ORDEN DE EJECUCIÓN
1. R01 [HU-02 · Funcional] El cupón NAVIDAD25 se aplica más de una vez o se combina con otras promociones
   P4 × I5 = 20 (Crítico) → residual 8 (Medio)
   Mitigación: Diseñar tabla de decisión y valores límite para todas las combinaciones de NAVIDAD25 (cupón repetido, combinación con otras promos, pedido mínimo, expiración) e incluir pruebas de concurrencia/doble clic en checkout validando el cálculo exclusivamente en backend.
2. R02 [HU-06 · Integración] La pasarela rechaza pagos diferidos de algunas tarjetas o cobra un monto incorrecto
   P4 × I5 = 20 (Crítico) → residual 8 (Medio)
   Mitigación: Ejecutar pruebas de integración en sandbox v3 cubriendo particiones de equivalencia por marca/emisor local (Visa, Mastercard, Diners, Discover), plazos diferidos (3, 6, 12 meses), montos límite, timeouts y webhooks idempotentes verificando conciliación exacta del monto.
3. R03 [HU-03 · Privacidad] El email de la promo llega a contactos que se dieron de baja
   P4 × I5 = 20 (Crítico) → residual 8 (Medio)
   Mitigación: Probar de extremo a extremo la sincronización CRM-plataforma de envío con casos límite de bajas recientes (mismo día y post-fallo de batch), validar consulta de lista de supresión justo antes del disparo masivo y ejecutar envío piloto controlado con auditoría de logs.
4. R04 [HU-11 · Rendimiento] La tienda colapsa cuando el email llega a 200 000 contactos en 10 minutos
   P4 × I5 = 20 (Crítico) → residual 6 (Medio)
   Mitigación: Ejecutar pruebas de pico (spike testing) y carga en staging simulando el tráfico equivalente al envío de 200 000 correos en 10 min (hasta 10× carga normal) midiendo p95 < 2 s y tasa de error < 1 %, además de validar envío escalonado por lotes (throttling) y caché CDN.
5. R13 [HU-04 · Seguridad] El formulario de leads acepta inyección de scripts o envíos masivos de bots
   P5 × I4 = 20 (Crítico) → residual 6 (Medio)
   Mitigación: Ejecutar pruebas de seguridad (OWASP) enviando payloads XSS/inyección y ráfagas automatizadas directamente al endpoint API (saltando el navegador), exigiendo sanitización en backend, rate limiting e incorporación de protección anti-bot.
6. R12 [HU-12 · Privacidad] El enlace «Darse de baja» del email abre una página 404 en móvil
   P4 × I4 = 16 (Alto) → residual 4 (Bajo)
   Mitigación: Probar el enlace de baja y el flujo completo de desuscripción en clientes móviles reales/emulados (Gmail, Apple Mail y Outlook en iOS/Android), validando rutas absolutas, token vigente y actualización inmediata del estado en CRM.
7. P14 [HU-06 · Seguridad] Manipulación del total o descuento en el cliente antes de crear la sesión de pago diferido, cobrando menos del valor real
   P3 × I5 = 15 (Alto) → residual 4 (Bajo)
   Mitigación: Interceptar peticiones de checkout (DevTools/proxy) alterando precios, porcentajes de descuento o códigos de cupón en el payload para confirmar recálculo íntegro en servidor y validación firmada hacia la API v3 de pagos.
8. R06 [HU-05 · Funcional] Las conversiones se atribuyen al canal equivocado en el dashboard
   P4 × I3 = 12 (Alto) → residual 6 (Medio)
   Mitigación: Definir convención escrita de UTM y probar tabla de escenarios (email, Meta, WhatsApp, orgánico) verificando normalización de mayúsculas/caracteres y persistencia de parámetros desde la landing hasta el dashboard de conversiones.
9. R09 [HU-07 · Integración] El chatbot responde con precios o stock desactualizados
   P4 × I3 = 12 (Alto) → residual 6 (Medio)
   Mitigación: Realizar pruebas de integración simulando cambios de precio promocional y agotamiento de SKU para validar el refresco de caché, manejo de stock 0 y mensajes aclaratorios de vigencia en WhatsApp, proponiendo sincronización horaria o por webhook.
10. P15 [HU-01 · Rendimiento] Los scripts de píxeles de conversión y banners pesados bloquean la carga en 4G móvil (>5 s), disparando el rebote antes de mostrar la oferta
   P4 × I3 = 12 (Alto) → residual 6 (Medio)
   Mitigación: Auditar Core Web Vitals (LCP < 2.5 s) con Lighthouse bajo red 4G simulada, exigiendo compresión WebP/AVIF de banners de agencia, carga async/defer de píxeles de conversión y lazy loading bajo el pliegue.
11. R07 [HU-01 · Funcional] El contador regresivo muestra una hora incorrecta según la zona horaria (Galápagos UTC-6)
   P3 × I3 = 9 (Medio) → residual 3 (Bajo)
   Mitigación: Probar en navegadores con zonas horarias UTC-5 (continental), UTC-6 (Galápagos) y reloj local adelantado/atrasado, verificando que el contador sincronice contra la hora oficial del servidor.
12. R08 [HU-09 · Accesibilidad] Los banners no tienen texto alternativo y su contraste es insuficiente
   P4 × I2 = 8 (Medio) → residual 2 (Bajo)
   Mitigación: Ejecutar auditoría automática con Axe/Lighthouse y revisión manual de contraste (>= 4.5:1) y atributos alt descriptivos antes de publicar cada lote de banners de la agencia.
13. R05 [HU-04 · Privacidad] El formulario guarda datos sin consentimiento explícito o con la casilla premarcada
   P1 × I4 = 4 (Bajo) → residual 4 (Bajo)
   Mitigación: Ejecutar prueba rápida de regresión/humo verificando que el checkbox de consentimiento inicie desmarcado y el botón de envío permanezca bloqueado sin aceptación explícita.
14. R10 [HU-08 · Funcional] Las recomendaciones muestran productos agotados
   P1 × I2 = 2 (Bajo) → residual 2 (Bajo)
   Mitigación: Realizar prueba exploratoria breve o smoke test automatizado verificando que los SKUs con stock 0 queden excluidos del carrusel de recomendaciones.
15. R11 [HU-10 · Funcional] Una publicación programada sale duplicada o en un horario incorrecto
   P1 × I2 = 2 (Bajo) → residual 2 (Bajo)
   Mitigación: Verificación ligera en staging/previsualización de zona horaria (America/Guayaquil UTC-5) y revisión de la cola programada antes de la activación.

Riesgos propios: 2

2. CRITERIOS DE ENTRADA Y SALIDA
Clasificación correcta: 13/13
DoR HU-02:
1. Reglas de negocio y matriz de compatibilidad definidas por escrito (monto mínimo de compra, vigencia horaria UTC-5, límite de usos por cliente y exclusividad/acumulación de NAVIDAD25).
2. Criterios de aceptación testables en formato Given/When/Then cubriendo cupones válidos, expirados, agotados, inválidos y doble envío concurrente en checkout.
3. Ambiente de staging desplegado con datos de prueba (catálogo, usuarios y cupones NAVIDAD25 activos, expirados y al límite de redenciones).
DoD HU-02:
1. 100 % de los casos de prueba derivados de tabla de decisión y valores límite ejecutados y aprobados en staging, incluyendo validación estricta en backend ante doble clic o concurrencia.
2. 0 defectos abiertos de severidad Crítica (S1) o Alta (S2) en cálculo y aplicación de descuentos; los defectos S3 documentados y aceptados por el Product Owner.
3. Suite de regresión automatizada del flujo de checkout con cupón ejecutada al 100 % en verde e informe de riesgo residual de HU-02 entregado al Product Owner.

3. CIERRE
¿Cuáles son sus 3 áreas de riesgo crítico y por qué?
Nuestras tres áreas de riesgo crítico prioritarias (P×I = 20) son: 1) Checkout, cupones y pagos diferidos (R01 y R02, HU-02/HU-06): la lógica de descuentos se reescribió este sprint y la pasarela migró a API v3 hace dos semanas; cualquier fallo impacta directamente ingresos, cobros y confianza en la semana navideña. 2) Privacidad y cumplimiento LOPDP en email marketing (R03, HU-03): la sincronización nocturna con el CRM falló dos veces el mes pasado y enviar a contactos dados de baja sobre 200 000 registros expone a multas LOPDP y bloqueo del dominio. 3) Escalabilidad bajo pico de campaña y seguridad en captación de leads (R04 y R13, HU-11/HU-04): nunca se probó más allá de 3× tráfico y el formulario sin captcha ni validación en servidor facilita ataques de bots o XSS.
¿Qué áreas quedan con pruebas ligeras o automatizadas y qué riesgo aceptan con eso?
Quedan con pruebas ligeras (smoke automatizado o verificación puntual de checklist, Ola 4) las áreas de riesgo bajo: recomendaciones personalizadas (R10, HU-08, P×I = 2), publicaciones programadas en redes sociales (R11, HU-10, P×I = 2) y la estructura base reutilizada del formulario de consentimiento (R05, HU-04, P×I = 4 en nuestra estimación inicial, aunque reforzando un smoke obligatorio de casilla desmarcada por su impacto legal LOPDP). Con ello aceptamos el riesgo residual menor de que ocasionalmente aparezca un producto agotado en el carrusel de recomendaciones o de tener que corregir/eliminar manualmente una publicación programada en el SaaS, priorizando la semana de pruebas sobre flujos transaccionales, LOPDP y carga.
¿Qué riesgo residual comunicarían al Product Owner antes del lanzamiento?
Comunicaríamos al Product Owner tres riesgos residuales clave para su decisión de lanzamiento: 1) En pagos diferidos (R02, residual 2×4 = 8 Medio) y cupones (R01, residual 2×4 = 8 Medio), aunque se pruebe en sandbox v3 y con tablas de decisión, la API v3 tiene apenas dos semanas y puede variar ante bancos emisores reales en producción, por lo que recomendamos activar monitoreo transaccional en vivo, tope máximo de descuento y contingencia de pago de contado. 2) En privacidad del envío masivo (R03, residual 2×4 = 8 Medio), como la sincronización con el CRM es nocturna, las bajas ocurridas el mismo día del disparo podrían no reflejarse a menos que se ejecute un corte o consulta previa al envío de los 200 000 correos. 3) En rendimiento pico (R04, residual 2×3 = 6 Medio) y seguridad del formulario de leads (R13, residual 2×3 = 6 Medio), si el envío no se escalona por lotes o no se añade protección anti-bot/validación server-side antes del 15 de diciembre, persiste exposición a saturación y spam.
¿En qué estimación discreparon más con la referencia del docente y por qué?
Nuestras mayores discrepancias (>4 puntos) fueron: 1) R13 (seguridad del formulario de leads): estimamos 5×4 = 20 (Crítico) frente a 3×4 = 12 (Alto) del docente (+8 puntos), porque sin captcha y con validación solo en el navegador el endpoint queda trivialmente expuesto a bots automatizados y payloads directos vía API. 2) R05 (formulario reutilizado y consentimiento): estimamos 1×4 = 4 (Bajo) frente a 2×5 = 10 (Alto) del docente (-6 puntos), donde coincidimos con la referencia en que el impacto legal ante la LOPDP sigue siendo máximo y amerita al menos verificación obligatoria más allá de confiar en su reutilización de 2025. 3) R02 (pasarela API v3): estimamos 4×5 = 20 (Crítico) frente a 3×5 = 15 (Alto) del docente (+5 puntos), al ponderar una probabilidad alta por tratarse de una migración reciente de hace solo dos semanas.

Comprobación proyecto/producto: 8/8
