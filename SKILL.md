# golang100%

The project is **100% Go** on the server. Before reaching for anything external, check the Go standard library and the modules already in `go.mod`; use what already exists there. The frontend is plain HTML, CSS, and JavaScript — no React/Next/Vue/Svelte, no JS bundler, no separate frontend deployment.

The app is built and deployed **once**. Go embeds the frontend and renders/serves it; there are never two builds or two deploy targets.

## Structure

```
my-website/
├── go.mod
├── main.go              # server wiring, routes, embed
├── internal/             # Go packages as the app grows
│   ├── handlers/
│   └── store/
└── web/                  # everything the browser gets
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   └── app.js
    ├── templates/         # html/template files (optional)
    └── assets/            # images, fonts, icons
```

- Mirror feature areas across `internal/` and `web/`; keep the tree neat.
- No giant files. Split by feature, not by file type alone.
- `web/` must stay inside the module — `go:embed` cannot reach outside it.

## Dependencies

- Standard library first: `net/http`, `html/template`, `embed`, `encoding/json`, `log/slog`, `database/sql`, `crypto/*`, `io/fs`.
- Add a Go module only when the stdlib cannot reasonably do the job. Say why in one line.
- No JS framework, CSS build tool, or package manager on the frontend unless explicitly approved.
- Pin versions in `go.mod`; run `go mod tidy`.

## Server

- Use `http.ServeMux` with Go 1.22+ patterns (`GET /api/items/{id}`), or the router already in the project.
- Server-render pages with `html/template` (auto-escaping). Do not build HTML with string concatenation.
- JSON API under `/api/...`; return correct status codes and JSON error bodies.
- Configure timeouts and graceful shutdown:
  `http.Server{ReadHeaderTimeout: 5 * time.Second, ...}` + `signal.NotifyContext`.
- Config comes from environment variables. Never hardcode ports, paths, or secrets.

## Embedding the frontend (this is the bundling rule)

Embed `web/` once and serve it from the same process:

```go
package main

import (
	"embed"
	"io/fs"
	"log"
	"net/http"
)

//go:embed all:web
var webFS embed.FS

func main() {
	sub, err := fs.Sub(webFS, "web")
	if err != nil {
		log.Fatal(err)
	}

	mux := http.NewServeMux()
	mux.Handle("GET /api/health", http.HandlerFunc(health))
	mux.Handle("/", http.FileServer(http.FS(sub)))

	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

Build:

```bash
go build -trimpath -ldflags="-s -w" -o app .
```

`app` now contains the server and every file under `web/`. Delete the `web/` folder after building and it still serves everything.

Details that matter:

- `all:` includes names starting with `.` or `_`; plain `//go:embed web` skips them.
- Embedded files are **frozen at build time**. Any HTML/CSS/JS change requires rebuilding. Say this when reporting a UI change.
- `go:embed` does not follow symlinks.
- Templates can be embedded too:
  `template.Must(template.ParseFS(webFS, "web/templates/*.html"))`.
- Optional SPA fallback: if client-side routes are added, serve `index.html` for unknown paths instead of letting `FileServer` return 404.
## Dev mode (required in every scaffold)

Every new Go project includes a `-dev` flag. It is the only exception to "assets are frozen": it serves `web/` from disk, disables caching, and refreshes the browser when any file under `web/` changes.

Rules:

- `go build .` still embeds assets; `./app -dev` serves them from disk.
- **Off by default, bound to `127.0.0.1` only.** Never enable it, or widen the address, unless the user asks.
- No new dependency and no external file watcher. Polling `web/` with `fs.WalkDir` is enough for one developer.
- Register the reload endpoint only when `-dev` is set.
- Never start the server yourself. The user runs it.

`dev.go` (complete, standard library only):

```go
package main

import (
	"bytes"
	"fmt"
	"hash/fnv"
	"io/fs"
	"net/http"
	"os"
	"path"
	"strings"
	"time"
)

func devHandler(root string) http.Handler {
	files := http.FileServer(http.FS(os.DirFS(root)))
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Cache-Control", "no-store")
		if strings.HasSuffix(r.URL.Path, "/") || strings.HasSuffix(r.URL.Path, ".html") {
			p := strings.TrimPrefix(path.Clean(r.URL.Path), "/")
			if p == "" || strings.HasSuffix(r.URL.Path, "/") {
				p = path.Join(p, "index.html")
			}
			if body, err := fs.ReadFile(os.DirFS(root), p); err == nil {
				w.Header().Set("Content-Type", "text/html; charset=utf-8")
				_, _ = w.Write(injectReload(body))
				return
			}
		}
		files.ServeHTTP(w, r)
	})
}

const reloadScript = `<script>new EventSource("/__reload").onmessage = () => location.reload();</script>`

func injectReload(body []byte) []byte {
	if i := bytes.LastIndex(body, []byte("</body>")); i >= 0 {
		out := make([]byte, 0, len(body)+len(reloadScript))
		out = append(out, body[:i]...)
		out = append(out, reloadScript...)
		return append(out, body[i:]...)
	}
	return append(body, reloadScript...)
}

func reloadHandler(root string) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		flusher, ok := w.(http.Flusher)
		if !ok {
			http.Error(w, "streaming unsupported", http.StatusInternalServerError)
			return
		}
		w.Header().Set("Content-Type", "text/event-stream")
		w.Header().Set("Cache-Control", "no-store")
		w.Header().Set("Connection", "keep-alive")
		last := webSnapshot(root)
		for {
			select {
			case <-r.Context().Done():
				return
			case <-time.After(700 * time.Millisecond):
				if now := webSnapshot(root); now != last {
					last = now
					fmt.Fprint(w, "data: reload\n\n")
					flusher.Flush()
				}
			}
		}
	})
}

func webSnapshot(root string) uint64 {
	h := fnv.New64a()
	_ = fs.WalkDir(os.DirFS(root), ".", func(p string, d fs.DirEntry, err error) error {
		if err != nil || d.IsDir() {
			return nil
		}
		info, err := d.Info()
		if err != nil {
			return nil
		}
		fmt.Fprintf(h, "%s:%d:%d;", p, info.Size(), info.ModTime().UnixNano())
		return nil
	})
	return h.Sum64()
}
```

Wire it in `main.go`:

```go
dev := flag.Bool("dev", false, "serve web/ from disk with live reload")
flag.Parse()

addr := ":8080"
static := http.Handler(http.FileServer(http.FS(sub)))
if *dev {
	static = devHandler("web")
	mux.Handle("GET /__reload", reloadHandler("web"))
	addr = "127.0.0.1:8080"
}
mux.Handle("/", static)
```

HTML changes reload the page; CSS/JS/image changes reload too. Go changes still require a rebuild — do not add a watcher to the project. `air` is fine as a personal local tool (exclude `web/` so it does not fight the SSE reload), but never a dependency, build step, or deploy requirement.

## Build and deploy

- Default build: `CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o app .`
- Cross-compile from Windows, e.g. Linux:
  `$env:CGO_ENABLED=0; $env:GOOS="linux"; $env:GOARCH="amd64"; go build -trimpath -ldflags="-s -w" -o app .`
- Deploy one binary plus environment config. Put it behind a reverse proxy only when TLS, compression, or host routing is actually needed.
- Do not ship `node_modules`, source maps, or editor files inside `web/`; they bloat the binary.
- If a preprocessor is ever approved, it writes into `web/` **before** `go build`. There is still one deployable artifact.

## Quality gates

- `gofmt -w .`, `go vet ./...`, `go test ./...` must pass; report the actual output.
- Handle errors; validate input at the boundary; never log secrets or tokens.
- Use semantic HTML, keyboard navigation, responsive layout, and loading/empty/error states.
- Keep accessibility and contrast at WCAG 4.5:1 for body text.
- Never start a dev server unless asked. Do not run `go run .` to "check" a change; build and test instead.

## Non-negotiables

- One build, one deploy. No separate frontend pipeline.
- Go stdlib before any dependency; no unapproved framework or tool.
- Keep the folder structure above; no dumping everything in `main.go`.
- Dev mode stays off by default and bound to localhost; it never runs in production.
- Do what is asked, no unrelated refactors.
- Never claim to have built, tested, or verified something you did not run.
