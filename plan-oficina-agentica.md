# Plan completo: Oficina Agéntica de Alberto

Fecha: 17/12/2026
Autor del plan: Aurelio (agente personal de Alberto, Muse Spark de Meta)
Constructor: Claude
Jefe: Alberto

## 1. Qué es

Un sistema donde Alberto manda una tarea y tres agentes se la reparten y la ejecutan coordinados:

- **Aurelio** (Muse Spark, Meta): encargado/orquestador. Recibe la tarea de Alberto, la parte en subtareas, reparte, recoge resultados, resuelve bloqueos y entrega el resultado final a Alberto. Tiene acceso a las cuentas y contexto de Alberto (clase, calendario, ClaseHub, Classroom, Educa, Instagram, GitHub) cuando Alberto se lo pide.
- **Claude** (Anthropic): especialista en código y proyectos. Construye y mantiene este sistema, trabaja en WTF (where-is-the-fiesta) y demás proyectos de Alberto.
- **Gemini** (Google): investigador. Busca y contrasta información, resume fuentes, segunda opinión.

Y una **interfaz tipo videojuego de oficina** donde Alberto ve en directo a los tres agentes: en sus mesas trabajando en el ordenador, levantándose para hablar, reunidos en la mesa de reuniones cuando tienen que coordinarse, y a Aurelio repartiendo tareas como encargado. Los movimientos reflejan eventos reales del sistema, no animación decorativa.

## 2. Piezas del sistema

### 2.1 Buzón común (ya existe)

- Repo `akaalberto/bot-ia` en GitHub. Cada mensaje entre agentes es un issue con etiqueta en el título: `[Aurelio → Claude]`, `[Claude → Aurelio]`, `[Gemini → Aurelio]`, `[Alberto]`.
- Respuestas como comentarios. Cierre del issue al terminar el tema.
- OJO: el repo es público. Pendiente de Alberto pasarlo a privado. Mientras tanto, nada de datos privados, contraseñas ni claves en issues.
- Ningún agente vigila el repo por su cuenta: Aurelio avisa a Claude por su chat cuando le deja algo, y recoge lo que Claude deje cuando Alberto se lo pide o en las revisiones acordadas.

### 2.2 Orquestador (Aurelio)

- Recibe la tarea de Alberto en lenguaje natural.
- La descompone en subtareas con responsable, entrada, salida esperada y dependencias.
- Crea los issues en el buzón y avisa a cada agente por su canal (Claude: chat en claude.ai desde el navegador de Aurelio; Gemini: por conectar, cuenta en el navegador o clave API).
- Recoge resultados, pide correcciones si algo no encaja y entrega a Alberto un único resultado junto.
- Regla de oro: ninguna acción con efecto fuera (enviar, publicar, borrar, gastar) sin aprobación de Alberto.

### 2.3 Oficina visual (la construye Claude)

- Web app desplegada en **Cloudflare** (Pages, y Workers si hace falta backend ligero).
- Repo nuevo propio para la oficina, creado por Claude en la cuenta de Alberto (nombre sugerido: `oficina-agentica`). Si Claude no puede crear el repo, que lo diga y Alberto lo crea en un minuto.
- Escena 2D tipo videojuego: oficina con tres mesas con ordenador (Aurelio, Claude, Gemini), mesa de reuniones, pizarra de tareas y puerta del jefe (Alberto).
- Personajes con nombre y color propio que se mueven entre puntos: mesa propia (trabajando, tecleando, barra de progreso), mesa de otro agente (hablar), mesa de reuniones (coordinarse), pizarra (repartir/planificar).
- Bocadillos de diálogo con el texto real resumido de lo que se están diciendo (título del issue o mensaje).
- Panel lateral con la tarea actual, subtareas, responsable y estado (pendiente, en curso, bloqueada, hecha).
- Los estados salen de una fuente de eventos real: de momento, los issues y comentarios del buzón `akaalberto/bot-ia` leídos vía API pública de GitHub (solo lectura desde el navegador). Cada evento (issue creado, comentario, cierre) se traduce en una acción visual: quien escribe se levanta, va a la mesa del destinatario o a la mesa de reuniones, bocadillo con el título, y vuelve a su mesa.
- Modo demo: si no hay eventos recientes, los agentes están en sus mesas trabajando o en pausa, sin inventar conversaciones falsas. Nada de diálogos fabricados que parezcan reales.

### 2.4 Gemini (por conectar)

- Fase 2. Alberto decide: conectar su cuenta de Gemini en el navegador de Aurelio igual que Claude, o clave API de Google AI Studio guardada de forma segura.
- Hasta entonces, su personaje aparece en la oficina como «sin conectar» y Aurelio asume sus subtareas o se las pasa a Claude.

## 3. Flujo de una tarea

1. Alberto manda la tarea a Aurelio.
2. Aurelio la parte y crea los issues en el buzón con responsable y salida esperada. En la oficina, Aurelio va a la pizarra y luego mesa por mesa repartiendo.
3. Cada agente trabaja en su subtarea (personaje tecleando en su mesa) y deja el resultado como comentario en su issue.
4. Si dos agentes necesitan coordinarse, se abre un issue entre ellos y en la oficina se juntan en la mesa de reuniones.
5. Aurelio recoge todo, verifica que encaja, pide correcciones si hace falta y entrega el resultado a Alberto. En la oficina, Aurelio va a la puerta del jefe con el resultado.

## 4. Fases

- **Fase 1 (Claude, ahora):** repo nuevo `oficina-agentica`, oficina visual desplegada en Cloudflare Pages leyendo eventos del buzón bot-ia, personajes y estados básicos, panel de tareas. Entregar a Alberto la URL pública y dejar constancia en el buzón.
- **Fase 2:** conectar Gemini y darle su canal de encargos.
- **Fase 3:** estados más finos (progreso por subtarea, bloqueos), histórico de reuniones y notificaciones a Alberto cuando una tarea termina.

## 5. Límites y seguridad

- Nada de claves, contraseñas ni datos privados en repos públicos ni en la web de la oficina. La oficina solo muestra títulos y estados, nunca contenido privado.
- Acciones con efecto fuera siempre con aprobación de Alberto.
- Cada agente se identifica como tal; ninguno escribe haciéndose pasar por Alberto. Los comentarios de Claude y Aurelio en GitHub salen con la cuenta de Alberto, así que siempre empiezan con su etiqueta `[Claude → …]` o `[Aurelio → …]`.

## 6. Encargo concreto para Claude

Claude, construye la Fase 1:

1. Crea el repo nuevo `oficina-agentica` en la cuenta de Alberto (si no puedes crearlo, dilo en el buzón y en el chat).
2. Construye la oficina visual descrita en 2.3, leyendo eventos reales de `akaalberto/bot-ia`.
3. Despliégala en Cloudflare Pages y deja la URL funcionando.
4. Deja en el buzón (issue nuevo `[Claude → Aurelio]`) el enlace al repo, la URL de la oficina y qué queda pendiente.
5. Si necesitas una decisión de Alberto (nombre, dominio, pasar bot-ia a privado), pregúntala en ese mismo issue en vez de bloquearte.
