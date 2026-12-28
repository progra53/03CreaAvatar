## $\color{#0969DA}{\textsf{\textbf{Audiencia: Todo público (seguidores del canal y autodidactas)}}}$ $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$

## Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)
Copyright (c) 2026 CreaAvatar

- Este repositorio (incluyendo guías PDF, archivos editables de LibreOffice, modelos y avatares) se distribuye bajo la licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional.

- Usted es libre de:

- Compartir: copiar y redistribuir el material en cualquier medio o formato.
- Adaptar: remezclar, transformar y construir a partir del material para cualquier propósito.
Bajo los siguientes términos:

- Atribución: Debe dar crédito de manera adecuada al proyecto CreaAvatar, brindar un enlace a la licencia e indicar si se han realizado cambios.
- CompartirIgual: Si remezcla, transforma o crea a partir del material, debe distribuir su contribución bajo la misma licencia del original.
Texto legal completo: https://creativecommons.org


# Solución Programática
## qtmesh facerig
- qtmesh facerig es una herramienta de línea de comandos (CLI) incluida en QtMeshEditor que utiliza inteligencia artificial para generar automáticamente 52 blend shapes faciales (estándar ARKit) y convertir un modelo 3D (.fbx) a formato .glb.

## Qué hace exactamente dentro del flujo de trabajo:
- **Genera expresiones faciales desde cero:** Los personajes descargados de Mixamo tienen esqueleto corporal, pero tienen el rostro completamente rígido. qtmesh facerig detecta la geometría de la cara (ojos, cejas, boca, mejillas) mediante modelos de aprendizaje automático (ONNX) y crea las deformaciones necesarias para parpadear, sonreír y hablar.
- **Convierte de FBX a GLB:** Transforma el archivo .fbx original de Mixamo en un archivo .glb estándar con todos esos morph targets incrustados, dejándolo listo para que pygltflib le agregue las etiquetas de VRM 1.0.
- **Ahorra horas de modelado manual:** Reemplaza el trabajo de esculpir una por una las 52 expresiones faciales en Blender antes de exportar el avatar para ser usado por XR Animator.

## Etapas
- Módulos nativos de Python (ya vienen incluidos)
  - os: Sirve para manejar archivos y rutas en la computadora. En el script se encarga de verificar que el .fbx de entrada exista, construir el nombre del archivo .glb temporal y borrarlo automáticamente al terminar.
  - subprocess: Sirve para ejecutar programas externos desde Python como si se escribieran en la terminal. El script se utiliza para lanzar el comando **qtmesh facerig** en segundo plano y capturar cualquier mensaje de error si falla.
- Biblioteca externa (se instala con pip)
  - **pygltflib:** Es el núcleo que lee, modifica y guarda archivos 3D en formato glTF/GLB/VRM. En el script se encarga de abrir el .glb generado por qtmesh, leer los nodos del esqueleto y los blend shapes, inyectar la estructura oficial VRMC_vrm 1.0 y exportar el archivo final .vrm.
- Módulo local (archivo propio en la misma carpeta)
  - **mapeos_vrm:** Es el archivo mapeos_vrm.py. Contiene los diccionarios de traducción entre Mixamo y VRM 1.0 (MAPEO_HUESOS_VRM1, HUESOS_OBLIGATORIOS_VRM1, BLENDSHAPES_ARKIT y MAPA_PRESETS_VRM1) para mantener el código ordenado.


    
