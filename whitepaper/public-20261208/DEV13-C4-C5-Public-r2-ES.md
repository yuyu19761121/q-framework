# HAVEFUN Q-Framework × Temporal Möbius

## DEV13 C4 / C5 | Evidencia de continuidad, rendimiento y calidad de cómputo

**Edición pública de investigación sin datos confidenciales | 2026-12-08 | HAVEFUN Research & Engineering**

Adaptación pública de la segunda revisión interna DEV13 C4/C5 del 3 de diciembre de 2026, que amplía el registro RC4/RC5 con calidad, recuperación y límites de evidencia. C4 y C5 son alias documentales de RC4 y RC5 de comercialización, no experimentos independientes adicionales.

> Límite de divulgación: esta edición informa resultados observables, clase de hardware, carga de trabajo, finalización, tiempo y limitaciones. La implementación propietaria, los parámetros de control, los detalles de protección y verificación del estado, los medios privados y los registros originales permanecen restringidos. No es un manual de reproducción del runtime propietario ni una garantía de rendimiento.

## 1｜Planteamiento de la investigación

Q-Framework investiga la viabilidad de las cargas de IA, la eficiencia de recursos y la continuidad del cómputo sin aumentar la memoria física de la GPU. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer y Temporal Möbius son nombres de capacidades de investigación. Professional prioriza el cómputo nativo y la entrega fiable; Turbo X1, X2 y X3 exploran compromisos medibles entre velocidad y calidad. El software no aumenta la memoria física, el ancho de banda ni la capacidad aritmética.

## 1.1 | Compra de estaciones de trabajo de IA: la VRAM de reserva no se suma automáticamente (suplemento de 2026-12-12)

Al considerar RTX PRO 6000 Blackwell (96 GB GDDR7 ECC) o GPU superiores, hay que distinguir memoria instalada, memoria accesible a una tarea y capacidad de respaldo. Mayor capacidad, ancho de banda y ECC aportan valor, pero no garantizan ausencia de OOM (memoria insuficiente).

Una GPU activa de 96 GB y otra dedicada a reserva suman 192 GB instalados; si el modelo debe residir íntegramente en una tarjeta, el límite sigue siendo la memoria disponible de esa tarjeta. Cuatro GPU independientes de 96 GB suman 384 GB, pero una tarea no recibe automáticamente 384 GB. Un modelo hipotético con 120 GB de pesos no cabe íntegramente en una tarjeta de 96 GB; cambiar a una reserva idéntica tampoco soluciona la falta de capacidad. Además de pesos se necesitan tensores intermedios, caché KV cuando corresponda y espacios de trabajo, por lo que un pico de asignación puede causar OOM. Time slicing comparte tiempo, no agrega VRAM; las réplicas con time slicing de NVIDIA GPU Operator no aíslan memoria ni fallos. Paralelismo de tensores o pipeline, partición, cuantización y offload a CPU/SSD son técnicas distintas, con contrapartidas de comunicación, ancho de banda, latencia o calidad.

### Q Series: Aproveche más cada nivel de hardware

Q Series no es una solución exclusiva para GPU de entrada ni pretende sustituir a las GPU de alto rendimiento. Es una capa de software de colaboración que puede utilizarse junto con GPU de entrada, estaciones de trabajo profesionales y clústeres empresariales.

- QVRAM: Controla el uso de VRAM y reduce la cantidad de memoria que debe ocuparse simultáneamente.
- QFREEZE, QSTATE, QRebirth: Conservan el progreso del cálculo para que el trabajo pueda continuar tras una interrupción sin empezar de cero.

Q Series puede funcionar con hardware de alto rendimiento compatible y con las arquitecturas existentes de planificación y redundancia. El objetivo es ejecutar más tipos de trabajo, completar más tareas, prolongar la vida útil del mismo hardware y reducir el coste de cada cálculo exitoso.

Q Series no aumenta la VRAM física ni garantiza compatibilidad con todo hardware y modelo o mejoras de rendimiento en todas las situaciones.

### Prueba real: dos GPU trabajando simultáneamente en una estación

El 28 de noviembre de 2026 utilizamos dos RTX 2080 Ti, cada una ampliada a 22 GB, en la misma estación de trabajo, ejecutando una tarea H3 de vídeo independiente en cada GPU:

- Una GPU utilizó Q Professional.
- La otra utilizó el modo LowVRAM original como referencia.

Las dos tareas se ejecutaron de forma solapada durante aproximadamente 61 minutos y cada una completó un vídeo de 468×832, 15 segundos y 360 fotogramas.

Condiciones de la prueba:

- Ambas GPU estaban trabajando; ninguna era una tarjeta de reserva.
- La VRAM de las dos GPU no se combinó en un único conjunto de 44 GB.
- No fue una prueba de conmutación por fallo.

Esto demuestra que las dos GPU de la misma máquina pueden ejecutar tareas independientes en paralelo en esta configuración. No significa que todos los modos Q hayan sido validados simultáneamente en ambas GPU. La CPU, la memoria del sistema y otros recursos del equipo siguen siendo compartidos, por lo que los resultados deben comprobarse según la carga de trabajo.

### Adopción empresarial: validar con datos

Los registros DEV13 GOLD que figuran abajo incluyen una prueba de 4K nativo de cinco fotogramas en una única GPU y un caso de finalización tras un OOM controlado. Son evidencias en hardware real bajo condiciones específicas, aún no validadas en la RTX PRO 6000 ni en diversos modelos empresariales.

Para la evaluación empresarial recomendamos mantener constantes el modelo, la precisión, la longitud del contexto o la resolución y el número de tareas simultáneas, y comparar:

- Uso máximo de VRAM
- Tasa de finalización íntegra de tareas y número de eventos OOM
- Tiempo de recuperación
- Rendimiento y latencia
- Coste total por tarea exitosa (incluidos hardware, electricidad y software)

También puede comprobarse si es posible reducir la capacidad de reserva dedicada sin modificar el nivel de servicio (SLA). Los fallos físicos reales siguen requiriendo que una GPU o un nodo sano asuma el trabajo, y no garantizamos que todas las GPU reservadas puedan liberarse.

[NVIDIA RTX PRO 6000 Blackwell](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000/) · [NVIDIA GPU time-slicing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html) · [Hugging Face Accelerate](https://huggingface.co/docs/accelerate/concept_guides/big_model_inference)

## 2｜Comparación histórica de vídeo de ocho pasos

El estudio histórico del 28–29 de noviembre de 2026 utilizó vídeo vertical 480p de 15 segundos a 24fps. Los tiempos nativos de ocho pasos toman No Q R3 (con LowVRAM) como referencia. Las razones comparan tiempos nativos, no garantizan aceleración de extremo a extremo ni calidad perceptiva equivalente.

| Elemento | Tiempo nativo (s) | Razón de tiempo |
| --- | ---: | ---: |
| No Q R3 | 3668.612 | Referencia |
| Turbo X1 | 1884.035 | 1.95× |
| Turbo X2 | 1277.996 | 2.87× |
| Turbo X3 | 1206.149 | 3.04× |

Un estudio independiente de cuatro pasos completó las tareas de vídeo especificadas con No Q + LowVRAM y Turbo X3 en 2295,946 y 922,844 segundos, respectivamente (razón aproximada de 2,49), en tarjetas físicas distintas de la misma clase. Esta comparación histórica no simultánea no debe combinarse con los resultados de ocho pasos ni atribuirse causalmente a un único algoritmo.

## 3｜Referencia física Windows DEV13 GOLD

La referencia física Windows del 3 de diciembre de 2026 utilizó una RTX 2080 Ti con memoria ampliada (aproximadamente 22 GB VRAM, no el modelo original de 11 GB). La tabla presenta tareas audiovisuales H3 completadas, tiempos nativos y especificaciones de entrega; no es garantía para todos los dispositivos y modos.

| Elemento | Salida entregada | Tiempo nativo (s) | Resultado acotado |
| --- | --- | ---: | --- |
| Professional 480p | 468×832 / 48f / 2s | 488.781 | Completado; sin OOM registrado |
| Professional 1080p | 1080×1920 / 48f / 2s | 3033.625 | Completado; sin OOM registrado |
| Professional 4K | 2160×3840 / 5f / ~0.21s | 1164.188 | Completado; sin OOM registrado |
| Professional 4K Rebirth | 2160×3840 / 5f / ~0.21s | 1752.140 | Completado tras recuperar OOM controlado |
| Turbo X3 | 468×832 / 360f / 15s | 1174.562 | Completado; sin OOM registrado |

Ambos resultados 4K de cinco fotogramas son demostraciones nativas de ingeniería en alta resolución, no vídeos largos 4K ni ampliaciones de baja resolución. La integridad estructural del medio y la aceptación humana de calidad son distintas.

## 4｜Regresión RC4/RC5

RC4 superó pruebas limitadas de regresión de módulos, pero no la aceptación de rendimiento de vídeo corto 480p; se detuvo de forma controlada sin completar el vídeo. RC5 se corrigió en la arquitectura existente y completó vídeos H3 nativos con audio de 2 y 15 segundos; ninguno registró CUDA OOM. RC5 de 15 segundos tardó 4,094 segundos más (aproximadamente +0,35%) que la receta GOLD correspondiente; las salidas no son idénticas bit a bit. Es un resultado de reparación acotado, no una aceleración general para todas las GPU.

| Elemento | Salida entregada | Tiempo nativo (s) | Resultado acotado |
| --- | --- | ---: | --- |
| C5 480p 2 segundos | 468×832 / 48f / 2s | 225.891 | Completado; sin OOM registrado |
| C5 480p 15 segundos | 468×832 / 360f / 15s | 1178.656 | Completado; sin OOM registrado |

## 5｜Calidad y comparabilidad

En la comparación histórica No Q y X3 con la misma semilla, 480p/15 segundos y 360 fotogramas, el PSNR global en escala de grises fue 14,99 dB y el SSIM medio 0,6856. Miden diferencias de píxeles y estructura, no un porcentaje de pérdida de calidad percibida. Se usaron tarjetas físicas distintas y No Q con LowVRAM; no es una regresión de calidad C5 en la misma tarjeta. La evaluación ciega independiente sigue pendiente; no puede afirmarse que Turbo y Professional tengan calidad idéntica.

## 6｜Recuperación y fiabilidad

El caso GOLD 4K de cinco fotogramas con CUDA OOM real controlado completó la entrega audiovisual nativa tras recuperarse en la misma tarea. Una comparación 4K previa de 56 fotogramas registró OOM real en No Q y recuperación controlada en la otra ruta, sin completar todo el vídeo. No Q 1080p de 15 segundos con OOM y Professional 1080p de 2 segundos exitoso en la misma tarjeta son cargas distintas, no un A/B equivalente. Las afirmaciones más fuertes de una misma tarea esperan registros primarios. PRE-OOM es distinto de CUDA OOM; la recuperación controlada no garantiza recuperar fallos arbitrarios ni progreso no guardado.

## 7｜Comercialización y plataformas

La investigación inicial de instalación Windows completó 1.000 transacciones controladas de instalación/desinstalación, no 1.000 renderizados GPU. Los éxitos GOLD y C5 corresponden a cargas reales especificadas. El 8 de diciembre de 2026 el instalador beta público Windows R10 está disponible, sin firma Authenticode; la activación por invitación compartida de 14 días sigue pendiente de despliegue. Licencias de modelos, elegibilidad regional, equipos limpios de clientes y validación de todos los modos son requisitos separados. macOS utiliza una implementación nativa con un contrato Q de producto común, no una copia del runtime Windows.

## 8｜Evidencia y evaluación posterior

Hay que distinguir entrega real de medios, regresión limitada de módulos, ejecución instalada pero incompleta y objetivos de investigación futuros. Evalúe primero la finalización y después tiempo, calidad, tasa de fallos y recuperación. Las pruebas externas deben comprobar hardware, licencias de modelos y condiciones de salida. Las pruebas de humo, éxitos individuales y planes no constituyen garantías universales. La evidencia propietaria completa permanece bajo acceso controlado; las evaluaciones externas utilizan resultados desidentificados y aprobados.

## Fuentes públicas y lecturas adicionales

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
