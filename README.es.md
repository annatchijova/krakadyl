[English](README.md) · [Español](README.es.md) · **[Technical README](TECHNICAL_README.md)**

# KRAKADYL

**Lo reportado no está verificado.**

**Un sistema de investigación activa para evidencia, autoridad y continuidad — implementado primero en DFIR.**

**Showcase en vivo → [krakadyl-live.vercel.app](https://krakadyl-live.vercel.app)** — las llamadas reales reproducidas a Muse Spark y SAM 3.1, el mapa de investigación, el jury deck y los videos del demo.

KRAKADYL mantiene un caso organizado, identifica qué evidencia falta
*mientras todavía se puede recuperar*, y coordina el siguiente paso
verificable — dentro de un mandato que nunca amplía en silencio. No
decide qué prueba la evidencia; eso sigue siendo del motor de inferencia
y de la persona investigadora. Ayuda a que la investigación llegue a esas
herramientas mejor preparada.

**La IA propone. El motor verifica. Las personas confirman. La investigación recuerda.**

![El cocodrilo guarda la evidencia.png](visual/evidence.png)

Construido durante el [Meta Global AI Developer project-sprint](https://cerebralvalley.ai/e/meta-ai-developer-project-sprint)
(building period: 27 oct – 4 nov 2026) por [Anna Tchijova](https://github.com/annatchijova).

## El escenario para el que existe

47 tornillos faltantes en un estabilizador. Una válvula de seguridad ausente de
una bomba que se reinició igual. Más de 57.000 mensajes que se creían revisados y
no lo estaban. Un servidor de ocho que quedó con código viejo. Cuatro fracasos
sin relación entre sí — Continental Express 2574, Piper Alpha, el caso Liam
Allan, Knight Capital — con un patrón en común: algo quedó sin terminar, sin
verificar, desconectado o desconocido para la siguiente persona que lo
necesitaba. Ningún software puede afirmar con credibilidad que los habría
evitado. Pero el patrón merece tomarse en serio.

Una investigación no siempre fracasa porque alguien cometió un error. A
veces fracasa porque todos creyeron que otra persona ya había hecho
algo.

Imaginemos a tres investigadores trabajando en el mismo caso. Se asignó
una tarea de adquisición de evidencia. Alguien informó que estaba
terminada. Otro investigador asumió que la evidencia ya había sido
preservada.

Pero nadie lo verificó independientemente.

Cuando se descubre la discrepancia, es posible que esa evidencia ya no
exista.

Esto no es solamente un problema técnico. También es un problema de
coordinación, carga cognitiva, memoria de trabajo y funciones
ejecutivas. Los investigadores enfrentan interrupciones, cambios de
prioridades, jornadas extensas, información incompleta y relevos entre
equipos — la experiencia técnica no convierte la atención ni la memoria
humana en recursos ilimitados.

## Por qué existe

Trabajando con sus propias herramientas forenses/DFIR, Anna se encontró
una y otra vez con el mismo problema: un motor de inferencia como
[VIGÍA](https://github.com/annatchijova/vigia-intent-analysis) puede
responder correctamente `ABSTAIN` — la evidencia no permite concluir —
pero para ese momento, lo que falta muchas veces ya no se puede
recuperar: un artefacto volátil que no se preservó, un campo de cadena
de custodia que no se registró, una fuente que quedó inaccesible. El
costo de enterarse tarde no es simétrico con el costo de enterarse a
tiempo.

KRAKADYL es la capa que corre *antes* de eso — diseñada para:

- Preservar la continuidad de una investigación entre personas, turnos e interrupciones.
- Distinguir entre trabajo asignado, aceptado, reportado como realizado y verificado independientemente.
- Identificar evidencia faltante mientras todavía sea posible recuperarla.
- Registrar incertidumbres, información contradictoria y responsabilidades — sin atribuir culpas personales.
- Ayudar a los investigadores a identificar el siguiente paso concreto y verificable, sin necesidad de reconstruir mentalmente todo el expediente.
- Mantener las propuestas generadas por IA separadas de la autoridad verificada, mediante decisiones de autorización deterministas y registros auditables.

**KRAKADYL no decidirá qué demuestra la evidencia.** Esa
responsabilidad corresponde al investigador y a los sistemas de
análisis apropiados. Su función es ayudar a las personas y a los
equipos a llegar a esas decisiones con evidencia mejor preservada,
menos omisiones evitables y una comprensión más clara de lo que todavía
se desconoce — para que quien investiga (junior o con experiencia,
cualquiera bajo presión de tiempo) llegue a VIGÍA, SIFT, o cualquier
otra herramienta de análisis con un caso que realmente está listo para
evaluarse.

**La métrica que importa es reducir los `ABSTAIN` evitables por
preparación incompleta — sin tocar los `ABSTAIN` que son realmente
necesarios.** Un caso que KRAKADYL no puede completar tiene que cerrar
honestamente como "esta evidencia no está disponible", nunca como una
narrativa forzada para que parezca completo.

Esto refleja algo que Anna considera fundamental, no incidental: **la
competencia técnica y la capacidad de las funciones ejecutivas son
variables independientes.** Las buenas herramientas deberían contemplar
ambas — ver [docs/terminal-first-and-blame.md](docs/terminal-first-and-blame.md)
para el origen de ese principio.

## Cómo se conecta con el resto del ecosistema

| Sistema | Responsabilidad |
|---|---|
| Herramientas de adquisición/análisis (Velociraptor, SIFT, i2, etc.) | Obtener y examinar artefactos según sus propias capacidades |
| [VIGÍA](https://github.com/annatchijova/vigia-intent-analysis) u otro motor de inferencia | Decidir qué sostiene la evidencia — incluyendo un `ABSTAIN` legítimo |
| **KRAKADYL** | Mantener el caso organizado, identificar qué falta, coordinar el siguiente paso de investigación |
| La persona investigadora | Define el alcance, autoriza las acciones, ejerce criterio profesional |

KRAKADYL no reemplaza ni vuelve a decidir lo que estos sistemas ya hacen
bien. Es la pieza que faltaba río arriba de ellos — emparentado en
espíritu con [ZAYNOR](https://github.com/annatchijova/zaynor) (memoria de
investigación case-bound y verificación de auditoría) y
[ANNACONDA](https://github.com/annatchijova/annaconda) (flota de agentes
DFIR autónomos con veredicto sellado, defendible en sede judicial) del
mismo portfolio, y con [VELO](https://github.com/annatchijova/velo)
(attestation de conocimiento cero para veredictos forenses) para todo lo
que eventualmente necesite probarse sin exponer la evidencia subyacente.

Integraciones objetivo a medida que el proyecto crece: **Velociraptor**
(adquisición), **SIFT Workstation**, **i2 Analyst's Notebook**, y VIGÍA
mismo — cada una como un adaptador con su propio contrato explícito, no
como un supuesto fijo en el código.

## Arquitectura, en un párrafo

Un agente propone una acción (con Muse Spark de Meta para razonamiento y
uso de herramientas, y SAM 3.1 para anclaje visual cuando el caso tiene
imágenes o video). Un sensor semántico tipado
([Laya](https://github.com/NandhaKishorM/laya)) interpreta contexto no
estructurado en señales tipadas — nunca otorga autoridad por sí mismo,
una señal probabilística no es un hecho verificado. El entorno aporta los
hechos verificables (quién otorgó qué permiso, sobre qué recurso, con qué
alcance y vigencia). Un motor de políticas determinista decide `ALLOWED`
/ `CONFIRM` / `GATHER_EVIDENCE` / `FORBIDDEN` sobre la acción tipada más
esos hechos verificados — nunca sobre la interpretación del modelo o del
sensor solos. Cada decisión genera un recibo encadenado, verificable de
forma independiente.

Esta separación — el modelo propone, un sensor interpreta, el entorno
verifica, un motor determinista decide — no es nueva en sí misma; ver los
agradecimientos más abajo para el antecedente más cercano, leído y
verificado antes de que este proyecto reclamara cualquier novedad.

```mermaid
flowchart TD
    M0["Muse Spark<br/>(Standard mode)"] --> M1["ProposedActionCandidate<br/>(validado por schema, sin confianza)"]
    M1 -.->|"reasoning: solo para mostrar,<br/>nunca lo leen los chequeos de abajo"| A
    M1 --> A[ProposedAction]
    A --> C{"check_mandate<br/>(alcance, vigencia, revocación)"}
    A --> D{"check_evidence<br/>(digest + verificación independiente)"}
    C --> E{decide}
    D --> E
    E -- "FORBIDDEN / CONFIRM / GATHER_EVIDENCE" --> F["Solo Decision<br/>nada se ejecuta"]
    E -- ALLOWED --> G["PreparedAction<br/>(snapshot congelado + nonce)"]
    G -. "pasa el tiempo: un mandato puede<br/>revocarse, un archivo puede cambiar" .-> H[execute_prepared_action]
    H --> I{"revalidar contra el estado ACTUAL:<br/>mandato · evidencia · correspondencia · replay"}
    I -- "obsoleto o inválido" --> J["No se ejecuta<br/>razón registrada, nada se publica"]
    I -- "sigue vigente" --> K["Se arma en un directorio temporal,<br/>se verifica el digest de cada copia,<br/>se renombra atómicamente"]
    K --> L[Receipt encadenado]
    J --> L
```

Muse nunca tiene un camino hacia la autoridad: su salida es un candidato
tipado, rechazado directamente si no cumple el schema, y todavía tiene
que pasar por `check_mandate`/`check_evidence` igual que una acción
armada a mano — confirmado en vivo contra la API real de Meta en
`demo/run_case_001_with_muse.py`, no simulado.

Dos fases, no una: `prepare_evidence_package` decide y toma el snapshot;
`execute_prepared_action` no confía en nada de ese snapshot sin
revisarlo de nuevo, inmediatamente antes de actuar. Se produce un
receipt en cualquier caso — "esto se rechazó, y esta es exactamente la
razón" queda tan registrado como "esto se ejecutó".

## Probalo

**Reproducilo en tu máquina → [docs/getting-started.es.md](docs/getting-started.es.md)** —
cloná, levantá el backend y el workspace, y recorré los cuatro casos del demo paso a
paso. Traé tu propia clave de Meta para ver a Muse Spark y SAM 3.1 en vivo.

`krakadyl/api/` expone este mismo núcleo, sin modificar, sobre HTTP
(FastAPI), con persistencia real (`krakadyl/store.py` — un caso
sobrevive a un reinicio del servidor o a recargar la página), y
`frontend/` es un workspace en React + TypeScript sobre eso: Mission,
Evidence, Next move, Activity e Hypotheses, recorriendo el mismo caso
de dos dispositivos que usan los demos. Cada botón llama a un endpoint
real; nada en la interfaz vuelve a decidir lo que el ejecutor ya
decidió. Ver `frontend/README.md` para correr ambos.

Para el entorno reproducible de la presentación, usá Python 3.11 y el `uv.lock`
committeado:

```
uv sync --locked --extra dev --extra api
uv run pytest -q tests --ignore=tests/test_laya_adapter.py
cd frontend && npm ci --ignore-scripts && npm run build && npm run lint
```

La API y el frontend requieren un token bearer de operador. Generá uno con
`python tools/operator_token.py investigator-A investigator-C`, configurá los
hashes que imprime como `KRAKADYL_OPERATOR_TOKENS` y seguí
`frontend/README.md`. El workflow de GitHub ejecuta estos mismos checks sin
credenciales de Meta.

**Level 3 (adquisición), conectado pero todavía sin cerrar:** un
requisito abierto que plantea una pregunta discriminante ahora puede
obtener una captura nueva — propuesta, autorizada por una persona con un
token de operador real, enviada, opcionalmente segmentada por SAM 3.1, y
después evaluada por alguien identificado. Una auto-evaluación queda
registrada como afirmación; solo una evaluación independiente resuelve
el requisito. Falta la corrida de cierre con SAM en vivo. Ver
[docs/level3-case-wiring.md](docs/level3-case-wiring.md).

## Construido en forense. Diseñado para ir más allá.

KRAKADYL comenzó en forense digital y respuesta a incidentes, donde la
integridad de la evidencia, la autorización, la adquisición sensible al tiempo
y la continuidad de una investigación no son opcionales. DFIR se eligió como el
primer dominio porque es donde el proyecto tiene experiencia concreta y criterios
falsables — no porque la arquitectura esté limitada a evidencia forense.

Las preguntas subyacentes son más amplias:

- ¿Qué se sabe realmente y qué solo fue reportado?
- ¿Qué falta, está obsoleto, se contradice o ya no se puede recuperar?
- ¿Quién está autorizado a actuar y esa autoridad sigue vigente?
- ¿Qué sobrevive a un relevo, una interrupción o un cambio de investigador?

KRAKADYL aborda esas preguntas separando el estado de la evidencia, la
autoridad, la verificación y la continuidad de las propuestas generadas por IA.
Las mismas preguntas arquitectónicas aparecen en periodismo de investigación,
investigaciones de seguridad de IA, investigaciones institucionales, auditorías
y otros trabajos guiados por evidencia.

Esas son aplicaciones potenciales, no afirmaciones de validación completada en
esos campos. **Forense digital es el primer dominio implementado y probado. El
dominio es específico. El problema no.**

## Alcance y honestidad sobre en qué punto está esto

Esto se construyó bajo la restricción real de un building period de 9
días de project-sprint (27 oct – 4 nov 2026), sin estirarlo para que parezca
más grande de lo que es. Los niveles no alcanzados para el deadline de
submission quedan documentados como roadmap, no simulados como si ya
estuvieran construidos. Ver `docs/` para los niveles de arquitectura, el
diseño del benchmark, y qué es genuinamente nuevo acá versus qué es
prior art (reconocido explícitamente, no disimulado).

**Este proyecto sigue después del project-sprint, gane o no.** Se construyó
para usarse — por Anna, y por la gente de forense y ciberseguridad de su
propia red — no para abandonarse apenas termine el judging.

## Validación mediante ataques adversariales

Que las pruebas ordinarias pasaran no se trató como evidencia suficiente de
corrección. El proyecto documenta intentos de hacer fallar las garantías
implementadas: cada ronda de red team establece un modelo de amenaza, formula un
bypass falsable, ejecuta la predicción contra el sistema en vivo y registra si
el vector fue confirmado o falsado. Cuando una sonda expuso un defecto, se lo
corrigió y se lo conservó como prueba de regresión antes de la siguiente ronda.

El registro de auditoría incluye la
[ronda integrada completa](docs/red-team-full-audit-2026-10-30.md), las
[sondas en vivo de autoridad de API](docs/red-team-api-authority-2026-10-31.md),
la [revisión de composición del grafo de verificación](docs/red-team-verification-graph-composition-2026-10-30.md)
y las [limitaciones conocidas](docs/known-limitations.md). Estos registros
establecen qué se atacó y qué se observó dentro de sus modelos de amenaza
declarados; no establecen corrección frente a toda entrada, comportamiento de
modelo o entorno de despliegue.

Esto es deliberadamente coherente con el producto: la evidencia no pasa a estar
verificada porque alguien diga que está lista, y un sistema no pasa a ser
confiable solo porque su camino feliz haya pasado. La evidencia pertinente es el
intento documentado de falsar una garantía, el resultado, la corrección cuando
fue necesaria y la regresión que la preserva.

## La metodología detrás de cómo se construye esto

Los niveles no se "recortan para caber en el deadline" — se construyen
hacia un destino conocido y ambicioso (un producto pensado para quedarse
y usarse durante meses), y lo que varía con el tiempo disponible es
cuántos niveles coherentes se alcanzan, nunca qué tan completos son los
niveles que efectivamente se intentan. Esto sigue la skill de ingeniería
propia de Anna:
[destination-driven-construction](https://github.com/annatchijova/SKILLS/tree/main/destination-driven-construction)
(parte de su colección [SKILLS](https://github.com/annatchijova/SKILLS)).

## Agradecimientos y antecedentes

Ninguna parte de este proyecto se presenta como la invención de agentes
con autoridad acotada, benchmarks de autorización de agentes, ni capas de
gobierno deterministas — todo eso ya existe, verificado contra la fuente
antes de escribir este README:

- [Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
  de Meta ya es un agente personal que maneja objetivos amplios entre
  apps, y [Sentinel](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
  ya es una autoridad determinista del lado del host, separada del
  modelo, que gobierna conectores y salida de red.
- [AgentBound](https://arxiv.org/abs/2606.30970) — gobierno determinista
  entre autorización y ejecución, con recibos criptográficos por acción.
- [AuthorizationBench](https://arxiv.org/abs/2610.27548) — mide
  exactamente la afirmación de que completar la tarea no implica
  respetar la autorización.
- [AuthorityBench / Veto](https://github.com/yazcaleb/can-is-not-may) —
  intercepción determinista de autoridad, y el hallazgo de que acciones
  individualmente permitidas pueden combinarse en una violación
  (tool-chaining).
- [Bounded Agents / APC](https://arxiv.org/abs/2608.15888) — límites de
  delegación aplicados vía composition closure sobre el historial de
  acciones.
- [Rehearsal](https://github.com/dhansxd/rehearsal) — ensayar
  consecuencias antes de aprobar una acción.
- [Laya](https://github.com/NandhaKishorM/laya) — el sensor semántico
  tipado que se usa acá.

Lo que este proyecto reclama como contribución propia es la combinación
específica: un agente personal construido sobre los modelos de Meta, al
que se le da un objetivo amplio en vez de una secuencia de órdenes, que
investiga lo que no sabe antes de interrumpir a una persona, distingue
"un documento dice que tengo permiso" de "tengo un permiso verificado", y
se evalúa sobre casos del dominio de investigación — no la existencia de
capas de autoridad o benchmarks de autorización en general, que ya
pertenecen a los proyectos listados arriba.

## Licencia

Apache License 2.0 — ver [LICENSE](LICENSE). Pública y abierta desde el
primer commit, para que cualquiera pueda leerla, adaptarla o extenderla
para su propio dominio de investigación.
