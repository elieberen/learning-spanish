# Grammar Tense Template

Use for new verb tense pages (pretérito pluscuamperfecto, futuro simple, condicional, etc.).

**Where to create:** `docs/grammar/tenses/<tense-slug>.md`

## Template

```markdown
---
tags:
  - <tense-slug>
  - gramática
  - tiempos-verbales
  - <tense-group-tag>
---

# <Nombre del tiempo verbal>

## Formación (tabla de terminaciones)

| Persona     | -ar | -er | -ir |
| ----------- | --: | --: | --: |
| yo          |     |     |     |
| tú          |     |     |     |
| él/ella/Ud. |     |     |     |
| nosotros    |     |     |     |
| vosotros    |     |     |     |
| ellos/Uds.  |     |     |     |

## Ejemplos regulares

| Persona  | hablar (-ar) | comer (-er) | vivir (-ir) |
| -------- | ------------ | ----------- | ----------- |
| yo       |              |             |             |
| tú       |              |             |             |
| él/ella  |              |             |             |
| nosotros |              |             |             |
| vosotros |              |             |             |
| ellos    |              |             |             |

## Verbos irregulares

| Infinitivo | Conjugación |
| ---------- | ----------- |
|            |             |

## Uso / cuándo usar

- ...

## Marcadores temporales

- ...

## Ejemplos

- ...

## Notas para A2

- ...

## Relacionado

- [Related page title](relative-path.md)
```

## Checklist

1. Create the file in `docs/grammar/tenses/`
2. Fill in conjugation tables
3. Add irregular verbs (at least the most common ones)
4. Add usage rules and temporal markers
5. Add cross-links in `## Relacionado`
6. Add to `nav:` in `mkdocs.yaml` under "Tiempos verbales"
7. Run `mkdocs build --strict`
