# Legal Documents

Source repository for the CStudios legal website, published at **[legal.chillboiostudios.com](https://legal.chillboiostudios.com)** via GitHub Pages.

**CStudios** is short for **Chillboio Studios LLC**. Because that LLC has not yet been registered, the Services are currently operated by an unincorporated collective of individuals operating the Chillboio Studios/CStudios project from Ohio, United States. References to "Chillboio Studios LLC" in these documents are brand/project identification only and are not a representation that the LLC has already been formed. The documents must be updated if formation is completed.

## Document system

Each platform extends the master CStudios documents. Source markdown lives in [`docs/`](docs/):

| Platform | Terms | Privacy | Community/Content |
| --- | --- | --- | --- |
| CStudios master | [Master Terms of Service](docs/terms/index.md) | [Master Privacy Policy](docs/privacy/index.md) | [Master Guidelines](docs/guidelines/index.md) |
| DawnChat | [Service Terms](docs/terms/dawnchat.md) | [Privacy Notice](docs/privacy/dawnchat.md) | [Guidelines](docs/guidelines/dawnchat.md) |
| BeSafe Network | [Service Terms](docs/terms/besafe-network.md) | [Privacy Notice](docs/privacy/besafe-network.md) | [Guidelines](docs/guidelines/besafe-network.md) |
| CreatorPlaza | [Service Terms](docs/terms/creatorplaza.md) | [Privacy Notice](docs/privacy/creatorplaza.md) | [Guidelines](docs/guidelines/creatorplaza.md) |
| SecondDawnVR | [Service Terms](docs/terms/seconddawnvr.md) | [Privacy Notice](docs/privacy/seconddawnvr.md) | [Guidelines](docs/guidelines/seconddawnvr.md) |
| CreatorPlaza Bots | [Service Terms](docs/terms/creatorplaza-bots.md) | [Privacy Notice](docs/privacy/creatorplaza-bots.md) | [Guidelines](docs/guidelines/creatorplaza-bots.md) |
| Chillboio Cloud Platform | [Service Terms](docs/terms/chillboio-cloud-platform.md) | [Privacy Notice](docs/privacy/chillboio-cloud-platform.md) | [Guidelines](docs/guidelines/chillboio-cloud-platform.md) |

Account/data deletion instructions: [Account and Data Deletion resource](docs/account-deletion.md).

## Distribution channels

Current intended distribution channels reflected in the platform terms:

| Platform | Channels |
| --- | --- |
| DawnChat | Apple App Store, Google Play, Meta Horizon/Meta Quest 2D distribution, web, Windows and other desktop applications |
| BeSafe Network | Apple App Store, Google Play, web, Windows desktop/development applications |
| SecondDawnVR | Meta Horizon/Meta Quest, Steam |
| CreatorPlaza | Web |
| CreatorPlaza Bots | Web, including bundled CreatorPlaza web access |
| Chillboio Cloud Platform | Web console, dashboards, and APIs |

## Website build

The site is built with [Zensical](https://zensical.org/) (the maintained successor to Material for MkDocs, using the classic Material-compatible theme variant). The project keeps the standard `mkdocs.yml` configuration format, so a plain MkDocs + Material build (`pip install mkdocs-material && mkdocs build`) remains a working fallback.

Local development:

```bash
pip install -r requirements.txt
zensical serve
```

Then open http://127.0.0.1:8000. Edits to files in `docs/` hot-reload.

Production build (validates links strictly; output in `site/`):

```bash
zensical build --strict
```

## Deployment

Deployment is automatic. Pushing to `main` triggers the GitHub Actions workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which builds the site with `zensical build --strict` and publishes it to GitHub Pages. The custom domain is provided by [`docs/CNAME`](docs/CNAME).

One-time GitHub setup required (repository owner):

1. **Settings → Pages → Source:** select **GitHub Actions**.
2. **Settings → Pages → Custom domain:** enter `legal.chillboiostudios.com` and enable **Enforce HTTPS** once the certificate is issued.
3. **DNS:** create a `CNAME` record for `legal` pointing to `chillboio-studios.github.io` at the DNS provider for `chillboiostudios.com`.

## Maintenance notes

These are the operative public versions of the CStudios legal documents. They must be updated when:

- the legal entity is formed (LLC registration completes);
- operational practices change, including credential encryption, age-verification image purging, retention periods, backup behavior, account-deletion methods, or contact deliverability;
- distribution channels or platform requirements change.

When editing, keep internal links as relative markdown links (e.g. `[Master Privacy Policy](../privacy/index.md)`) so both GitHub browsing and the built website resolve them. `zensical build --strict` fails on broken links, and the deploy workflow runs it on every push.

## Contact

Legal, privacy, safety, copyright, and appeal correspondence: **administration@chillboiostudios.com**
