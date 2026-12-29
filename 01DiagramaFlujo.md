## Diagrama de Flujo del Convertidor (`convertidor_vrm.py`)

```mermaid
flowchart TD
    subgraph CLI ["Punto de Entrada (__main__)"]
        A(["Inicio"]) --> B{"¿len(sys.argv) >= 2?"}
        B -- No --> C(["Imprimir uso y sys.exit(1)"])
    end

    B -- Sí --> E{"¿os.path.exists(ruta_fbx)?"}

    subgraph MAIN ["Orquestación: convertir_fbx_a_vrm1()"]
        E -- No --> F(["Mostrar error y sys.exit(1)"])
        E -- Sí --> G["Definir ruta_glb_temp e iniciar try"]

        subgraph STEP1 ["Paso 1: Rigging Facial Externo"]
            H["generar_glb_con_facerig()<br/>(subprocess: qtmesh facerig)"]
            H --> I{"¿Comando exitoso?"}
            I -- No --> J["Capturar error y sys.exit(1)"]
        end

        G --> H

        subgraph STEP2 ["Paso 2: Mapeo y Estructura VRM 1.0 (pygltflib)"]
            K["Cargar _temp.glb con<br/>pygltflib.GLTF2().load()"]
            K --> L["mapear_huesos_vrm()<br/>→ usa normalizar_nombre_hueso_mixamo()"]
            L --> M{"¿Faltan huesos en<br/>HUESOS_OBLIGATORIOS_VRM1?"}
            M -- Sí --> N["Imprimir advertencia en consola"]
            M -- No --> O["construir_expresiones_vrm()<br/>→ usa obtener_nombres_morph_targets()"]
            N --> O
            O --> P["Validar targets reales y armar<br/>presets VRM 1.0 + custom ARKit"]
            P --> Q["Inyectar extensión VRMC_vrm 1.0<br/>(meta, humanoid, expressions, lookAt)"]
        end

        I -- Sí --> K

        subgraph STEP3 ["Paso 3: Exportación y Limpieza"]
            R["Exportar binario final:<br/>gltf.save_binary(ruta_vrm_salida)"]
            S["finally: eliminar _temp.glb si existe"]
            R --> S
        end

        Q --> R
        J -- "Excepción" --> S
    end

    S --> T(["Fin"])
```

