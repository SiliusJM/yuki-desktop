# Historial de cambios de Yuki Desktop

## 1.0.1 para Windows x64

### Añadido

- Selección de dispositivo para RVC entre Automático, CPU y NVIDIA CUDA, con indicación del dispositivo efectivo y del motivo cuando Automático recurre a CPU.
- Compatibilidad con un subconjunto IVFFlat L2 para VoiceV2 RVC v2, incluida la recuperación de perfiles compatibles que la versión anterior rechazaba.

### Mejorado

- **IA y modelos.** Guardar un perfil, probar la conexión y elegir el orden de uso son acciones separadas. Se conservan perfiles y catálogos, incluido OmniRoute. El reinicio aplica la prioridad guardada y recupera el borrador sin reenviarlo. Las actualizaciones del servicio OmniRoute se gestionan por separado.
- **Voz.** Se simplificaron los controles de importación RVC y se distingue Importar índice de Cambiar índice. Los perfiles nuevos válidos se seleccionan al alcanzar READY. Elegir un perfil existente conserva sus ajustes. Pocket TTS sigue disponible si RVC falla.
- **Interfaz.** Panel de ajustes con dimensiones coherentes, barras de desplazamiento alineadas con Herramientas, listas de modelos que se ajustan a la ventana y tarjetas de Integraciones que dejan visibles sus acciones.
- **Avatar 2D.** Vista previa a la izquierda, configuración en el centro y capas y articulaciones a la derecha, con paneles adaptables en ventanas más estrechas. Perfiles independientes, articulaciones tras guardar, ajustes con dos decimales y once nombres de archivo exactos en el prompt. Se conservan la asignación manual y las tres vías de importación.
- **VRM y avatar externo.** Importación principal y opciones adicionales agrupadas, con biblioteca, encuadre y controles de micrófono y cancelación desde el avatar. El estado de grabación se refleja en la ventana externa.
- **Marca.** La flor original sustituye el marcador anterior en la aplicación, el instalador y los iconos de Windows. Inicio y ventana apuntan al recurso propio de esta versión.

### Corregido

- Al cerrar la salida del proceso padre, el manejo de EPIPE evita que fallen el proceso principal, la apertura de herramientas y la preparación RVC. Las acciones como abrir Spotify conservan su ejecución única y los permisos existentes.
- El primer turno de voz conserva la entrega de audio durante preparación local activa y acotada. Se informa el timeout y se puede cancelar o reintentar sin arrastrar la espera al siguiente turno.
- Las tablas Markdown sencillas se leen como tablas en el chat. La síntesis omite los separadores y conserva el texto de las celdas.
- Las opciones largas y el contenido de Integraciones conservan sus controles accesibles al reducir la ventana. Las integraciones existentes de Google y los demás servicios conservan su configuración y permisos.

### Seguridad

- RVC valida formato, tamaño, dimensiones, límites de listas, identificadores y valores de un índice antes de usarlo. El adaptador verificado interpreta índices compatibles sin deserializar un índice personal con el lector nativo de FAISS. Se conservan los controles de checkpoint, integridad y procedencia.
- El diagnóstico EPIPE se registra localmente con redacción. Los contenidos activos del chat no se ejecutan. El instalador excluye credenciales, sesiones y recursos personales.
- Los artefactos generados por Python se dirigen a cachés externas al runtime inventariado. La prueba de RMS se ejecuta con su propia caché Numba temporal.

### Rendimiento

- Se verifica primero lo que necesita STT para armar el micrófono. La preparación de Pocket TTS y RVC puede avanzar en paralelo con otros pasos verificados, incluida la espera de una respuesta.
- Se reutiliza el supervisor cuando el perfil válido y preparado sigue vigente. El calentamiento de RVC reduce el trabajo de arranque y usa la caché estándar del controlador para CUDA. [Mediciones y condiciones](docs/PERFORMANCE.md)

### Compatibilidad

- Voz local opcional en español, inglés y japonés. Síntesis y reconocimiento siguen siendo funciones existentes. Se conservan los componentes compatibles y verificados y se comprueban los que falten durante el aprovisionamiento.
- RVC admite FlatL2 hasta 256 MiB y el subconjunto IVFFlat documentado hasta 576 MiB. Los pesos y los archivos originales siguen siendo responsabilidad del usuario.
- Runtime opcional PyTorch 2.10.0 + CUDA 12.8 para arquitecturas compatibles. RTX 20, 30, 40 y 50 contempladas. Prueba física con RTX 5060. [Cobertura CUDA](docs/yuki-1.0.1-cuda-es.md)
- Se mantiene la identidad de instalación de 1.0.0, el perfil dedicado, la protección de credenciales y la actualización manual por usuario.

### Limitaciones conocidas

- Windows 11 x64. El instalador gratuito carece de firma Authenticode. Verifica el archivo antes de abrirlo.
- El tiempo de voz varía con almacenamiento, controlador, modelo y servicio. Algunos perfiles de RVC CPU pueden producir audio más lentamente que la reproducción.
- CUDA requiere un controlador compatible y VRAM suficiente. Puede haber limitaciones en equipos con varias GPU. El instalador ligero obtiene los componentes opcionales bajo demanda.
- Los accesos anclados previamente pueden conservar un icono en caché. La compatibilidad de VRM depende de cada modelo.
- Se conserva la actualización manual. Sigue pendiente la migración histórica desde stable.4. Los ajustes e integraciones remotos requieren una cuenta y permisos propios.
