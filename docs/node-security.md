# Node.js security maintenance

## December 2026 security releases

The December 9 security releases brought fixes to HTTP/2, TLS, the runtime, and bundled dependencies. OpenAmbience requires Node 22.24.0, 24.24.0, or 26.15.1 or later in those supported lines. The 26.x minimum includes the December 17 follow-up. [December advisory](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [Node.js 26.15.1](https://nodejs.org/en/blog/release/v26.15.1)

The published OpenAmbience container uses `nginx:stable-alpine`. Its Dockerfile copies static app files and does not install Node.js. Browser audio, radio requests and mix ZIP handling run in the browser. A Node.js security update therefore requires development/CI maintenance, rather than replacing a Node runtime inside the application image. Nginx/Alpine base-image security updates are a separate maintenance task.

## Local development

Use Node 24.24.0 or a later 24.x patch. `.node-version` records the recommended version. `package.json` records the supported Node versions. Upgrade your installed Node separately.

After installing, check `node --version` and `npm --version` in a new terminal. Restart development servers to replace any already-running Node processes. Check any separately installed tooling runtimes as well. [Node.js 24.24.0 downloads](https://nodejs.org/en/blog/release/v24.24.0)

## GitHub Actions

The Check workflow resolves `>=22.24.0 <23` and `>=24.24.0 <25`. Container validation resolves `>=24.24.0 <25`. Each `setup-node` step sets `check-latest: true` to prefer the newest matching version. [Version selection](https://github.com/actions/setup-node/blob/main/docs/advanced-usage.md#check-latest-version)

Keep the minimum versions, `.node-version`, package engine policy and contributor documentation in step when future security releases require new minimums. Review successful workflow setup logs to confirm the resolved versions. The CI matrix deliberately keeps both supported LTS branches covered.
