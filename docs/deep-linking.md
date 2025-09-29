## Deep linking (stardom://) - cross-platform guide

This document explains how to register and handle a custom URL scheme `stardom://...` across Windows, Linux, macOS and WSL. It includes drop-in templates and a small Windows launcher that can forward links to a WSL-installed app.

Overview
- Website: use a normal link or a button that navigates to `stardom://...` and provide a fallback to a download/help page if the app isn't installed.
- App: accept a single command-line argument containing the full deep link (e.g. `stardom://action=open&doc=123`).

1) Website (same for all platforms)

Example JS that attempts to open the app and falls back to /download if it doesn't:

```html
<button id="open">Open in App</button>
<script>
document.getElementById('open').addEventListener('click', () => {
  const params = new URLSearchParams({ action: 'open', doc: '123', sig: 'abc' });
  const deep = `stardom://${params.toString()}`;

  const t = setTimeout(() => {
    window.location.href = '/download';
  }, 1500);

  window.location.href = deep;
  window.addEventListener('blur', () => clearTimeout(t), { once: true });
});
</script>
```

2) Go app: parsing the incoming deep link

Your Go program should accept the deep link as a single argument. Here's a robust starter that handles Windows quoting and scheme parsing:

```go
package main

import (
    "fmt"
    "log"
    "net/url"
    "os"
    "strings"
)

func main() {
    if len(os.Args) < 2 {
        log.Fatal("expected deep link like stardom://action=open&doc=123")
    }
    raw := os.Args[1]
    raw = strings.Trim(raw, "\"'")
    if strings.HasPrefix(raw, "stardom://") && !strings.Contains(raw, "?") {
        raw = strings.Replace(raw, "stardom://", "stardom://?", 1)
    }
    u, err := url.Parse(raw)
    if err != nil {
        log.Fatalf("invalid deep link: %v", err)
    }
    q := u.Query()
    fmt.Printf("action=%s doc=%s\n", q.Get("action"), q.Get("doc"))
}
```

3) Windows

A) Registry template (per-user, no admin required)

Use a `.reg` template that registers the `stardom` scheme and points it at a small launcher executable you ship (recommended path: `%LOCALAPPDATA%\\Stardom\\stardom-launch.exe`). A ready-to-use template lives in `tools/stardom-launcher/templates/stardom.reg`.

B) Smart launcher (Windows exe)

Because Windows is responsible for invoking the handler, ship a tiny launcher that:
- If a native Windows `stardom.exe` is installed, run it with the link.
- Else if the app is installed only in WSL, forward the link via `wsl.exe -e bash -lc "stardom '<url>' &"`.
- Else open the download/help page.

An example Windows launcher implementation (Go) is included at `tools/stardom-launcher/main.go`. Build it for Windows (GOOS=windows) and place it at `%LOCALAPPDATA%\\Stardom\\stardom-launch.exe`.

4) Linux (XDG desktops)

Create `~/.local/share/applications/stardom.desktop` with content similar to `tools/stardom-launcher/templates/stardom.desktop` in this repo. Then run:

```
xdg-mime default stardom.desktop x-scheme-handler/stardom
update-desktop-database ~/.local/share/applications
```

5) macOS

If you ship a GUI app bundle, add `CFBundleURLTypes` to your `Info.plist` with the `stardom` scheme. If your product is CLI-only, ship a tiny `.app` wrapper that forwards the URL to your CLI binary.

6) WSL scenarios

- Windows browser + app in WSL: the Windows launcher forwards into WSL.
- Linux browser inside WSLg: register the `.desktop` inside the distro to handle `stardom://` natively.

7) Security & UX

- Browsers prompt the user before launching external apps — this is expected and by design.
- Avoid putting long-lived secrets into the URL. Use short-lived tokens or an out-of-band exchange.

Files related to this guide are under `tools/stardom-launcher/`.
