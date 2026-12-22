# Query Recipes for Kosh

SQL templates for unmatched records, common table expressions, ranking and running totals. The desktop reads [extension.toml](extension.toml) as data. Review the SQL and replace the example identifiers before executing a query. The Rust provider here serves completions for testing without opening a database.

| Trigger | Inserts |
| --- | --- |
| `missing_match` | Find unmatched rows |
| `with_totals` | Summarize with a common table expression |
| `rank_rows` | Rank within each group |
| `running_total` | Running total by account |

## Build and test

Use stable Rust with edition 2024 support. Run the following from this directory.

~~~sh
cargo test --locked
cargo build --release --locked
target/release/kosh-query-recipes --check
target/release/kosh-query-recipes --manifest
printf '%s\n' '{"id":1,"method":"complete","prefix":"mis"}' | target/release/kosh-query-recipes --stdio
~~~

The native provider reads newline-delimited JSON using the [completion SDK](https://github.com/koshdb/plugins/tree/96d83daac7aaf9eb0c31e5b5c075b6bafd1e573d/crates/kosh-plugin-sdk). Each request contains the trigger prefix only. The desktop pack runs no external code.

## Publish a pack

Edit the snippets and update the ID and version in the manifest, Cargo.toml and the provider check in [src/main.rs](src/main.rs). Update the expected triggers in [tests/cli.rs](tests/cli.rs). Commit the generated Cargo.lock after running the tests. Review the manifest before registering your own repository and immutable revision through the [registry](https://github.com/koshdb/registry/blob/main/CONTRIBUTING.md).

[Apache 2.0](LICENSE)
