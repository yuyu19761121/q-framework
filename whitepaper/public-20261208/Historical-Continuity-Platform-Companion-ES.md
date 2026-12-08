# HAVEFUN Q-Framework × Temporal Möbius

## Compendio histórico e investigación de plataformas | RC1–RC4.5, Möbius y macOS

**Edición pública de investigación sin datos confidenciales | 2026-12-08 | HAVEFUN Research & Engineering**

Este compendio facilita el acceso en seis idiomas a los resultados de las publicaciones históricas y la investigación posterior. No es una traducción literal de cada manuscrito. Se conservan los originales; los detalles restringidos de versiones anteriores no se vuelven a publicar conforme a la política BlackBox vigente.

> Límite de divulgación: esta edición informa resultados observables, clase de hardware, carga de trabajo, finalización, tiempo y limitaciones. La implementación propietaria, los parámetros de control, los detalles de protección y verificación del estado, los medios privados y los registros originales permanecen restringidos. No es un manual de reproducción del runtime propietario ni una garantía de rendimiento.

## 1｜Planteamiento de la investigación

Q-Framework investiga la viabilidad de las cargas de IA, la eficiencia de recursos y la continuidad del cómputo sin aumentar la memoria física de la GPU. QmRNA, QVRAM, QSTATIC, QSTATE, QFREEZE, QRebirth, QAnswer y Temporal Möbius son nombres de capacidades de investigación. Professional prioriza el cómputo nativo y la entrega fiable; Turbo X1, X2 y X3 exploran compromisos medibles entre velocidad y calidad. El software no aumenta la memoria física, el ancho de banda ni la capacidad aritmética.

## 2｜Guía de las publicaciones históricas

RC1–RC3 son panoramas públicos iniciales del cómputo heterogéneo (los Markdown existentes de un mismo idioma son idénticos; se conservan los PDF por versión). RC4.3 separa resultados H3 de una GPU y varias GPU: una entrega segmentada de 15 segundos con una RTX 2080 Ti ampliada tuvo nueve eventos CUDA OOM seguidos de reintentos; otro vídeo 1080p de cinco segundos y 120 fotogramas utilizó segmentos nativos de alta resolución, recortados sin ampliación, en 1h39min16s y cero CUDA OOM registrados. Cuatro GPU independientes y edición CPU entregaron un vídeo 480p de 15 segundos en 14min37s de extremo a extremo, no un muestreo único ni una GPU con VRAM combinada. RC4.4 es una revisión de observaciones OOM en alta resolución, no prueba de vídeo final. RC4.5 presenta la visión del inventor e hitos de salida 4K nativa; la evidencia posterior distingue clips mínimos y vídeos largos.

## 3｜Temporal Möbius y recuperación entre GPU

La investigación Temporal Möbius ha obtenido resultados numéricos entre dispositivos en alcance limitado, producción de vídeo con varias GPU y recuperación nativa H3 tras una interrupción real de energía. La ejecución nativa se reanudó tras recuperarse; una comparación controlada independiente de continuidad coincidió con su referencia. No deben combinarse experimentos distintos como una única tarea completa. La recuperación automática con cualquier hardware, modelo y fallo, y una red global de cómputo autónomo general, siguen siendo objetivos de investigación.

## 4｜Investigación nativa en Mac y estado del producto

Apple Silicon y Mac Intel requieren adaptaciones diferentes. Ejecuciones anteriores en M1 de 16 GB y M2 de 8 GB completaron cada una un vídeo H3 nativo de ingeniería 480p/15 segundos con audio. Usaron una receta LoRA anterior de cuatro pasos, no el flujo Q Windows R10 de ocho pasos. Ambos superaron una prueba numérica acotada con pesos reales del mismo componente candidato Metal nativo ARM64; cálculo matricial completo, FFN, integración Q y aceleración de extremo a extremo siguen sin verificar. DMG Mac, integración Intel, firma de confianza, notarización y validación integral siguen en desarrollo. Un estudio separado en M2 de 8 GB completó una pregunta sencilla con Qwen2.5-14B cuantizado; no garantiza contexto largo, modelos generales ni velocidad.

## 5｜Comercialización y plataformas

La investigación inicial de instalación Windows completó 1.000 transacciones controladas de instalación/desinstalación, no 1.000 renderizados GPU. Los éxitos GOLD y C5 corresponden a cargas reales especificadas. El 8 de diciembre de 2026 el instalador beta público Windows R10 está disponible, sin firma Authenticode; la activación por invitación compartida de 14 días sigue pendiente de despliegue. Licencias de modelos, elegibilidad regional, equipos limpios de clientes y validación de todos los modos son requisitos separados. macOS utiliza una implementación nativa con un contrato Q de producto común, no una copia del runtime Windows.

## 6｜Evidencia y evaluación posterior

Hay que distinguir entrega real de medios, regresión limitada de módulos, ejecución instalada pero incompleta y objetivos de investigación futuros. Evalúe primero la finalización y después tiempo, calidad, tasa de fallos y recuperación. Las pruebas externas deben comprobar hardware, licencias de modelos y condiciones de salida. Las pruebas de humo, éxitos individuales y planes no constituyen garantías universales. La evidencia propietaria completa permanece bajo acceso controlado; las evaluaciones externas utilizan resultados desidentificados y aprobados.

## Fuentes públicas y lecturas adicionales

- [RC4.3](../Q-Framework-v1.0-RC4.3-EN.md)
- [RC4.4](../Q-Framework-v1.0-RC4.4-ZH-TW-REVIEW.md)
- [RC4.5](../Q-Framework-v1.0-RC4.5-ZH-TW.md)
- [Public evidence ledger](../../docs/claim-ledger.md)
- [BlackBox disclosure policy](../../docs/blackbox-disclosure-policy.md)
- [Windows beta application](../../docs/windows-beta-application.md)

**HAVEFUN Q-Framework × Temporal Möbius — Beyond OOM. Beyond Hardware. Beyond Boundaries.**
