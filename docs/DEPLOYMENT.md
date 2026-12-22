# Deployment notes

The static application is published from the repository root by the GitHub Actions workflow at `.github/workflows/deploy.yml`.

The expected public URL is:

https://caleb6130188.github.io/gxyz6130-between-us/

The workflow requires GitHub Pages to be enabled for this repository with the publishing source set to **GitHub Actions**. The repository connector available for this session can write source files and workflows, but does not expose the GitHub Pages settings API. If the first workflow reports that Pages is not enabled, select **Settings → Pages → Build and deployment → Source → GitHub Actions** in the repository settings once; subsequent pushes deploy automatically.
