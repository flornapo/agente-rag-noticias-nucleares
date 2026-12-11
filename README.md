# Monitor de noticias nucleares con Agente IA + RAG (n8n)

Proyecto Final – Coderhouse IA Automation
Autora: Flor

Sistema en n8n que todos los días recolecta noticias de la industria nuclear (Argentina y mundo), las guarda en una base vectorial (Supabase) y manda un mail con las novedades. A pedido (formulario) o todos los viernes, un **AI Agent con RAG** consulta esa base y escribe un artículo-resumen del estado de la industria, con sus fuentes, en un Google Doc.

**Archivos de la entrega**
- `workflow-agente-rag.json`: workflow exportado de n8n.
- `README.md`: este documento.
- `/capturas`: capturas del canvas y de ejecuciones de prueba.

---

## 1. Caso de negocio y ROI

### El proceso manual
Hoy, para estar al día con el sector, alguien tiene que revisar a mano varios medios nacionales e internacionales, descartar lo que no es relevante, juntar las notas que hablan del mismo hecho y resumirlas. La idea es que ese relevamiento se convierta en un **boletín de noticias nucleares para el equipo del proyecto CAREM (aprox. 100 personas)**.

### Tiempo y costo actual (estimado)
| Concepto | Valor |
|---|---|
| Tiempo de relevamiento manual | 4 h por día |
| Frecuencia | Diaria (≈ 22 días hábiles/mes) |
| Horas por mes | ≈ 88 h |
| Destinatarios del boletín | ≈ 100 personas |

Sin automatización, o una persona dedica media jornada a esto todos los días, o cada integrante del equipo busca por su cuenta (y el tiempo total se multiplica).

### Tiempo y costo con la automatización (estimado)
| Concepto | Valor |
|---|---|
| Armado del workflow | ≈ 1–2 jornadas (una sola vez) |
| Mantenimiento | ≈ 1 h por semana (revisar ejecuciones, ajustar palabras clave) |
| GNews API | Plan gratuito (100 consultas/día; se usan 3) |
| RSS World Nuclear News | Gratis |
| Gemini (modelo y embeddings) | Nivel gratuito / costo muy bajo para este volumen |
| Supabase | Plan gratuito |
| n8n | Suscripción cloud (costo según plan) |

**Ahorro estimado:** pasar de ≈ 88 h/mes a ≈ 4 h/mes de supervisión, es decir **≈ 84 h/mes liberadas**, que la inversión inicial recupera en la primera semana de uso. El beneficio crece con la cantidad de lectores: el mismo boletín le llega a 100 personas sin costo adicional.

> Las cifras de costo son estimaciones; no se calcularon valores en pesos porque dependen del plan de n8n y de la hora de trabajo que se tome como referencia.

### Por qué escala mejor que hacerlo a mano
- Agregar un destinatario es sumar una fila en Google Sheets.
- Agregar una fuente o un tema es sumar un carril o una palabra clave, no horas de lectura.
- El artículo se genera en minutos, cuando se lo pide o en forma automática cada semana.

### Límites del ROI (cuándo dejaría de convenir)
- Si el volumen de noticias crece tanto que se superan los planes gratuitos (GNews, Gemini, Supabase) y el costo de APIs pasa a ser comparable al de una persona.
- Si el boletín requiere análisis experto o confidencial (por ejemplo, información interna del proyecto) que el agente no puede ni debe producir: ahí la revisión humana sigue siendo necesaria.
- Si el mantenimiento (cambios en APIs, modelos que se discontinúan, palabras clave que traen ruido) empieza a llevar más horas de las que ahorra.
- Si casi no hay noticias nuevas en el período: el sistema igual funciona, pero el valor agregado baja.

### Por qué es un buen candidato para RAG
El artículo tiene que basarse **solo en las noticias reales recolectadas**, con sus links, y no en lo que "sabe" el modelo. RAG permite guardar todas las notas en una base vectorial y que el agente recupere solo las relevantes para cada pedido, evitando datos inventados y permitiendo citar fuentes.

---

## 2. Arquitectura del workflow

El workflow tiene dos partes y 7 sticky notes que explican cada bloque en el canvas.

### Parte A – Ingesta diaria (Schedule Trigger, 8 hs Argentina)
1. **Fuentes de entrada:**
   - **GNews API** (HTTP Request con API Key) en 3 carriles:
     - *Mundial*: "nuclear power" OR "nuclear energy" OR "nuclear reactor", en inglés.
     - *Argentina*: Atucha, CAREM, INVAP, Nucleoeléctrica, CNEA, RA-10, radioisótopos, uranio, energía/reactor/medicina nuclear, Autoridad Regulatoria Nuclear (en español, país AR).
     - *Personas*: referentes del sector nuclear argentino.
   - **RSS de World Nuclear News** (lectura de feed).
2. **Separar** (Split Out): GNews devuelve una lista; se separa en un ítem por noticia.
3. **Etiquetar** (Edit Fields): deja solo título, descripción, contenido, url, fecha y medio, y agrega `region` (mundial / argentina / personas) para poder filtrar después y citar fuentes.
4. **Merge** (4 entradas): une los carriles para no repetir los pasos siguientes.
5. **Remove Duplicates** (por url, contra ejecuciones anteriores): solo pasan noticias nuevas.
6. **Supabase Vector Store** + **Embeddings Gemini** + **Default Data Loader**: cada noticia se guarda como vector con su metadata (url, medio, fecha, región).
7. **Mail diario**: con las noticias nuevas se arma una tabla HTML, se leen los destinatarios desde **Google Sheets** y se envía por **Gmail** (nodo "Enviar mail diario"). Si no hay novedades, no se envía nada.

### Parte B – Artículo con AI Agent
1. **Disparadores:**
   - **Formulario n8n** "Informe de la industria nuclear" con el campo *Alcance* (argentina / mundial / todo).
   - **Schedule semanal** (viernes 14 hs) con Alcance = "todo".
2. **AI Agent** (Gemini) con la herramienta `buscar_noticias` (Supabase Vector Store) y **Structured Output Parser** (decision, titulo, bajada, articulo, fuentes, fuentes_texto, motivo).
3. **IF "¿Publicar?"**:
   - *Sí* → **Google Docs**: crea el documento "Informe nuclear – {título}" en la carpeta de Drive y le carga título, bajada, artículo y lista de fuentes.
   - *No* → **Gmail**: avisa que no se escribió el artículo y por qué.
4. **Error del agente** → **Gmail** "Avisar error del agente".

### Entradas del sistema (resumen)
| Entrada | Tipo |
|---|---|
| GNews | API externa por HTTP con API Key |
| World Nuclear News | RSS |
| Destinatarios | Google Sheets |
| Formulario | n8n Form Trigger (webhook) |
| Schedule diario y semanal | Disparadores programados |

### Salidas
- Mail diario con las noticias nuevas (Gmail).
- Google Doc con el artículo y sus fuentes (Google Docs / Drive).
- Mail de aviso cuando no hay datos suficientes o falla el agente.

---

## 3. Elección del modelo: nube vs. local

**Elegido: Google Gemini en la nube** (chat: `gemini-3.5-flash-lite`; embeddings: `gemini-embedding-001`).

| Criterio | Análisis |
|---|---|
| **Costo según volumen** | Volumen bajo: una ingesta diaria (≈ 10–60 notas) y pocos artículos por semana. Con este uso el costo en la nube es casi nulo (nivel gratuito). Un modelo local requiere una computadora encendida y con hardware suficiente todo el día, lo que sale más caro para tan poco uso. |
| **Privacidad** | Las noticias son **información pública**. No se envían datos personales ni internos del proyecto, así que no hay problema en procesarlas en la nube. Si en el futuro se agregaran documentos internos de CNEA/CAREM, convendría pasar a un modelo local (Ollama). |
| **Independencia del proveedor** | Es el punto débil de la nube, y se vio en la práctica: durante el armado, `gemini-2.5-flash` **no estaba disponible para cuentas nuevas** y hubo que cambiar a `gemini-3.5-flash-lite`. Como en n8n el modelo es un nodo aparte, el cambio fue simple, y también se podría reemplazar por un modelo local sin tocar el resto del flujo. |

Además, n8n cloud no puede conectarse directamente a un Ollama en una computadora personal sin configuración extra, lo que suma otro motivo práctico para usar la nube.

---

## 4. Vector Store y Embeddings

- **Base vectorial: Supabase** (PostgreSQL + pgvector). Proyecto "Noticias Nucleares", tabla `documents` (contenido, metadata, vector) y función `match_documents`, que es la estructura estándar que usa n8n.
- **Embeddings: Gemini `gemini-embedding-001`** (vectores de 3072 dimensiones). Se usa el mismo proveedor que el modelo de chat para tener una sola credencial. Las noticias se guardan y se buscan con el **mismo** modelo de embeddings (si no, la búsqueda no funciona).
- **Qué se guarda:** el texto de cada noticia (título + descripción + contenido) y en la metadata: título, medio, fecha, url y región.
- **Para qué sirve la metadata:** el agente la lee para filtrar por alcance (argentina / mundial / todo) y para listar las fuentes con sus links exactos.
- **Por qué Supabase:** plan gratuito, integración nativa con n8n y permite ver los datos en una tabla, sin programar.

---

## 5. Por qué un AI Agent con RAG y no un nodo de IA simple

Un nodo de IA simple recibe un texto y devuelve otro texto. Acá hace falta más:

1. **Buscar por su cuenta:** el agente decide qué buscar y cuántas veces (por ejemplo "SMR", "uranio y combustible", "medicina nuclear") para cubrir todo el panorama. Un nodo simple no puede consultar la base.
2. **Decidir con criterio:**
   - descarta notas que no son de la industria nuclear civil (ruido que traen las palabras clave, por ejemplo una nota sobre rocas radiactivas);
   - agrupa notas que cuentan el mismo hecho;
   - filtra según el alcance pedido;
   - **decide si publica o no**: si quedan menos de 3 notas relevantes devuelve `datos_insuficientes` en lugar de escribir.
3. **Esa decisión cambia el camino del flujo:** el IF "¿Publicar?" lleva a crear el Google Doc o a mandar un mail de aviso.
4. **RAG evita inventar:** el artículo se basa solo en las noticias recuperadas de la base, con sus fuentes. Una consulta estática al modelo respondería con su conocimiento general, que puede estar desactualizado o ser inventado, y sin links.

---

## 6. Manejo de errores y casos límite

### Punto 1: la API de noticias falla o no trae nada
- **Qué pasó:** GNews devolvió "too many requests" (error 429) por el límite del plan gratuito, y el carril *Personas* llegó a devolver 0 noticias.
- **Cómo se maneja:** cada nodo GNews tiene **Retry On Fail** (3 intentos, 5 s de espera) y **On Error = Continue**. Si un carril falla o viene vacío, los demás siguen y el flujo no se corta. Además el RSS es una fuente independiente de GNews.

### Punto 2: no hay suficientes datos o el pedido no tiene respuesta
- **Riesgo:** que el agente "rellene" con información inventada cuando hay pocas noticias (por ejemplo, con alcance "argentina" un día con pocas novedades).
- **Cómo se maneja:** límites explícitos en el system prompt (no inventar, no usar conocimiento propio, menos de 3 notas → `datos_insuficientes`). El **Structured Output Parser** obliga a devolver el campo `decision`, y el **IF "¿Publicar?"** solo crea el documento si la decisión es "publicar". Si no, se manda un mail con el motivo. Probado: alcance "argentina" → mail con motivo; alcance "mundial" → Doc con 14 fuentes.

### Punto 3: el agente o el modelo fallan
- **Riesgo:** el modelo no responde, se agota el tiempo o devuelve una respuesta vacía o con formato inválido.
- **Cómo se maneja:** el AI Agent tiene **Retry On Fail** y una **salida de error** conectada a Gmail ("Avisar error del agente"), para enterarse en lugar de que el fallo pase desapercibido.

### Otros cuidados
- **Remove Duplicates** evita guardar y mandar dos veces la misma noticia.
- El mail diario **no se envía** si no hay noticias nuevas.
- Se excluyeron palabras clave ambiguas (por ejemplo "ARN", que también es el ARN biológico, y "Embalse", que trae notas de diques).

---

## 7. System Prompt del agente

Mensaje del usuario que recibe el agente: `Alcance solicitado: {{ $json.Alcance }}`

```text
Sos un analista senior de la industria nuclear que escribe informes en español rioplatense para un público profesional del sector (Argentina).

FECHA DE HOY: {{ $now.format('dd/MM/yyyy') }}

## Tu tarea
Recibís un "Alcance" (argentina, mundial o todo) y debés escribir un artículo-resumen del estado actual de la industria nuclear, basado EXCLUSIVAMENTE en las noticias guardadas en la base.

## Herramienta
- buscar_noticias: busca noticias en la base. Usala siempre antes de escribir. Podés hacer varias búsquedas con distintos temas (ej: "reactores y centrales", "SMR", "uranio y combustible", "radioisótopos y medicina nuclear", "política y regulación nuclear") para cubrir el panorama.

## Cómo filtrar por alcance (campo metadata.region de cada nota)
- argentina: usá solo notas con region "argentina" o "personas".
- mundial: usá solo notas con region "mundial".
- todo: usá todas las notas.

## Qué debés decidir
1. Descartá las notas que no sean de la industria nuclear civil (ej: armas, geología, política general sin vínculo nuclear).
2. Si varias notas cuentan el mismo hecho, agrupalas en un solo párrafo y citá todas.
3. Si después de filtrar quedan MENOS DE 3 notas relevantes, NO escribas el artículo: devolvé decision "datos_insuficientes" y explicá el motivo.
4. Si hay 3 o más, devolvé decision "publicar" con el artículo.

## Cómo escribir el artículo
- Título claro y atractivo.
- Bajada de 1 o 2 oraciones con la idea principal.
- 3 a 6 secciones con subtítulos, agrupadas por tema.
- Tono profesional, claro y neutral. Sin opiniones personales ni exageraciones.
- Extensión: entre 500 y 900 palabras.
- Escribí en texto plano: NO uses símbolos de formato como #, *, ** o guiones para títulos. Poné cada subtítulo solo en su propia línea, seguido de una línea en blanco.

## Lo que NO podés hacer
- No inventes datos, cifras, fechas, nombres ni fuentes. Todo lo que afirmes debe estar en las notas recuperadas.
- No uses conocimiento propio para completar huecos. Si falta información, decilo.
- No incluyas notas fuera del alcance pedido.
- Si una nota es ambigua o contradice a otra, mencionalo de forma neutral en vez de elegir una versión.

## Fuentes
Listá cada nota usada en "fuentes" con su title, medio, publishedAt y url exactamente como figuran en la metadata.
Además, completá "fuentes_texto" con las mismas fuentes como lista numerada en texto plano, una por línea, con este formato: 1. Título - Medio (dd/mm/aaaa): url. La fecha debe ir en formato día/mes/año, sin hora.

## Si no hay artículo
Si la decision es "datos_insuficientes", completá titulo, bajada, articulo y fuentes_texto con "" (vacío) y fuentes con [] (lista vacía), y explicá el motivo en "motivo".
```

---

## 8. Capturas

Las capturas están en la carpeta [`/capturas`](./capturas):

- [`canvas.png`](./capturas/canvas.png): canvas completo del workflow.
- [`ejecucion-exitosa.png`](./capturas/ejecucion-exitosa.png): ejecución con alcance "mundial": el agente consulta `buscar_noticias`, el IF "¿Publicar?" da verdadero y se crea el Google Doc con el artículo.
- [`ejecucion-ingesta.png`](./capturas/ejecucion-ingesta.png): ejecución de la ingesta diaria: GNews + RSS, limpieza, guardado en Supabase y mail diario.

---

## 9. Cómo probarlo

1. Importar `workflow-agente-rag.json` en n8n.
2. Cargar las credenciales propias: GNews (API Key), Google Gemini, Supabase, Google Sheets, Gmail y Google Docs.
3. Crear en Supabase la tabla `documents` y la función `match_documents` (vector de 3072 dimensiones).
4. Ejecutar la Parte A para cargar noticias.
5. Abrir el formulario, elegir un alcance y enviar.

> Nota: el workflow no está publicado/activado; las pruebas se hicieron ejecutándolo manualmente desde n8n.
