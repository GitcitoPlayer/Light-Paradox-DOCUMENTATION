# 25 — Sistema: Pipeline de Importación USD y Shaders
### Sistema: Importación de assets USD/USDA (artista externa) + estructura de materiales resultante
### Base Asset: N/A — pipeline de arte propio de Light Paradox (independiente de EasySurvivalRPGv5)
### Fuente: Flujo de trabajo confirmado por el usuario — sesión Light Paradox (Shader Pipeline)
### Proyecto: Light Paradox · UE 5.4.4

---

## Contexto

La artista entrega los modelos en formato **USD/USDA**, no en formatos tradicionales
de malla (FBX, etc.). Cada entrega consiste en **4 archivos**, de los cuales **3 llevan
el label**:

| Label | Contenido |
|---|---|
| `geo` | Geometría del modelo |
| `material` | Definición de materiales (USD Preview Surface) |
| `textures` | Texturas referenciadas por los materiales |

El **4º archivo** es el archivo principal (sin label de los tres anteriores) — es el
único que se importa manualmente. Este archivo principal referencia internamente a
los otros tres (`geo`, `material`, `textures`) y Unreal los resuelve automáticamente
al importarlo.

> **Regla confirmada:** solo se importa el archivo principal. Nunca importar `geo`,
> `material` o `textures` por separado — el importador USD de Unreal sigue las
> referencias internas del archivo principal y trae todo el set correctamente
> vinculado.

---

## Procedimiento de importación

### Paso 1 — Importar el archivo principal

1. Content Browser → botón **Import** (o arrastrar el archivo `.usd`/`.usda` principal
   directamente al Content Browser).
2. Seleccionar el archivo principal entregado por la artista (el que NO lleva label
   `geo`/`material`/`textures`).
3. Unreal abre el menú **USD Import Options**.

### Paso 2 — USD Import Options — ajuste obligatorio por material

> **✅ Confirmado funcional por el usuario.**

Dentro del menú de importación, **para cada material** que trae el archivo, hay que:

1. Localizar la propiedad de shader correspondiente a **Opacity Texture**.
2. **Desmarcar (desactivar)** esa opción.

**Motivo:** con `Opacity Texture` activo durante la importación, el shader resultante
produce un **error visual equivalente a normales invertidas** — el material deja de
ocluir correctamente y se ven otras mallas "a través" del objeto. Ver diagnóstico
completo en la sección "Problema conocido — Opacity Texture" más abajo.

> **Regla:** repetir el desmarcado de `Opacity Texture` para **cada material** listado
> en el menú de importación, no solo el primero. El menú USD Import Options lista los
> materiales del archivo individualmente — cada uno tiene su propio checkbox.

### Paso 3 — Confirmar importación

Con `Opacity Texture` desmarcado en todos los materiales del archivo, continuar con la
importación normal. Con este único ajuste el shader funciona correctamente — **no se
requiere ningún paso adicional** para que el modelo se vea bien en el nivel.

---

## Problema conocido — Opacity Texture activo causa oclusión rota

### Síntoma

La textura del material se ve correctamente, pero el mesh muestra otras mallas que
están detrás de él — comportamiento visualmente idéntico a cuando las normales de
una malla están invertidas, aunque la causa real es distinta.

### Causa raíz (diagnóstico)

Al dejar `Opacity Texture` activo en el importador USD, Unreal arma el material
resultante con `Blend Mode` en un modo translúcido (en vez de `Opaque`), guiado por la
textura de opacidad del USD. Un material en modo translúcido no escribe al depth
buffer de la misma forma que uno opaco y no hace depth-sorting correctamente contra
otras mallas — el resultado es que se "ve a través" del objeto, aunque la textura en
sí esté bien.

### Fix aplicado (confirmado)

Desmarcar `Opacity Texture` en el menú **USD Import Options**, por material, antes de
confirmar la importación (ver Paso 2 arriba). Con esto el material se genera en modo
`Opaque` (o el modo correcto según el material) y el problema no ocurre.

> **Nota:** si en el futuro se necesita opacidad/transparencia real para algún
> material específico (vidrio, cristal, efectos), no usar este checkbox del
> importador — en su lugar, configurar manualmente `Blend Mode = Translucent` en el
> material ya importado y revisar iluminación (Skylight, Build Lighting, Reflection
> Captures) según la sección siguiente.

---

## Estructura de materiales resultante tras la importación

### Jerarquía confirmada

El pipeline de importación USD de Unreal genera una cadena de materiales, no un
material plano:

```
UsdPreviewSurface1                          ← Material base (Engine/USD plugin), editable
      ↑ Parent
UsdPreviewSurfaceTranslucent1                ← Material Instance intermedio (generado por el importador)
      ↑ Parent
MI_[NombreAsset]Base (ej. MI_CuerpoBase)     ← Material Instance final, el que se aplica al mesh
```

> **⚠️ Nota de nomenclatura:** pese al nombre `UsdPreviewSurfaceTranslucent1`, este
> material intermedio no implica necesariamente que el `Blend Mode` final sea
> `Translucent` — depende de cómo haya quedado configurado tras el fix del Paso 2.
> Confirmar `Blend Mode` real inspeccionando el material, no asumir por el nombre.

### Por qué la primera ventana que se abre no tiene grafo de nodos

Al abrir `MI_[NombreAsset]Base` (el Material Instance final, el que está asignado al
mesh en el nivel) se abre una ventana con una lista de parámetros (**Global Scalar
Parameters**, **Global Texture Parameters**, **Global Vector Parameters**), **sin**
grafo de nodos visible. Esto es esperado — los Material Instance nunca muestran el
grafo; solo exponen los parámetros que el Material padre decidió dejar editables.

Para editar el grafo (agregar nodos, cambiar conexiones) hay que subir en la
jerarquía hasta `UsdPreviewSurface1`, que es el único nivel editable con grafo
completo.

### Parámetros confirmados en `MI_[NombreAsset]Base` (ejemplo: `MI_CuerpoBase`)

| Grupo | Parámetro | Notas |
|---|---|---|
| Global Texture Parameters | `AmbientOcclusionTexture` | |
| Global Texture Parameters | `BaseColorTexture` | |
| Global Texture Parameters | `EmissiveColorTexture` | Desmarcado por defecto (usa `WhiteSquareTexture`, sin efecto) |
| Global Texture Parameters | `MetallicTexture` | |
| Global Texture Parameters | `NormalTexture` | |
| Global Texture Parameters | `OpacityTexture` | Desmarcado por defecto (usa `127grey`) — resultado directo del fix del Paso 2 |
| Global Texture Parameters | `RefractionTexture` | Desmarcado por defecto (usa `127grey`) |
| Global Texture Parameters | `RoughnessTexture` | |
| Global Scalar Parameters | `Opacity` | Valor confirmado `1.0` |
| Global Scalar Parameters | `Refraction` | Valor confirmado `1.4` |
| Global Scalar Parameters | (patrón por canal) `[Canal]Rotation`, `[Canal]UVIntensity` | Confirmado para BaseColor, Metallic, Normal, Emissive, Opacity, Refraction — cada canal de textura tiene su propio control de rotación/tiling de UV expuesto |

> **Nota:** `OpacityTexture` y `RefractionTexture` aparecen desmarcados y en gris en
> instancias ya importadas con el fix del Paso 2 aplicado — es el estado esperado,
> no un error.

---

## Cómo editar el shader (flujo para el custom shader próximo)

### Regla de oro — nunca editar material de Engine Content directamente

`UsdPreviewSurface1` (y `UsdPreviewSurfaceTranslucent1` si corresponde) son
materiales que vienen con el plugin USD de Unreal — son Engine Content, no assets del
proyecto. Mismo principio que **Rule 4.1** de `03_LIGHTPARADOX_PROJECT_RULES.md`
(nunca editar el asset base directamente, siempre trabajar en una copia/clase hija):
no se edita el grafo de `UsdPreviewSurface1` original.

### Flujo correcto — duplicar y reconectar jerarquía

1. Content Browser → click derecho sobre el material base (`UsdPreviewSurface1` o
   equivalente) → **Duplicate**.
2. Guardar el duplicado dentro de la carpeta del proyecto (ej.
   `Content/LightParadox/Materials/M_[NombreAsset]_Custom`).
3. Abrir `MI_[NombreAsset]Base` → panel Details → scroll hasta arriba → campo
   **Parent**.
4. Cambiar el `Parent` para que apunte al material duplicado editable, en vez de a
   `UsdPreviewSurfaceTranslucent1`/`UsdPreviewSurface1` original.
   - Si existen varios Material Instance intermedios en la cadena y alguno de ellos
     también es editable (no Engine Content), se puede optar por redirigir ese
     intermedio hacia el duplicado en vez de saltarlo — a elección, ambos caminos
     son válidos.
5. `Save`. El mesh no debería cambiar de aspecto en este punto — el duplicado es
   idéntico al original hasta que se edite su grafo. Si el aspecto visual se
   mantiene igual, la reconexión fue exitosa.
6. A partir de acá, todo el grafo del duplicado es editable libremente — este es el
   punto de partida para el custom shader tipo Genshin.

### Nota — Emissive Color no sirve para saturar colores

Confirmado en sesión: subir la intensidad de `Emissive Color` **no** satura/vibra los
colores del material — **suma** luz blanca por encima de todo lo demás (es un canal
additive), lavando el resultado hacia blanco cuanto más alto se sube.

- Para colores más vibrantes/saturados: usar un nodo `Desaturation` con `Fraction`
  negativo (ej. `-0.3` a `-0.6`) sobre el `Base Color`, expuesto como Scalar
  Parameter (ej. `BaseColorSaturation`) para ajustar por instancia.
- Para que el material brille sin lavar el color: el Vector Parameter que alimenta
  `Emissive Color` debe tener un color saturado específico (no blanco/gris) antes de
  multiplicarlo por la intensidad — así el brillo mantiene el tono del material en
  vez de blanquearlo.

---

## Checklist de diagnóstico — material se ve negro tras importar

Aplica sobre todo a materiales que quedan en modo `Translucent` (intencional o no).

1. **Skylight en el nivel** — los materiales Translucent dependen de reflejos de
   entorno para no verse negros (a diferencia de los opacos). Verificar que exista un
   `Sky Light` en la escena.
2. **Lighting Mode del material** (panel Details del material, sección
   `Translucency`) — si está en `Surface TranslucencyVolume` (default), requiere
   Volumetric Lightmaps construidos (`Build Lighting`).
3. **Build Lighting nunca corrido** — causa muy común de "todo se ve negro" en
   translúcidos mientras los opacos se ven bien.
4. **Reflection Capture** cerca del mesh — `Place Actors` → `Sphere Reflection
   Capture` → colocar cerca → `Update Captures`/Build.
5. **Valores de `Opacity`** — confirmar que no esté en un valor bajo combinado con
   `OpacityTexture` en gris medio (`127grey` ≈ 0.5), lo cual puede leerse como "casi
   invisible = negro" sobre fondo oscuro.
6. **Modo de vista** — confirmar `Lit`, no `Unlit`/`Wireframe`.

---

## Custom Shader tipo Genshin Impact — roadmap y avance

### Fuentes consultadas

- 80.lv — *Breakdown: Setting Up a Genshin Impact-Style Shader in Unreal Engine 5* (HyeungKun Park).
- Ben Ayers — *Blender NPR: Recreating the Genshin Impact Shader* (bjayers.com/blog/9oOD) — desglose técnico más completo de los "ingredientes" del shader original (cel-shading, SSS artificial, metal matcap, outline por inverted hull, rim light, facial light map).
- Adrian Mendez — *Genshin Impact Character Shader Breakdown [Unity URP]* (artstation.com/artwork/wJZ4Gg) — ángulo de implementación en tiempo real (NdotL custom, outer shadow, outline).
- Erfan Ghaemian — *Anime Character Materials and Shaders Inspired by Genshin Impact* (artstation.com/artwork/g0gGOm) — confirma que un shader 100% **Unlit** (sin post-process) es un enfoque válido y usado en proyectos reales, compatible con hardware mobile.

> **Nota sobre interpretación de imágenes:** de estos artículos solo se pudo interpretar el **texto** (descripciones, specs, tablas) — las imágenes y gifs embebidos en las páginas no son visibles para Claude al leer una URL. Las capturas y texturas que el usuario sube directamente al chat sí se interpretan visualmente sin problema. Cuando una técnica requiera calibrar un detalle visual fino (ej. el degradado exacto de color del SSS), conviene que el usuario suba una captura de referencia puntual en vez de asumir que Claude ya la vio en el artículo.

### Roadmap por nivel de prioridad

| Nivel | Técnica | Estado |
|---|---|---|
| 0 | NdotL custom (`SkyAtmosphereLightDirection` + `VertexNormalWS` → `Dot`) + remapeo `[-1,1]→[0,1]` + `LUT Curve` (rampa dura) → `Emissive Color` | ✅ Hecho (base del shader, Unlit, reactivo al ciclo día/noche/luna) |
| 1.1 | Doble banda de sombra + SSS artificial (filo cálido/frío) vía keyframes adicionales en la misma `LUT Curve` | ✅ Hecho y verificado por el usuario |
| 1.2 | Metal matcap procedural (sin textura externa) enmascarado por canal Metallic de la ORM, sumado (`Add`) al resultado del cel-shading | ✅ Hecho (Hebillas verificadas) |
| 2 | Outline (contorno de silueta) — Post Process Material + Custom Depth | ✅ Funcional, con deuda pendiente de estabilidad (ver abajo) |
| 2.2 | Hair shine (especular anisotrópico en cabello) | ⏳ No iniciado |
| 3 | Rim light estilizado (Fresnel) | ⏳ No iniciado — prioridad baja, bajo retorno según Ben Ayers (ni su propio shader lo logra igual al juego real sin compositing) |
| 3 | Face light map dedicado por personaje | ⏳ No iniciado — requiere arte custom por personaje, alto costo, no es tarea de shader |
| 4 | Dithering, tonemapper custom, fog volumétrico, normales artificiales tipo Zhongli | ❌ Descartado — fuera de alcance, riesgo de chocar con el sistema de día/noche propio del proyecto (`21_SYSTEM_DayNightCycle_Migration.md`) |

**Corte recomendado:** detenerse en el Nivel 2 completo (outline estable + metal matcap + doble sombra) — con eso el resultado ya se lee claramente "estilo Genshin" y es sostenible de mantener para múltiples personajes del roster.

### Nivel 1.1 — Doble banda de sombra + SSS artificial (✅ cerrado)

Se edita directamente la `Curve Linear Color` que alimenta el nodo `LUT Curve`/`Curve Atlas Row Parameter` del Nivel 0 (no se tocan nodos nuevos del grafo, solo keyframes de la curva). Tabla de keyframes usada como punto de partida (el usuario calibró a ojo desde acá):

| # | Time (t) | Color RGB | Interpolation | Qué logra |
|---|---|---|---|---|
| 1 | `0.00` | `(0.45, 0.45, 0.58)` | Constant | Outer shadow — sombra más profunda, lado opuesto a la luz |
| 2 | `0.28` | `(0.45, 0.45, 0.58)` | Constant | Sostiene el outer shadow |
| 3 | `0.35` | `(0.65, 0.60, 0.70)` | Cubic/Auto | Transición a sombra "normal" |
| 4 | `0.46` | `(0.85, 0.55, 0.55)` | Cubic/Auto | Filo rojizo de SSS (lado sombra) |
| 5 | `0.50` | `(1.0, 0.80, 0.55)` | Constant | Corte luz/sombra + filo amarillo de SSS (lado luz) |
| 6 | `0.56` | `(1.0, 1.0, 1.0)` | Cubic/Auto | Vuelve al color base sin tinte |
| 7 | `1.00` | `(1.0, 1.0, 1.0)` | Constant | Sostiene zona de luz plena |

### Nivel 1.2 — Metal matcap procedural (✅ cerrado)

Cadena de nodos (todos nuevos, en paralelo al Nivel 0):

```
Pixel Normal WS → Transform Vector (World→View) → Component Mask (R,G) → Length
   → LUT Curve nuevo ("MetalMatcapCurve", pico angosto t≈0.55–0.68)
      → Multiply (× canal B de la textura ORM = Metallic)
         → Add (sumado al resultado del cel-shading del Nivel 0)
            → Emissive Color (Material Output)
```

Curva del matcap (pico angosto, no degradado ancho — da el look "cromado" en vez de "plástico"):

| Time (t) | Color RGB | Interpolation |
|---|---|---|
| `0.00` | `(0.1, 0.1, 0.1)` | Constant |
| `0.55` | `(0.1, 0.1, 0.1)` | Constant |
| `0.62` | `(2.0, 2.0, 2.2)` | Cubic/Auto |
| `0.68` | `(0.3, 0.3, 0.35)` | Cubic/Auto |
| `1.00` | `(0.3, 0.3, 0.35)` | Constant |

Verificado visualmente sobre `Hebillas` — brillo tipo "Solar Pearl" que se desplaza con la cámara, sin afectar tela/piel.

---

## Nivel 2 — Outline (contorno de silueta)

### Decisión de enfoque

Se descartó el método clásico de **"inverted hull"** (geometría duplicada con normales invertidas, descrito por Ben Ayers) porque requiere repetirse por cada material de cada mesh de cada personaje — no escala con la base de personajes del proyecto. Se optó por **detección de bordes por profundidad en un Post Process Material**, configurado una sola vez para todo el proyecto.

### Prerrequisitos de proyecto (una sola vez)

1. `Edit → Project Settings` → `Rendering → Postprocessing` → **`Custom Depth-Stencil Pass` = `Enabled with Stencil`**.
2. En el componente de malla del personaje: panel Details → tildar **`Render CustomDepth Pass`**.

### Arquitectura del grafo — `PPM_Outline` (Material Domain: Post Process)

```
ScreenPosition.ViewportUV ──┬─────────────────────────────────────────┐
                             │ (×4, uno por dirección)                │
Constant2Vector(1,0 / -1,0 / 0,1 / 0,-1)                               │
   → Multiply (× OutlineThickness)                                    │
      → Multiply (× InvSize, tomado de un SceneTexture:CustomDepth)   │
         → Add (+ ViewportUV) ──────────────────────────────────────→ Add
            → UVs de 4× SceneTexture:CustomDepth (direcciones)

SceneTexture:CustomDepth (central, UVs vacío = pixel actual)
   junto a las 4 muestras direccionales:
      Subtract (centro − dirección) → Abs  ×4
         → Add → Add → Add (suma las 4 diferencias absolutas)
            → Divide (÷ OutlineDepthSensitivity)
               → Clamp(0,1)

SceneTexture:PostProcessInput0 (Color) → Component Mask (RGB) ──┐
OutlineColor (Vector Parameter) → Component Mask (RGB) ─────────┤
                                                                  → Lerp (A=imagen, B=OutlineColor, Alpha=Clamp)
                                                                     → Emissive Color (Material Output)
```

**Nota de tipos (bug resuelto):** `SceneTexture:PostProcessInput0.Color` y `OutlineColor` (Vector Parameter) son `float4`; el `Lerp` requiere que `A` y `B` sean del mismo tipo. Fix: `Component Mask` (R,G,B tildados, A destildado) en **ambos** pines antes de entrar al `Lerp` — no alcanza con enmascarar solo uno de los dos.

### Aplicación al nivel

1. `Post Process Volume` → `Infinite Extent (Unbound)` = true.
2. `Rendering Features → Post Process Materials` → agregar `PPM_Outline` (o su Material Instance).

### Valores calibrados (confirmados por el usuario)

| Parámetro | Valor final | Notas |
|---|---|---|
| `OutlineThickness` | `1.0`–`2.0` | Unidad = texels reales del buffer `CustomDepth` desde que se corrigió con `InvSize` (ver bug de vibración abajo) |
| `OutlineDepthSensitivity` | `100.0` | Escala real de `SceneDepth`/`CustomDepth` está en **centímetros**, no normalizada 0–1 — valores tipo `0.0005` (intuitivos para un rango 0–1) saturan el resultado a `1.0` en toda la malla, incluida la curvatura normal, no solo los bordes reales |
| `OutlineColor` | `(0.02, 0.02, 0.02, 1.0)` aprox. | Casi negro |

### Problemas conocidos y resueltos durante la construcción

1. **Cuadrícula/grilla visible en todo el personaje.** Causa: `OutlineDepthSensitivity` demasiado chico (`0.0005`) para la escala real en centímetros de `SceneDepth`/`CustomDepth` — saturaba el `Clamp` a `1.0` en casi toda la superficie por simple curvatura de malla, y el patrón de grilla era ruido de precisión de punto flotante en esa saturación. Fix: subir el valor a escala de centímetros (`20`→`100`).
2. **Pantalla/personaje completamente negro tras enmascarar `OutlineColor` a RGB completo.** Causa: el pin `A` del `Lerp` (`PostProcessInput0.Color`) es `float4`, no `float3` como se asumió — al dejar de depender del comportamiento tolerante de HLSL con escalares (que sí tolera mezclar con un solo canal `R`), quedó un conflicto de tipos. Fix: `Component Mask` también en el pin `A`, no solo en `B`.
3. **Nodo `Divide`/`Clamp` sin conectar tras reorganizar el grafo**, arrastrando `ERROR!` al `Lerp` → revisar visualmente que ningún pin muestre su valor-caja-editable de "sin conexión" (`1.0` en Alpha, por ejemplo) antes de asumir que el error está en el nodo que lo reporta — Unreal propaga el error desde el origen real.
4. **Corrupción de estado del Material Editor.** En un punto, el grafo quedó en un estado inconsistente (valores no reflejaban cambios, `Alpha` saturado sin explicación) que **no se resolvió ajustando parámetros** — se resolvió recreando el commit/los nodos desde cero. Recomendación: si tras cambiar un `Scalar Parameter` el resultado visual no cambia **en absoluto** (ni con valores extremos de prueba), sospechar de un Material Instance con el valor "pisado" (checkbox tildado con valor viejo) antes que de un error de cableado; si eso se descarta y sigue sin responder, considerar reconstruir esa sección del grafo en vez de seguir depurando el estado actual.

### ⚠️ Deuda técnica abierta — vibración del outline con TSR (sin resolver)

**Síntoma:** el contorno generado por `PPM_Outline` vibra/parpadea de forma perceptible con el `Anti-Aliasing Method` del proyecto en `TSR` (default de UE5), tanto a 20 FPS como a 60 FPS (solo cambia la velocidad aparente del parpadeo, no lo elimina).

**Diagnóstico confirmado:** al cambiar `Anti-Aliasing Method` a `FXAA` (Project Settings → Rendering → Anti-Aliasing), la vibración **desaparece por completo** — confirma que la causa es el jitter de sub-pixel que `TSR` (y en menor medida `TAA`) aplican a la cámara para lograr su upscaling/anti-aliasing temporal. Ese jitter hace que las 4 muestras vecinas de `CustomDepth` caigan en una posición ligeramente distinta cada frame, generando ruido en el resultado del `Clamp`/`SmoothStep` en los pixeles cercanos al umbral.

**Mitigaciones aplicadas, insuficientes hasta ahora:**
- Se reemplazó el segundo `Clamp` por un nodo `SmoothStep(Min≈0.8, Max≈1.2, Value=Divide)` para suavizar la transición del umbral — no eliminó la vibración de forma perceptible.
- Se reemplazó el offset fijo (`Multiply(,0.001)`, una fracción arbitraria de pantalla) por `InvSize` del propio `SceneTexture:CustomDepth` (tamaño real de un texel del buffer, en la resolución interna real que use TSR en ese momento) — mejora conceptual correcta y necesaria (evita que el offset caiga por debajo de un texel real), pero **tampoco eliminó la vibración** en la prueba del usuario.

**Estado:** sin resolver al cierre de esta sesión. Opciones a explorar en la próxima sesión, en orden sugerido de costo/beneficio:
1. Ampliar el rango del `SmoothStep` bastante más (ej. `0.5`/`1.5` o más ancho) — probar si un umbral mucho más tolerante amortigua el jitter, aceptando un contorno ligeramente más "blando".
2. Revisar si existe una opción de **Temporal Upsampling / Screen Percentage** fijo al 100% (desactivar el downscaling interno de TSR) — si el ruido viene de la resolución interna variable, fijarla podría estabilizar sin sacrificar TSR por completo.
3. Evaluar si Unreal expone algún nodo o Custom Node HLSL para desactivar el jitter de cámara **solo** en el muestreo de este Post Process Material (acceso a la matriz de proyección sin jitter), en vez de afectar todo el anti-aliasing del proyecto.
4. Como último recurso si nada de lo anterior funciona: evaluar el costo real de cambiar el proyecto a `TAA` o `FXAA` de forma permanente (impacto en calidad de imagen general del resto del juego, no solo el shader) vs. convivir con una vibración leve en el outline.
5. Alternativa de arquitectura: volver a evaluar el método de **inverted hull** (geometría) solo para esto, ya que al no depender de un buffer de profundidad muestreado por pixel, no es sensible al jitter temporal de la misma manera — descartado antes por escalabilidad, pero podría reconsiderarse si el Post Process resulta inviable.

---

## Pendientes / deuda técnica registrada

| Problema | Notas | Estado |
|---|---|---|
| Confirmar si `UsdPreviewSurfaceTranslucent1` es editable o Engine Content en todos los casos | Depende de cómo el importador USD genera la cadena — puede variar | ⏳ Pendiente verificar caso a caso |
| Documentar nombre real del material duplicado tras `Duplicate` | Unreal asigna sufijo automático (`_Copy` u otro) — no hay convención de nombre fijada todavía | ⏳ Pendiente — definir convención de nombres para materiales custom (ej. `M_[NombreAsset]_Custom`) |
| Validar si el fix de `Opacity Texture` desmarcado aplica igual para materiales que sí necesitan transparencia real (vidrio, cristal) | El Paso 2 asume que ningún material de la entrega actual necesita opacidad real vía USD — revisar si la artista entrega algún material con transparencia intencional en el futuro | ⏳ Pendiente — sin casos de prueba todavía |
| Formalizar convención de nombres de Vector/Scalar Parameters nuevos agregados en shaders custom (ej. `BaseColorSaturation`, `EmissiveIntensity`) | Para mantener consistencia entre materiales distintos del proyecto | ⏳ Pendiente — definir al iniciar el custom shader tipo Genshin |
| **Vibración del outline (`PPM_Outline`) con `TSR` activo** | Ver sección "Deuda técnica abierta" arriba — diagnóstico confirmado (jitter de TSR), mitigaciones probadas insuficientes | 🔴 **Pendiente — prioridad alta, continuar próxima sesión** |
| Hair shine (especular anisotrópico en cabello) | Nivel 2.2 del roadmap, no iniciado | ⏳ Pendiente |
| Crear Material Instance de `PPM_Outline` para calibración sin reabrir el grafo | Mencionado como recomendación, no confirmado si ya se creó | ⏳ Pendiente confirmar |

---

## Ver también

- `03_LIGHTPARADOX_PROJECT_RULES.md` — Rule 4.1, principio de no editar assets base directamente (aplicado aquí a materiales de Engine Content).
- Próxima sesión: resolver vibración del outline bajo TSR (ver deuda técnica abierta), luego continuar con Nivel 2.2 (hair shine) del roadmap del custom shader.

---

*Archivo actualizado — sesión Light Paradox (Shader Pipeline)*
*Cambios: documentación inicial del flujo de importación USD (4 archivos, solo se importa el principal), fix de Opacity Texture en USD Import Options, estructura de jerarquía de materiales resultante (UsdPreviewSurface1 → UsdPreviewSurfaceTranslucent1 → MI_[NombreAsset]Base), flujo de duplicación para edición custom, nota sobre Emissive vs saturación, checklist de diagnóstico de material negro. Agregado: roadmap completo del custom shader tipo Genshin (niveles 0–4), cierre de Nivel 0/1.1/1.2 (NdotL + LUT Curve de doble sombra/SSS + metal matcap procedural) con valores de curva confirmados, arquitectura completa del Nivel 2 (Outline vía Post Process + Custom Depth) con grafo documentado, bugs resueltos durante su construcción, valores calibrados (OutlineThickness, OutlineDepthSensitivity, OutlineColor), y deuda técnica abierta de vibración del outline bajo TSR sin resolver (diagnóstico confirmado, mitigaciones insuficientes, próximos pasos sugeridos).*
*Project: Light Paradox · UE 5.4.4*
