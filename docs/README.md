# Docs

Operator runbooks and in-cluster manifests belong in **[kwd-selfhosted](https://github.com/hrodrig/kwd-selfhosted)** when that repo is published. This tree holds product-facing assets for the CLI README.

## Hero

| Asset | Role |
|-------|------|
| [`kwd-hero-oss.jpg`](kwd-hero-oss.jpg) | README hero banner |

<a id="terminal-demo-vhs"></a>
## Terminal demo (VHS)

| Asset | Role |
|-------|------|
| [`demo.tape`](demo.tape) | Charmbracelet [VHS](https://github.com/charmbracelet/vhs) script |
| [`demo-kwd.yaml`](demo-kwd.yaml) | Minimal config for `analyze` in the tape (no cluster required) |
| [`demo.gif`](demo.gif) | Recorded GIF embedded in the root README |

From the repository root (same family pattern as gghstats/pgwd):

```bash
make install
PATH="$(go env GOPATH)/bin:$PATH" bash -c "vhs docs/demo.tape"
```

Use `bash -c` so the recorder does not inherit zsh/Oh My Zsh. Prepend `$(go env GOPATH)/bin` so a stale Homebrew binary does not shadow the VERSION build. Demo config is repo-relative (`docs/demo-kwd.yaml`). Do not record absolute machine paths (`$HOME`, `GOPATH`, `pwd`).

**Re-record after every `VERSION` bump** — `kwd version` in the GIF must match **`VERSION`**.
