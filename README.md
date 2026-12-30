<img src="assets/yuki-sakura.png" alt="Flor de cerezo, icono original de Yuki" width="84">

# Yuki Desktop

Asistente personal de escritorio con IA para **Windows 11 (x64)**. Yuki combina conversación, proveedores configurables, personalidad, herramientas, integraciones y avatares.

## Descargar Yuki 1.0.1

Descarga el instalador, la documentación en español y las sumas de comprobación desde [GitHub Releases](https://github.com/SiliusJM/yuki-desktop/releases). Las fuentes correspondientes de FFmpeg se ofrecen en la misma publicación. Yuki se distribuye gratuitamente para Windows 11 x64.

Verifica el instalador con `sha256sums.txt` antes de abrirlo. El instalador carece de firma Authenticode. Respeta las políticas de seguridad de Windows.

- [sha256sums.txt](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/sha256sums.txt)
- [yuki-1.0.1-ffmpeg-sources.tar.gz](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-ffmpeg-sources.tar.gz)
- [yuki-1.0.1-windows-documentation-es.zip](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-documentation-es.zip)
- [yuki-1.0.1-windows-x64.exe](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-x64.exe)

## Qué puedes hacer con Yuki

- Conversa por escrito o por voz en español, inglés y japonés. Configura tu proveedor de IA.
- Organiza tu asistente con perfiles, sesiones, herramientas e integraciones compatibles.
- Personaliza la ventana y usa un avatar 2D o VRM con tus propios recursos.

## Novedades de 1.0.1

- Arranque de voz más fiable, preparación de RVC en paralelo y elección de CPU o NVIDIA CUDA.
- Perfiles de proveedor con prioridad explícita y reinicio con recuperación de borrador.
- Mejoras del editor de Avatar 2D, importación VRM, tablas del chat y marca Sakura.

Consulta el [historial de cambios](CHANGELOG.md) y la [comparativa de rendimiento](docs/PERFORMANCE.md). La versión anterior se conserva en [v1.0.0](https://github.com/SiliusJM/yuki-desktop/releases/tag/v1.0.0).

## Rendimiento observado en el desarrollo

| Operación | Antes | Evaluación final | Reducción |
| --- | ---: | ---: | ---: |
| Activación del micrófono | 110 s | 12 s | 89,1 % |
| Primera respuesta audible | 20 s | 8 s | 60 % |
| Preparación RVC nuevo | 45 s | 22 s | 51,1 % |
| Preparación RVC guardado | 28 s | 15 s | 46,4 % |

Son mediciones humanas en distintas etapas del desarrollo. La evaluación final usó una RTX 5060 con RVC ya preparado al pedir el micrófono. Las condiciones, la caché y las medidas técnicas están en [Rendimiento](docs/PERFORMANCE.md).

## Requisitos, instalación y privacidad

Usa Windows 11 x64. Comprueba la suma y ejecuta el instalador. Para actualizar desde 1.0.0, respalda el perfil, cierra Yuki y usa el mismo usuario y destino. Si omites la voz en el asistente, puedes prepararla después desde **Ajustes → Voz de Yuki**. La voz funciona localmente. El chat y las integraciones remotas envían al servicio elegido los datos necesarios para la solicitud.

## Primera ejecución

El asistente de primera ejecución guía la selección del proveedor, la configuración inicial y las descargas opcionales de voz. Las credenciales de servicios externos son propias del usuario y no se incluyen en la distribución.

Las capturas de la interfaz se incluyen en este repositorio:

| Vista | Captura |
| --- | --- |
| Chat de Yuki | ![Chat de Yuki](assets/chat-yuki.png) |
| Proveedores de IA | ![Proveedores de IA](assets/proveedores-ia.png) |
| Integraciones de Google | ![Integraciones de Google](assets/integraciones-google.png) |
| Avatar 2D | ![Avatar 2D](assets/avatar-2d.png) |
| Avatar VRM | ![Avatar VRM](assets/avatar-vrm.png) |

## Actualizaciones y componentes

Yuki utiliza actualizaciones manuales. Un usuario nuevo puede instalar directamente la última versión disponible y un usuario existente puede actualizar directamente a una versión compatible sin instalar versiones intermedias.

La aplicación conserva la memoria, sesiones, personalidad, credenciales protegidas, configuración, avatares, modelos RVC y componentes de voz verificados. Los componentes que coinciden con los manifiestos de integridad y compatibilidad se reutilizan. Solo se descargan componentes faltantes, incompatibles, corruptos o modificados.

No se habilitan actualizaciones automáticas públicas.

## Compatibilidad de voz y RVC

El instalador es ligero. La voz en español, inglés y japonés se prepara bajo demanda. RVC admite CPU y la edición opcional PyTorch 2.10.0 + CUDA 12.8. Hay cobertura técnica para RTX 20, 30, 40 y 50 y validación física con RTX 5060. Consulta la [guía de CUDA](docs/yuki-1.0.1-cuda-es.md). Los modelos RVC personales no se redistribuyen. El usuario puede importar recursos legítimamente obtenidos mediante los importadores locales.

## Limitaciones conocidas

- Windows x64 es la plataforma soportada para esta release.
- La configuración de proveedores externos requiere cuentas y credenciales propias.
- La instalación no tiene firma Authenticode.
- Las descargas opcionales de voz dependen de los recursos que el usuario elija aportar y de sus derechos de uso.
- No se incluyen recursos de terceros cuya autorización no está acreditada.

Consulta `installation-es.md`, `release-notes-es.md`, `voice-notices-es.md` y `third-party-notices.txt` dentro del asset de documentación.

## Recursos y soporte

- [Guías de instalación, voz y licencias](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.1/yuki-1.0.1-windows-documentation-es.zip)
- [Canal de YouTube del proyecto](https://www.youtube.com/channel/UCHdZLPRE5LOw4vgCqo_4QkA/join)

## Otras versiones e incidencias

Las releases históricas permanecen disponibles como archivo. Reporta defectos en [GitHub Issues](https://github.com/SiliusJM/yuki-desktop/issues), indicando la versión, Windows y pasos de reproducción, sin claves API, tokens, capturas sensibles, registros personales o credenciales.

## Desinstalación

Usa **Configuración de Windows → Aplicaciones → Aplicaciones instaladas → Yuki → Desinstalar**. Antes de actualizar o desinstalar, respalda los datos importantes.

## Sobre este repositorio

Este repositorio público contiene documentación y archivos de distribución. No debe alojar credenciales, datos personales, modelos privados ni artefactos internos del desarrollo.
