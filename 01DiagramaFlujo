## Diagrama de Flujo del Convertidor (`convertidor_vrm.py`)

```mermaid
flowchart TD
    A(["Inicio: bloque <b>__main__</b>"]) --> B{"¿len(sys.argv) >= 2?"}
    B -- No --> C["Imprimir uso y sys.exit(1)"]
    B -- Sí --> D["Llamar a <b>convertir_fbx_a_vrm1()</b><br/>y definir ruta _temp.glb"]
    
    D --> E{"¿os.path.exists(ruta_fbx)?"}
    E -- No --> F["Mostrar error y sys.exit(1)"]
    E -- Sí --> G["<b>generar_glb_con_facerig()</b><br/>Ejecutar subprocess qtmesh facerig"]
    
    G --> H{"¿Comando exitoso?"}
    H -- No --> I["Capturar FileNotFoundError /<br/>CalledProcessError y sys.exit(1)"]
    H -- Sí --> J["Cargar _temp.glb con<br/>pygltflib.GLTF2().load()"]
    
    J --> K["<b>mapear_huesos_vrm()</b><br/>usa <b>normalizar_nombre_hueso_mixamo()</b>"]
    K --> L{"¿Faltan huesos en<br/>HUESOS_OBLIGATORIOS_VRM1?"}
    L -- Sí --> M["Imprimir advertencia en consola"]
    L -- No --> N["Continuar"]
    M --> N
    
    N --> O["<b>construir_expresiones_vrm()</b><br/>usa <b>obtener_nombres_morph_targets()</b>"]
    O --> P["Validar targets reales y armar<br/>presets VRM 1.0 + custom ARKit"]
    
    P --> Q["Inyectar extensión VRMC_vrm 1.0<br/>(meta, humanoid, expressions, lookAt)"]
    Q --> R["Exportar binario final:<br/>gltf.save_binary(ruta_vrm_salida)"]
    R --> S["Bloque finally:<br/>os.remove(ruta_glb_temp)"]
    S --> T(["Fin: Conversión exitosa"])
```
