## $\color{#0969DA}{\textsf{\textbf{Audiencia: Todo público (autodidactas)}}}$ $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$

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
# Flujo Híbrido sin Blender: QtMesh -> Unity C# -> UniVRM

Este flujo genera los 52 *blendshapes* de ARKit únicamente sobre la geometría de la cabeza usando **QtMeshEditor**, los transfiere al modelo original de Mixamo dentro de **Unity** mediante **C#** (sin alterar el esqueleto ni los pesos de piel) y exporta un `.vrm` limpio listo para **XR Animator**.

---

## Fase 1: Generación de la cabeza con 52 *BlendShapes* (Consola / QtMesh)

1. **Partir del modelo base limpio:**
   * Usa tu archivo original descargado de Mixamo (`Ch33_FBX.fbx`) en **pose T** y **sin animación**.
2. **Segmentar la cabeza con `qtmesh`:**
   * Ejecuta el subcomando de segmentación corporal (`qtmesh segment --category body --split-parts`) sobre `Ch33_FBX.fbx` para obtener el archivo con las partes separadas (`partes.glb`).
3. **Generar los 52 *morph targets* faciales con `qtmesh facerig`:**
   * Ejecuta `qtmesh facerig` únicamente sobre la malla de la cabeza aislada para generar `cabeza_rig.glb` con las 52 expresiones estándar de Apple ARKit (esto evita procesar los ~55,000 triángulos del cuerpo completo y reduce el tiempo a unos pocos segundos).

---

## Fase 2: Preparación del proyecto en Unity

4. **Crear o abrir el proyecto en Unity:**
   * Usa una versión estándar LTS de Unity (por ejemplo, Unity 2022.3 LTS o Unity 6).
5. **Instalar el importador de `.glb`:**
   * Instala **UnityGLTF** (que ya conoces) o **glTFast** desde el *Package Manager* para que Unity pueda leer el archivo `cabeza_rig.glb` junto con sus *morph targets*.
6. **Instalar UniVRM:**
   * Descarga e importa el paquete `.unitypackage` desde [UniVRM Releases](https://github.com) (elige **VRM-0.x** o **UniVRM-1.0**; para **XR Animator**, VRM 0.x suele tener la compatibilidad más directa con expresiones faciales y seguimiento corporal).
7. **Importar los dos modelos a `Assets/`:**
   * Copia `Ch33_FBX.fbx` y `cabeza_rig.glb` dentro de la carpeta `Assets/` de tu proyecto.
8. **Configurar el Rig Humanoide de `Ch33_FBX.fbx`:**
   * Selecciona `Ch33_FBX.fbx` en la ventana *Project*.
   * En el *Inspector*, abre la pestaña **Rig**.
   * Cambia *Animation Type* a **Humanoid** y haz clic en **Apply** (opcionalmente entra a *Configure...* para verificar que todos los huesos `mixamorig:*` estén en verde).
   * En la pestaña **Model**, asegúrate de que *Read/Write* esté marcado para permitir que el script C# lea y modifique los vértices de la malla.

---

## Fase 3: Transferencia de *BlendShapes* con Script C# de Editor

9. **Colocar ambos modelos en la escena:**
   * Arrastra `Ch33_FBX` y `cabeza_rig` a la jerarquía de la escena (*Hierarchy*) en la posición `(0, 0, 0)` y escala `(1, 1, 1)`.
   * Verifica que la cabeza de `cabeza_rig` quede superpuesta espacialmente sobre la cabeza de `Ch33_FBX` (si `qtmesh` cambió ligeramente la escala o rotación, ajústala visualmente en el *Transform* antes de transferir).
10. **Ejecutar el Script C# de Editor (Transferencia por proximidad 3D):**
    * Crea una carpeta `Assets/Editor/` y coloca el script de transferencia que:
      * Obtiene el `Mesh` original del `SkinnedMeshRenderer` de `Ch33_FBX` y crea una instancia editable (`Instantiate(originalMesh)`).
      * Lee cada uno de los 52 *BlendShapes* de `cabeza_rig` mediante `GetBlendShapeName` y `GetBlendShapeFrameVertices`.
      * Empareja cada vértice de `cabeza_rig` con el vértice más cercano en espacio local/mundial dentro de `Ch33_FBX` usando distancia euclidiana al cuadrado (`Vector3.SqrMagnitude`) y un umbral de tolerancia (por ejemplo, `< 0.0001f`), dejando en `(0, 0, 0)` todos los vértices del cuerpo y la ropa.
      * Registra los 52 *BlendShapes* en la copia de la malla con `AddBlendShapeFrame(...)`, guarda la malla como un `.asset` permanente en `Assets/` (`AssetDatabase.CreateAsset`) y la asigna al `SkinnedMeshRenderer` de `Ch33_FBX`.
11. **Verificar en el Inspector:**
    * Selecciona el objeto de malla de `Ch33_FBX` en la escena, despliega **BlendShapes** dentro del `SkinnedMeshRenderer` y mueve algunos deslizadores (`jawOpen`, `eyeBlinkLeft`, `mouthSmileLeft`) para confirmar que solo se deforma el rostro y no el resto del cuerpo.
    * Elimina `cabeza_rig` de la escena una vez verificada la transferencia.

---

## Fase 4: Mapeo de Expresiones VRM y Exportación

12. **Configurar los *Presets* de VRM:**
    * Usa [VRM_ARKit_Blendshape_Setup](https://github.com) o un script C# de Editor propio para vincular automáticamente los 52 *BlendShapes* de ARKit con los *presets* estándar de VRM (`Joy`/`Happy`, `Angry`, `Sorrow`/`Sad`, `Blink`, `A`, `I`, `U`, `E`, `O`, `LookUp`, `LookDown`, `LookLeft`, `LookRight`).
13. **Exportar a `.vrm`:**
    * Selecciona el objeto raíz de `Ch33_FBX` en la jerarquía.
    * Abre el menú superior **VRM0 -> Export to VRM 0.x** (o **VRM1 -> Export to VRM 1.0**), rellena los metadatos obligatorios (Título, Versión, Autor) y guarda el archivo como `Ch33_LISTO.vrm`.
14. **Probar en XR Animator:**
    * Carga `Ch33_LISTO.vrm` en **XR Animator** y valida el seguimiento de cabeza, manos, cuerpo y las 52 expresiones faciales con cámara web.
