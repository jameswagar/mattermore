# About this fork

This is a downstream build of [dennisklappe/mattermore](https://github.com/dennisklappe/mattermore). It
exists to carry changes that are still waiting for review upstream, and to ship Calls 1 as the default.
Everything here is sent upstream as a pull request, so the differences below should shrink over time.

## Which one should I install?

| | Upstream Mattermore | This fork |
|---|---|---|
| Calls | Calls 2, which needs a LiveKit server | Calls 1, built in, nothing extra to run |
| Ports for calls | LiveKit's own TLS name, 7881/TCP and 7882/UDP | one port, 8443 UDP and TCP |
| Changes still in review | not included | included |
| Image | `ghcr.io/dennisklappe/mattermore` | `ghcr.io/jameswagar/mattermore` |

Exact versions of the server and each plugin change with every release, so they are not listed here. Read
`upstream.env` on the tag you are installing: [upstream's](https://github.com/dennisklappe/mattermore/blob/main/upstream.env)
or [this fork's latest release](https://github.com/jameswagar/mattermore/releases/latest).

Pick **upstream** if you want Calls 2 (SIP, host controls, call audit, and more) or the version the
maintainer supports directly. Pick **this fork** for a small group that wants group calls with nothing
extra to run, or for the changes that have not merged upstream yet. Which ones those are is listed under *What is in review*, and that list shrinks as upstream merges them.

Calls 1 and Calls 2 are two release lines of the same upstream plugin and cannot run in one install.
Upstream also publishes a Calls 1 bundle you can upload to his image; this fork ships Calls 1 inside the image instead.

## Install

```
docker run -d --name mattermost \
  -p 8065:8065 -p 8443:8443/udp -p 8443:8443/tcp \
  ghcr.io/jameswagar/mattermore:latest
```

Use the exact version tag from [Releases](https://github.com/jameswagar/mattermore/releases) for anything
you intend to keep, so an update is a choice rather than a pull.

Match the compose file to the Calls line you run. A compose file written for Calls 2 starts a job service
that a Calls 1 plugin cannot talk to, and activation then fails with `/jobs/init` returning EOF. Upstream's
`main` is written for Calls 2, so do not use its `compose.yaml` with this image unless it says otherwise.

## What is not different

The patch series, the build scripts and the licence terms are upstream's. Nothing here edits
`server/enterprise` or `LICENSE.enterprise`. See [CONTRIBUTING.md](CONTRIBUTING.md) for how patches are made.

## What is in review

Open pull requests from this fork: <https://github.com/dennisklappe/mattermore/pulls?q=is%3Apr+author%3Ajameswagar>

## Support

Report problems with this build on this fork's issues. If it also reproduces on upstream's image, report it
there too.
