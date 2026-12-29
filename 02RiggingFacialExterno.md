## Paso 1: Rigging Facial Externo (`generar_glb_con_facerig`)

Esta etapa delega el procesamiento geométrico 3D a la herramienta externa **`qtmesh`**, ya que los modelos descargados de Mixamo incluyen esqueleto corporal pero carecen de expresiones faciales.

### Flujo paso a paso

1. **Preparación y llamada desde Python (`subprocess`):**
   El script arma el comando `["qtmesh", "facerig", ruta_fbx, "-o", ruta_glb_temp]` y lo ejecuta como un subproceso en segundo plano, esperando a que finalice antes de continuar.
2. **Lectura del modelo de entrada (`.fbx`):**
   `qtmesh` importa el personaje de Mixamo junto con su esqueleto, mallas (*meshes*), texturas y materiales.
3. **Detección de la anatomía facial:**
   El algoritmo de `facerig` identifica la malla del rostro humanoide y ubica las regiones clave (párpados, cejas, mejillas, nariz, labios y mandíbula).
4. **Generación de las 52 *blend shapes* de ARKit:**
   Calcula y crea automáticamente 52 deformaciones de vértices (*morph targets*) siguiendo el estándar de Apple ARKit (`eyeBlinkLeft`, `jawOpen`, `mouthSmileLeft`, `browInnerUp`, etc.).
5. **Exportación al archivo intermedio (`_temp.glb`):**
   Empaqueta la geometría original junto con los nuevos *morph targets* y sus nombres en un archivo binario glTF 2.0 temporal, listo para ser leído por `pygltflib`.
6. **Validación y control de errores:**
   * **Ejecución exitosa:** Muestra la salida de progreso en consola y devuelve el control a Python para pasar a la etapa de mapeo VRM 1.0.
   * **Fallo controlado:** Si `qtmesh` no está instalado en el `PATH` (`FileNotFoundError`) o el `.fbx` no puede procesarse (`CalledProcessError`), imprime el mensaje de error y detiene el programa con `sys.exit(1)`.

> **¿Por qué es un paso externo?**  
> Porque `pygltflib` únicamente manipula la estructura JSON y los búferes binarios de glTF 2.0, pero no cuenta con motores geométricos para esculpir o generar deformaciones faciales sobre una malla 3D.
