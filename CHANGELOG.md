# Changelog

## 1.3.0 - 2026-12-20

- Generated token modules have `describe(value)`, which gives a token's kind and text as a pair, such as `#("Ident", "answer")`. Parsers can read tokens without knowing every token class.
- `lexie init` generates into a `lexer` folder, such as `src/demo/lexer/`, rather than `syntax`.

## 1.2.0

- Consume the first byte of an identifier when it is allowed only at the start.

## 1.1.0

- Run the generated lexer tests with Poke and Pooka stdlib 0.4.1.

## 1.0.0

- Initial release of `lexie`.
- Generate lexers, token classes, spans and optional syntax highlighters from TOML.
- Keep the standalone specification in an ignored `.lexie/lexie.toml`.
- Configure generated directories and choose located lexemes or plain tokens.
- Use Poke for unit, property, regression, generated-code and snapshot tests.
- Licensed under the Apache License, Version 2.0.
