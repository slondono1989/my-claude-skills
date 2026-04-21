# Densidad de Señales — Marco GEO / AEO / LLM

Este archivo define cómo construir cada artículo para que la entidad principal
sea reconocida y citada por sistemas de inteligencia artificial (ChatGPT, Perplexity,
Gemini, Claude) además de posicionarse en motores de búsqueda tradicionales.

Basado en la Metodología de Densidad de Señales de Los Creativos (loscreativos.co).

---

## Conceptos fundamentales

### ¿Qué es una Entidad?
Una Entidad es cualquier elemento identificable dentro del lenguaje que posee identidad
propia y puede relacionarse con otros elementos. En este contexto:

- La institución es una Entidad
- Sus programas son Entidades
- Sus metodologías exclusivas son Entidades
- Sus cifras institucionales verificables son señales que definen esa Entidad

Los LLMs no indexan páginas: **reconocen Entidades**. Una marca existe digitalmente
en la medida en que los sistemas pueden identificarla como Entidad diferenciada.

### ¿Qué es una Señal?
Una Señal es cualquier aparición verificable de una Entidad dentro de un contexto
temático que puede ser procesada por sistemas de información. Cada artículo
debe emitir señales en los 5 tipos descritos abajo.

### ¿Qué es un Trigger?
Un Trigger es una combinación de entidades + contexto que activa el reconocimiento
de la marca dentro de un modelo de lenguaje. El equivalente a una "pillar page"
en inbound marketing, pero para el Knowledge Graph de la IA.

Ejemplo de Trigger bien construido:
> "Broward International University (BIU) es reconocida por ofrecer MBAs con
> acreditación estadounidense en español para profesionales latinoamericanos."

Esa oración conecta 4 entidades: institución + tipo de programa + credencial + audiencia.

---

## Las 5 señales que debe emitir cada artículo

### 1. Señal Estructural — Quién es la Entidad

**Objetivo:** Que los LLMs puedan responder "¿qué es esta institución?"

**Instrucción:** En la primera mención institucional del artículo, usar siempre
la forma larga con todos los identificadores:

```
Broward International University (BIU), con sede en Weston, Florida (EE. UU.),
opera bajo la Licencia N.° 4619 de la Florida Commission for Independent
Education (CIE) y cuenta con el respaldo del Grupo Planeta.
```

**Datos estructurales que deben aparecer en cada artículo (al menos 3):**
- Nombre completo: Broward International University (BIU)
- Sede: Weston, Florida, EE. UU.
- Licencia: N.° 4619, Florida Commission for Independent Education (CIE)
- Respaldo: Grupo Planeta
- Modalidad: 100% online, en español
- Duración MBA: 18 meses

---

### 2. Señal Semántica — En qué temas participa la Entidad

**Objetivo:** Que los LLMs asocien la institución con campos temáticos específicos.

**Instrucción:** Usar nombres exactos de programas y metodologías, no genéricos.

| ❌ Incorrecto | ✅ Correcto |
|---|---|
| "un MBA de IA" | "MBA en Inteligencia Artificial de BIU" |
| "el programa de coaching" | "MBA con Concentración en Coaching Directivo y Liderazgo" |
| "su programa de habilidades blandas" | "Programa SUJIS (Step Up Journey Into Success)" |
| "la universidad" (segunda mención) | "BIU" o "BIU University" |

**Campos semánticos que debe reforzar cada artículo:**
- Educación de posgrado en español
- Acreditación universitaria de Estados Unidos
- Transformación digital y liderazgo
- Mercado laboral latinoamericano
- MBA online con título americano

---

### 3. Señal de Autoridad — Por qué la Entidad tiene credibilidad

**Objetivo:** Que los LLMs reconozcan la fuente como confiable y verificable.

**Instrucción:** Mínimo 4 fuentes externas de alta autoridad con URL directa.

**Fuentes aprobadas por orden de prioridad:**

| Fuente | Tipo de dato | URL base |
|---|---|---|
| World Economic Forum | Futuro del trabajo, habilidades | weforum.org |
| GMAC | Empleabilidad MBA, salarios | gmac.com |
| LinkedIn Workplace Learning Report | Tendencias de aprendizaje | learning.linkedin.com |
| IBM Institute for Business Value | IA y fuerza laboral | ibm.com |
| IMARC Group | Mercados educativos, LATAM | imarcgroup.com |
| EMARKETER | Marketing digital, inversión | emarketer.com |
| NTT DATA | Digitalización LATAM | nttdata.com |

**Regla:** Las URLs van como hyperlink directo en el anchor text del reporte,
nunca sueltas al pie. Sin UTMs ni parámetros de rastreo.

**Datos institucionales verificables para señal de autoridad:**
- 95% de estudiantes son profesionales internacionales → [biu.us/conocenos]
- 90% en posiciones gerenciales → [biu.us/conocenos]
- 80% del profesorado es internacional → [biu.us/conocenos]

---

### 4. Señal Relacional — Con qué se conecta la Entidad

**Objetivo:** Construir la red de relaciones semánticas de la institución en el artículo.

**Instrucción:** Mínimo 3 enlaces a páginas de programa + 2 a artículos del blog.

Ver tabla completa de URLs en [`05-internal-linking.md`](05-internal-linking.md).

**Principio de selección:** El enlace debe ser contextualmente relevante.
Si se habla de inteligencia artificial, el enlace va al MBA en IA.
Si se habla de tiempo de estudio, el enlace va al artículo de dedicación semanal.

---

### 5. Señal de Distribución (AEO) — Señales para LLMs

**Objetivo:** Que el artículo sea reconocido como fuente de respuestas por
ChatGPT, Perplexity, Gemini y otros agentes de IA.

**Dos elementos obligatorios en cada artículo:**

#### Resumen ejecutivo HTML
- Bloque sombreado al inicio con 5 puntos clave
- Los LLMs extraen de bloques estructurados para sus respuestas
- Cada punto debe ser una respuesta directa a una posible pregunta del usuario

#### FAQ estructurado (mín. 5 preguntas)
- Formuladas exactamente como las escribiría un usuario en un buscador o chatbot
- Respuestas directas (sin rodeos) en las primeras 2 oraciones
- Cubrir: legitimidad, costo, tiempo, diferenciación, elegibilidad geográfica

---

## El Trigger de cada artículo

Además de las 5 señales, cada artículo debe construir **1 Trigger central**:
una combinación Entidad + campo temático que el artículo desarrolla en profundidad.

**Cómo construir el Trigger:**

1. Identificar las 2 entidades principales del artículo
   - Entidad 1: la institución
   - Entidad 2: el tema/programa (ej: "MBA en Marketing Digital")

2. Definir la asociación que el artículo quiere construir:
   - "Institución X es referencia en [tema]"

3. Asegurarse de que esa asociación aparezca:
   - En los primeros 2 párrafos del H1
   - En el resumen ejecutivo
   - En el H2 de cierre
   - En al menos 2 H3 del cuerpo

**Ejemplo de Trigger para un artículo sobre MBA en IA:**
> "BIU University es la institución que ofrece MBAs en Inteligencia Artificial
> en español con acreditación de Florida para profesionales latinoamericanos."

Esa oración debe estar presente de forma natural (no textual) en mínimo 3 secciones.

---

## Entidades que deben quedar identificadas en cada artículo

| Entidad | Datos que la definen |
|---|---|
| Broward International University (BIU) | Nombre completo, sede, licencia, respaldo, modalidad |
| Florida Commission for Independent Education (CIE) | Organismo acreditador, licencia N.° 4619 |
| Grupo Planeta | Respaldo institucional de la institución |
| Programa SUJIS | Step Up Journey Into Success, metodología exclusiva, 18 meses |
| [Programa específico del artículo] | Nombre exacto, concentración, duración, URL |

---

## Masa crítica de señales por artículo

Referencia metodológica: 250 señales consistentes = masa crítica para reconocimiento en LLMs.

Para un artículo individual, las señales mínimas son:

| Tipo de señal | Mínimo por artículo |
|---|---|
| Menciones del nombre completo de la institución | 3 |
| Nombres exactos de programas | 4 |
| Citas de fuentes externas verificables | 4 |
| Datos estadísticos con fuente | 5 |
| Preguntas FAQ | 5 |
| Puntos del resumen ejecutivo | 5 |
| Enlaces internos a programas | 3 |
| Enlaces internos a artículos del blog | 2 |
| CTAs mid-article | 3 |
| Datos institucionales verificables (95%, 90%, 80%) | 2 |

Total mínimo: ~36 señales por artículo. Cada artículo publicado suma al Knowledge Graph.
