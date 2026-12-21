# <Project>

<One paragraph: what it is, who uses it, what "good" means for it.>

This is the design index. The rules live in the files under [docs/design/](docs/design/), one file per area. Read this page and the files for your area. Every file states the current design and must keep matching the code.

## Principles

- <The few rules that settle most arguments, one line each, with a short reason only where the reason stops someone re-proposing the opposite.>

## Design files

| File | Covers |
|---|---|
| [<area>.md](docs/design/<area>.md) | <what it decides> |

A design file lists rules as short bullets. Under a rule, point to where it lives so nobody has to search:

```
- <Rule, in the present tense.>
  - Code: `<function>` in `<path>`
  - Tests: `<test file>`, "<test name>"
```

Split a file once it covers two areas or grows past a few screens.

## Next: planned changes

Decisions that are made but not yet built. Each item says what to build and the acceptance bar. The agent that ships an item moves it into the matching design file.

- <item>

## Rejected

Alternatives the owner turned down, one undated line each, so they are not proposed again.

- <alternative>: <reason in a few words>.
