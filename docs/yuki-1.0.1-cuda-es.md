# CUDA y RVC en Yuki Desktop 1.0.1

Yuki ofrece una edición CUDA para Windows x64 con PyTorch y Torchaudio 2.10.0 + CUDA 12.8. Los binarios de CUDA, cuBLAS y cuDNN vienen con el runtime de voz. Para ejecutar RVC necesitas un controlador NVIDIA compatible con tu GPU y el runtime. La instalación global de CUDA Toolkit es opcional. [Notas de CUDA 12.8](https://docs.nvidia.com/cuda/archive/12.8.0/cuda-toolkit-release-notes/)

## Generaciones GPU

| Serie | Arquitectura | Capacidad | Cobertura de PyTorch | Verificación de Yuki |
|---|---|---|---|---|
| RTX 20 | Turing | SM 7.5 | Cubin `sm_75` | Detección y selección simuladas |
| RTX 30 | Ampere | SM 8.6 | Cubin `sm_86` | Detección y selección simuladas |
| RTX 40 | Ada Lovelace | SM 8.9 | Cubin `sm_86` compatible | Detección y selección simuladas |
| RTX 50 | Blackwell | SM 12.0 | Cubin `sm_120` | RTX 5060 física con driver 621.47, inferencia RVC y pruebas de audio |

El runtime local devolvió `sm_70, sm_75, sm_80, sm_86, sm_90, sm_100, sm_120` en `torch.cuda.get_arch_list()`. Los cubins con la misma versión mayor y una versión menor igual o inferior son compatibles según NVIDIA. Por ejemplo, `sm_86` sirve para Ampere 8.6 y Ada 8.9. Turing y Blackwell tienen sus propios cubins. La lista indica lo incluido en PyTorch. En un equipo concreto, también tienen que funcionar el controlador, las bibliotecas CUDA y la carga del modelo. [Reglas de compatibilidad binaria de NVIDIA](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-programming-guide/01-introduction/cuda-platform.html), [guía de Ada](https://docs.nvidia.com/cuda/ada-compatibility-guide/)

## Selección y disponibilidad

- **Automático** usa CUDA si la edición CUDA activa supera la comprobación de ejecución. Si el sondeo informa que CUDA no está disponible, puede seleccionar CPU e indicar el motivo.
- **GPU NVIDIA — CUDA** requiere la edición CUDA y una inicialización efectiva en GPU. Si falla la preparación, Yuki informa el error del perfil y Pocket TTS sigue disponible.
- **CPU — Intel/AMD** usa el procesador para la conversión. La reproducción puede entrecortarse si el modelo no produce los bloques a tiempo. El rendimiento depende del equipo y del modelo.
- Para probar CUDA, prepara la edición desde **Ajustes → Voz de Yuki**, confirma la operación y reinicia. La detección de una GPU en Ajustes identifica el hardware. El estado del motor se confirma al preparar un perfil RVC.
- Con varias GPU, el sondeo de PyTorch comprueba el dispositivo lógico inicial. El motor RVC elige una sola GPU elegible y ordena candidatas por capacidad de cómputo y VRAM total. En un equipo donde falle el dispositivo lógico inicial, el sondeo puede fallar aunque haya otro adaptador. Esta versión carece de selector individual de GPU y de distribución del modelo entre adaptadores.

## VRAM, controlador y fallos

El sondeo inicial usa una asignación pequeña. Durante la preparación del perfil, RVC carga el modelo y el worker comprueba que el dispositivo final coincide con el motor validado antes de indicar que está listo. El motor aplica un filtro interno de memoria total cercano a 4 GiB. La VRAM **libre** necesaria durante la inferencia depende del modelo y de qué otras aplicaciones usen la GPU. Si el controlador es incompatible o el modelo no entra en memoria, cierra aplicaciones que usen VRAM o actualiza el controlador y vuelve a preparar el perfil. Pocket TTS sigue disponible si RVC falla.

La comprobación física se realizó con una RTX 5060. Turing, Ampere y Ada cuentan con comprobación de compatibilidad binaria y casos simulados, con pruebas físicas pendientes. La selección entre varias GPUs, el controlador incompatible y la memoria insuficiente se evaluaron con simulaciones. No se provocó deliberadamente el agotamiento de VRAM del equipo.
