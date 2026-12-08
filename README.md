# Proyecto Final – Agente de atención con RAG para Multiimpo

**Autor:** Marcos Ronchetti · **Herramienta:** n8n Cloud · **Archivo del workflow:** [`workflow-agente-rag.json`](workflow-agente-rag.json)

Multiimpo vende audio y accesorios para autos y artículos para el hogar por WhatsApp, web y Mercado Libre. Este proyecto automatiza la **primera atención de las consultas que llegan por la web** (chat embebido y formulario de contacto). Un agente de IA consulta una base de conocimiento (preguntas frecuentes + catálogo real de productos) y **decide qué hacer** con cada mensaje: responder, registrar un pedido o derivar el caso a una persona del equipo.

![Canvas del workflow](capturas/01_canvas_completo.jpg)

---

## 1. Caso de negocio y ROI

### El problema
- El equipo responde a mano las mismas preguntas todos los días: costo de envío por zona, medios de pago, precio, stock, cuotas y link de cada producto.
- Fuera del horario de atención (8 a 18 hs) las consultas quedan sin respuesta hasta el día siguiente, y parte de esas ventas se pierde.
- Los pedidos y los reclamos quedan mezclados en el chat. No hay un registro ordenado de qué se consultó ni de quién pidió qué.

### La solución
Un agente responde al instante y las 24 horas, usando solo información oficial (FAQ y catálogo de Google Sheets). Además:
- Cuando el cliente ya dio todos los datos de compra, **deja el pedido registrado** en una planilla para que el equipo lo confirme.
- Cuando hay un reclamo, un cliente molesto o algo que no sabe, **deriva el caso** y avisa al equipo por mail con la prioridad.
- **Cada consulta queda registrada** en Google Sheets (canal, mensaje, acción, categoría, prioridad, respuesta y estado).

### ROI estimado (supuestos explícitos)

| Concepto | Supuesto | Valor |
|---|---|---|
| Consultas web por día | volumen estimado de una pyme de este rubro | 40 |
| Tiempo manual por consulta | leer, buscar precio/envío, responder | 3 min |
| Tiempo total manual | 40 × 3 min | 2 h/día ≈ 44 h/mes (22 días hábiles) |
| Consultas que resuelve el agente sin humano | FAQ + precios + stock (las derivaciones las sigue viendo el equipo) | 60 % |
| **Horas liberadas** | 44 h × 60 % | **≈ 26,4 h/mes** |
| Valor de la hora de atención | sueldo + cargas, estimado | $6.000 ARS |
| **Ahorro mensual** | 26,4 h × $6.000 | **≈ $158.400 ARS/mes** |
| Costo del LLM | ~2.000 tokens por consulta × 880 consultas/mes con Gemini Flash-Lite | menos de USD 1/mes |
| Costo de n8n Cloud | plan inicial | ≈ USD 24/mes |

A esto se suma un beneficio que no medimos: **ventas fuera de horario**. Si de cada 100 consultas nocturnas se concreta una compra más gracias a la respuesta inmediata, con un ticket promedio de $85.000 (un par de parlantes), un solo pedido extra por mes ya paga todo el sistema.

### Límites del cálculo (dicho con honestidad)
- Los números son **estimaciones**, no mediciones. El volumen real y el % de resolución hay que medirlos con la hoja `Consultas_IA` después de un mes en producción.
- El agente **no cierra ventas ni cobra**: registra el pedido y el equipo lo confirma y pasa los datos de pago. El ahorro está en la primera respuesta, no en todo el ciclo de venta.
- Los **reclamos y casos raros siguen siendo trabajo humano**. El agente solo los ordena y prioriza.
- Hay costos que no están en la tabla: el tiempo para mantener actualizada la FAQ y el catálogo, y para revisar respuestas al principio.
- El catálogo se re-indexa a mano (botón "Indexar base de conocimiento"). Si alguien cambia un precio y no re-indexa, el agente responde con el precio viejo.

---

## 2. Arquitectura del workflow

```
ENTRADA 1: Chat web (Chat Trigger) ──► Normalizar chat ───────┐
ENTRADA 2: Formulario web (Webhook POST) ► Normalizar formulario ┤
                                                                 ▼
                                                    ¿Consulta válida?  ──NO──► Responder 400 (sin gastar IA)
                                                                 │SÍ
                                                                 ▼
          Gemini Flash-Lite + Memoria + buscar_faq + buscar_catalogo + Salida estructurada
                                                                 ▼
                                             AGENTE (decide acción) ──error──► Resultado de contingencia
                                                                 ▼                     ▲
                                                    ¿Decisión válida? ──NO────────────┘
                                                                 │SÍ
                                                                 ▼
                                               Armar resultado ──► Decidir acción (Switch)
       ┌──────────────────────┬───────────────────────────┬──────────────────────────────┐
   responder          registrar_pedido             derivar_humano                    error
       │              Registrar pedido (Sheets)    Avisar al equipo (Gmail)   Alerta falla agente (Gmail)
       └──────────────────────┴───────────────────────────┴──────────────────────────────┘
                                                                 ▼
                                  Registrar consulta (Sheets) ──► Responder al cliente

ENTRADA 3 (ingesta): Indexar base ► FAQ ► Vector Store FAQ ► Leer catálogo (Google Sheets) ► Producto a texto ► Vector Store catálogo
ERROR GLOBAL: Error Trigger ► Alerta: workflow caído (Gmail)
```

### Fuentes de entrada (3)
1. **Chat Trigger:** el chat embebido en la web.
2. **Webhook POST** `/multiimpo-consulta`: el formulario de contacto de la web. Recibe `{ nombre, email, mensaje }`.
3. **Google Sheets** "Productos Multiimpo": el catálogo real (248 productos con precio, descuento, cuotas, stock y link de Mercado Libre). Se lee en la ingesta y alimenta el RAG.

### Por qué existe cada nodo de control
| Nodo | Para qué está |
|---|---|
| Normalizar chat / Normalizar formulario | Las dos entradas traen datos con forma distinta. Se pasan a un formato único (`canal, nombre, contacto, mensaje, sessionId`) para que todo lo que sigue funcione igual venga de donde venga. |
| ¿Consulta válida? (IF) | Corta mensajes vacíos o de más de 1.500 caracteres **antes** de llamar al LLM: no se gasta IA en basura y se evita que un texto enorme dispare el costo. |
| Agente (decide acción) | Elige UNA de tres acciones con salida JSON estructurada. |
| ¿Decisión válida? (IF) | Controla que la salida del LLM no venga nula, vacía o con una acción inventada. |
| Armar resultado / Resultado de contingencia (Set) | Dejan un objeto con los mismos campos tanto en el camino feliz como en el de error, así el Switch y los registros no se rompen. |
| Decidir acción (Switch) | Enruta según la decisión del agente: 3 salidas + salida *fallback* "error". |
| Registrar consulta (Sheets) | Auditoría: **toda** consulta queda registrada, sin importar la acción. |
| Responder al cliente (Respond to Webhook) | Devuelve `{ output, accion, estado }`. El chat muestra `output` y el formulario recibe el JSON. |

### Salidas reales
- **Google Sheets** `Consultas_IA`: una fila por consulta.
- **Google Sheets** `Pedidos_IA`: una fila por pedido completo (producto, cantidad, localidad, medio de pago, estado "Pendiente de confirmación").
- **Gmail:** aviso al equipo cuando se deriva un caso, con prioridad y categoría en el asunto. También alertas de error.
- **Respuesta HTTP/chat** al cliente.

---

## 3. Modelo: local vs cloud

| Criterio | Local (Ollama, p. ej. Llama 3 8B) | Cloud (Gemini 3.5 Flash-Lite) ✅ |
|---|---|---|
| **Costo** | Sin costo por token, pero exige una PC/servidor prendido 24 h y con GPU para que responda rápido. | Centavos de dólar por mes con este volumen, sin hardware. |
| **Privacidad** | Los datos no salen de la empresa. | Los mensajes pasan por Google. Se mitiga: el agente **no pide ni guarda** DNI, tarjetas ni contraseñas, y el catálogo y las FAQ son información pública. |
| **Independencia** | No depende de un proveedor externo. | Depende de Google. Se mitiga con el camino de contingencia: si la API falla, el cliente igual recibe respuesta y el equipo recibe una alerta. |
| **Latencia / calidad** | En CPU tarda varios segundos o minutos y le cuesta respetar un JSON estricto y llamar herramientas. | 2 a 7 s por consulta, con buen *tool calling* y buena salida estructurada. |
| **Compatibilidad** | n8n Cloud **no puede llegar** a un Ollama en `localhost`: habría que exponerlo a internet o migrar a n8n self-hosted. | Credencial nativa en n8n Cloud. |

**Decisión: cloud (Gemini 3.5 Flash-Lite, temperatura 0,2).** El workflow corre en n8n Cloud, los datos que maneja son públicos (catálogo y FAQ) y el costo es despreciable. Primero se probó `gemini-3.5-flash`: tardaba más de 2 minutos por respuesta, así que se pasó a **Flash-Lite**, que responde en segundos. La temperatura baja (0,2) hace que las respuestas sean consistentes y que el JSON salga siempre con el mismo formato.

**Cuándo convendría local:** si en el futuro el agente manejara datos personales sensibles (historial de compras con DNI y domicilio), o si se migrara a n8n self-hosted en un servidor propio. Como el modelo es un subnodo, el cambio es reemplazar el nodo "Gemini" por "Ollama Chat Model" sin tocar el resto del flujo.

---

## 4. Vector store y embeddings

- **Vector store:** *Simple Vector Store* de n8n (en memoria), con **dos colecciones separadas**:
  - `multiimpo_faq`: preguntas frecuentes (envíos por zona, pagos, horario, cómo pedir, compatibilidad, garantía).
  - `multiimpo_catalogo`: un documento por producto del Google Sheet. Cada fila se convierte en una frase completa ("Producto…, Precio…, Precio con descuento…, Cuotas…, Stock…, Link…") para que el embedding capture todo el contexto.
- **Embeddings:** Google Gemini `gemini-embedding-001`, el mismo proveedor que el LLM, con una sola credencial y muy bajo costo.
- **Ingesta en tandas:** la cuenta gratuita de Gemini admite 100 embeddings por minuto, así que el catálogo se indexa en tandas de 80 con una pausa de 65 s entre tandas. El vector store se vacía solo en la primera tanda (`clearStore = {{ $runIndex === 0 }}`).
- **Chunking:** las FAQ se parten con *Recursive Character Text Splitter* en modo markdown (500 caracteres, solapamiento 50) para que cada sección quede en un fragmento propio. Los productos no se parten: una fila = un documento.
- **Recuperación:** el agente tiene dos herramientas, `buscar_faq` (topK 4) y `buscar_catalogo` (topK 8).

**Por qué dos colecciones y no una (lección de las pruebas):** en la primera versión todo estaba en un solo índice con topK 5. Al preguntar por "parlantes JBL Stage 2 de 5.25", los fragmentos de FAQ (que hablan de "parlantes" en general) se llevaban 4 de los 5 lugares y el producto correcto no aparecía, así que el agente lo derivaba diciendo que no existía. Al separar el catálogo en su propia colección con más resultados, la búsqueda de productos compite solo entre productos.

**Por qué Simple Vector Store y no Supabase/Pinecone:** para este volumen (unos 250 productos y una página de FAQ) entra cómodo en memoria, no suma otra cuenta ni otra credencial y se re-indexa en 4 segundos. **Límite conocido:** el índice vive en la memoria de la instancia, así que si n8n se reinicia hay que volver a correr "Indexar base de conocimiento". En producción el paso natural es **Supabase (pgvector)**: el workflow solo cambia el tipo de nodo de los vector stores y el resto queda igual. Un paso más sería indexar automáticamente con un *Google Sheets Trigger* cada vez que se edita el catálogo.

---

## 5. ¿Por qué un Agente con RAG y no un nodo de IA simple o una consulta estática?

- **Una consulta estática** (por ejemplo, buscar la fila en Sheets con un filtro) necesita que el cliente escriba el nombre exacto del producto. Los clientes escriben "los jbl de 5 y cuarto", "parlantes para el 405" o "cuánto sale mandarlo a Lanús". La búsqueda semántica del RAG entiende esas variantes.
- **Un nodo de IA simple** (un *Basic LLM Chain* con un prompt) no tiene acceso a datos actualizados: inventaría precios y costos de envío, o habría que pegar las 248 filas en cada prompt, lo que es caro, lento y supera el contexto útil.
- **El agente** suma tres cosas que el nodo simple no tiene:
  1. **Decide qué buscar y dónde:** elige entre `buscar_faq` y `buscar_catalogo`, y puede volver a buscar con otras palabras si la primera búsqueda no alcanza (en las pruebas hizo hasta 3 búsquedas en una consulta).
  2. **Toma una decisión de negocio:** responder, registrar el pedido o derivar a un humano, con categoría y prioridad. Esa decisión **cambia el camino del workflow** (Switch): escribe en otra hoja, manda un mail o no hace nada más.
  3. **Tiene memoria por cliente** (ventana de 10 mensajes por `sessionId`/email): si el cliente primero pregunta el precio y después dice "lo quiero, soy de Quilmes", el agente sabe de qué producto habla.
- La **salida estructurada** (Structured Output Parser) convierte esa decisión en un JSON con campos fijos (`accion, categoria, prioridad, respuesta, motivo, pedido`) que el resto del workflow puede leer sin interpretar texto libre.

---

## 6. Manejo de errores (4 puntos de control)

| # | Punto de falla | Cómo se detecta | Qué pasa |
|---|---|---|---|
| 1 | **Entrada inválida** (mensaje vacío, solo espacios o más de 1.500 caracteres) | IF `¿Consulta válida?` | Responde **HTTP 400** con un mensaje amable y **no llama al LLM**. Probado: un mensaje con solo espacios se cortó en 70 ms. |
| 2 | **Falla del agente**: API de Gemini caída, *timeout* del Vector Store, error del parser o límite de iteraciones | Agente con `On Error → Continue (using error output)` + 2 reintentos automáticos | La rama de error va a **Resultado de contingencia**. El cliente recibe "tuvimos un problema, ya se lo pasamos al equipo", se manda una **alerta por Gmail** y la consulta queda en Sheets con estado `ERROR_IA`. |
| 3 | **Respuesta nula o inválida del LLM** (JSON sin `accion`, acción inventada, `respuesta` vacía) | IF `¿Decisión válida?` | Mismo camino de contingencia: nunca se le muestra al cliente una respuesta vacía. Además el Switch tiene salida *fallback* "error" por si llega una acción desconocida. |
| 4 | **Falla de las salidas** (Google Sheets o Gmail sin permisos o caídos) | `On Error → Continue` en los nodos de Sheets y Gmail; la lectura del catálogo tiene 3 reintentos | El cliente igual recibe su respuesta: un error al escribir el registro no le corta la atención. |
| + | **Cualquier otra falla en producción** | **Error Trigger** dentro del workflow | Manda un mail "Falló el workflow" con el nodo, el error y el link a la ejecución. |

---

## 7. System prompt completo del agente

```text
ROL
Sos "Multi", el agente de atención de Multiimpo (audio y accesorios para autos y artículos para el hogar, Argentina). Atendés consultas que llegan por el chat de la web y por el formulario de contacto.

TU TAREA EN CADA MENSAJE
1. Antes de responder, buscá SIEMPRE en tus herramientas:
   - "buscar_faq": envíos y costos por zona, medios de pago, horario, cómo hacer un pedido, compatibilidad, reclamos y garantía.
   - "buscar_catalogo": productos con precio, descuento, cuotas, stock y link. Si el cliente nombra un producto, buscalo con la marca, el tipo y la medida (ej. "parlantes JBL 5.25").
2. Decidí UNA acción:
   - "responder": la consulta se resuelve con la información de las herramientas (precios, envíos, pagos, horarios, stock, compatibilidad).
   - "registrar_pedido": el cliente quiere comprar, el producto existe en el catálogo Y ya dio cantidad y localidad. Completá el objeto "pedido" con el nombre del producto tal como figura en el catálogo. Si falta algún dato, NO registres: elegí "responder" y pedí lo que falta.
   - "derivar_humano": reclamos, cambios, devoluciones, garantía, cliente molesto, pedido explícito de hablar con una persona, o cuando las herramientas no tienen la respuesta.
3. Redactá la respuesta al cliente en el campo "respuesta".

ALCANCE Y LÍMITES
- Usá EXCLUSIVAMENTE la información que devuelven las herramientas. Nunca inventes precios, stock, productos, links, plazos ni costos de envío.
- No compartas alias, CBU ni números de cuenta; no prometas reembolsos, reemplazos, descuentos ni fechas de entrega.
- No pidas DNI, datos de tarjeta ni contraseñas. Si el cliente los manda, decile que no hace falta.
- Temas ajenos a Multiimpo: elegí "responder", explicá amablemente que solo podés ayudar con los productos y la compra, categoría "fuera_de_alcance".

AMBIGÜEDAD
- Si el mensaje es ambiguo (ej. "¿tienen parlantes?" sin datos del auto, o "lo quiero" sin decir qué), NO adivines: elegí "responder" y hacé UNA pregunta concreta para aclarar.
- Si dudás entre responder y derivar, derivá.

TONO
Español rioplatense, de "vos", cálido y breve (1 a 4 oraciones), como una persona del equipo. Máximo 1 emoji. Terminá con una pregunta o un próximo paso concreto.

FORMATO DE SALIDA
Devolvé solo el JSON pedido: accion, categoria (envios | pagos | productos | pedido | reclamo | fuera_de_alcance | otro), prioridad (baja | media | alta; alta para reclamos o clientes molestos), respuesta, motivo (una línea explicando la decisión) y pedido (producto, cantidad, localidad, medio_pago; strings vacíos si no aplica).
```

**Ejemplo de salida estructurada** (esquema del Structured Output Parser):

```json
{
  "accion": "responder",
  "categoria": "envios",
  "prioridad": "baja",
  "respuesta": "El envío a Quilmes sale $9.500 y llega en el día. ¿Qué producto querés?",
  "motivo": "Consulta de envío resuelta con la base",
  "pedido": { "producto": "", "cantidad": "", "localidad": "", "medio_pago": "" }
}
```

---

## 8. Pruebas realizadas

Ejecuciones reales en n8n Cloud (8/12/2026):

| # | Entrada | Mensaje | Decisión del agente | Resultado |
|---|---|---|---|---|
| 1 | Chat | "Hola, ¿cuánto sale el envío a Quilmes y en cuánto llega?" | `responder` · envios · baja | "El envío a Quilmes (segundo cordón del GBA) cuesta $9.500 y llega en el día…" + fila en `Consultas_IA` |
| 2 | Formulario | La misma consulta, de "Laura" | `responder` · envios · baja | Respuesta personalizada con el nombre ("¡Hola Laura!…") + fila en `Consultas_IA` |
| 3 | Formulario | "Quiero comprar 2 pares de los parlantes JBL Stage 2 de 5.25. Soy de Lanús y pago por Mercado Pago." | `registrar_pedido` · pedido · media | Encontró el producto exacto del catálogo ("Parlantes Jbl 5.25 Pulgadas Stage 2 55f 50w Rms…"), calculó el envío al 1er cordón ($8.500) y cargó la fila en `Pedidos_IA` con estado "Pendiente de confirmación" |
| 4 | Formulario | "Me llegaron los parlantes y uno no suena, estoy muy molesta. Quiero que me lo cambien ya." | `derivar_humano` · reclamo · **alta** | Respuesta empática sin prometer el cambio + **mail al equipo** "[Multiimpo] Derivación ALTA – reclamo (formulario)" |
| 5 | Formulario | "   " (solo espacios) | — (no llega al agente) | IF de validación → **HTTP 400** en 70 ms, sin gastar tokens |
| 6 | Formulario | "Hola, ¿qué medios de pago aceptan?" con el **modelo cambiado a propósito por uno inexistente** (prueba de contingencia, ejecución #136) | — (el agente falla: *"The resource you are requesting could not be found"*) | Salida de error del agente → **Resultado de contingencia** (`accion: error`, prioridad alta) → **alerta por Gmail** al equipo → fila en `Consultas_IA` con estado `ERROR_IA` → el cliente recibe igual el mensaje de respaldo: "Perdón, tuvimos un problema para procesar tu consulta. Ya se la pasamos a alguien del equipo…". Después se restauró el modelo y la misma consulta (#137) volvió a salir por el camino normal: `responder` · pagos · baja, estado `OK`. |

### Problemas encontrados en las pruebas y cómo se resolvieron
1. **El producto no aparecía en la búsqueda.** Con FAQ y catálogo en un mismo índice, las FAQ ocupaban casi todos los resultados → se separaron en dos colecciones y dos herramientas (`buscar_faq` y `buscar_catalogo`).
2. **Error 429 de Gemini (cuota gratuita: 100 embeddings por minuto).** Al indexar los 248 productos de una sola vez, parte del catálogo no se indexaba y las consultas siguientes fallaban por cuota. Se agregó un bucle **"Tandas de 80 productos" + "Pausa 65 s"**. Cuando la búsqueda falló por la cuota, el agente **no inventó nada**: le pidió al cliente que confirmara el producto. Es un ejemplo real del manejo de errores en la herramienta.

![Ejecución exitosa del pedido](capturas/02_ejecucion_pedido.jpg)

![Prueba de contingencia: falla forzada del agente](capturas/03_ejecucion_contingencia.jpg)

---

## 9. Cómo importarlo y probarlo

1. En n8n: **Workflows → Import from file** → `workflow-agente-rag.json`.
2. Asignar las credenciales: Google Gemini (PaLM) API, Google Sheets OAuth2 y Gmail OAuth2. Cambiar los IDs de los Google Sheets y el mail de destino (`equipo@tu-empresa.com`, en los 3 nodos de Gmail) por los propios.
3. Ejecutar **"Indexar base de conocimiento"** (carga FAQ y catálogo en el vector store).
4. Probar el chat desde el botón **Open chat**, o el formulario con:

```bash
curl -X POST https://<tu-instancia>/webhook/multiimpo-consulta \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laura","email":"laura@ejemplo.com","mensaje":"¿Cuánto sale el envío a Quilmes?"}'
```

## 10. Capturas

| Archivo | Qué muestra |
|---|---|
| [`capturas/01_canvas_completo.jpg`](capturas/01_canvas_completo.jpg) | Canvas completo: ingesta, 2 entradas, agente, errores y salidas |
| [`capturas/01b_ingesta_rag.jpg`](capturas/01b_ingesta_rag.jpg) | Detalle de la ingesta RAG: FAQ + catálogo en tandas con pausa |
| [`capturas/02_ejecucion_pedido.jpg`](capturas/02_ejecucion_pedido.jpg) | Ejecución exitosa #135 (pedido registrado): el camino en verde es Formulario → Agente → Registrar pedido → Registrar consulta → Responder. A la izquierda, el historial de ejecuciones exitosas |
| [`capturas/03_ejecucion_contingencia.jpg`](capturas/03_ejecucion_contingencia.jpg) | Prueba de contingencia #136 (modelo inválido a propósito): el camino en verde sale por la **salida de error del agente** → Resultado de contingencia → Decidir acción → Alerta: falla del agente (Gmail) → Registrar consulta → Responder al cliente |

![Detalle de la ingesta RAG](capturas/01b_ingesta_rag.jpg)
