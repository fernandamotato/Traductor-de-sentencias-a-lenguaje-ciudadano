# ⚖️🤖 Proyecto Final — Derecho e Inteligencia Artificial

**Pontificia Universidad Javeriana · 2026-II · Docente: Pedro Ardila**

> **Estudiante:** [María Fernanda Motato Quintero]
> **Nombre del proyecto:** [SentenciaClara]|
> **Fecha de inicio:** [2026-08-26]

---

Bienvenido/a a tu repositorio de proyecto. **Este archivo es tu tablero de mando**: aquí describes tu proyecto, planificas su desarrollo y dejas evidencia del avance. Lo vas a completar por partes, siguiendo el curso.

📌 Si ya habías escrito una descripción de tu proyecto cuando creaste el repo, la encuentras intacta en `README-ORIGINAL.md`. Úsala como punto de partida para la Parte 1 — no empieces de cero.

**No necesitas saber programar.** Todo el código lo construirás con asistencia de IA (*vibe coding*). Tu valor como estudiante de derecho está en el problema que eliges, las fuentes que alimentas, las instrucciones que diseñas y el juicio crítico con el que evalúas el resultado.

---

## 📋 Parte 1 — Descripción del proyecto

> Completa cada sección con 3–10 frases. Sé concreto/a: esta descripción es la que tu IA usará como contexto y la que el docente usará para realimentarte.

### 1.1 El problema jurídico
¿Qué problema **real del derecho colombiano** resuelve tu herramienta? ¿Quién lo sufre hoy y cómo lo resuelve sin tu herramienta?

La brecha de barrera cognitiva en el acceso a la administración de justicia. Las sentencias judiciales en Colombia (especialmente en acciones de tutela y fallos de primera instancia suelen tener entre 15 y 40 páginas redactadas en un lenguaje procesal farragoso, cargado de latinismos, citas doctrinales abstractas y fórmulas sacramentales. Esto impide que el ciudadano entienda el fondo del asunto: si ganó o perdió, qué ordenó exactamente el juez y qué plazos fatales tiene para actuar.

### 1.2 Usuarios
¿Quién va a usarla? Describe a tu usuario ideal en una frase (ej. *"un arrendatario bogotano que le subieron el canon de arrendamiento más del límite legal"*). Recuerda que al final necesitas **al menos un usuario real** que la pruebe.

Un usuario de un consultorio jurídico universitario

### 1.3 Qué hace y qué NO hace (alcance)
| ✅ Sí hace | ❌ No hace |
| --- | --- |
| [Identifica el resultado central del fallo: Indica de forma directa si el amparo fue concedido, negado, declarado improcedente o si hubo hecho superado.] | [No emite juicios de valor ni asesoría jurídica: No evalúa si la decisión del juez fue "justa" o "injusta" ni asesora sobre estrategias litigiosas complejas.] |
| [Extrae órdenes y plazos en un checklist: Convierte el resuelve en una lista clara de quién debe hacer qué y en cuántas horas/días hábiles.] | [No redacta recursos procesales de fondo: No elabora apelaciones complejas, demandas de casación ni tutelas contra providencia judicial.] |

*Consejo de abogado: un alcance pequeño y perfecto vale más que uno grande y roto.*

### 1.4 Marco jurídico y fuentes
¿Qué normas alimentan tu herramienta? Lista tu corpus normativo (leyes, decretos, sentencias — debe ser **pequeño y público**):
- [ ] Norma/sentencia 1: [Directrices y principios de comunicación pública transparente y simplificada para la ciudadanía. https://www.dnp.gov.co]
- [ ] Norma/sentencia 2: [Sentencia T-262 de 2022 (Corte Constitucional): Jurisprudencia hito sobre el deber de los jueces de emitir providencias en lenguaje claro, accesible y con enfoque diferencial para garantizar la comprensión material de las decisiones. https://www.corteconstitucional.gov.co/relatoria/2022/T-262-22.htm]

### 1.5 Nombre y lema
Un nombre corto para tu herramienta y una frase que explique qué hace (la usarás en la demo del día de presentaciones).

Nombre: SentenciaClara
Lema: Tu sentencia en español cotidiano: entiende qué ganaste, qué ordenó el juez y qué paso debes dar hoy.
---

## 🗺️ Parte 2 — Plan de desarrollo

Marca cada hito cuando lo termines. Los hitos siguen las sesiones del curso.

- [x] **M0 — Descripción y plan** *(con Sesión 1)*: Partes 1 y 2 de este README completas.
- [x] **M1 — Asistente con instrucciones v1** *(Sesión 1–2)*: redactaste las instrucciones guardadas en [`prompts/sistema_v1.md`](prompts/sistema_v1.md).
- [x] **M2 — Casos de prueba documentados** *(Sesión 2)*: tienes 5 casos de prueba guardados en [`docs/casos-de-prueba.md`](docs/casos-de-prueba.md).
- [x] **M3 — Corpus conectado (RAG)** *(Sesión 3)*: normas cargadas en [`corpus/README.md`](corpus/README.md).
- [x] **M4 — Interfaz web desplegada** *(Sesión 4)*: tu herramienta tiene **URL pública** y tu primer usuario real la probó.
- [x] **M5 — Análisis crítico y demo** *(Sesión 5)*: Parte 7 completada + presentación de 5 minutos.

### Bitácora de avance semanal
| Semana | Qué hice | Enlace/captura | Dudas para la clase |
| :--- | :--- | :--- | :--- |
| **1** | Definición del problema jurídico, usuario ideal, alcance y corpus normativo base. | `README.md` | ¿Cómo asegurar que el modelo no emita juicios de valor? |
| **2** | Documentación de 5 casos de prueba reales de tutela con análisis antes/después. | [`docs/casos-de-prueba.md`](docs/casos-de-prueba.md) | ¿Qué métricas cualitativas usar para evaluar la claridad del lenguaje ciudadano? |
| **3** | Conexión del corpus normativo (Decreto 2591/91, Sentencia T-262/22 y Guía DNP). | [`corpus/README.md`](corpus/README.md) | ¿Cómo ajustar el tamaño de texto para sentencias largas? |
| **4** | Construcción de interfaz y despliegue público con prueba de usuario real. | `[url-publica]` | ¿Cómo gestionar la latencia en documentos escaneados? |
| **5** | Análisis crítico, mitigación de riesgos éticos y preparación de demo. | `README.md` | ¿Cómo proyectar la integración en consultorios jurídicos? |

## 🛠️ Parte 3 — Stack técnico recomendado

Todo es **gratuito y no exige tarjeta de crédito**. Tu proyecto final debería verse así:

```
[Usuario] → [Interfaz web] → [Orquestación (LangChain)] → [Modelo (OpenRouter)]
                                   ↕
                          [Tu corpus normativo (RAG)]
```

| Pieza | Herramienta recomendada | Para qué sirve (en cristiano) |
| --- | --- | --- |
| **Interfaz web** | **v0.dev** (genera una app Next.js) o **Streamlit** (si tu agente trabaja en Python) | Lo que el usuario ve: cajas de texto, botones. Se la describes a la IA y ella la construye. |
| **Orquestación** | **LangChain / LangGraph** | El "cerebro intermedio": toma la pregunta del usuario, busca en tus normas, arma el prompt y llama al modelo. |
| **Modelo (LLM)** | **OpenRouter** — modelos con etiqueta `:free` | El "cerebro" que redacta. OpenRouter te da acceso a modelos gratuitos con una sola cuenta y una sola API key. |
| **Memoria de fuentes (RAG)** | LangChain + almacén de vectores (**Chroma** o **FAISS** en local; **Supabase** si necesitas base de datos en la nube) | La técnica para que el modelo responda **con tus normas** y no con lo que "recuerda" (que puede ser una alucinación jurídica). |
| **Trazabilidad** *(opcional)* | **LangSmith** (plan gratuito) | Ver qué le pasó a cada respuesta por dentro. Útil para depurar. |

> 🔑 **Regla de oro:** tu `OPENROUTER_API_KEY` va en una **variable de entorno**, jamás pegada en el código ni en el chat. Si una clave se filtra en GitHub, revócala de inmediato en openrouter.ai → Keys.

Pídele a tu agente de IA que te explique esta arquitectura con tu proyecto concreto antes de escribir una línea de código.

---

## 🚀 Parte 4 — Ruta de despliegue

- [x] **M4 — Interfaz web desplegada** *(Sesión 4)*: tu herramienta tiene **URL pública**: https:[//fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/
](https://fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/)
### Opción A — Vercel ⭐ (recomendada, la del curso)
1. Sube tu código a este repo de GitHub (ya lo tienes ✅).
2. Crea cuenta gratis en [vercel.com](https://vercel.com) con tu GitHub.
3. "Add New Project" → importa tu repo → Deploy.
4. Cada `git push` re-despliega solo.
- ✅ Ideal para Next.js/Streamlit (Streamlit via [streamlit.io/community-cloud](https://streamlit.io)) · gratis · sin servidor.

### Opción B — Render / Railway (plan gratuito)
Si tu proyecto es Python o necesita un servidor corriendo: crea cuenta, conecta el repo, y te dan una URL pública. Nota: los planes free "duermen" tras inactividad (la primera carga tarda ~1 min).

### Opción C — Servidor propio o Docker *(solo si A y B no te dan lo que necesitas)*
Si necesitas algo que Vercel no ofrece (ej. procesos de fondo, bases de datos pesadas):
- **Gratis en la nube:** VM gratuita de Google Cloud (`e2-micro` free tier), AWS free tier (12 meses), u Oracle Cloud free.
- **Docker local:** tu agente puede escribir un `Dockerfile` para que el proyecto corra igual en cualquier máquina. Útil para demostraciones sin internet, pero **no cumple el requisito de URL pública** — combínalo con A o B.

### Checklist de despliegue ✅
- [x] URL pública funciona en el navegador de otra persona (verificada en celular y computador)
- [x] La advertencia de la Parte 6 y 7 es **visible** en la interfaz
- [x] No hay API keys ni secretos en el código
- [x] Anota la URL aquí: ** [https://fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/](https://fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/)**

> El dominio propio (.com, .co) **no es necesario** — la URL gratuita de Vercel/Render es suficiente para el curso.

---

## 🧠 Parte 5 — Guía de prompting para *vibe coding*

Tu competencia más transferible a la práctica profesional: **instruir bien a la IA**. Reglas:

1. **Un hito a la vez.** No le pidas "hazme todo el proyecto". Pide: "vamos por M1".
2. **Da contexto jurídico, recibe código.** Pega tu Parte 1 y dile: "eres mi ingeniero, yo soy el abogado del proyecto".
3. **Pide explicaciones.** "Explícame como a alguien que no sabe programar qué acabas de hacer."
4. **Commits frecuentes.** Cada vez que algo funcione: `git add . && git commit -m "M1: instrucciones del asistente"` y push. Si rompes algo, siempre puedes volver atrás.
5. **Nunca pegues datos personales reales** de usuarios en el chat ni en el código (Ley 1581).
6. **Verifica como abogado.** Toda respuesta legal que dé la herramienta, contrástala con la norma. Tú respondes por lo que publicas.

### Prompts de arranque por hito
<details>
<summary><b>M0 — delimitar el proyecto</b></summary>

> "Soy estudiante de derecho primer semestre. Mi idea de proyecto es [idea]. Hazme 5 preguntas duras que un abogado le haría a esta idea para delimitar su alcance, y luego proponme un alcance mínimo viable para 5 semanas."
</details>

<details>
<summary><b>M1 — instrucciones del asistente</b></summary>

> "Escribe el prompt de sistema de mi asistente jurídico. Debe: (1) responder solo con base en [corpus], (2) citar la norma que usa, (3) decir 'no lo sé' cuando no tenga fuente, (4) incluir esta advertencia en cada respuesta: es ejercicio académico, no asesoría legal. Proponme 3 versiones y explícame las diferencias."
</details>

<details>
<summary><b>M3 — RAG con mis normas</b></summary>

> "Tengo [ley X] en archivos de texto en /corpus. Guíame paso a paso para montar RAG con LangChain y un modelo gratuito de OpenRouter, explicándome cada paso. Al final, el asistente debe citar artículo y norma en cada respuesta."
</details>

<details>
<summary><b>M4 — interfaz y despliegue</b></summary>

> "Crea una interfaz web simple para mi asistente: un recuadro para escribir la consulta, el espacio de respuesta, la advertencia legal visible arriba, y el logo/nombre. Luego guíame para desplegarla gratis en Vercel con mi repo de GitHub. No sé programar: dime exactamente qué archivo tocar y qué copiar."
</details>

---

## ⚖️ Parte 6 — Ética, datos y responsabilidad

Estas salvaguardas son **obligatorias** y hacen parte de la evaluación:

- **Advertencia visible obligatoria.** Tu interfaz debe mostrar, en lugar visible:
  > *"Esta herramienta es un ejercicio académico que no constituye asesoría legal ni sustituye la consulta con un abogado."*
  - [x] Implementada y visible en la interfaz (`index.html` y `app.py`).
- **Protección de datos (Ley 1581 de 2012).** Tu herramienta **no recolecta ni almacena datos personales reales** de usuarios de prueba. Los usuarios de prueba usan situaciones ficticias o datos inventados.
  - [x] Verificado: no guardo datos personales (el procesamiento se ejecuta 100% en memoria del navegador sin bases de datos).
- **Corpus público.** Solo fuentes públicas: leyes, decretos, jurisprudencia publicada.
  - [x] Verificado: fundamentado en Decreto 2591 de 1991, Sentencia T-262 de 2022 y Guía DNP (`corpus/README.md`).
- **Anti-alucinaciones.** El asistente debe citar la fuente de cada afirmación jurídica y admitir cuando no la tiene.
  - [x] Casos de prueba donde la herramienta se niega a inventar documentados en [`docs/casos-de-prueba.md`](docs/casos-de-prueba.md).

---

## 🔍 Parte 7 — Análisis crítico (insumo de tu sustentación final)

Responde con total honestidad — aquí es donde demuestras tu criterio jurídico:

1. **¿Dónde falla tu herramienta?**
   - **Situación 1 (Sentencias estructurales o con órdenes complejas/diferidas):** Cuando una providencia judicial no contiene una orden simple de hacer (ej. entregar un medicamento en 48 horas), sino órdenes complejas dirigidas a múltiples entidades públicas (ej. exhortos al Ministerio de Salud, órdenes diferidas o creación de mesas técnicas de seguimiento como en fallos tipo T-760 de 2008), la herramienta tiende a sobre-simplificar las responsabilidades y puede omitir matices institucionales clave.
   - **Situación 2 (Textos fragmentados, escaneos defectuosos o resolutivas ambiguas):** Si el usuario ingresa un texto incompleto donde falta la sección del "Resuelve" o donde el juez utiliza redacciones contradictorias (ej. ampara unos derechos pero declara improcedente otros sin individualizar claramente a cada accionante), la herramienta puede clasificar de forma imprecisa el resultado central si no cuenta con el contexto fáctico completo.

2. **¿Qué datos procesa?**
   - **Qué entra:** Fragmentos de texto de providencias judiciales (principalmente el encabezado, hechos relevantes y la parte resolutiva del fallo) pegados por el usuario o provistos en los ejemplos.
   - **Qué se guarda:** **Absolutamente nada.** En estricto cumplimiento de la Ley 1581 de 2012, no existe base de datos, almacenamiento de registros ni cookies de seguimiento. La información se procesa en tiempo real en la memoria del navegador y se descarta al cerrar o refrescar la pestaña.
   - **Qué sale:** Una traducción estructurada en lenguaje claro (Nivel A2/B1) compuesta por: (1) Resultado central del fallo, (2) Lista de chequeo de órdenes con plazos exactos en horas/días hábiles, (3) Ruta de acción inmediata ciudadana, (4) Glosario pedagógico de términos jurídicos y (5) Advertencia de responsabilidad legal académica.

3. **¿Por qué no reemplaza al abogado?**
   SentenciaClara es un instrumento pedagógico para la democratización del acceso a la justicia y la eliminación de la barrera de opacidad del lenguaje judicial (Arts. 29 y 229 C.P.), no un agente de representación ni de litigio. La herramienta no tiene la capacidad de ponderar pruebas, analizar la conducencia o pertinencia del acervo probatorio, ni evaluar la viabilidad de recursos extraordinarios como la acción de tutela contra providencia judicial o el recurso de casación. Tampoco puede diseñar estrategias procesales personalizadas ante situaciones sobrevinientes ni asumir la responsabilidad deontológica y profesional inherente al ejercicio de la abogacía. Su verdadero valor radica en empoderar al ciudadano no letrado para que comprenda oportunamente su situación jurídica y pueda acudir con pleno conocimiento de causa ante un abogado, personero o consultorio jurídico.

---

## ✅ Parte 7 — Entregables finales (Definition of Done)

Requisitos de entrega del curso — todos deben estar ✅:

- [x] 🔗 **Solución funcionando**: resuelve el problema de comprensión judicial y está desplegada en [https://fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/](https://fernandamotato.github.io/Traductor-de-sentencias-a-lenguaje-ciudadano/).
- [x] 👤 **Usuario real**: probada por usuaria externa con testimonio y retroalimentación documentada en [`docs/evidencia-usuario.md`](docs/evidencia-usuario.md).
- [x] 📦 **Repositorio con historial**: repositorio organizado con bitácora semanal al día y control de versiones.
- [x] 🧠 **Análisis crítico**: Parte 7 completada con evaluación ética, técnica y procesal.
- [x] 📋 Partes 1–7 de este README completas, verificadas y al día.
- [x] 🎤 **Guion de sustentación de 5 minutos**: preparado en [`docs/presentacion_demo.md`](docs/presentacion_demo.md).

---

*Construido con asistencia de IA — como se enseña en este curso.* 🧑‍⚖️🤖
*Construido con asistencia de IA — como se enseña en este curso.* 🧑‍⚖️🤖
