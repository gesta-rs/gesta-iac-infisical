# gesta-iac-infisical

An [Infisical](https://infisical.com) secret source for
[gesta](https://gesta-rs.github.io/gesta/)'s infrastructure as code. When a run starts, `Infisical`
downloads one environment's secrets, and the program's lookups are answered from them.

```toml
[dependencies]
gesta-iac-infisical = "0.2"
```

| `gesta-iac-infisical` | `gesta-iac` |
|---|---|
| 0.2 | 0.4 |
| 0.1 | 0.3 |

## Read an environment

```rust
use gesta_iac::StageId;
use gesta_iac::secrets::SecretSource;
use gesta_iac_infisical::Infisical;

fn sources(stage: &StageId) -> Vec<Box<dyn SecretSource>> {
    let environment = if stage.stage() == "prod" { "prod" } else { "dev" };
    vec![Infisical::new("shop", environment).path("/workers").into()]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(sources(&stage)[0].describe(), "Infisical shop/prod:/workers");
```

Give the function to your runner: `Runner::new("shop").secrets(sources)`.
[Secrets](https://gesta-rs.github.io/gesta/infrastructure/secrets/) says how sources are ordered.

`Infisical::new(project, environment)` takes the project's id or slug, and the environment's slug.
`.path("/workers")` picks a folder (default `/`), and `.recursive()` adds its subfolders. The
environment is downloaded once: imports included, secret references expanded, personal overrides
applied. A secret defined in the folder overrides one it imports.

A refused token, a missing project or an answer it cannot read fails the run. Errors never show a
credential or a secret's value. Each request times out after 30 s.

## Credentials

Every variable is looked up in the sources before this one, usually the environment. The first complete
set is used, in the table's order:

| Variable | Means |
|---|---|
| `INFISICAL_TOKEN` | an access token, used as given |
| `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET` | a machine identity's universal auth |
| `INFISICAL_MACHINE_IDENTITY_ID` | a machine identity's OIDC auth, with the token in `INFISICAL_JWT`, else GitHub Actions' |

A machine identity logs in, and logs in again once if its token is refused.

| Setting | Means |
|---|---|
| `INFISICAL_OIDC_AUDIENCE` | the audience to ask GitHub Actions for, if the identity expects one |
| `INFISICAL_API_URL`, else `INFISICAL_DOMAIN` | a self-hosted instance, with or without `/api` (default `https://app.infisical.com`) |

### In GitHub Actions

A job with `id-token: write` gets an OIDC token that says which repository and branch it runs for.
Infisical's OIDC auth trades it for an access token, so the repository stores no secret:

```yaml
permissions:
  contents: read
  id-token: write
env:
  INFISICAL_MACHINE_IDENTITY_ID: 0b9e7d1c-4c1a-4f6e-9a57-2f9c0d1e3a4b
steps:
  - uses: actions/checkout@v4
  - run: cargo run -p shop-infra -- deploy --stage prod --yes
```

Bind the identity to the repository and the branch.

## Moving from `gesta-infisical`

This crate was called `gesta-infisical` up to 0.2.0. Change its name in two places:

| | Before | After |
|---|---|---|
| `Cargo.toml` | `gesta-infisical = "0.2"` | `gesta-iac-infisical = "0.2"` |
| Rust | `gesta_infisical::Infisical` | `gesta_iac_infisical::Infisical` |

The type and its methods are the same, and the variables 0.2.0 read still work. Two things are new:

- `INFISICAL_DOMAIN` is read when `INFISICAL_API_URL` is not set. If your environment sets it for
  another tool, check that it names the instance you want.
- `INFISICAL_MACHINE_IDENTITY_ID` logs in with an OIDC token when no other credential is set.

Use `gesta-iac` 0.4 and providers built for that engine version in the same stack.

## Tests

`cargo test` runs against a fake Infisical on localhost. `tests/live.rs` runs against Infisical itself.
It is opt-in, and its first lines say what it needs.

## Licence

MIT or Apache-2.0, at your option.
