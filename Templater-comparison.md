|     | eml | mlx   | TyXML | TyXML<br>`let%html` | dream-html |
| --- | --- | ----- | ----- | ---------- | --- |
| Syntax style | HTML | HTML | OCaml | HTML | OCaml |
| Data type | `string` | AST | AST | AST | AST |
| Tag<br>balance | Unchecked | Yes<br>mlx | Yes<br>(OCaml) | Yes<br>(Markup.ml) | Yes<br>(OCaml) |
| Validation | No | No **?** | Partial<br>(OCaml) | Partial<br>(OCaml,<br>Markup.ml) | No **?** |
| Escaping | Content-<br>insensitive | Yes | Yes | Yes | Yes |
| VSCode<br>support | No | No | Yes<br>(OCaml) | No | Yes<br>(OCaml) |
| Dune<br>boilerplate | `dune-project` | `dune-project` | `dune` | `dune` | `dune` |
| Learning<br>curve | Syntax<br>interaction | JSX quirks | Polymorphic<br>variants | Low **?** | Low **?** |
| Difference<br>with HTML | 0 | JSX quirks | OCaml | Low | OCaml |
| Implementation | Simple<br>parser | Dialect+PPX | OCaml | Markup.ml+PPX | OCaml |

This resurrects #1181 by @gpetiot which stalled, as I understand it, due to a lack of 

Rows omitted:

- Composability: all of these are composable through OCaml's own composition mechanisms.
- Control flow: all of these depend on OCaml control flow. With eml, the syntax for interleaving templates with control flow can be unclear.
- Emitted whitespace: haven't checked, but I would expect only eml emits lots of spurious whitespace, as is typical for a string-based approach.

Potential things to consider: performance, debugging, testing, coverage, docs.