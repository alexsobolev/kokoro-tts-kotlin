

# Kokoro TTS Kotlin

[![Kotlin](https://img.shields.io/badge/Kotlin-2.3.0-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Ktor](https://img.shields.io/badge/Ktor-3.4.0-087CFA?logo=ktor&logoColor=white)](https://ktor.io)
[![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-1.23.2-005CED?logo=onnx&logoColor=white)](https://onnxruntime.ai)
[![JDK](https://img.shields.io/badge/JDK-25-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-0.8.4-green)](https://modelcontextprotocol.io)
[![Coverage](https://img.shields.io/badge/Coverage-86%25-brightgreen)]()

Un servidor de texto a voz (TTS) puro en JVM impulsado por el modelo neuronal TTS [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M). Ejecuta inferencia ONNX de forma nativa en la JVM: sin Python, sin servicios externos. Ofrece una API REST a través de Ktor y un endpoint MCP para la integración con asistentes de IA.

Soporta síntesis de voz única, diálogos multivoz con pausas naturales entre turnos, mezcla de voces, anotaciones fonéticas en línea para palabras extranjeras y salida en formato WAV/MP3 a 24 kHz.

Todo el proceso de construcción de este proyecto, desde la investigación del modelo y la ingeniería G2P hasta la arquitectura limpia, el despliegue y la optimización de rendimiento, se describe en detalle en [How to Build Self-Hosted TTS That Actually Sounds Good](https://open.substack.com/pub/sobolev/p/how-to-build-self-hosted-tts-that?utm_campaign=post-expanded-share&utm_medium=web).

## Instalación

### Requisitos previos

- **JDK 25+** — descárgalo desde [Oracle](https://www.oracle.com/java/technologies/downloads/) o instálalo mediante [SDKMAN!](https://sdkman.io/):
  ```bash
  sdk install java 25-open
  ```
- **curl** — necesario para el script de descarga de datos (preinstalado en macOS/Linux)
- **Credenciales de AWS** (opcional) — solo necesarias para el modo de almacenamiento S3; el modo local no requiere configuración de AWS

### Clonar y configurar

```bash
git clone https://github.com/alexsobolev/kokoro-tts-kotlin.git
cd kokoro-tts-kotlin
```

### Descarga de archivos del modelo

El pipeline de TTS requiere pesos del modelo, incrustaciones de voz (voice embeddings) y diccionarios de pronunciación (~400 MB en total). El script omite los archivos que ya existen.

```bash
./scripts/download-data.sh
```

Esto descarga los archivos en el directorio `data/`:

| File                     | Size    | Source | Description                          |
|--------------------------|---------|--------|--------------------------------------|
| `kokoro-v1.0.int8.onnx`  | 92.3 MB | [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.0) | Modelo TTS ONNX cuantizado |
| `voices-v1.0.bin`        | 28.2 MB | [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.0) | Incrustaciones de estilo de voz |
| `config.json`            | 2.3 KB  | [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Vocabulario del tokenizador |
| `us_gold.json`           | 3.0 MB  | [misaki](https://github.com/hexgrad/misaki) | Diccionario de pronunciación inglés estadounidense (gold) |
| `us_silver.json`         | 3.0 MB  | [misaki](https://github.com/hexgrad/misaki) | Diccionario de pronunciación inglés estadounidense (silver) |
| `gb_gold.json`           | 2.8 MB  | [misaki](https://github.com/hexgrad/misaki) | Diccionario de pronunciación inglés británico (gold) |
| `gb_silver.json`         | 3.6 MB  | [misaki](https://github.com/hexgrad/misaki) | Diccionario de pronunciación inglés británico (silver) |
| `en-pos-perceptron.bin`  | 3.9 MB  | [Apache OpenNLP](https://opennlp.sourceforge.net/models-1.5/) | Modelo de etiquetado POS de OpenNLP |
| `lexicon_fixes.json`     | 0.1 KB  | Local | Anulaciones de pronunciación personalizadas |

### Configurar entorno

Por defecto, el servidor utiliza **almacenamiento local**: los archivos de audio se guardan en un directorio `output/` y se sirven vía HTTP. No se necesitan credenciales de AWS.

Para almacenamiento S3, establece:

```bash
export STORAGE_MODE=s3
export AWS_REGION=eu-central-1
export S3_BUCKET=my-tts-bucket
```

Consulta la sección [Configuración](#configuration) para ver todos los ajustes disponibles.

### Compilar y verificar

```bash
./gradlew build    # Compilar, lint, análisis estático y pruebas
```

## Inicio rápido

Descarga los archivos del modelo y del léxico (necesario una vez; ver [Descarga de archivos del modelo](#download-model-files)):

```bash
./scripts/download-data.sh
```

Luego ejecuta el servidor:

```bash
./gradlew :app:run
```

El servidor se inicia en el puerto **8080** con almacenamiento local de archivos (no se requiere AWS). Los archivos de audio se guardan en `output/` y se sirven en `http://localhost:8080/audio/...`. Swagger UI en `/swagger`, especificación OpenAPI en `/openapi`.

## API

### Sintetizar voz

```
POST /v1/tts
```

**Voz única:**

```json
{
  "turns": [
    { "voice": "af_heart", "text": "Hello, world!" }
  ],
  "speed": 1.0,
  "format": "wav"
}
```

**Diálogo multivoz** (turnos concatenados con pausas de silencio aleatorias de 250 a 500 ms):

```json
{
  "turns": [
    { "voice": "af_heart", "text": "How are you today?" },
    { "voice": "am_adam", "text": "I am doing great, thanks for asking!" }
  ],
  "speed": 1.2,
  "format": "mp3"
}
```

**Mezcla de voces** (promedio ponderado de incrustaciones de estilo, los pesos deben sumar 1.0):

```json
{
  "turns": [
    { "voice": "af_heart:0.6+af_bella:0.4", "text": "A blended voice." }
  ]
}
```

**Anotaciones fonéticas en línea** para palabras extranjeras y nombres propios:

```json
{
  "turns": [
    { "voice": "af_heart", "text": "We visited (Machu Picchu)[mˈɑːtʃuː pˈiːtʃuː] in (Peru)[pəɹˈuː]." }
  ]
}
```

**Respuesta (modo local):**

```json
{
  "url": "http://localhost:8080/audio/af_heart/uuid.wav",
  "key": "af_heart/uuid.wav",
  "expiresInSeconds": 0,
  "sizeBytes": 48044,
  "format": "wav",
  "voice": "af_heart"
}
```

**Valores predeterminados:** `speed` = 1.0, `format` = "wav", `voice` = "af_heart".

**Límites:** velocidad en [0.5, 2.0], texto por turno <= 5.000 caracteres, al menos un turno.

### Otros endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Verificación de estado (devuelve `OK`) |
| `GET /v1/voices` | Lista las voces disponibles con sus IDs e idiomas |
| `/mcp` | Endpoint MCP para integración con asistentes de IA (transporte SSE) |
| `/swagger` | Documentación interactiva de la API |

### Errores

| Status | Condition |
|--------|-----------|
| 400 | Texto demasiado largo, velocidad fuera de rango, diálogo vacío, JSON mal formado |
| 404 | Voz no encontrada |
| 500 | Error de inferencia o almacenamiento |

## Integración con MCP

Tanto el servidor Ktor como Lambda exponen endpoints MCP (Model Context Protocol), lo que permite a asistentes de IA como Claude Desktop sintetizar voz mediante llamadas a herramientas (tool calls).

**Herramientas:**
- **`list_voices`** — devuelve todos los IDs de voz e idiomas
- **`synthesize_speech`** — síntesis de voz única con parámetros de texto, voz, velocidad y formato
- **`synthesize_dialogue`** — diálogo multivoz con diferentes voces por turno

Las descripciones de las herramientas indican a los LLM que envuelvan los nombres propios extranjeros en anotaciones `(palabra)[AFI]` para una pronunciación correcta.

**Pruebas con MCP Inspector:** conéctate a `http://localhost:8080/mcp` (transporte SSE).

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "kokoro-tts": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:8080/mcp"]
    }
  }
}
```

## Arquitectura

Arquitectura limpia distribuida en cinco módulos Gradle:

![Estructura de módulos](images/modules.jpg)

- **domain** — Tipos de valor puros (`VoiceId`, `SpeechRate`, `AudioFormat`, `SynthesisException`), sin dependencias externas
- **core** — Interfaces de puerto (`PhonemeGenerator`, `InferenceEngine`, `AudioEncoder`, `VoiceRepository`, `AudioStorage`), DTOs, casos de uso, orquestación del servicio TTS
- **infra** — Adaptadores: inferencia ONNX, G2P sensible al POS (OpenNLP + diccionarios misaki), codificación WAV/MP3, almacenamiento local/S3, fábrica del servidor MCP
- **app** — Capa HTTP de Ktor con composición DI de Koin
- **lambda** — Controlador de AWS Lambda con inicialización singleton al arranque en frío (cold-start)

### Pipeline de TTS

```
Text --> EnglishPhonemeGenerator --> KokoroTokenizer --> OnnxKokoroEngine --> SentencePostProcessor --> LocalAudioEncoder --> AudioStorage
         (POS-aware G2P)            (IPA -> tokens)     (ONNX @ 24kHz)      (volume envelopes)        (WAV/MP3)            (local disk or S3)
```

### G2P (Grafiema a Fonema)

`EnglishPhonemeGenerator` convierte texto en inglés a fonemas IPA utilizando un enfoque híbrido sensible al POS que coincide con la lógica de [misaki](https://github.com/hexgrad/misaki). Cuatro diccionarios JSON de misaki se fusionan al inicio (US gold > US silver > GB gold > GB silver) en un `PosAwareLexicon` que conserva variantes de pronunciación por POS (por ejemplo, "live" como adjetivo `lˈIv` vs verbo `lˈɪv`, "record" como sustantivo `ɹˈɛkəɹd` vs verbo `ɹəkˈɔɹd`). Un archivo de correcciones `lexicon_fixes.json` se fusiona en profundidad por encima con la máxima prioridad, corrigiendo 3 errores VBP de misaki aguas arriba (read, reread, wound tenían el VBP de presente mapeado a pronunciaciones de pasado).

**Pipeline de dos pasadas:**

1. **Primera pasada** — Etiquetar todos los tokens por POS con [Apache OpenNLP](https://opennlp.apache.org/) (modelo de perceptrón, etiquetas Penn Treebank, caso original preservado para precisión del etiquetador), resolver fonemas mediante búsqueda en diccionario sensible al POS con stemming morfológico y regla de letra como respaldo
2. **Segunda pasada** — Escaneo inverso de fonemas para calcular el contexto `futureVowel`, aplicar anulaciones de palabras funcionales ("the" → `ði`/`ðə`, "to" → `tʊ`/`tə`/`tu`), rebuscar palabras finales de oración con variantes estresadas de clave `None`

**Resolución de palabras** (en orden de prioridad):

1. **Anotaciones fonéticas en línea** — la sintaxis `(palabra)[AFI]` omite todo el pipeline G2P
2. **Expansión de contracciones** — por ejemplo, "I'm" se expande a "I am" antes de la fonemización
3. **Palabras funcionales sensibles al contexto** — "the" usa `ði` antes de vocales / `ðə` antes de consonantes; "to" usa `tʊ` antes de vocales / `tə` antes de consonantes / `tu` al final de la oración
4. **Abreviaturas** — palabras con 2+ letras mayúsculas se deletrean letra por letra
5. **Expansión numérica** — enteros, decimales y secuencias con ceros iniciales se expanden a palabras
6. **Búsqueda en diccionario sensible al POS** — selecciona la variante correcta basada en la etiqueta POS con normalización de etiqueta padre (VBD→VERBO, NN→SUSTANTIVO, JJ→ADJETIVO, RB→ADVERBIO) y formas finales de oración estresadas mediante la clave `None`
7. **Stemming morfológico** — sufijos plurales, pasado, progresivo, adverbial, agente, privativo con flapping de T del inglés estadounidense ('t' final del lexema → 'ɾ' antes de vocales en -ed/-ing)
8. **División de palabras compuestas** — prueba todas las posiciones de división (mínimo 3 caracteres), reduce el acento de la segunda parte
9. **Respaldo letra-a-fonema** — ~100 patrones de grafema en inglés coincidentes de forma ávida con reglas vocálicas sensibles al contexto

### Post-procesamiento de la entonación

El modelo Kokoro no diferencia fuertemente la entonación por puntuación. `TtsService` y `SentencePostProcessor` lo compensan:

- **Preguntas (`?`)** — velocidad 0.92x; rampa de volumen ascendente (1.0 -> 1.15x, cuadrática) en los últimos 600 ms. Las preguntas multiclaúsulas se dividen en el límite de la última cláusula
- **Exclamaciones (`!`)** — aumento de ganancia (1.20x -> 1.0, desvanecimiento lineal) en los primeros 400 ms
- **Enunciacions** — sin modificar

La detección de límites del habla con ventana RMS asegura que los efectos de volumen se dirijan al contenido sonoro, no al silencio generado por el modelo.

### Mezcla de voces

Las voces mezcladas (por ejemplo, `af_heart:0.6+af_bella:0.4`) se crean mediante el promedio ponderado de incrustaciones de estilo de 256 dimensiones. Después de la mezcla, el vector resultante se renormaliza en L2 al promedio ponderado de las normas de entrada; sin esto, los vectores mezclados tendrían menor magnitud y producirían audio degradado.

### Inferencia ONNX

- Carga perezosa de la sesión en la primera llamada, no al inicio
- Secuencias de fonemas truncadas a 510 tokens (ventana de contexto de 512 del modelo menos BOS/EOS)
- Fade-in/fade-out de 10 ms en cada segmento para eliminar artefactos de clic en los límites
- Todos los hilos de CPU disponibles mediante `setIntraOpNumThreads()`

## Despliegue

### Docker (servidor Ktor)

```bash
docker build -t kokoro-tts .
docker run -p 8080:8080 kokoro-tts                          # almacenamiento local (predeterminado)
docker run -p 8080:8080 \
  -e STORAGE_MODE=s3 \
  -e AWS_REGION=eu-central-1 \
  -e S3_BUCKET=my-tts-bucket \
  kokoro-tts                                                # almacenamiento S3
```

Usuario no root, 3 GB de heap, `ExitOnOutOfMemoryError`. Construcción en múltiples etapas con caché de dependencias de Gradle.

### Lambda

```bash
docker build -f Dockerfile.lambda -t kokoro-tts-lambda .
```

Runtime personalizado JDK 25 (más allá de los administrados por AWS), 8 GB de heap para el modelo ONNX. La DI de Koin se inicializa una vez por arranque en frío del contenedor. Detecta y decodifica automáticamente cuerpos de solicitud en base64 desde URLs de funciones Lambda.

## Configuración

`app/src/main/resources/application.yaml`:

```yaml
tts:
  tokenizer:
    configPath: "data/config.json"
  voices:
    path: "data/voices-v1.0.bin"
  phonemizer:
    goldDictPath: "data/us_gold.json"
    silverDictPath: "data/us_silver.json"
    gbGoldDictPath: "data/gb_gold.json"
    gbSilverDictPath: "data/gb_silver.json"
    fixesDictPath: "data/lexicon_fixes.json"
  pos:
    modelPath: "data/en-pos-perceptron.bin"
  model:
    onnxPath: "data/kokoro-v1.0.int8.onnx"
  aws:
    region: "$AWS_REGION:"
    s3Bucket: "$S3_BUCKET:"
  storage:
    mode: "$STORAGE_MODE:local"
    prefix: "$STORAGE_PREFIX:tts-audio"
    localOutputDir: "$LOCAL_OUTPUT_DIR:output"
    baseUrl: "$BASE_URL:http://localhost:8080"
```

Todos los ajustes admiten anulaciones mediante variables de entorno usando la sintaxis `$VAR_ENTORNO:predeterminado` de Ktor. El controlador Lambda lee los mismos ajustes directamente desde las variables de entorno.

| Variable | Default | Description |
|----------|---------|-------------|
| `STORAGE_MODE` | `local` | Backend de almacenamiento: `local` (disco + HTTP) o `s3` |
| `LOCAL_OUTPUT_DIR` | `output` | Directorio para archivos de audio locales |
| `BASE_URL` | `http://localhost:8080` | URL base pública para enlaces de descarga de audio local |
| `AWS_REGION` | — | Región de AWS (obligatoria para modo `s3`) |
| `S3_BUCKET` | — | Bucket S3 (obligatorio para modo `s3`) |
| `STORAGE_PREFIX` | `tts-audio` | Prefijo de clave de objeto S3 |

## Construcción

```bash
./gradlew build              # Compilar + ktlint + detekt + pruebas
./gradlew :app:run           # Servidor de desarrollo en el puerto 8080
./gradlew buildFatJar        # Fat JAR en app/build/libs/app-all.jar
./gradlew ktlintFormat       # Formateo automático del código
./gradlew koverHtmlReport    # Informe combinado de cobertura de código → build/reports/kover/html/
./gradlew koverXmlReport     # Informe XML combinado de cobertura (para CI)
```

### Calidad del código

La compilación ejecuta **ktlint** (formateo), **detekt** (análisis estático) y todas las pruebas como una única barrera de control. **Kover** exige una cobertura de línea mínima del **85%** en los cinco módulos con informes combinados a nivel raíz. Todas las pruebas siguen el patrón given-when-then con comentarios de sección `// given`, `// when`, `// then`.

Consulta [GUIDELINES.md](GUIDELINES.md) para convenciones de codificación detalladas, reglas de arquitectura y decisiones de diseño.

## Stack tecnológico

Kotlin 2.3.0, JDK 25, Ktor 3.4.0, Koin 4.1.1, ONNX Runtime 1.23.2, Apache OpenNLP 2.5.3, kotlinx.serialization 1.8.1, AWS SDK for Kotlin 1.6.12, MCP SDK 0.8.4, jump3r (codificador LAME MP3).
