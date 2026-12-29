# chex-garage

A Bun-based monorepo for Chrome extensions (Manifest V3).

## Layout

- `extensions/` - Maintained Chrome extensions (currently none; create the directory when adding one)
- `packages/` - Shared packages used by the extensions
- `archive/` - Extensions and packages that are no longer maintained

## Archive

[archive/](archive/) mirrors the root layout and is kept as reference code. It is excluded from the Bun workspaces, CI, formatting, and Renovate, so its dependencies are not updated.

To use something from the archive, move it back to the same path without the `archive/` prefix (for example, `archive/extensions/reprise` to `extensions/reprise`), then:

1. Add its path to `references` in the root `tsconfig.json`.
2. Update its dependencies and run `bun install`.
3. Run the format, lint, test, and build commands.

Some extensions work together with a package. Move both back:

- `extensions/distill` and `packages/distill-server`
- `extensions/native-bridge` and `packages/native-bridge`

## Build

```bash
bun install
bun run build
```

## Development

```bash
bun run test
bun run lint
bun run fmt
```

### Tooling

CLI tools (`lefthook`) are managed by [aqua](https://aquaproj.github.io/) with versions pinned in [aqua.yaml](aqua.yaml).

Install aqua itself first (see the [aqua installation guide](https://aquaproj.github.io/docs/install)), then install the pinned tools:

```
aqua install
```

[lefthook](lefthook.yml) runs lint and format checks on staged files before each commit. Register the hooks once after cloning:

```
lefthook install
```
