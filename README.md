# website

Install [fnm](https://github.com/Schniz/fnm) and [pnpm](https://pnpm.io/installation). The repository pins Node in `.node-version` and pnpm in `package.json`. Run these commands from the repository root.

```sh
fnm install
fnm use
pnpm install --frozen-lockfile
pnpm dev
```

Run `pnpm build` to build the site and `pnpm preview` to serve that build locally.
