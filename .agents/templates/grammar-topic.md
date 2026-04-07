# Grammar Topic Template

Use for non-tense grammar topics (ser/estar/haber, prepositions, por/para, direct/indirect objects, etc.).

**Where to create:** `docs/grammar/<topic-slug>.md`

## Template

```markdown
---
tags:
  - <topic-slug>
  - gramática
---

# <Topic Name>

## Regla

<Clear explanation of the rule>

## Ejemplos

- ...

## Errores comunes

- ...

## Notas para A2

- ...

## Relacionado

- [Related page](relative-path.md)
```

## Checklist

1. Create the file in `docs/grammar/`
2. Write clear rules with examples
3. Add common mistakes section
4. Add cross-links in `## Relacionado`
5. Add to `nav:` in `mkdocs.yaml` under "Gramática"
6. Update `docs/grammar/index.md` to list the new topic
7. Run `mkdocs build --strict`
