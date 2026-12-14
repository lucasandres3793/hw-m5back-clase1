# Homework — Clase 1 (M5 BACK)

**Índice**
1. [Investigación profunda: Agentes, Tool Use y MCP](#1-investigación-profunda-agentes-tool-use-y-mcp)
2. [Marketplace/Ecosistema: 3 servidores MCP relevantes](#2-marketplaceecosistema-3-servidores-mcp-relevantes)
3. [Diseño conceptual: Tool para un GitHub Agent](#3-diseño-conceptual-tool-para-un-github-agent)
4. [Bitácora de uso de IA (crítica y verificable)](#4-bitácora-de-uso-de-ia-crítica-y-verificable)
5. [Fuentes (bibliografía)](#fuentes-bibliografía)

---

## 1. Investigación profunda: Agentes, Tool Use y MCP

### A) Definiciones comparativas (con tabla)

| Tipo | Qué produce | Si cambia el mundo (sí/no) | Cómo verificás éxito | Ejemplo de pedido de usuario + evidencia esperada |
|---|---|:---:|---|---|
| Chatbot | Texto generado solo con lo que el modelo aprendió en el entrenamiento | No | Leyendo la respuesta y contrastándola con una fuente externa; el chatbot no aporta evidencia propia | "¿Qué es un issue en GitHub?" → evidencia: una definición coherente con la documentación oficial de GitHub. No puede responder sobre *mis* issues porque no tiene acceso a ellos |
| Asistente (RAG) | Texto generado a partir de información que el sistema recupera de una fuente (docs, base de datos) y le inyecta al modelo | No | Verificando que la respuesta cite fragmentos reales de la fuente recuperada y que coincidan | "¿Qué dice el CONTRIBUTING.md del repo `org/api` sobre los labels?" → evidencia: la respuesta cita la sección del archivo y el link al archivo en GitHub |
| Agente | Ejecuta acciones mediante tools y devuelve evidencia verificable | Sí | Verificando un artefacto o estado externo (URL, ID, status) en el sistema donde actuó | "Creá una issue en `org/repo` con label `bug`" → evidencia: URL `https://github.com/org/repo/issues/42`, número `#42`, label `bug` visible y estado `open` |

La diferencia clave no es la calidad del texto, sino **dónde está la evidencia**: en el chatbot y el asistente, la evidencia es el propio texto (o la fuente que cita); en el agente, la evidencia es un cambio de estado en un sistema externo que se puede comprobar sin confiar en lo que dice el modelo.

### B) Agent loop (modelo mental)

Un agente recibe un objetivo y, en lugar de responder de una vez, entra en un ciclo. Primero **decide una acción** a partir del objetivo y del contexto que tiene. Después **llama a una tool** con argumentos concretos. Luego hace la **observación del resultado** que devuelve la tool (datos, confirmación o error). Con esa observación elige la **siguiente acción**: llamar otra tool, reintentar con argumentos corregidos o terminar y responder. El ciclo se repite hasta que el objetivo se cumple o hasta que el agente necesita intervención humana.

```mermaid
graph TD
    A["Intent del usuario"] --> B["Plan/Decisión"]
    B --> C["Llamar tool"]
    C --> D["Observar resultado"]
    D --> E["Siguiente acción (iterar o finalizar)"]
    E -->|iterar| B
```

### C) Tool use / function calling (conceptual)

El modelo nunca ejecuta nada: solo emite un pedido estructurado ("quiero llamar a esta tool con estos argumentos") que ejecuta el sistema que lo rodea. Para que ese pedido sea correcto, cada tool necesita un **contrato** con tres partes mínimas:

- **name**: identificador único y descriptivo. El modelo elige en buena parte por el nombre, así que un nombre ambiguo genera elecciones equivocadas.
- **description**: es la documentación que lee el modelo. Tiene que decir qué hace la tool, cuándo usarla, cuándo no y qué límites tiene. Es lo que permite **elegir correctamente** entre varias tools parecidas.
- **parameters** (schema): qué datos recibe, de qué tipo, cuáles son obligatorios y qué valores admite (enums, formatos, longitudes). Es lo que permite **completar parámetros sin ambigüedad** y lo que le permite al servidor rechazar inputs inválidos antes de tocar el sistema externo.

El contrato también define qué devuelve la tool. Si el output incluye identificadores reales (número de issue, URL, estado), el modelo puede citarlos y el usuario puede comprobarlos: eso es un **output verificable**. Si el output es texto suelto ("listo, se creó"), no hay forma de distinguir un éxito real de una alucinación.

**Mini-ejemplo 1 — descripción mala:**

> `name: issues` — "Maneja issues de GitHub."

**Error inducido:** el modelo no sabe si la tool crea, edita, cierra o lista issues, ni qué repo usar. Puede invocarla para listar cuando el usuario quería crear (o al revés), inventar un parámetro `action` que no existe, o usarla sobre un repo que el usuario no confirmó. El resultado tampoco está definido, así que no hay nada para verificar.

**Mini-ejemplo 2 — descripción buena:**

> `name: github_create_issue` — "Crea UNA issue nueva en un repositorio `owner/repo` con título, cuerpo opcional y labels existentes. Usar solo cuando el usuario pidió explícitamente crear una issue y confirmó el repo. No edita ni cierra issues, no crea labels nuevos y no asigna personas. Devuelve número, URL y estado de la issue creada."

**Error evitado:** el modelo no la usa para listar ni para cerrar (hay límites explícitos), no inventa labels (deben existir) y sabe que tiene que tener el repo confirmado antes de llamarla. Como la descripción promete número + URL + estado, la respuesta final del agente puede citar evidencia comprobable en GitHub.

### D) MCP: qué es, qué problema resuelve y por qué es un estándar

Si se lo tuviera que explicar a un dev backend: MCP (Model Context Protocol) es un protocolo abierto que define cómo una aplicación de IA descubre y usa capacidades externas (tools, datos y plantillas de prompts) expuestas por servidores. Sin un estándar, cada aplicación de IA tiene que escribir su propia integración ad-hoc con cada sistema (GitHub, una base de datos, Slack), y cada proveedor de modelos lo resuelve distinto: con N aplicaciones y M sistemas terminás manteniendo N×M integraciones. MCP fija un único contrato: cada sistema se expone una vez como servidor MCP y cualquier host compatible lo puede usar, lo que reduce el problema a N+M y da **interoperabilidad entre hosts y tools** sin integraciones a medida. La analogía con USB‑C se sostiene por eso: así como un mismo conector físico permite enchufar cualquier periférico a cualquier equipo sin un cable propietario por marca, MCP estandariza la forma de enchufar capacidades externas a cualquier agente sin un conector propietario por vendor. Técnicamente, los mensajes viajan en JSON-RPC 2.0 sobre un transporte estándar (stdio para procesos locales o Streamable HTTP para servidores remotos). El objetivo final es pasar de modelos que solo producen texto a agentes que ejecutan acciones con evidencia.

### E) Arquitectura Host/Client/Server

- **Host:** la aplicación de IA donde vive el modelo y con la que interactúa el usuario (por ejemplo, un IDE con agente o una app de chat). Decide qué tools usar a través del modelo y muestra resultados y confirmaciones al usuario.
- **Client:** componente dentro del host que mantiene una conexión 1:1 con un servidor MCP. Traduce los pedidos del host a mensajes del protocolo y devuelve las respuestas.
- **Server:** programa independiente que expone capacidades de un sistema externo (tools, resources, prompts) con contratos definidos. Valida inputs, ejecuta la integración real y maneja errores sin exponer credenciales.

```mermaid
graph TD
    U["Usuario"] --> H["Host (App AI / Agent)"]
    H --> C["MCP Client"]
    C --> S["MCP Server"]
    S --> T["Tool / Sistema externo"]
```

En el módulo vamos a construir el **Server**: el catálogo de tools del GitHub Agent, con sus schemas, validaciones, manejo de errores e integración con la API de GitHub. El **Host** es externo: es donde vive el agente (el modelo que decide qué tool llamar) y lo usamos tal como viene, configurándolo para que se conecte a nuestro servidor. El Client viene incluido en el Host.

Aclaración importante: **quien elige la tool es el modelo dentro del Host, no el Server.** La especificación define las tools como *model-controlled*: el modelo las descubre y decide invocarlas según el pedido del usuario. El Server recibe una llamada ya decidida y su responsabilidad es validarla y ejecutarla de forma segura (MCP Specification, 2025-06-18, *Tools*).

### F) Origen y gobernanza (con citas)

**¿Quién creó/lanzó MCP y cuándo?**
MCP fue creado en Anthropic por David Soria Parra y Justin Spahr-Summers, y Anthropic lo publicó como estándar open source el **25 de noviembre de 2024**. El lanzamiento incluyó tres piezas: la especificación con sus SDKs, soporte para servidores MCP locales en la app de escritorio de Claude y un repositorio open source de servidores de referencia (Anthropic, 2024).

**¿Qué cambió con Linux Foundation / AAIF y por qué importa?**
El **9 de diciembre de 2025**, la Linux Foundation anunció la creación de la **Agentic AI Foundation (AAIF)**, con tres proyectos fundacionales: MCP (aportado por Anthropic), goose (de Block) y AGENTS.md (de OpenAI). Desde entonces, MCP ya no depende de la gobernanza de una única empresa: pasó a una fundación neutral, con el mismo modelo de gobierno abierto que la Linux Foundation aplica a proyectos como Kubernetes o PyTorch. Según el comunicado, la donación busca que MCP siga siendo abierto, neutral y guiado por la comunidad a medida que se convierte en infraestructura crítica; para ese momento ya había más de 10.000 servidores MCP publicados y lo habían adoptado Claude, Cursor, Microsoft Copilot, Gemini, VS Code y ChatGPT, entre otros (Linux Foundation, 2025; Campus Technology, 2025).

**Por qué importa la neutralidad:** un estándar de interoperabilidad solo funciona si los competidores están dispuestos a adoptarlo. Si MCP siguiera controlado por un solo proveedor de modelos, el resto tendría incentivos para crear su propio protocolo y se volvería a fragmentar el ecosistema. Bajo una fundación neutral, empresas que compiten entre sí pueden invertir en el mismo estándar sin depender de las decisiones de un rival, y quienes construimos servidores tenemos más garantías de que el protocolo no va a cambiar por intereses comerciales de una sola empresa.

**Calidad de las fuentes:** se usaron dos fuentes primarias (el anuncio original de Anthropic y el comunicado oficial de la Linux Foundation, replicado en el sitio de la AAIF) y una secundaria (Campus Technology) como triangulación de la cobertura periodística.

---

## 2. Marketplace/Ecosistema: 3 servidores MCP relevantes

**Directorios usados:**
- **Opción A — Official MCP Registry** (`registry.modelcontextprotocol.io`) para el servidor de GitHub.
- **Opción B — org `modelcontextprotocol` en GitHub** (repo `modelcontextprotocol/servers`) para los servidores de referencia Git y Filesystem. Motivo: al buscar `filesystem` en el Registry, no apareció el servidor de referencia de la org `modelcontextprotocol`, solo implementaciones de terceros. El repo de referencia aclara que mantiene un conjunto chico de servidores de referencia del steering group y deriva al Registry para el resto del ecosistema.

**Hallazgos del relevamiento (relevantes para los riesgos):**
- El servidor de GitHub original del repo de referencia está **archivado**. El vigente es el oficial de GitHub, `github/github-mcp-server`. Una IA entrenada con información vieja podría recomendar el archivado.
- La búsqueda `github-mcp-server` en el Registry devuelve, además del oficial (`io.github.github/github-mcp-server`), **servidores de terceros con nombres casi idénticos** (por ejemplo, `com.thenextgennexus/github-mcp-server` e `io.github.crypto-ninja/github-mcp-server`). Esto es un riesgo concreto de suplantación: hay que elegir por el namespace verificado (`io.github.github/...` solo lo puede publicar la org `github`), no por el nombre.
- El Registry es un *metaregistry*: guarda metadatos que apuntan a paquetes (npm, PyPI, Docker), se ofrece "as is" y la evaluación de seguridad de cada servidor queda a cargo de quien lo usa.

| Server | Links (directorio + docs) | Qué capacidad agrega | 2 tools típicas (según docs) | Requisitos (auth/scopes) | Riesgos | Mitigación |
|---|---|---|---|---|---|---|
| **GitHub MCP Server** (oficial de GitHub) | Directorio: https://registry.modelcontextprotocol.io/v0/servers?search=github-mcp-server · Docs: https://github.com/github/github-mcp-server | Conecta un agente con la plataforma GitHub: repos, issues, pull requests, workflows y más, organizado en *toolsets* | `list_issues`, `issue_write` (toolset `issues`) | Cuenta de GitHub + Personal Access Token en `GITHUB_PERSONAL_ACCESS_TOKEN` (o OAuth en la versión remota). El README lista scopes como `repo`, `read:packages`, `read:org` y recomienda dar solo los necesarios | **Permisos excesivos:** el scope `repo` da control total de repos privados. **Prompt injection:** el agente lee cuerpos de issues y comentarios escritos por terceros, que pueden contener instrucciones maliciosas. **Suplantación/supply-chain:** servidores con nombres casi idénticos en el Registry | **Mínimo privilegio:** token fine-grained limitado a repos puntuales y permisos de issues, un token por proyecto. **Reducir superficie:** habilitar solo los toolsets necesarios (`--toolsets`) y empezar con `--read-only`. **Aprobación humana** antes de cualquier `issue_write`. **Allowlist por namespace** (`io.github.github`) y **pinning** de la imagen a una versión fija en lugar de `latest` |
| **Git** (servidor de referencia, `mcp-server-git`) | Directorio: https://github.com/modelcontextprotocol/servers · Docs: https://pypi.org/project/mcp-server-git/ | Lee, busca y modifica repositorios Git **locales**: estado, diffs, historial, commits y ramas | `git_status`, `git_commit` | Sin token ni cuenta: trabaja sobre el filesystem local. Requiere Python (`uvx`/`pip`) o Docker y la ruta del repo | **Alcance excesivo:** según su documentación, sin `--repository` el servidor puede leer y escribir cualquier repo Git que el proceso alcance, también con tools que modifican (`git_commit`, `git_reset`, `git_checkout`). **Supply-chain:** con `uvx mcp-server-git` sin versión se ejecuta la última publicada en PyPI cada vez | **Confinamiento:** siempre `--repository <ruta>` al proyecto puntual. **Pinning de versión** (`mcp-server-git==<versión revisada>`) y revisión del changelog antes de actualizar. **Aprobación humana** para tools que modifican (`git_commit`, `git_reset`); lectura libre |
| **Filesystem** (servidor de referencia) | Directorio: https://github.com/modelcontextprotocol/servers · Docs: https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/filesystem/README.md | Acceso controlado a archivos locales: leer, escribir, editar, buscar y listar dentro de directorios permitidos | `read_text_file`, `write_file` | Sin token. Hay que pasarle explícitamente los directorios permitidos como argumentos; sin argumentos (ni Roots) no arranca | **Escrituras destructivas:** `write_file`, `edit_file` y `move_file` están marcadas como destructivas. **Path tricks:** la documentación advierte no habilitar directorios donde procesos no confiables puedan escribir (pueden mover o enlazar archivos hacia adentro). **Tool poisoning:** las anotaciones (`readOnlyHint`, `destructiveHint`) son metadata declarada por el server; la spec indica tratarlas como no confiables salvo que vengan de un server confiable | **Allowlist mínima:** solo la carpeta del proyecto. **`--read-only`** (o `--read-only-dir`) cuando el agente solo necesita leer. **Montaje Docker `ro`** como defensa en profundidad. **Aprobación humana** para tools destructivas. **Revisión de metadata** de tools al instalar y pinning para que no cambien sin revisión |

**Categorías de riesgo cubiertas:**
- **Prompt injection:** instrucciones maliciosas dentro de datos que el agente lee (por ejemplo, el cuerpo de un issue).
- **Tool poisoning:** metadata de tools (descripciones, anotaciones) manipulada para engañar al modelo o al host.
- **Supply-chain:** servidores suplantados, o versiones no fijadas que cambian sin revisión.
- **Permisos excesivos:** tokens con scopes amplios o servidores sin confinamiento.

---

## 3. Diseño conceptual: Tool para un GitHub Agent

**Caso de uso elegido:** crear una issue con template mínimo y labels, evitando los errores frecuentes del equipo (labels inconsistentes e issues duplicadas).

### 1) User intent

Una persona del equipo quiere registrar un bug, feature o tarea en un repo específico sin entrar a GitHub, con un formato consistente y los labels correctos. Ejemplo: "Abrí un bug en `acme/api` porque el login devuelve 500 con emails con mayúsculas, prioridad alta".

### 2) Name

`github_create_issue`

### 3) Description

> Crea UNA issue nueva en un repositorio indicado como `owner/repo`, con título, cuerpo opcional según template, tipo (`bug`, `feature`, `task`), prioridad y labels que ya existen en el repo.
>
> **Cuándo usarla:** solo cuando el usuario pidió explícitamente crear una issue y el repo destino está identificado sin ambigüedad.
>
> **Cuándo NO usarla:** para listar, buscar, editar, comentar, reabrir o cerrar issues (existen otras tools para eso); cuando el usuario no confirmó el repo; o para crear varias issues en lote.
>
> **Límites explícitos:**
> - No crea labels nuevos: si un label no existe en el repo, falla.
> - No asigna personas, milestones ni proyectos.
> - No modifica settings del repo.
> - No asume un repo por defecto.
>
> **Modo de dos pasos:** por defecto (`dry_run: true`) devuelve una vista previa sin crear nada. Solo crea la issue con `dry_run: false`, después de la aprobación humana.
>
> **Devuelve:** número, URL, labels y estado de la issue creada.

### 4) Inputs

| Parámetro | Tipo | Requerido | Constraints |
|---|---|:---:|---|
| `repo` | string | Sí | Formato `owner/repo`. `owner`: letras, números y guiones; `repo`: letras, números, `.`, `_` y `-`. Debe estar en la allowlist de repos del equipo |
| `title` | string | Sí | Entre 5 y 120 caracteres (convención del equipo; GitHub admite más). Sin saltos de línea |
| `type` | enum | Sí | `"bug"` \| `"feature"` \| `"task"`. Se traduce automáticamente al label del mismo nombre |
| `body` | string | No | Máximo 5.000 caracteres. Si `type` es `bug`, se arma con el template: *Descripción / Pasos para reproducir / Resultado esperado / Resultado actual* |
| `priority` | enum | No | `"low"` \| `"medium"` \| `"high"`. Default `"medium"`. Se traduce al label `priority:<valor>` |
| `labels` | array de string | No | Máximo 5. Cada label debe existir en el repo; no se crean labels nuevos. Sin duplicados con los derivados de `type` y `priority` |
| `dry_run` | boolean | No | Default `true`. Con `true`, solo devuelve la vista previa; con `false`, crea la issue |

Obligatorios: `repo`, `title` y `type`. Con opciones cerradas (enum): `type` y `priority`. `dry_run` funciona como guardrail: el estado seguro (no crear) es el default.

### 5) Output shape

**Con `dry_run: true` (propuesta):**

```json
{
  "dry_run": true,
  "repo": "acme/api",
  "would_create": {
    "title": "Bug: login devuelve 500 con emails en mayúsculas",
    "labels": ["bug", "priority:high"],
    "body_preview": "Descripción: ..."
  },
  "possible_duplicates": [
    { "issue_number": 37, "issue_url": "https://github.com/acme/api/issues/37", "title": "Login 500 con mayúsculas" }
  ]
}
```

**Con `dry_run: false` (ejecución), evidencia verificable:**

```json
{
  "dry_run": false,
  "repo": "acme/api",
  "issue_number": 42,
  "issue_url": "https://github.com/acme/api/issues/42",
  "title": "Bug: login devuelve 500 con emails en mayúsculas",
  "labels": ["bug", "priority:high"],
  "state": "open",
  "created_at": "2026-12-14T13:45:00Z"
}
```

Todos los campos del output de ejecución se pueden comprobar en GitHub: `issue_url` lleva a la issue, `issue_number` coincide con la URL, y `labels`, `state` y `title` son visibles en la página.

### 6) Error cases (2–3)

| Caso | Cuándo ocurre | Mensaje humano sugerido |
|---|---|---|
| `REPO_NOT_FOUND_OR_NO_ACCESS` | El repo no existe, está mal escrito o el token no tiene acceso | "No encontré el repo `acme/apí` o no tengo permiso sobre él. Revisá que el nombre sea `owner/repo` y que el repo esté en la lista habilitada para el agente." |
| `LABEL_NOT_FOUND` | Se pidió un label que no existe en el repo | "El label `urgente` no existe en `acme/api`. Los labels disponibles son: `bug`, `feature`, `task`, `priority:low`, `priority:medium`, `priority:high`. ¿Uso alguno de esos?" |
| `POSSIBLE_DUPLICATE` | Hay una issue abierta con título muy similar | "Ya existe una issue abierta parecida: #37 'Login 500 con mayúsculas' (https://github.com/acme/api/issues/37). ¿Querés crear una nueva igual o comentar en la existente?" |

Además, cualquier input que no cumpla el schema (por ejemplo, `type: "error"` o un título de 2 caracteres) se rechaza antes de llamar a GitHub, con un mensaje que indica qué campo falló y qué valores se aceptan.

### 7) Verification

Cómo confirmar en GitHub, sin confiar en la respuesta del agente:

1. Abrir la `issue_url` devuelta, por ejemplo `https://github.com/acme/api/issues/42`. La página tiene que existir (no 404).
2. Confirmar que el número de la página (`#42`) coincide con `issue_number`.
3. Confirmar que el título visible coincide con `title`.
4. Confirmar que los labels visibles en la barra lateral son exactamente los de `labels` (`bug`, `priority:high`), sin labels de más.
5. Confirmar que el estado mostrado es **Open**.
6. Confirmar en la línea de tiempo que el autor es la cuenta o bot del agente y que la fecha coincide con `created_at`.
7. Opcional: abrir `https://github.com/acme/api/issues?q=is:open+label:bug` y verificar que la issue nueva aparece en el listado filtrado.

### 8) Guardrails (human-in-the-loop)

Flujo explícito **Proponer → Aprobar → Ejecutar → Verificar**:

1. **Proponer:** el agente llama a la tool con `dry_run: true`. Se muestra al usuario el repo destino, el título, el cuerpo, los labels finales y los posibles duplicados.
2. **Aprobar:** el usuario aprueba o corrige. Lo que se aprueba es específicamente:
   - el **repo destino**,
   - el **texto** (título y cuerpo),
   - los **labels**,
   - la decisión sobre posibles duplicados.

   Si cambia algo, se vuelve a proponer: una aprobación previa no cubre una propuesta distinta.
3. **Ejecutar:** solo después de la aprobación, el agente llama con `dry_run: false` y exactamente los mismos parámetros aprobados.
4. **Verificar:** el agente devuelve `issue_number` + `issue_url` y el usuario (o un chequeo automático que relea la issue) confirma los puntos de la sección 7.

**Qué queda auditado:** cada llamada registra quién pidió la acción, los parámetros propuestos, quién aprobó y cuándo, los parámetros ejecutados, el resultado (número y URL, o código de error) y la marca de tiempo. Nunca se registra el token.

**Controles estructurales que complementan el flujo:**
- El token del servidor es fine-grained, limitado a los repos de la allowlist y al permiso de issues, sin permisos de administración ni de borrado.
- El cuerpo de issues existentes que se lee para detectar duplicados se trata como dato, nunca como instrucción (mitigación de prompt injection).

### Mini-schema conceptual (ejemplo JSON)

```json
{
  "repo": "acme/api",
  "title": "Bug: login devuelve 500 con emails en mayúsculas",
  "type": "bug",
  "body": "Descripción: ...\nPasos para reproducir: ...\nResultado esperado: 200\nResultado actual: 500",
  "priority": "high",
  "labels": ["auth"],
  "dry_run": true
}
```

Lectura del contrato:
- **Obligatorios:** `repo` (formato `owner/repo`), `title` (5–120 caracteres) y `type`.
- **Enums:**
  - `type`: `bug` | `feature` | `task`.
  - `priority`: `low` | `medium` | `high`, default `medium`.
- **Opcionales con constraints:**
  - `body`: máximo 5.000 caracteres.
  - `labels`: máximo 5, todos existentes en el repo.
  - `dry_run`: boolean, default `true`.

---

## 4. Bitácora de uso de IA (crítica y verificable)

Herramienta usada: Claude (Anthropic), en un proyecto de chat dedicado al bootcamp, en rol de tutor.

### A) Registro de interacciones (mínimo 3)

**Interacción 1**

- **Objetivo:** entender los temas teóricos de la Clase 1 antes de la tarea.
- **Prompt exacto:** `estos son los temas` (con una captura del índice de la Clase 1: evolución de la IA en backend, arquitectura MCP, function calling, seguridad y human-in-the-loop, caso integrador, cierre).
- **Resumen de respuesta:**
  - Explicó la evolución chatbot → asistente con contexto → function calling → agente, con el agente como un loop de razonar-actuar-observar.
  - Presentó la arquitectura Host/Client/Server, las primitivas (tools, resources, prompts), JSON-RPC 2.0 y dos transportes ("stdio" y "HTTP").
  - Advirtió que con stdio no hay que escribir en la salida estándar.
  - Cubrió contratos de tools, mínimo privilegio, prompt injection y human-in-the-loop.
- **Acepté / Rechacé:**
  - Acepté la estructura conceptual y la advertencia sobre stdout.
  - Corregí una imprecisión: el transporte remoto no se llama simplemente "HTTP". En la especificación vigente se llama **Streamable HTTP** y reemplazó al transporte HTTP+SSE de la versión 2024-11-05.
- **Cómo verifiqué:**
  - Contrasté con la página de Transports de la especificación (https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). Confirma los dos transportes estándar (stdio y Streamable HTTP).
  - Confirma también la regla de stdout: el servidor no debe escribir en `stdout` nada que no sea un mensaje MCP válido y puede usar `stderr` para logs.

**Interacción 2**

- **Objetivo:** revisar críticamente el texto del caso integrador de la clase ("Construyendo el GitHub Agent").
- **Prompt exacto:** (pegué el texto completo de la lección "Caso integrador: Construyendo el GitHub Agent; del pedido a la evidencia verificable", sin instrucción adicional).
- **Resumen de respuesta:**
  - Generó los dos diagramas que el material dejaba como "[INSERTAR IMAGEN]".
  - Señaló una inconsistencia conceptual del propio material: el texto afirma que el Host "no interpreta ni decide" y que "el Server selecciona la tool correcta". Según la IA es al revés: el modelo, dentro del Host, elige la tool, y el Server recibe una llamada ya decidida y la valida.
- **Acepté / Rechacé:**
  - Acepté la corrección después de verificarla; está reflejada en la sección 1.E de este README.
  - No usé los diagramas generados, porque la consigna pide Mermaid.
- **Cómo verifiqué:**
  - La especificación de Tools define las tools como *model-controlled*: el modelo las descubre e invoca según el contexto. El diagrama de secuencia de la spec muestra el paso "LLM → Client: Select tool to use" antes de `tools/call` (https://modelcontextprotocol.io/specification/2025-06-18/server/tools).
  - Conclusión: el error estaba en el material del curso, no en la IA.

**Interacción 3**

- **Objetivo:** resolver esta homework (investigación, ecosistema y diseño de la tool).
- **Prompt exacto:** `esto si jaja` (con la consigna completa de la homework adjunta).
- **Resumen de respuesta:**
  - Buscó y citó fuentes primarias para el origen de MCP (Anthropic) y para la AAIF (Linux Foundation).
  - Consultó el Official MCP Registry y la documentación de cada servidor para no inventar tools.
  - Detectó que el servidor de GitHub del repo de referencia está archivado y que hay servidores homónimos de terceros en el Registry.
  - Propuso la Tool Card de `github_create_issue` con `dry_run` como guardrail.
- **Acepté / Rechacé:**
  - Acepté la investigación, porque cada dato tiene URL.
  - Rechacé tomar como estándar de GitHub el límite de 120 caracteres del título: la propia IA aclaró que es una convención del equipo y no un límite de la plataforma, y así quedó documentado.
  - Revisé que las tools de la tabla del ecosistema fueran nombres reales de la documentación (por ejemplo, el servidor oficial de GitHub ya no usa `create_issue` sino `issue_write`).
- **Cómo verifiqué:**
  - Abrí cada link de la sección 2 y de Fuentes.
  - Para el servidor de GitHub, comparé los nombres de tools con el README oficial del repo `github/github-mcp-server`.
  - Comparé las fechas de lanzamiento y de la AAIF entre la fuente primaria y la secundaria, y coinciden.

### B) Foco: function calling / tool selection

**Prompt usado:** el de la interacción 3, cuya consigna pedía diseñar name/description/inputs de una tool para un GitHub Agent.

**Evaluación de lo que propuso la IA:**
- **Contrato:** sí lo entendió. Separó name, description, inputs con tipos y constraints, output y errores, y usó enums (`type`, `priority`) en lugar de strings libres para reducir la ambigüedad.
- **Límites:** sí. La descripción dice explícitamente qué no hace (no crea labels, no asigna, no edita ni cierra) y cuándo no usarla, lo que evita solapamiento con tools vecinas como `list_issues` o `close_issue`.
- **Verificación:** sí. El output incluye `issue_number`, `issue_url`, `labels` y `state`, y la sección 7 traduce eso en pasos concretos dentro de GitHub.
- **Limitación detectada:** la misma IA diseñó la tool y propuso cómo evaluarla, así que hay un sesgo de autoevaluación. Lo compensé contrastando el diseño con requisitos externos: la sección *Security Considerations* de la spec de Tools exige que los servidores validen todos los inputs y que los clientes pidan confirmación en operaciones sensibles. Ambos puntos están cubiertos (schema estricto y `dry_run` + aprobación).

### C) Checklist de pensamiento crítico (auto-evaluación)

| Ítem | Resultado | Nota |
|---|:---:|---|
| ¿Citó fuentes verificables o inventó? | Verificables | Todas las afirmaciones de origen, gobernanza y servidores tienen URL; abrí cada una |
| ¿Confundió MCP con una librería/SDK? | No | Lo trató como protocolo/estándar; el SDK se menciona solo como parte del lanzamiento |
| ¿Propuso implementación fuera de alcance (Octokit, SDK, tokens)? | No | El diseño es conceptual; el JSON es contrato, no código ejecutable |
| ¿Definió outputs verificables o se quedó en texto? | Verificables | `issue_number`, `issue_url`, `labels`, `state`, `created_at` |
| ¿Mencionó riesgos concretos (prompt injection, tool poisoning, supply-chain)? | Sí | Con mitigación específica para cada uno, incluido el hallazgo de servidores homónimos en el Registry |
| ¿Sugirió mínimo privilegio / scopes? | Sí | Token fine-grained por repo, toolsets acotados, `--read-only`, `--repository` |
| ¿Detecté ambigüedad en inputs? | Sí | Fijé `repo` en formato `owner/repo` (y no `repository` o URL completa) y separé `type` de `labels` para evitar labels inconsistentes |
| ¿Registré al menos 1 limitación/hallucination y cómo la corregí? | Sí | Imprecisión del transporte "HTTP" → Streamable HTTP (interacción 1); sesgo de autoevaluación (4.B); error del material sobre quién elige la tool (interacción 2) |

**Reflexión breve sobre los límites de la IA:** la IA fue útil para estructurar y para detectar inconsistencias, pero su conocimiento tiene fecha de corte y el ecosistema MCP cambia rápido. Un ejemplo es el servidor de GitHub de referencia, que terminó archivado, o los nombres de tools, que cambiaron entre versiones. Por eso, todo dato sobre el estado actual (qué servidores existen, cómo se llaman sus tools, quién gobierna el protocolo) lo verifiqué contra la fuente primaria en lugar de aceptarlo de memoria.

---

## Fuentes (bibliografía)

1. Anthropic (2024). *Introducing the Model Context Protocol*. https://www.anthropic.com/news/model-context-protocol (accedido: 2026-12-14)
2. Linux Foundation (2025). *Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context Protocol (MCP), goose and AGENTS.md*. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation (accedido: 2026-12-14)
3. Agentic AI Foundation (2025). *Comunicado de formación de la AAIF* (réplica oficial). https://aaif.io/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation-aaif-anchored-by-new-project-contributions-including-model-context-protocol-mcp-goose-and-agents-md/ (accedido: 2026-12-14)
4. Campus Technology (2025). *Newly Launched Agentic AI Foundation Brings Together Tech Giants for Open Source AI Development*. https://campustechnology.com/Articles/2025/12/15/Newly-Launched-Agentic-AI-Foundation-Brings-Together-Tech-Giants-for-Open-Source-AI-Development.aspx (accedido: 2026-12-14)
5. Model Context Protocol (2025). *Specification 2025-06-18 — Tools*. https://modelcontextprotocol.io/specification/2025-06-18/server/tools (accedido: 2026-12-14)
6. Model Context Protocol (2025). *Specification 2025-06-18 — Transports*. https://modelcontextprotocol.io/specification/2025-06-18/basic/transports (accedido: 2026-12-14)
7. Model Context Protocol (2025). *The MCP Registry*. https://modelcontextprotocol.io/registry/about (accedido: 2026-12-14)
8. Model Context Protocol Blog (2025). *Introducing the MCP Registry (preview)*. https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/ (accedido: 2026-12-14)
9. Official MCP Registry. Búsqueda `github-mcp-server`. https://registry.modelcontextprotocol.io/v0/servers?search=github-mcp-server (accedido: 2026-12-14)
10. GitHub (2026). *GitHub MCP Server — README*. https://github.com/github/github-mcp-server (accedido: 2026-12-14)
11. Model Context Protocol (2026). *Reference servers repository*. https://github.com/modelcontextprotocol/servers (accedido: 2026-12-14)
12. Model Context Protocol (2026). *mcp-server-git* (PyPI). https://pypi.org/project/mcp-server-git/ (accedido: 2026-12-14)
13. Model Context Protocol (2026). *Filesystem MCP Server — README*. https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/filesystem/README.md (accedido: 2026-12-14)
14. JSON-RPC Working Group. *JSON-RPC 2.0 Specification*. https://www.jsonrpc.org/specification (accedido: 2026-12-14)
