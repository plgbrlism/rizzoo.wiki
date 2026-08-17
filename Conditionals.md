## Conditionals

Templates support a ternary expression for conditional rendering:

```handlebars
{{ condition ? if_true : if_false }}
```
> note: whitespace between the colon(`:`) of if_true and if_false is necessary as the no whitespace means chaining to a filter.

The condition determines which branch is evaluated:

| Form | Example | Meaning |
|------|---------|---------|
| `==` (equality) | `{{ mode == dark ? primary : primary_light }}` | true if left var equals the right **literal string** |
| bare var (truthiness) | `{{ custom_accent ? custom_accent : primary }}` | true if var exists and is non-empty |
| `!` (negation) | `{{ !custom_accent ? primary : secondary }}` | true if var is missing or empty |

Branches can be variables (with optional filters) or quoted string literals:

```handlebars
{{ mode == dark ? "dark" : "light" }}                 # string branches
{{ mode == dark ? primary : primary_light }}          # variable branches
{{ mode == dark ? primary:hex_raw : secondary }}      # filter inside a branch
{{ custom_accent ? custom_accent : primary }}         # truthiness fallback
{{ !custom_accent ? primary : secondary }}            # negated truthiness
```

The `{{ mode }}` variable resolves to `"dark"` or `"light"` based on the active render mode, controlled by `--mode` (CLI) or `mode` in [config](Configuration#general-options).

> This is a separated continuation of [templating guide](https://github.com/plgbrlism/rizzoo/wiki/Templating) and [filters](https://github.com/plgbrlism/rizzoo/wiki/Filters) in order to showcase a clean separation of concern considering how powerful conditionals can be in theming.