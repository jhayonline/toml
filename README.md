# toml

Reads and writes [TOML](https://toml.io) in [Xenith](https://github.com/jhayonline/xenith).

```sh
ace grab toml
```

## Reading

The type on the left says what to make:

```xenith
grab { read_toml } from "toml";

struct Server {
    host: string,
    port: i32 = 8080
}

struct Config {
    title: string,
    server: Server
}

function main() -> i32 {
    let config: Config = read_toml("title = \"Shop\"\n[server]\nhost = \"127.0.0.1\"");

    echo("{config.title} on {config.server.host}:{config.server.port}");
    return 0;
}
```

- A field with a default, or of type `Option`, may be missing. Any other has to be there.
- What isn't TOML raises an error that says the line: `line 3: this text has no end`.
- What doesn't fit the type raises one that says the field:
  `server.port: expected a whole number, found a string`.
- Dates and times become a `string`.

`to_json(text)` gives the document as JSON, for tables whose values have different types.
`std::json` can take that apart.

## Writing

```xenith
let text = write_toml(config);
```

Fields that are `None` are left out.

## Limits

It reads TOML 1.1, except for the numbers `inf` and `nan`. Whole numbers are an `i64`, and
values can be nested 100 deep.

## Tests

`xenith run` in [`tests`](tests).
