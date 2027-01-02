# PDF image

Build context for the `leplusorg/pdf` container image. See the
[root readme](../README.md) for what the image does and how to run it.

## Files

- `Dockerfile` — the image definition. System packages come from the base
  distribution's package manager and are pinned to exact versions here.
- `docker-compose.test.yml` — the smoke test run in CI against the built image:
  the `sut` service checks that the container runs as the non-root user (UID 1000) and that each bundled tool starts.
- `pipx/<app>/requirements.in` — the Python tools installed in the image, one
  directory each, with their pinned versions. The `Dockerfile` installs each
  one globally with `pipx`, in its own virtual environment. `pipx/_shared` pins
  the `pip` of pipx's shared virtual environment.
- `pipx/*/requirements.txt` — the lock of the `requirements.in` next to it:
  every dependency pinned, with hashes, so each tool gets exactly the versions
  it was locked with. To add a tool, create `pipx/<app>/requirements.in` and
  run `pip-compile --allow-unsafe --generate-hashes --strip-extras
requirements.in` in that directory with Python 3.12 (the lock header records
  both, and Dependabot reuses them).
- `pipx/ocrmypdf/osv-scanner.toml` — the vulnerabilities in ocrmypdf's lock that
  osv-scanner should not report, each with its reason and an expiry date
  (mirrored in `allow-ghsas` in the dependency review workflow).
- `pdftk` — the wrapper script installed as `/usr/bin/pdftk`. It runs the
  pdftk-java jar, which the `Dockerfile` downloads from GitLab at build time.
  The jar's version and SHA-256 checksum are pinned in the `Dockerfile` (as
  `PDFTK_VERSION` and `PDFTK_SHA256`) since no Dependabot-supported manifest
  can express them; the weekly `PDFTK Check Versions` workflow reports new
  releases instead.

## Manifests

The manifests (`pipx/*/requirements.txt`) expose the pinned versions of some of
the packages and tools included in the image in a machine-readable format. They
can be used to generate an SBOM, and they are kept up to date automatically by
Dependabot (see [`dependabot.yml`](../.github/dependabot.yml)); Renovate would
work too.
