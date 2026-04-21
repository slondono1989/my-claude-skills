---
name: content-writer
description: >
  Redacta artículos de blog SEO completos listos para publicar. Úsalo cuando el usuario
  pida escribir, redactar, crear o generar un artículo de blog, o cuando mencione una
  keyword, un tema de posgrado, MBA, maestría, doctorado o programa educativo que necesite
  desarrollar en contenido. Produce el artículo completo con metadatos, estructura H1-H4,
  resumen ejecutivo HTML, investigación de fuentes, FAQ, enlazado interno, checklist de
  calidad y Google Doc final listo para revisión editorial.
argument-hint: "[keyword-principal] [tema-del-artículo]"
disable-model-invocation: true
allowed-tools: web_search web_fetch
---

# Content Writer — Redactor de Artículos SEO

Antes de escribir cualquier contenido, lee los siguientes archivos de referencia en este orden:

1. [`references/02-seo-standards.md`](references/02-seo-standards.md) — reglas técnicas SEO (leer completo)
2. [`references/01-tone-guide.md`](references/01-tone-guide.md) — voz, tono y vocabulario de marca (leer completo)
3. [`references/04-density-signals-geo.md`](references/04-density-signals-geo.md) — metodología GEO/AEO/señales (leer completo)
4. [`references/03-seo-writer.md`](references/03-seo-writer.md) — instrucciones de redacción SEO (leer completo)
5. [`references/05-internal-linking.md`](references/05-internal-linking.md) — consultar al construir el artículo
6. [`references/06-quality-review.md`](references/06-quality-review.md) — ejecutar antes de entregar

El patrón de artículo de referencia está en [`examples/article-reference.md`](examples/article-reference.md).

---

## Proceso obligatorio: 6 fases en orden

### FASE 1 — Recibir el brief

El usuario debe proporcionar:
- **Keyword principal** (obligatorio)
- **Tema o ángulo** del artículo (obligatorio)
- **Programa relacionado** si lo conoce (opcional)
- **Keywords secundarias** si las tiene (opcional)

Si falta la keyword principal, pregúntala antes de continuar. No inicies la FASE 2 sin ella.

---

### FASE 2 — Investigar fuentes

Usa `web_search` para encontrar datos verificables sobre el tema.

**Fuentes prioritarias (en orden):**
- World Economic Forum (weforum.org)
- GMAC (gmac.com)
- LinkedIn Workplace Learning Report (learning.linkedin.com)
- IBM Institute for Business Value
- IMARC Group (imarcgroup.com)
- EMARKETER (emarketer.com)
- Reportes gubernamentales o académicos de LATAM

**Reglas de investigación:**
- Busca mínimo 4 fuentes externas verificables con URL directa
- Busca datos numéricos concretos (porcentajes, cifras de mercado, proyecciones)
- Verifica que las URLs existan y sean accesibles
- No inventes estadísticas ni atribuyas datos sin fuente
- Usa `web_fetch` para confirmar el dato exacto si hay duda
- Anota las fuentes con formato: `[N] Organización · Título del reporte · URL`

---

### FASE 3 — Presentar metadatos y estructura para aprobación

Antes de redactar, presenta al usuario:

```
METADATOS
─────────────────────────────────────────────
Metatítulo (N chars): [texto]
Metadescripción (N chars): [texto]
URL optimizada: /[slug]/
Keyword principal: [keyword]
Keywords secundarias: [kw1] · [kw2] · [kw3]

ESTRUCTURA DEL ARTÍCULO
─────────────────────────────────────────────
Resumen ejecutivo: [5 puntos clave]
H1: [título completo]
H2: [sección 1]
  H3: [subsección]
    H4: [subsección detalle]
H2: [sección 2]
  ...
H2: FAQ (5 preguntas)
H2: CTA final
H2: Referencias
```

**Espera aprobación explícita antes de continuar a FASE 4.**
Si el usuario pide ajustes, modifica y vuelve a presentar.

---

### FASE 4 — Redactar el artículo completo

Redacta con todas las capas activas simultáneamente:
- Capa de tono → aplicar `01-tone-guide.md`
- Capa SEO técnico → aplicar `02-seo-standards.md`
- Capa de redacción → aplicar `03-seo-writer.md`
- Capa GEO/AEO → aplicar `04-density-signals-geo.md`
- Capa de enlaces → consultar `05-internal-linking.md`

**Estructura obligatoria de entrega:**

```
Metatítulo (N chars): [texto]
Metadescripción (N chars): [texto]
Keyword principal: [keyword]
Keywords secundarias: [kw1] · [kw2] · [kw3]
URL optimizada: /[slug]/
✓ Metatítulo: N chars (máx. 60) · ✓ Metadescripción: N chars (máx. 155) · URL sin artículos

[RESUMEN EJECUTIVO HTML — bloque sombreado]

Tiempo de lectura estimado: N minutos

# H1: [título]

[cuerpo del artículo con H2, H3, H4]

## H2: Referencias
[listado numerado con formato estándar]
```

---

### FASE 5 — Revisión interna con checklist

Antes de crear el Google Doc, ejecuta el checklist completo de [`references/06-quality-review.md`](references/06-quality-review.md).

Reporta el resultado al usuario con este formato:

```
CHECKLIST DE CALIDAD
─────────────────────────────────────────────
★ SEO Técnico       [✓/✗] — observación si hay algo pendiente
★ Densidad GEO      [✓/✗] — observación
★ Enlazado interno  [✓/✗] — observación
★ Tono y redacción  [✓/✗] — observación
★ Estructura Doc    [✓/✗] — observación
─────────────────────────────────────────────
Estado: LISTO PARA PUBLICAR / REQUIERE AJUSTE
```

Si algún ítem falla, corrígelo antes de continuar.

---

### FASE 6 — Crear Google Doc

Crea el documento en Google Drive con la misma estructura del artículo de referencia:

**Estructura del Doc:**
1. Metadatos al inicio (metatítulo, metadescripción, keyword, URL) — en texto normal
2. Línea de validación de caracteres: `✓ Metatítulo: N chars · ✓ Metadescripción: N chars · URL sin artículos`
3. Resumen ejecutivo en bloque sombreado con bullets
4. Tiempo de lectura
5. H1 → estilo Heading 1
6. H2 → estilo Heading 2
7. H3 → estilo Heading 3
8. H4 → estilo Heading 4
9. Texto normal para párrafos
10. Listas numeradas para secuencias anunciadas
11. CTAs en negrita con flecha `→`
12. Referencias al pie en formato `[N] Organización · Título · URL`

Entrega el link al documento con este mensaje:
```
Artículo listo: [título]
Google Doc: [URL]
Checklist: APROBADO
Fuentes citadas: N
Palabras estimadas: ~N
```
