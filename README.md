# my-claude-skills

Colección privada de skills para Claude Code.
Cada skill extiende las capacidades de Claude en flujos de trabajo específicos.

---

## Skills disponibles

| Skill | Comando | Descripción |
|---|---|---|
| `content-writer` | `/content-writer` | Redacta artículos de blog SEO completos con GEO/AEO, enlazado interno y Google Doc |

---

## Instalación

### Opción A — Uso personal (disponible en todos tus proyectos)

```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/my-claude-skills.git

# Copia la skill que necesitas a tu carpeta personal de Claude
cp -r my-claude-skills/skills/content-writer ~/.claude/skills/
```

### Opción B — Uso por proyecto (solo en un proyecto específico)

```bash
# Desde la raíz del proyecto
cp -r my-claude-skills/skills/content-writer .claude/skills/
```

### Opción C — Todas las skills de una vez

```bash
# Copia todas las skills disponibles
cp -r my-claude-skills/skills/* ~/.claude/skills/
```

---

## Uso

Una vez instalada, invoca la skill directamente en Claude Code:

```
/content-writer "keyword principal" "tema del artículo"
```

Para ver todas las skills disponibles en tu sesión:
```
/help
```

---

## Estructura del repositorio

```
my-claude-skills/
├── README.md                          ← Este archivo
├── .gitignore
└── skills/
    └── content-writer/                ← Skill de redacción SEO
        ├── SKILL.md                   ← Orquestador principal
        ├── references/
        │   ├── 01-tone-guide.md       ← Voz y tono de marca
        │   ├── 02-seo-standards.md    ← Estándares SEO técnico
        │   ├── 03-seo-writer.md       ← Instrucciones de redacción
        │   ├── 04-density-signals-geo.md ← Marco GEO/AEO/LLM
        │   ├── 05-internal-linking.md ← URLs y criterios de enlazado
        │   └── 06-quality-review.md   ← Checklist pre-entrega
        └── examples/
            └── article-reference.md  ← Artículo anotado de referencia
```

---

## Agregar una nueva skill

```bash
# 1. Crea la carpeta de la nueva skill
mkdir -p skills/nueva-skill/references skills/nueva-skill/examples

# 2. Crea el SKILL.md con frontmatter mínimo
cat > skills/nueva-skill/SKILL.md << 'EOF'
---
name: nueva-skill
description: >
  Descripción de cuándo usar este skill.
---
# Nueva Skill
Instrucciones aquí.
EOF

# 3. Agrega, commitea y sube
git add skills/nueva-skill
git commit -m "feat: add nueva-skill"
git push
```

---

## Mantenimiento

Para actualizar una skill en tu entorno local después de un cambio en el repo:

```bash
git pull
cp -r skills/content-writer ~/.claude/skills/
```

> Los cambios en `~/.claude/skills/` se detectan automáticamente en la sesión activa de Claude Code sin necesidad de reiniciar.
