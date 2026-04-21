# Estándares SEO Técnico

## Metadatos

### Metatítulo
- Máximo **60 caracteres** (contar exacto, reportar en el formato: `Metatítulo (N chars):`)
- Debe incluir la keyword principal
- Puede incluir el año si el tema es de tendencia (2026)
- No usar punto final
- Ejemplo aprobado: `Mejor MBA online en español: 7 factores clave 2026` (56 chars)

### Metadescripción
- Máximo **155 caracteres** (contar exacto, reportar en el formato: `Metadescripción (N chars):`)
- Tono aspiracional: hablar de beneficio para el lector
- No mencionar precio ni costos
- Incluir un verbo de acción: "Descubre", "Compara", "Aprende"
- Ejemplo aprobado: `Descubre los 7 criterios para elegir el mejor MBA online. Acreditación EE.UU., flexibilidad y retorno real. Compara y decide con datos verificados.` (153 chars)

### URL optimizada
- Sin artículos: `el`, `la`, `un`, `una`, `de`, `los`, `las`
- Sin acentos ni caracteres especiales
- Sin guiones bajos, usar solo guiones `-`
- Todo en minúsculas
- Ejemplo: `/7-factores-para-elegir-mejor-mba-online-espanol/`

### Línea de validación (incluir siempre tras los metadatos)
```
✓ Metatítulo: N chars (máx. 60) · ✓ Metadescripción: N chars (máx. 155) · URL sin artículos
```

---

## Estructura de Headings

### H1
- Único en todo el artículo
- Comienza con verbo CTA: `Descubre`, `Aprende`, `Conoce`, `Entiende`, `Domina`
- Incluye la keyword principal
- Puede incluir el año

### H2
- Secciones principales del artículo
- En negrita en el documento
- Formato en el texto de entrega: `## **H2: [título]**`

### H3
- Subsecciones dentro de un H2
- En negrita en el documento
- Formato: `### **H3: [título]**`

### H4
- Detalles o criterios dentro de un H3
- En negrita en el documento
- Formato: `#### **H4: [título]**`
- Usar frecuentemente como preguntas reales de búsqueda para señales AEO

---

## Resumen Ejecutivo HTML

Ubicación: al inicio del artículo, antes del H1.

Formato estándar (bloque sombreado estilo HubSpot):

```
**Lo que debes saber de este artículo**

[Dato de impacto en 1-2 líneas que contextualiza el tema]

* **[Concepto clave 1]:** [beneficio o dato concreto]
* **[Concepto clave 2]:** [beneficio o dato concreto]
* **[Concepto clave 3]:** [beneficio o dato concreto]
* **[Concepto clave 4]:** [beneficio o dato concreto]
* **[Concepto clave 5]:** [beneficio o dato concreto]

**Tiempo de lectura estimado: N minutos**
```

Reglas:
- Exactamente 5 puntos clave
- Cada punto en negrita + dos puntos + beneficio concreto
- El dato de apertura debe ser estadístico y de fuente verificable
- Calcular tiempo de lectura: ~200 palabras por minuto

---

## Párrafos y Texto

- Máximo **5-6 líneas por párrafo** (para responsive mobile)
- Sin guiones largos `—`, reemplazar con `,` `:` `;` `.`
- Sin muletillas de IA:
  - ✗ "nunca ha sido tan fácil"
  - ✗ "no solo...sino también"
  - ✗ "especialmente en el contexto actual"
  - ✗ "es importante destacar que"
  - ✗ "en el mundo actual"
  - ✗ "el problema es..."
  - ✗ "en conclusión"
- Sin adverbios innecesarios: "realmente", "verdaderamente", "absolutamente"

---

## Listas

- **Listas numeradas:** cuando el texto anuncia explícitamente "N razones / pasos / factores / criterios"
  - Ejemplo: "Los 7 factores..." → lista numerada del 1 al 7
- **Listas de bullets:** para enumeraciones sin orden jerárquico
- Nunca mezclar en la misma sección sin razón

---

## Enlazado interno

Ver archivo completo: [`05-internal-linking.md`](05-internal-linking.md)

Resumen de reglas:
- Mínimo **3 enlaces a páginas de programa**
- Mínimo **2 enlaces a artículos del blog**
- Máximo **1 enlace por párrafo**
- Anchor text descriptivo, nunca "haz click aquí" o "ver más"
- No repetir la misma URL dos veces en el mismo artículo
- Las citas de fuentes externas van como URL directa en el anchor text, no sueltas al pie

---

## FAQ

- Mínimo **5 preguntas** (señales AEO/LLM)
- Los H4 de FAQ deben formularse como preguntas reales que haría un buscador o usuario
- Las respuestas deben ser concretas, entre 2-5 oraciones
- Incluir al menos 1 enlace interno dentro del FAQ

---

## CTAs dentro del artículo

- Mínimo **3 CTAs mid-article** distribuidos a lo largo del cuerpo
- 1 CTA de cierre en el H2 final
- Formato de CTA mid-article:
  ```
  **→ [Acción]: [texto del enlace]**
  [Descriptor breve en cursiva o texto secundario]
  ```
- El CTA final incluye siempre teléfono y mención a sesión informativa gratuita

---

## Bloque de Referencias

Al final del artículo, H2: `## **H2: Referencias**`

Formato de cada referencia:
```
**[N] Organización ·** Título del reporte o artículo · URL completa
```

Ejemplo:
```
**[1] World Economic Forum ·** Future of Jobs Report 2025 · https://www.weforum.org/publications/the-future-of-jobs-report-2025/
```

Reglas:
- Mínimo 4 referencias externas verificables
- URLs directas, sin UTMs ni parámetros de rastreo
- Incluir siempre al menos 1 referencia de la institución (página de conócenos o programas)
- Ordenar numéricamente según orden de aparición en el texto
