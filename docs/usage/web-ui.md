# Web UI

```bash
ansreview serve --root ~/git                    # a folder of repos (or one repo)
ansreview serve --root ~/git/infra --root ~/git/platform --open
```

It prints a link with an access token (`http://localhost:8765/?token=…`). Open
it once; the token becomes a cookie.

[![The ansreview web UI: findings of a scan, by severity and source](../assets/screenshots/findings.png){ loading=lazy }](../assets/screenshots/findings.png)

## What you can do

- **Scan** a repository, with the same options as the CLI: diff mode, only some
  roles, model override, skip the model, lint profile.
- **Run in the background.** Scans and fixes go into a queue on the server and
  keep running when you close the page. The **Jobs** button in the top bar
  shows what is running, what is waiting (with its place in the queue) and what
  finished, with progress, the log, Cancel/Remove, and download buttons.
- **Pick the AI server** (e.g. `amd` or `nvidia`) in the top bar when more than
  one Ollama server is configured (`OLLAMA_SERVERS`, see
  [Choosing the AI server](../reference/configuration.md#choosing-the-ai-server)).
  Each server shows whether it is up; new scans and fixes run on the one you pick.
- **Pick the model** in the top bar from the models your Ollama has (or type
  one). It applies to every new scan and fix and survives restarts (saved in
  `~/.cache/ansreview/settings.json`). A model set in a repo's Options still
  wins for that repo.
- **Browse findings** by severity, source (AR / ansible-lint / model) or rule,
  with the suggested fix and the code around each line.
- **Preview fixes** (`fix --dry-run`), read the fix report and the colour diff,
  then **Apply fixes**. Nothing is ever committed; review with `git diff` as usual.
- **Upload a ZIP** of an Ansible repo (button or drag and drop). It is unpacked
  and its scan is queued straight away. **Fix & download** fixes it in the
  background; when it is done you get a notification with the fixed ZIP. A
  GitHub "Download ZIP" works as-is.
- **Download** the results: every finished job offers its files (fixed ZIP,
  `fix.patch`, fix report, report as Markdown, JSON or SARIF), and each repo has
  a **Downloads** tab with the latest ones.

=== "A model finding"

    [![A model finding with its suggested fix, confidence and the code around it](../assets/screenshots/finding-detail.png){ loading=lazy }](../assets/screenshots/finding-detail.png)

=== "Fix preview"

    [![The fix report of a preview: what was fixed, what needs a human](../assets/screenshots/fixes.png){ loading=lazy }](../assets/screenshots/fixes.png)

=== "Diff"

    [![The diff of a fix preview](../assets/screenshots/fix-diff.png){ loading=lazy }](../assets/screenshots/fix-diff.png)

=== "Background jobs"

    [![The jobs panel: one scan running, finished jobs with their downloads](../assets/screenshots/jobs.png){ loading=lazy }](../assets/screenshots/jobs.png)

## How jobs run

Scans and fixes run as `ansreview scan|fix` subprocesses, so they behave exactly
like the CLI and write the same `.ansreview/` reports. Jobs run one at a time,
in order, since they share the GPU; up to 20 can wait. The job list lives in the
server process, so a restart of `ansreview serve` forgets it (the reports on
disk stay).

With `--watch-mrs`, the same process also reviews GitLab merge requests. See
[GitLab merge requests](merge-requests.md).

The UI is a React app built into the Python package, so a normal install needs
no Node and nothing is loaded from a CDN: it works on an air-gapped host.

## Uploads

| Setting | Default |
|---|---|
| Folder | `~/.cache/ansreview/uploads` (`--upload-dir`) |
| Largest ZIP | 100 MB (`--max-upload-mb`) |
| Kept for | 7 days (`--upload-keep-days`, `0` = keep), or the Delete button |
| Off | `--no-upload` |

Each upload becomes its own small git repository, so `fix` works on it.
Extraction refuses paths that leave the folder, skips symlinks and any `.git`,
and stops ZIP bombs: size, file count and compression ratio are checked on the
bytes actually written.

!!! warning "Uploaded code runs ansible-lint"
    ansible-lint runs on the uploaded code just as on a repo under `--root`. Only
    share the token with people you would let run ansible-lint on this host.

## Security

- It listens on `127.0.0.1` by default, and every API call needs the token.
  Set a fixed one with `--token` or `$ANSREVIEW_WEB_TOKEN`; otherwise you get a
  random one at every start.
- Only repositories under the `--root` folders are reachable, and file reads
  cannot leave a repo.
- The Ollama host, output folder, config file and vault password file cannot be
  set from the browser.
- POSTs need a custom header, so other sites cannot trigger a scan.
- `--no-auth` is refused unless you bind to localhost.

To reach it from another machine, prefer an SSH tunnel:

```bash
ssh -L 8765:localhost:8765 gpu-box
```

If you do use `--bind 0.0.0.0`, put it behind a TLS reverse proxy, because the
token travels in plain HTTP otherwise.

To run the UI as a service, see [Docker](../deploy/docker.md) and
[systemd service](../deploy/systemd.md).

## Single sign-on behind a reverse proxy (authentik)

Put the web UI behind a reverse proxy that does forward auth (for example Traefik's
`forwardAuth` middleware with an authentik proxy provider) and tell ansreview which proxy to
trust. Requests from that proxy that carry the signed-in user's name are let in without
the access token; everything else still needs the token.

| Variable | Default | Meaning |
|---|---|---|
| `ANSREVIEW_TRUSTED_PROXIES` | *(empty: SSO off)* | Comma-separated IPs/CIDRs of the reverse proxy, e.g. `192.168.1.10` |
| `ANSREVIEW_SSO_HEADER` | `X-authentik-username` | Header the proxy sets to the signed-in user |
| `ANSREVIEW_SSO_URL` | *(empty)* | Shown as **Sign in with SSO** on the token page, e.g. `https://ansreview.example.com/` |

Only trust a proxy that **overwrites** the header on every request (Traefik does this
for every header in `authResponseHeaders`), and make sure the app's port can't be
reached around the proxy by anything you don't trust.

### Token login off with single sign-on
While single sign-on is on (OIDC, or `ANSREVIEW_SSO_URL` set), the login page shows only the SSO button: the token box,
the `?token=` link and the token cookie are off. Scripts and CI keep working with `Authorization: Bearer <token>`.

### Limit where the token works
| Variable | Default | Meaning |
|---|---|---|
| `ANSREVIEW_API_ALLOWED_IPS` | *(empty: any address)* | Comma-separated IPs/CIDRs, e.g. `192.168.1.10, 10.0.0.0/8`. When set, a request that authenticates with the token from any other address is refused. An entry that is not an address or network is ignored and logged; a list with only such entries lets nobody in. A single sign-on session is not checked. |
| `ANSREVIEW_TRUST_PROXY` | `0` | `1` behind a reverse proxy: the client address is then the **last** `X-Forwarded-For` entry (the one your proxy added). Only set it when every request passes through such a proxy. |
