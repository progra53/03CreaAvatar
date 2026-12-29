## Diagrama de Flujo del Convertidor (`convertidor_vrm.py`)

```mermaid
flowchart TD
    A([Inicio: Terminal CLI]) --> B{"¿Se recibió ruta<br/>del archivo .fbx?"}
    B -- No --> C[Mostrar uso correcto y salir]
    B -- Sí --> D[Definir ruta .vrm de salida<br/>y archivo _temp.glb]
    
    D --> E{"¿Existe el archivo<br/>.fbx en disco?"}
    E -- No --> F[Mostrar error y salir]
    E -- Sí --> G["Paso 1: Ejecutar<br/>qtmesh facerig"]
    
    G --> H{"¿qtmesh tuvo éxito?"}
    H -- No --> I[Mostrar error de consola y salir]
    H -- Sí --> J["Paso 2: Cargar _temp.glb<br/>en memoria con pygltflib"]
    
    J --> K["Normalizar nombres Mixamo<br/>y mapear huesos VRM 1.0"]
    K --> L{"¿Faltan huesos<br/>obligatorios?"}
    L -- Sí --> M[Imprimir advertencia en consola]
    L -- No --> N[Continuar]
    M --> N
    
    N --> O["Extraer nombres de morph targets<br/>y validar geometría real"]
    O --> P["Construir expresiones VRM 1.0<br/>(presets + 52 custom ARKit)"]
    
    P --> Q["Inyectar extensión VRMC_vrm 1.0<br/>(meta, humanoid, expressions, lookAt)"]
    Q --> R["Paso 3: Exportar archivo<br/>binario final (.vrm)"]
    R --> S["Bloque finally: Eliminar<br/>archivo _temp.glb"]
    S --> T([Fin: Conversión exitosa])
```
