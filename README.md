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
