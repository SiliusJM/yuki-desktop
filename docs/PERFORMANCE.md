# Rendimiento de Yuki 1.0.1

## Mediciones del propietario durante el desarrollo

| Operación | Antes | Evaluación final | Reducción observada | Procedencia de «Antes» |
| --- | ---: | ---: | ---: | --- |
| Activación del micrófono | 110 s | 12 s | 89,1 % | Medición física tras iniciar Windows, recogida en el diagnóstico de la evaluación inicial |
| Primera respuesta audible | 20 s | 8 s | 60 % | Cronometraje histórico aportado por el propietario para esta comparativa |
| Preparación RVC nuevo | 45 s | 22 s | 51,1 % | Cronometraje histórico aportado por el propietario para esta comparativa |
| Preparación RVC guardado | 28 s | 15 s | 46,4 % | Cronometraje histórico del propietario, recogido como referencia en la evaluación final |

La columna «Evaluación final» procede de una sola aceptación humana. Pasaron el primer turno, el segundo turno, la reactivación y la escucha de RVC. Son observaciones de distintas etapas de desarrollo con variación de E/S, preparación y caché. No hubo un benchmark controlado entre los instaladores públicos 1.0.0 y 1.0.1. Las referencias de 20 y 45 s se publican como observaciones comunicadas, sin trazas sincronizadas que permitan reproducir su intervalo exacto.

La aceptación usó Windows 11 x64, NVIDIA RTX 5060 con controlador 621.47 y PyTorch 2.10.0 + CUDA 12.8. Yuki se abrió unos 12 minutos después de reiniciar Windows. La primera solicitud PTT llegó unos 218 s después de abrir la aplicación, con RVC ya listo. Persistían archivos de caché del controlador. El ensayo no midió un primer turno con RVC completamente frío.

## Mediciones técnicas

| Intervalo registrado | Tiempo | Origen |
| --- | ---: | --- |
| Solicitud de micrófono → captura armada | 7,129 s | Traza de la sesión humana de la evaluación final |
| Cierre de captura → señal de reproducción del navegador | 4,472 s | Traza de la sesión humana de la evaluación final |
| Reactivación → captura armada | 18 ms | Segundo turno de esa sesión |
| Persistencia de perfil nuevo | 130 ms | Laboratorio de perfiles de la evaluación final |
| Perfil nuevo hasta READY | 18,025 s | Laboratorio de perfiles de la evaluación final |
| Recuperación de un perfil IVFFlat hasta READY | 14,282 s | Laboratorio de perfiles de la evaluación final |
| Primera previsualización | 5,806 s | Laboratorio de perfiles de la evaluación final |
| Despacho al proveedor → primer texto | 3,353 s | Primer turno registrado |
| Primer texto → reproducción | 385 ms | Resto del mismo primer turno |

El evento de reproducción mide el navegador. La percepción acústica corresponde a la aceptación humana. Guardar un perfil registra sus referencias, mientras que READY requiere verificar y preparar modelo, índice y motor. Las mediciones de laboratorio de perfiles corresponden al entorno local con CUDA y sin reinicio controlado para cada muestra. La caché de disco y CUDA y la reutilización de un proceso pueden alterar los costes. Se observó preparación de Pocket en paralelo al proveedor, con 233 ms pendientes después del primer texto. 

## Fiabilidad del primer turno

Durante el desarrollo, la verificación completa y el arranque de voz podían demorar la captura o dejar al primer turno sin audio si la preparación local superaba el plazo de espera del puente. Yuki ahora verifica primero los componentes imprescindibles para capturar, prepara el perfil seleccionado en cuanto sus recursos quedan verificados y conserva la entrega de audio durante la preparación activa dentro de límites de tiempo. Cancelar el turno cancela la espera. Un fallo o un plazo agotado se informa y permite reintentar. la evaluación final completó cuatro primeros turnos y tres segundos turnos en laboratorio, incluido un ensayo con lecturas deliberadamente lentas. La aceptación posterior confirmó los turnos y la fluidez con RVC preparado.

## Cómo interpretar las pruebas de hardware

RTX 5060 fue la GPU física utilizada para las pruebas RVC. RTX 20, 30 y 40 cuentan con revisión de compatibilidad binaria y detección simulada. Las pruebas de selección multi-GPU, controlador incompatible y memoria escasa simulan entradas. El tiempo de arranque depende del almacenamiento, la caché, el controlador, el modelo y el proveedor. El capítulo [CUDA y RVC](yuki-1.0.1-cuda-es.md) describe la cobertura completa.
