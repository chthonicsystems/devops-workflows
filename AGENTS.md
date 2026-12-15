# AGENTS.md — devops-workflows

Repo: `/home/fakhrus/chthonicsystems/devops-workflows`
Load skill `chthonic-devops` (and `chthonic-platform`).

Reusable GitHub Actions workflows + composite actions for Chthonic products
(RFC 0019). Read `README.md`, `docs/REUSABLE-WORKFLOWS.md`,
`docs/COMPOSITE-ACTIONS.md`, `docs/VERSIONING.md`.

## Surface

- Reusable workflows (`.github/workflows/`): `deploy-beta`, `deploy-prod`,
  `deploy-cdk`, `deploy-monitoring`, `e2e-gate`, `mobile-build-android`,
  `mobile-build-ios`; plus `test-composites`.
- Composite actions (`actions/`): `setup-dotnet-with-packages`,
  `setup-node-with-packages`, `find-green-beta-commit`,
  `appleboy-ssh-with-env`, `playwright-e2e-gate`, `docker-buildx-push`.
- Consumers call `uses: chthonicsystems/devops-workflows/.github/workflows/
  <name>.yml@v0` (or exact version) with `secrets: inherit`; inputs and
  required secrets are in the docs and YAML headers.
- Versioning: floating `@v0` during 0.x, exact tag for reproducibility; bump to
  v1 when first sister product GA. Moving the `v0` tag changes all consumers,
  so treat it as high-impact.
- Custom domains/prod env passthrough (e.g. Cloudflare secrets) may be pending
  per `../architecture/custom-domains/00-README.md`; check before changing
  deploy workflows.
- Shared-host products (PetCare) may use custom deploy scripts/overlays; keep
  backward compatibility with existing caller workflows. Never weaken gates or
  bake secrets into workflow files.
- Host lacks git/gh; inspect YAML/docs, report unrun checks.
