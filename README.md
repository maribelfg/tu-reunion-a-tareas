# De la reunión a tareas

Pasas a tu asistente la transcripción o las notas de una reunión y te devuelve un resumen con las decisiones, las
tareas con su responsable y su fecha, **lo que no se dijo** (decisiones sin cerrar, tareas sin dueño, preguntas sin
respuesta) y un mensaje de seguimiento listo para mandar. Las tareas, también en un CSV para importarlas en tu
gestor.

Es el **día 10 del calendario de adviento de [Cardan School](https://www.cardanschool.com/adviento?utm_source=tu-reunion-a-tareas&utm_medium=readme&utm_campaign=adviento-2026)**.

## Cómo se usa

Pega esto en tu asistente (Claude, ChatGPT, Claude Code, Codex…):

> Pasa mi reunión a tareas siguiendo github.com/CardanSchool/tu-reunion-a-tareas

Te pide la transcripción (pegada o en un archivo) y la fecha de la reunión. Cada decisión y cada tarea lleva la
frase de la que sale: no se inventa responsables ni fechas. Si tu asistente tiene acceso a tu gestor de tareas, te
ofrece crearlas allí, y solo lo hace cuando le dices que sí.

Para ver cómo queda, mira el [ejemplo](ejemplo/reunion.md) (ficticio), que sale de [esta
transcripción](ejemplo/transcripcion.txt).

## Qué hay

| Archivo | Qué es |
|---|---|
| `AGENTS.md` | Las instrucciones que sigue tu asistente |
| `plantilla/reunion.md` | Los apartados del resumen, en su orden |
| `plantilla/tareas.csv` | Las columnas del CSV de tareas |
| `ejemplo/` | Una transcripción inventada y lo que sale de ella |
| `test/` | Los tests: `npm test`, sin dependencias (Node 18 o superior) |

## Tus datos

La transcripción pasa por la conversación con tu asistente y lleva lo que dijeron otras personas: mira si tu empresa
lo permite y, si dudas, quita nombres de clientes y datos personales antes de pegarla. Tu asistente solo lee o
escribe en tus herramientas con tu permiso.

## Mejóralo tú

Es de código abierto. Pega en tu asistente «Quiero proponer una mejora a De la reunión a tareas» y te ayuda a
preparar el *pull request* paso a paso, sin enviar nada sin tu OK. Ideas: el formato de CSV de tu gestor, otros
tipos de reunión (entrevistas con clientes, retros), una versión en inglés. Lo que se acepta, en
[`CONTRIBUTING.md`](CONTRIBUTING.md).

Licencia MIT.
