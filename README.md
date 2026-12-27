# Yuki Desktop 🌸

Asistente personal de escritorio con IA para **Windows 11 (x64)**. Yuki combina conversación, proveedores configurables, personalidad, herramientas, integraciones y avatares.

## Descargar la versión actual

**Versión pública más reciente: [v1.0.0 — Windows 11](https://github.com/SiliusJM/yuki-desktop/releases/tag/v1.0.0).**

Para una instalación normal solo necesitas descargar el instalador EXE de la release. Las fuentes correspondientes de FFmpeg se ofrecen como asset separado en la misma página.

### Archivos de la release

- [Instalador Windows x64 — `yuki-1.0.0-windows-x64.exe`](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.0/yuki-1.0.0-windows-x64.exe)
- [Fuentes de FFmpeg — `yuki-1.0.0-ffmpeg-sources.tar.gz`](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.0/yuki-1.0.0-ffmpeg-sources.tar.gz)
- [Documentación en español — `yuki-1.0.0-windows-documentation-es.zip`](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.0/yuki-1.0.0-windows-documentation-es.zip)
- [Sumas SHA-256 — `sha256sums.txt`](https://github.com/SiliusJM/yuki-desktop/releases/download/v1.0.0/sha256sums.txt)

SHA-256 del instalador: `7ADD30EDE79DE30C2BF890AC357457B5FE5C7AB3BA4C96C39D31C1B357852AE5`

El instalador no está firmado con Authenticode, por lo que Windows puede mostrar advertencias de SmartScreen. No desactives Defender ni SmartScreen para instalarlo.

## Primera ejecución

El asistente de primera ejecución guía la selección del proveedor, la configuración inicial y las descargas opcionales de voz. Las credenciales de servicios externos son propias del usuario y no se incluyen en la distribución.

La captura aprobada del asistente se encuentra en la documentación de la release. Las demás capturas preparadas no forman parte de esta publicación.

Las capturas de la interfaz se incluyen en este repositorio:

| Vista | Captura |
| --- | --- |
| Chat de Yuki | ![Chat de Yuki](assets/chat-yuki.png) |
| Proveedores de IA | ![Proveedores de IA](assets/proveedores-ia.png) |
| Integraciones de Google | ![Integraciones de Google](assets/integraciones-google.png) |
| Avatar 2D | ![Avatar 2D](assets/avatar-2d.png) |
| Avatar VRM | ![Avatar VRM](assets/avatar-vrm.png) |

La captura de primera ejecución aprobada se encuentra en la documentación de la release.

## Actualizaciones y componentes

Yuki utiliza actualizaciones manuales. Un usuario nuevo puede instalar directamente la última versión disponible y un usuario existente puede actualizar directamente a una versión compatible sin instalar versiones intermedias.

La aplicación conserva la memoria, sesiones, personalidad, credenciales protegidas, configuración, avatares, modelos RVC y componentes de voz verificados. Los componentes que coinciden con los manifiestos de integridad y compatibilidad se reutilizan. Solo se descargan componentes faltantes, incompatibles, corruptos o modificados.

No se habilitan actualizaciones automáticas públicas.

## Compatibilidad de voz y RVC

La distribución incluye los componentes de voz verificados descritos en los avisos y manifiestos. Los modelos RVC personales no se redistribuyen. El usuario puede importar recursos legítimamente obtenidos mediante los importadores locales.

## Limitaciones conocidas

- Windows x64 es la plataforma soportada para esta release.
- La configuración de proveedores externos requiere cuentas y credenciales propias.
- La instalación no tiene firma Authenticode.
- Las descargas opcionales de voz dependen de los recursos que el usuario elija aportar y de sus derechos de uso.
- No se incluyen recursos de terceros cuya autorización no está acreditada.

Consulta `installation-es.md`, `release-notes-es.md`, `voice-notices-es.md` y `third-party-notices.txt` dentro del asset de documentación.

## Otras versiones e incidencias

Las releases históricas permanecen disponibles como archivo. Reporta defectos en [GitHub Issues](https://github.com/SiliusJM/yuki-desktop/issues), indicando la versión, Windows y pasos de reproducción, sin claves API, tokens, capturas sensibles, registros personales o credenciales.

## Desinstalación

Usa **Configuración de Windows → Aplicaciones → Aplicaciones instaladas → Yuki → Desinstalar**. Antes de actualizar o desinstalar, respalda los datos importantes.

## Sobre este repositorio

Este repositorio público contiene documentación y archivos de distribución. No debe alojar credenciales, datos personales, modelos privados ni artefactos internos del desarrollo.
