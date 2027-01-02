<img src="assets/yuki-sakura.png" alt="Flor de cerezo, icono original de Yuki" width="84">

# Yuki Desktop

Yuki es un asistente personal de escritorio con IA para **Windows 11 x64**. Puedes conversar por texto o por voz, elegir tu proveedor de IA y personalizar a Yuki con una personalidad y un avatar propios.

**[Descargar Yuki Desktop 1.0.1 para Windows](https://github.com/SiliusJM/yuki-desktop/releases/tag/v1.0.1)**

Yuki se distribuye gratuitamente. Los proveedores externos pueden cobrar por el uso de sus modelos, según tu cuenta y su plan.

## Qué puedes hacer con Yuki

- **Conversar por texto o por voz.** Elige tu proveedor para el chat y prepara la voz local en español, inglés o japonés.
- **Dar vida a tu asistente.** Usa tus propios recursos para configurar un avatar 2D con capas y articulaciones o importar un personaje 3D compatible con VRM.
- **Personalizar su voz y personalidad.** Ajusta sus preferencias de conversación y usa perfiles RVC con procesamiento en CPU o NVIDIA CUDA.
- **Organizar tu día.** Trabaja con sesiones y herramientas de escritorio y conecta integraciones compatibles, como Google Tasks, con tu propia cuenta y los permisos correspondientes.

Consulta las novedades de esta versión y las condiciones de las mediciones de voz. [Historial de cambios](CHANGELOG.md) · [Rendimiento observado](docs/PERFORMANCE.md)

## Yuki en acción

### Conversación interactiva con Yuki

![Chat de Yuki junto a un avatar 2D que muestra una respuesta en una burbuja y ofrece controles de micrófono y detención.](assets/showcase/yuki-conversation-2d.png)

Conversa por texto o por voz desde el escritorio. El avatar 2D puede mostrar las respuestas en burbujas y ofrece controles rápidos para activar el micrófono o detener una respuesta.

### Avatar 3D en el escritorio

![Conversación en Yuki con un avatar tridimensional VRM activo junto a la ventana de chat.](assets/showcase/yuki-avatar-3d.png)

Usa un personaje 3D compatible con VRM para que te acompañe en el escritorio mientras conversas con Yuki.

### Biblioteca local de avatares VRM

![Biblioteca de modelos VRM con una vista previa 3D y controles para encuadrar, importar y seleccionar el modelo.](assets/showcase/yuki-vrm-library.png)

Importa tus propios modelos VRM, revisa la vista previa animada y elige qué personaje usar. Los modelos importados se guardan en tu dispositivo.

### Personalización del avatar 2D

![Avatar 2D de Yuki junto al panel de personalización con vista previa, perfiles, capas y controles de articulaciones.](assets/showcase/yuki-avatar-2d-settings.png)

Configura tus propios personajes 2D mediante perfiles personalizados, importación de imágenes, capas y articulaciones. Ajusta la intensidad de movimiento y visualiza los cambios antes de activar el avatar en el escritorio.

### Avatar de escritorio — Controles y personalización visual

![Avatar independiente de Yuki con burbuja de diálogo, menú contextual y controles de posición, animación, micrófono y presentación visual.](assets/showcase/yuki-desktop-avatar-controls.png)

Personaliza la presencia de Yuki directamente en el escritorio, sin necesidad de mantener abierta la ventana principal. Ajusta el tamaño y la posición del avatar, su animación, la frecuencia de actualización, los controles del micrófono y la presentación de las respuestas. Accede rápidamente al chat y a los ajustes mediante su menú contextual.

### Proveedores y modelos de inteligencia artificial

![Ajustes de IA con un control para probar la conexión, OmniRoute como perfil principal y Groq como alternativa.](assets/showcase/yuki-ai-providers.png)

Elige tus modelos, prueba la conexión y ordena los perfiles de respaldo. Puedes configurar servicios como OmniRoute y Groq. Yuki guarda las claves API en el almacén protegido de Windows.

### Integraciones y productividad personal

![Panel de integraciones de Yuki con conexión de Google verificada y opciones para Google Tasks y comentarios de YouTube, junto a un avatar de escritorio.](assets/showcase/yuki-productivity-integrations.png)

Amplía las capacidades de Yuki mediante integraciones con Google Calendar, Google Tasks, Drive y Sheets, según los permisos concedidos. También dispone de opciones de integración de solo lectura para comentarios de YouTube y perfiles de osu!.

### Síntesis y conversión de voz

![Ajustes de voz de Yuki con NVIDIA CUDA seleccionado como motor RVC y controles para preparar los modelos de voz.](assets/showcase/yuki-voice-settings.png)

Prepara los modelos de síntesis local y selecciona un motor de conversión RVC. Puedes usar CPU o NVIDIA CUDA según el equipo y el perfil de voz.

### Micrófono y dispositivos de audio

![Ajustes de audio con selectores de idioma, micrófono y altavoces y botones de prueba local.](assets/showcase/yuki-audio-devices.png)

Elige el idioma de la conversación por voz y los dispositivos de entrada y salida. El panel ofrece controles para probar el micrófono y los altavoces de forma local.

### Personajes y personalidad

![Panel de personajes con un campo de nombre, un botón para crear el personaje y un selector de personalidad.](assets/showcase/yuki-character-personality.png)

Crea un personaje con su propio nombre e imagen y vincúlalo a una personalidad base o a un perfil personalizado para ajustar su estilo de conversación.

## Requisitos e instalación

Necesitas **Windows 11 x64**. El espacio requerido aumenta según los componentes de voz y recursos que decidas preparar. RVC con NVIDIA CUDA requiere una GPU y un controlador compatibles, además de VRAM suficiente para el perfil elegido. [Compatibilidad y requisitos CUDA](docs/yuki-1.0.1-cuda-es.md)

1. Descarga el instalador y verifica su SHA-256 con el archivo de sumas. El instalador carece de firma Authenticode. Respeta las políticas de seguridad de tu equipo. [Instalador](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-x64.exe) · [Sumas de comprobación](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/sha256sums.txt)
2. Ejecuta el instalador y abre Yuki desde **Inicio**.
3. Sigue el asistente inicial para configurar el proveedor. Puedes omitir la preparación de voz y hacerla más adelante desde **Ajustes → Voz de Yuki**.

Para actualizar desde 1.0.0, respalda el perfil, cierra Yuki y ejecuta el instalador con el mismo usuario y destino. En el recorrido verificado 1.0.0 → 1.0.1 se conservaron los datos del perfil. Yuki reutiliza componentes de voz que coinciden con los manifiestos de integridad y compatibilidad. Las actualizaciones son manuales y la migración desde stable.4 sigue sin verificarse. [Guía de instalación en español](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-documentation-es.zip) · [Versión 1.0.0](https://github.com/SiliusJM/yuki-desktop/releases/tag/v1.0.0)

## Proveedores e integraciones

Puedes guardar perfiles de proveedor y elegir su orden de uso. Entre las opciones se incluyen proveedores configurables y endpoints compatibles como OmniRoute. Los modelos disponibles dependen del servicio que elijas. Las integraciones y los proveedores remotos requieren cuentas, credenciales y permisos propios.

## Voz y avatares

Yuki prepara bajo demanda el reconocimiento de voz local con Moonshine y la síntesis con Pocket TTS. RVC es opcional y admite CPU o la edición NVIDIA con PyTorch 2.10.0 y CUDA 12.8. Las RTX 20, 30, 40 y 50 tienen cobertura técnica. La validación física publicada se realizó con una RTX 5060. El rendimiento depende del equipo y del modelo, y en CPU algunos perfiles RVC generan audio más lentamente de lo que se reproduce.

Usa modelos RVC y avatares que tengas derecho a utilizar. Los recursos personales no se incluyen en la descarga. La compatibilidad VRM depende del modelo. [Guía de CUDA y RVC](docs/yuki-1.0.1-cuda-es.md)

## Privacidad y seguridad

El reconocimiento y la síntesis de voz se ejecutan localmente. El chat con modelos remotos y las integraciones transmiten al servicio configurado los datos necesarios para procesar la solicitud. La distribución excluye las credenciales y los recursos personales. Conserva un respaldo de tu perfil antes de actualizar o desinstalar.

## Limitaciones conocidas

- La distribución está destinada a Windows 11 x64. El instalador carece de firma Authenticode.
- Las actualizaciones automáticas permanecen desactivadas. La modalidad incremental está diferida.
- La preparación de la voz puede requerir descargas opcionales. Los tiempos varían según el almacenamiento, el modelo, la caché, el controlador y el proveedor.
- Los accesos anclados anteriormente pueden conservar un icono en caché.

Para quitar Yuki, usa **Configuración de Windows → Aplicaciones → Aplicaciones instaladas → Yuki → Desinstalar**.

## Recursos, licencias y soporte

El kit en español incluye `installation-es.md`, `release-notes-es.md`, `voice-notices-es.md` y `third-party-notices.txt`. Los avisos reconocen el trabajo de los proyectos y contribuidores que hacen posible Yuki. [Kit de documentación y avisos](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-documentation-es.zip) · [Fuentes correspondientes de FFmpeg](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-ffmpeg-sources.tar.gz)

Las versiones históricas están disponibles en Releases. Si reportas un problema, indica tu versión de Yuki, la versión de Windows y los pasos para reproducirlo. Comparte solo evidencia sanitizada. [Historial de releases](https://github.com/SiliusJM/yuki-desktop/releases) · [GitHub Issues](https://github.com/SiliusJM/yuki-desktop/issues)

[Canal de YouTube de Silius Xix](https://www.youtube.com/@SiliusXix)
