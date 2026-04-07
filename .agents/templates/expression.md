# Expression Template

Use for interesting phrases, idioms, and useful everyday expressions.

**Where to create:** `docs/expressions/<group-slug>.md`

## Template

```markdown
---
tags:
  - expresiones
  - <context-tag>
---

# <Expression Group or Theme>

## <Expresión 1>

**<expression>** — <meaning/translation>

- Ejemplo: <example sentence>
- Contexto: <when to use it>

## <Expresión 2>

...

## Relacionado

- [Related page](relative-path.md)
```

## Checklist

1. Create the file in `docs/expressions/` (or add to an existing expressions page)
2. Include meaning/translation and example sentences
3. Add context for when to use each expression
4. Add cross-links in `## Relacionado`
5. Add to `nav:` in `mkdocs.yaml` under "Expresiones"
6. Update `docs/expressions/index.md` if creating a new file
7. Run `mkdocs build --strict`
