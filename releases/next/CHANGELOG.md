# RHDH Release next changelog

Changes between Backstage 1.54.7 (RHDH 2.1) and Backstage 1.58.0-next.2 (RHDH next) — 10 added, 0 removed, 206 upgraded, 4 unchanged packages.

## Summary

- [Newly added packages](#newly-added-packages): 10 packages
- [Breaking changes](#breaking-changes): 37 packages
- [Major version bumps](#major-version-bumps): 3 packages
- [0.x minor version bumps](#0x-minor-version-bumps): 7 packages
- [0.0.x patch version bumps](#00x-patch-version-bumps): 4 packages
- [0.x patch version bumps](#0x-patch-version-bumps): 90 packages
- [Other minor version bumps](#other-minor-version-bumps): 22 packages
- [Other patch version bumps](#other-patch-version-bumps): 7 packages
- [Excluded dependency updates](#excluded-dependency-updates): 36 packages

## Table of contents

- [Newly added packages](#newly-added-packages)
  - [`@backstage/cli-module-catalog` (new, 0.2.2-next.1)](#backstagecli-module-catalog-new-022-next1)
  - [`@backstage/cli-module-package-manager-yarn` (new, 0.1.6-next.1)](#backstagecli-module-package-manager-yarn-new-016-next1)
  - [`@backstage/cli-module-plugin-analyzer` (new, 0.1.0-next.0)](#backstagecli-module-plugin-analyzer-new-010-next0)
  - [`@backstage/cli-module-scaffolder` (new, 0.2.2-next.1)](#backstagecli-module-scaffolder-new-022-next1)
  - [`@backstage/cli-module-search` (new, 0.2.2-next.1)](#backstagecli-module-search-new-022-next1)
  - [`@backstage/frontend-adapter-react-router-v6` (new, 0.2.1-next.0)](#backstagefrontend-adapter-react-router-v6-new-021-next0)
  - [`@backstage/frontend-adapter-react-router-v7` (new, 0.2.1-next.0)](#backstagefrontend-adapter-react-router-v7-new-021-next0)
  - [`@backstage/frontend-adapter-tanstack-router` (new, 0.2.1-next.0)](#backstagefrontend-adapter-tanstack-router-new-021-next0)
  - [`@backstage/plugin-scaffolder-backend-module-workspace-database` (new, 0.1.3-next.1)](#backstageplugin-scaffolder-backend-module-workspace-database-new-013-next1)
  - [`@backstage/plugin-techdocs-backend-module-zensical` (new, 0.1.3-next.0)](#backstageplugin-techdocs-backend-module-zensical-new-013-next0)
- [Breaking changes](#breaking-changes)
  - [`@backstage/backend-defaults` (0.17.8 → 0.20.0-next.2)](#backstagebackend-defaults-0178--0200-next2)
  - [`@backstage/backend-dynamic-feature-service` (0.8.6 → 0.9.0-next.2)](#backstagebackend-dynamic-feature-service-086--090-next2)
  - [`@backstage/backend-plugin-api` (1.10.0 → 1.12.1-next.2)](#backstagebackend-plugin-api-1100--1121-next2)
  - [`@backstage/cli` (0.36.5 → 0.37.0-next.1)](#backstagecli-0365--0370-next1)
  - [`@backstage/cli-module-build` (0.1.7 → 0.2.0-next.1)](#backstagecli-module-build-017--020-next1)
  - [`@backstage/cli-node` (0.3.4 → 0.4.0-next.1)](#backstagecli-node-034--040-next1)
  - [`@backstage/connections` (0.3.0 → 0.5.0-next.0)](#backstageconnections-030--050-next0)
  - [`@backstage/core-compat-api` (0.5.14 → 0.6.1-next.1)](#backstagecore-compat-api-0514--061-next1)
  - [`@backstage/core-plugin-api` (1.12.9 → 1.13.1-next.0)](#backstagecore-plugin-api-1129--1131-next0)
  - [`@backstage/eslint-plugin` (0.3.2 → 0.4.0-next.0)](#backstageeslint-plugin-032--040-next0)
  - [`@backstage/filter-predicates` (0.1.4 → 0.2.1)](#backstagefilter-predicates-014--021)
  - [`@backstage/frontend-app-api` (0.16.7 → 1.0.2-next.1)](#backstagefrontend-app-api-0167--102-next1)
  - [`@backstage/frontend-plugin-api` (0.18.0 → 1.1.0-next.0)](#backstagefrontend-plugin-api-0180--110-next0)
  - [`@backstage/frontend-test-utils` (0.6.3 → 1.0.1-next.2)](#backstagefrontend-test-utils-063--101-next2)
  - [`@backstage/plugin-app` (0.5.2 → 0.6.2-next.2)](#backstageplugin-app-052--062-next2)
  - [`@backstage/plugin-app-react` (0.2.6 → 0.3.1-next.0)](#backstageplugin-app-react-026--031-next0)
  - [`@backstage/plugin-auth-backend` (0.30.0 → 0.32.0-next.2)](#backstageplugin-auth-backend-0300--0320-next2)
  - [`@backstage/plugin-auth-backend-module-atlassian-provider` (0.4.18 → 0.5.2-next.1)](#backstageplugin-auth-backend-module-atlassian-provider-0418--052-next1)
  - [`@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.19 → 0.5.0-next.1)](#backstageplugin-auth-backend-module-aws-alb-provider-0419--050-next1)
  - [`@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.4.18 → 0.5.4-next.2)](#backstageplugin-auth-backend-module-cloudflare-access-provider-0418--054-next2)
  - [`@backstage/plugin-auth-node` (0.7.5 → 0.8.0-next.1)](#backstageplugin-auth-node-075--080-next1)
  - [`@backstage/plugin-catalog-backend` (3.9.1 → 4.0.7-next.2)](#backstageplugin-catalog-backend-391--407-next2)
  - [`@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.7.15 → 0.9.2-next.2)](#backstageplugin-catalog-backend-module-incremental-ingestion-0715--092-next2)
  - [`@backstage/plugin-catalog-backend-module-ldap` (0.12.8 → 0.13.1-next.1)](#backstageplugin-catalog-backend-module-ldap-0128--0131-next1)
  - [`@backstage/plugin-catalog-react` (3.2.2 → 4.0.1-next.2)](#backstageplugin-catalog-react-322--401-next2)
  - [`@backstage/plugin-events-backend-module-azure` (0.2.34 → 0.3.1-next.0)](#backstageplugin-events-backend-module-azure-0234--031-next0)
  - [`@backstage/plugin-events-backend-module-github` (0.4.15 → 0.5.1-next.1)](#backstageplugin-events-backend-module-github-0415--051-next1)
  - [`@backstage/plugin-events-backend-module-gitlab` (0.3.15 → 0.4.1-next.0)](#backstageplugin-events-backend-module-gitlab-0315--041-next0)
  - [`@backstage/plugin-kubernetes-backend` (0.21.10 → 0.22.0-next.1)](#backstageplugin-kubernetes-backend-02110--0220-next1)
  - [`@backstage/plugin-kubernetes-node` (0.4.7 → 0.4.11-next.1)](#backstageplugin-kubernetes-node-047--0411-next1)
  - [`@backstage/plugin-kubernetes-react` (0.5.23 → 0.7.0-next.2)](#backstageplugin-kubernetes-react-0523--070-next2)
  - [`@backstage/plugin-scaffolder-backend-module-gcp` (0.2.24 → 0.3.1-next.2)](#backstageplugin-scaffolder-backend-module-gcp-0224--031-next2)
  - [`@backstage/plugin-scaffolder-backend-module-github` (0.9.13 → 0.10.5-next.2)](#backstageplugin-scaffolder-backend-module-github-0913--0105-next2)
  - [`@backstage/plugin-scaffolder-backend-module-sentry` (0.3.7 → 0.4.3-next.1)](#backstageplugin-scaffolder-backend-module-sentry-037--043-next1)
  - [`@backstage/plugin-search-backend-module-elasticsearch` (1.8.7 → 2.0.3-next.0)](#backstageplugin-search-backend-module-elasticsearch-187--203-next0)
  - [`@backstage/plugin-techdocs-node` (1.15.4 → 2.3.1-next.2)](#backstageplugin-techdocs-node-1154--231-next2)
  - [`@backstage/ui` (0.17.1 → 0.20.1-next.0)](#backstageui-0171--0201-next0)
- [Major version bumps](#major-version-bumps)
  - [`@backstage/frontend-dev-utils` (0.1.5 → 1.0.1-next.1)](#backstagefrontend-dev-utils-015--101-next1)
  - [`@backstage/plugin-scaffolder-node` (0.13.6 → 2.0.0-next.2)](#backstageplugin-scaffolder-node-0136--200-next2)
  - [`@backstage/plugin-scaffolder-react` (2.0.3 → 3.1.0-next.2)](#backstageplugin-scaffolder-react-203--310-next2)
- [0.x minor version bumps](#0x-minor-version-bumps)
  - [`@backstage/plugin-catalog-backend-module-github` (0.13.5 → 0.14.4-next.2)](#backstageplugin-catalog-backend-module-github-0135--0144-next2)
  - [`@backstage/plugin-catalog-graph` (0.6.7 → 0.7.0-next.2)](#backstageplugin-catalog-graph-067--070-next2)
  - [`@backstage/plugin-events-node` (0.4.25 → 0.5.1-next.0)](#backstageplugin-events-node-0425--051-next0)
  - [`@backstage/plugin-kubernetes-common` (0.9.12 → 0.10.0-next.0)](#backstageplugin-kubernetes-common-0912--0100-next0)
  - [`@backstage/plugin-notifications` (0.5.20 → 0.6.3-next.2)](#backstageplugin-notifications-0520--063-next2)
  - [`@backstage/plugin-org` (0.7.8 → 0.8.2-next.2)](#backstageplugin-org-078--082-next2)
  - [`@backstage/plugin-scaffolder-backend-module-gitlab` (0.11.10 → 0.12.5-next.2)](#backstageplugin-scaffolder-backend-module-gitlab-01110--0125-next2)
- [0.0.x patch version bumps](#00x-patch-version-bumps)
  - [`@backstage/plugin-kubernetes-cluster` (0.0.40 → 0.0.44-next.2)](#backstageplugin-kubernetes-cluster-0040--0044-next2)
  - [`@backstage/plugin-signals` (0.0.34 → 0.0.38-next.2)](#backstageplugin-signals-0034--0038-next2)
  - [`@backstage/plugin-signals-react` (0.0.25 → 0.0.29-next.1)](#backstageplugin-signals-react-0025--0029-next1)
  - [`@backstage/release-manifests` (0.0.14 → 0.0.16)](#backstagerelease-manifests-0014--0016)
- [0.x patch version bumps](#0x-patch-version-bumps)
  - [`@backstage/backend-openapi-utils` (0.7.1 → 0.7.5-next.1)](#backstagebackend-openapi-utils-071--075-next1)
  - [`@backstage/cli-common` (0.3.0 → 0.3.3)](#backstagecli-common-030--033)
  - [`@backstage/cli-defaults` (0.1.5 → 0.1.9-next.1)](#backstagecli-defaults-015--019-next1)
  - [`@backstage/cli-module-actions` (0.1.3 → 0.1.6-next.1)](#backstagecli-module-actions-013--016-next1)
  - [`@backstage/cli-module-auth` (0.1.4 → 0.1.7-next.1)](#backstagecli-module-auth-014--017-next1)
  - [`@backstage/cli-module-info` (0.1.4 → 0.1.7-next.1)](#backstagecli-module-info-014--017-next1)
  - [`@backstage/cli-module-lint` (0.1.5 → 0.1.8-next.1)](#backstagecli-module-lint-015--018-next1)
  - [`@backstage/cli-module-maintenance` (0.1.4 → 0.1.8-next.1)](#backstagecli-module-maintenance-014--018-next1)
  - [`@backstage/cli-module-migrate` (0.2.1 → 0.2.4-next.1)](#backstagecli-module-migrate-021--024-next1)
  - [`@backstage/cli-module-new` (0.1.6 → 0.1.10-next.1)](#backstagecli-module-new-016--0110-next1)
  - [`@backstage/cli-module-test-jest` (0.1.5 → 0.1.9-next.1)](#backstagecli-module-test-jest-015--019-next1)
  - [`@backstage/core-components` (0.18.13 → 0.18.17-next.2)](#backstagecore-components-01813--01817-next2)
  - [`@backstage/create-app` (0.9.1 → 0.9.5-next.2)](#backstagecreate-app-091--095-next2)
  - [`@backstage/frontend-defaults` (0.5.5 → 0.5.9-next.1)](#backstagefrontend-defaults-055--059-next1)
  - [`@backstage/frontend-dynamic-feature-loader` (0.1.15 → 0.1.19-next.1)](#backstagefrontend-dynamic-feature-loader-0115--0119-next1)
  - [`@backstage/integration-aws-node` (0.2.1 → 0.2.5-next.0)](#backstageintegration-aws-node-021--025-next0)
  - [`@backstage/module-federation-common` (0.1.4 → 0.1.8-next.0)](#backstagemodule-federation-common-014--018-next0)
  - [`@backstage/plugin-api-docs` (0.14.4 → 0.14.10-next.2)](#backstageplugin-api-docs-0144--01410-next2)
  - [`@backstage/plugin-api-docs-module-protoc-gen-doc` (0.1.11 → 0.1.12)](#backstageplugin-api-docs-module-protoc-gen-doc-0111--0112)
  - [`@backstage/plugin-app-backend` (0.5.17 → 0.5.21-next.1)](#backstageplugin-app-backend-0517--0521-next1)
  - [`@backstage/plugin-app-module-user-settings` (0.1.1 → 0.1.5-next.2)](#backstageplugin-app-module-user-settings-011--015-next2)
  - [`@backstage/plugin-app-visualizer` (0.2.7 → 0.2.11-next.1)](#backstageplugin-app-visualizer-027--0211-next1)
  - [`@backstage/plugin-auth` (0.1.11 → 0.1.15-next.1)](#backstageplugin-auth-0111--0115-next1)
  - [`@backstage/plugin-auth-backend-module-auth0-provider` (0.4.4 → 0.4.9-next.2)](#backstageplugin-auth-backend-module-auth0-provider-044--049-next2)
  - [`@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.23 → 0.2.27-next.1)](#backstageplugin-auth-backend-module-azure-easyauth-provider-0223--0227-next1)
  - [`@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.18 → 0.3.22-next.1)](#backstageplugin-auth-backend-module-bitbucket-provider-0318--0322-next1)
  - [`@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.18 → 0.2.22-next.1)](#backstageplugin-auth-backend-module-bitbucket-server-provider-0218--0222-next1)
  - [`@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.18 → 0.4.22-next.1)](#backstageplugin-auth-backend-module-gcp-iap-provider-0418--0422-next1)
  - [`@backstage/plugin-auth-backend-module-github-provider` (0.5.6 → 0.5.10-next.1)](#backstageplugin-auth-backend-module-github-provider-056--0510-next1)
  - [`@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.6 → 0.4.10-next.1)](#backstageplugin-auth-backend-module-gitlab-provider-046--0410-next1)
  - [`@backstage/plugin-auth-backend-module-google-provider` (0.3.18 → 0.3.22-next.1)](#backstageplugin-auth-backend-module-google-provider-0318--0322-next1)
  - [`@backstage/plugin-auth-backend-module-guest-provider` (0.2.22 → 0.2.26-next.1)](#backstageplugin-auth-backend-module-guest-provider-0222--0226-next1)
  - [`@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.18 → 0.3.22-next.1)](#backstageplugin-auth-backend-module-microsoft-provider-0318--0322-next1)
  - [`@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.18 → 0.4.22-next.1)](#backstageplugin-auth-backend-module-oauth2-provider-0418--0422-next1)
  - [`@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.2 → 0.3.6-next.1)](#backstageplugin-auth-backend-module-oauth2-proxy-provider-032--036-next1)
  - [`@backstage/plugin-auth-backend-module-oidc-provider` (0.4.20 → 0.4.24-next.1)](#backstageplugin-auth-backend-module-oidc-provider-0420--0424-next1)
  - [`@backstage/plugin-auth-backend-module-okta-provider` (0.2.18 → 0.2.22-next.1)](#backstageplugin-auth-backend-module-okta-provider-0218--0222-next1)
  - [`@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.18 → 0.3.22-next.1)](#backstageplugin-auth-backend-module-onelogin-provider-0318--0322-next1)
  - [`@backstage/plugin-auth-backend-module-openshift-provider` (0.1.10 → 0.1.14-next.1)](#backstageplugin-auth-backend-module-openshift-provider-0110--0114-next1)
  - [`@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.17 → 0.3.21-next.1)](#backstageplugin-auth-backend-module-pinniped-provider-0317--0321-next1)
  - [`@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.17 → 0.5.21-next.1)](#backstageplugin-auth-backend-module-vmware-cloud-provider-0517--0521-next1)
  - [`@backstage/plugin-auth-react` (0.1.30 → 0.1.34-next.1)](#backstageplugin-auth-react-0130--0134-next1)
  - [`@backstage/plugin-bitbucket-cloud-common` (0.3.12 → 0.3.16-next.1)](#backstageplugin-bitbucket-cloud-common-0312--0316-next1)
  - [`@backstage/plugin-catalog-backend-module-ai-model` (0.1.3 → 0.1.7-next.1)](#backstageplugin-catalog-backend-module-ai-model-013--017-next1)
  - [`@backstage/plugin-catalog-backend-module-aws` (0.4.27 → 0.4.31-next.2)](#backstageplugin-catalog-backend-module-aws-0427--0431-next2)
  - [`@backstage/plugin-catalog-backend-module-azure` (0.3.21 → 0.3.26-next.2)](#backstageplugin-catalog-backend-module-azure-0321--0326-next2)
  - [`@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.14 → 0.5.18-next.2)](#backstageplugin-catalog-backend-module-bitbucket-cloud-0514--0518-next2)
  - [`@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.14 → 0.5.18-next.2)](#backstageplugin-catalog-backend-module-bitbucket-server-0514--0518-next2)
  - [`@backstage/plugin-catalog-backend-module-gitea` (0.1.15 → 0.1.19-next.2)](#backstageplugin-catalog-backend-module-gitea-0115--0119-next2)
  - [`@backstage/plugin-catalog-backend-module-github-org` (0.3.25 → 0.3.29-next.1)](#backstageplugin-catalog-backend-module-github-org-0325--0329-next1)
  - [`@backstage/plugin-catalog-backend-module-gitlab` (0.8.7 → 0.8.12-next.2)](#backstageplugin-catalog-backend-module-gitlab-087--0812-next2)
  - [`@backstage/plugin-catalog-backend-module-msgraph` (0.10.5 → 0.10.9-next.1)](#backstageplugin-catalog-backend-module-msgraph-0105--0109-next1)
  - [`@backstage/plugin-catalog-backend-module-puppetdb` (0.2.25 → 0.2.29-next.1)](#backstageplugin-catalog-backend-module-puppetdb-0225--0229-next1)
  - [`@backstage/plugin-catalog-backend-module-unprocessed` (0.6.15 → 0.6.19-next.1)](#backstageplugin-catalog-backend-module-unprocessed-0615--0619-next1)
  - [`@backstage/plugin-catalog-import` (0.13.17 → 0.13.21-next.1)](#backstageplugin-catalog-import-01317--01321-next1)
  - [`@backstage/plugin-catalog-unprocessed-entities` (0.2.34 → 0.2.38-next.1)](#backstageplugin-catalog-unprocessed-entities-0234--0238-next1)
  - [`@backstage/plugin-config-schema` (0.1.83 → 0.1.87-next.2)](#backstageplugin-config-schema-0183--0187-next2)
  - [`@backstage/plugin-devtools` (0.1.42 → 0.1.46-next.1)](#backstageplugin-devtools-0142--0146-next1)
  - [`@backstage/plugin-devtools-react` (0.2.5 → 0.2.9-next.0)](#backstageplugin-devtools-react-025--029-next0)
  - [`@backstage/plugin-events-backend` (0.6.5 → 0.6.9-next.0)](#backstageplugin-events-backend-065--069-next0)
  - [`@backstage/plugin-events-backend-module-google-pubsub` (0.2.6 → 0.2.10-next.0)](#backstageplugin-events-backend-module-google-pubsub-026--0210-next0)
  - [`@backstage/plugin-home` (0.9.9 → 0.9.13-next.2)](#backstageplugin-home-099--0913-next2)
  - [`@backstage/plugin-home-react` (0.1.41 → 0.1.45-next.2)](#backstageplugin-home-react-0141--0145-next2)
  - [`@backstage/plugin-kubernetes` (0.12.22 → 0.12.26-next.2)](#backstageplugin-kubernetes-01222--01226-next2)
  - [`@backstage/plugin-mcp-actions-backend` (0.2.1 → 0.2.5-next.1)](#backstageplugin-mcp-actions-backend-021--025-next1)
  - [`@backstage/plugin-mui-to-bui` (0.2.10 → 0.2.14-next.1)](#backstageplugin-mui-to-bui-0210--0214-next1)
  - [`@backstage/plugin-notifications-backend` (0.6.8 → 0.6.12-next.1)](#backstageplugin-notifications-backend-068--0612-next1)
  - [`@backstage/plugin-notifications-backend-module-email` (0.3.24 → 0.3.28-next.1)](#backstageplugin-notifications-backend-module-email-0324--0328-next1)
  - [`@backstage/plugin-notifications-backend-module-slack` (0.4.5 → 0.4.9-next.1)](#backstageplugin-notifications-backend-module-slack-045--049-next1)
  - [`@backstage/plugin-notifications-node` (0.2.29 → 0.2.33-next.0)](#backstageplugin-notifications-node-0229--0233-next0)
  - [`@backstage/plugin-org-react` (0.1.53 → 0.1.57-next.1)](#backstageplugin-org-react-0153--0157-next1)
  - [`@backstage/plugin-permission-react` (0.5.4 → 0.5.8-next.1)](#backstageplugin-permission-react-054--058-next1)
  - [`@backstage/plugin-proxy-backend` (0.6.17 → 0.6.21-next.1)](#backstageplugin-proxy-backend-0617--0621-next1)
  - [`@backstage/plugin-scaffolder-backend-module-azure` (0.2.25 → 0.2.29-next.2)](#backstageplugin-scaffolder-backend-module-azure-0225--0229-next2)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.10 → 0.3.14-next.2)](#backstageplugin-scaffolder-backend-module-bitbucket-cloud-0310--0314-next2)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.25 → 0.2.29-next.2)](#backstageplugin-scaffolder-backend-module-bitbucket-server-0225--0229-next2)
  - [`@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.25 → 0.3.29-next.2)](#backstageplugin-scaffolder-backend-module-confluence-to-markdown-0325--0329-next2)
  - [`@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.26 → 0.3.30-next.2)](#backstageplugin-scaffolder-backend-module-cookiecutter-0326--0330-next2)
  - [`@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.25 → 0.4.29-next.1)](#backstageplugin-scaffolder-backend-module-yeoman-0425--0429-next1)
  - [`@backstage/plugin-scaffolder-node-test-utils` (0.3.14 → 0.3.18-next.1)](#backstageplugin-scaffolder-node-test-utils-0314--0318-next1)
  - [`@backstage/plugin-search-backend-module-catalog` (0.3.18 → 0.3.22-next.1)](#backstageplugin-search-backend-module-catalog-0318--0322-next1)
  - [`@backstage/plugin-search-backend-module-explore` (0.3.17 → 0.3.21-next.0)](#backstageplugin-search-backend-module-explore-0317--0321-next0)
  - [`@backstage/plugin-search-backend-module-pg` (0.5.58 → 0.5.62-next.0)](#backstageplugin-search-backend-module-pg-0558--0562-next0)
  - [`@backstage/plugin-search-backend-module-techdocs` (0.4.17 → 0.4.21-next.1)](#backstageplugin-search-backend-module-techdocs-0417--0421-next1)
  - [`@backstage/plugin-signals-backend` (0.3.18 → 0.3.22-next.0)](#backstageplugin-signals-backend-0318--0322-next0)
  - [`@backstage/plugin-techdocs-common` (0.1.1 → 0.1.3)](#backstageplugin-techdocs-common-011--013)
  - [`@backstage/plugin-user-settings` (0.9.6 → 0.9.10-next.2)](#backstageplugin-user-settings-096--0910-next2)
  - [`@backstage/plugin-user-settings-backend` (0.4.6 → 0.4.10-next.1)](#backstageplugin-user-settings-backend-046--0410-next1)
  - [`@backstage/repo-tools` (0.19.0 → 0.19.4-next.2)](#backstagerepo-tools-0190--0194-next2)
  - [`@backstage/theme` (0.7.3 → 0.7.5-next.0)](#backstagetheme-073--075-next0)
- [Other minor version bumps](#other-minor-version-bumps)
  - [`@backstage/app-defaults` (1.7.11 → 1.8.1-next.2)](#backstageapp-defaults-1711--181-next2)
  - [`@backstage/backend-app-api` (1.7.3 → 1.9.1-next.0)](#backstagebackend-app-api-173--191-next0)
  - [`@backstage/backend-test-utils` (1.11.6 → 1.13.0-next.2)](#backstagebackend-test-utils-1116--1130-next2)
  - [`@backstage/dev-utils` (1.1.26 → 1.2.1-next.2)](#backstagedev-utils-1126--121-next2)
  - [`@backstage/errors` (1.3.1 → 1.4.0)](#backstageerrors-131--140)
  - [`@backstage/integration` (2.1.1 → 2.4.0-next.1)](#backstageintegration-211--240-next1)
  - [`@backstage/integration-react` (1.2.21 → 1.3.1-next.2)](#backstageintegration-react-1221--131-next2)
  - [`@backstage/plugin-catalog` (2.0.8 → 2.1.1-next.2)](#backstageplugin-catalog-208--211-next2)
  - [`@backstage/plugin-catalog-common` (1.1.10 → 1.2.2)](#backstageplugin-catalog-common-1110--122)
  - [`@backstage/plugin-scaffolder` (1.38.2 → 1.41.1-next.2)](#backstageplugin-scaffolder-1382--1411-next2)
  - [`@backstage/plugin-scaffolder-backend` (4.1.0 → 4.3.2-next.2)](#backstageplugin-scaffolder-backend-410--432-next2)
  - [`@backstage/plugin-scaffolder-common` (2.2.3 → 2.4.1-next.1)](#backstageplugin-scaffolder-common-223--241-next1)
  - [`@backstage/plugin-search` (1.7.7 → 1.8.1-next.2)](#backstageplugin-search-177--181-next2)
  - [`@backstage/plugin-search-react` (1.11.7 → 1.12.1-next.2)](#backstageplugin-search-react-1117--1121-next2)
  - [`@backstage/plugin-techdocs` (1.18.0 → 1.20.1-next.2)](#backstageplugin-techdocs-1180--1201-next2)
  - [`@backstage/plugin-techdocs-addons-test-utils` (2.0.8 → 2.1.1-next.1)](#backstageplugin-techdocs-addons-test-utils-208--211-next1)
  - [`@backstage/plugin-techdocs-backend` (2.2.4 → 2.4.4-next.2)](#backstageplugin-techdocs-backend-224--244-next2)
  - [`@backstage/plugin-techdocs-module-addons-contrib` (1.1.39 → 1.2.1-next.1)](#backstageplugin-techdocs-module-addons-contrib-1139--121-next1)
  - [`@backstage/plugin-techdocs-react` (1.3.14 → 1.5.1-next.1)](#backstageplugin-techdocs-react-1314--151-next1)
  - [`@backstage/test-utils` (1.7.21 → 1.8.1-next.2)](#backstagetest-utils-1721--181-next2)
  - [`@backstage/version-bridge` (1.0.12 → 1.1.0)](#backstageversion-bridge-1012--110)
  - [`@techdocs/cli` (1.11.4 → 1.15.1-next.1)](#techdocscli-1114--1151-next1)
- [Other patch version bumps](#other-patch-version-bumps)
  - [`@backstage/catalog-client` (1.16.1 → 1.16.4)](#backstagecatalog-client-1161--1164)
  - [`@backstage/catalog-model` (1.10.0 → 1.10.3)](#backstagecatalog-model-1100--1103)
  - [`@backstage/config` (1.3.8 → 1.3.11)](#backstageconfig-138--1311)
  - [`@backstage/config-loader` (1.11.2 → 1.11.5)](#backstageconfig-loader-1112--1115)
  - [`@backstage/core-app-api` (1.20.4 → 1.20.9-next.2)](#backstagecore-app-api-1204--1209-next2)
  - [`@backstage/plugin-search-backend` (2.1.6 → 2.1.10-next.0)](#backstageplugin-search-backend-216--2110-next0)
  - [`@backstage/plugin-search-backend-node` (1.4.7 → 1.4.11-next.0)](#backstageplugin-search-backend-node-147--1411-next0)
- [Excluded dependency updates](#excluded-dependency-updates)

## Newly added packages

### `@backstage/cli-module-catalog` (new, [0.2.2-next.1](../../changelogs/@backstage/cli-module-catalog.md#022-next1))

#### 0.2.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands take their main input as a positional argument: an entity or template reference, a file path (or `-` for standard input) for `catalog validate` and `template dry-run`, a URL for `catalog register`, and the search terms for `search` and `docs search`. Repeatable `key=value` flags are used for filters, template values, and secrets, and comma-separated lists for `--fields`. Unknown flags are rejected.

  The commands that list results, `catalog list`, `template list`, `search`, and `docs search`, support `--output human` (the default) or `--output json`, along with `--limit` and `--cursor` for paging. Each command prints a single page. Human output shows how many results were shown and, when more are available, prints the `--cursor` value to continue from. All other commands always print JSON. `catalog validate` checks every entity in a multi-document YAML file and prints a JSON array with one result per entity. `catalog validate` and `template dry-run` exit with a non-zero code when the input is invalid, while connection and authentication problems are reported as errors.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

#### 0.2.0-next.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands support human-readable and JSON output, positional entity and template references, repeatable `key=value` filters and inputs, comma-separated fields and search types, and file-based catalog entity and template input.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

### `@backstage/cli-module-package-manager-yarn` (new, [0.1.6-next.1](../../changelogs/@backstage/cli-module-package-manager-yarn.md#016-next1))

#### 0.1.6-next.0

##### Patch Changes

- [`2277b95`](https://github.com/backstage/backstage/commit/2277b95): Updated `@yarnpkg/core` to `^4.9.3`, which fixes the broken `got` dependency published in `@yarnpkg/core@4.9.2`. The `pm verify-patches` command now works out of the box again, without adding any Yarn packages or resolutions to your project. If you added `@yarnpkg/cli`, `@yarnpkg/core`, `@yarnpkg/plugin-patch` or the `@yarnpkg/core/got` resolution to your root `package.json` for this command, you can remove them.

#### 0.1.5

##### Patch Changes

- [`1cffd6f`](https://github.com/backstage/backstage/commit/1cffd6f): Made `@yarnpkg/cli`, `@yarnpkg/core`, and `@yarnpkg/plugin-patch` optional peer dependencies. `@yarnpkg/core@4.9.2` was published with a dependency on a patch file that only exists in the Yarn repository, which made installation fail for all projects depending on this module. To use the `pm verify-patches` command until this is fixed upstream, add these packages as `devDependencies` in your root `package.json`, together with the resolution `"@yarnpkg/core/got": "npm:^11.8.6"`. They will become regular dependencies again once a fixed version of `@yarnpkg/core` is published.

#### 0.1.5-next.0

##### Patch Changes

- [`1cffd6f`](https://github.com/backstage/backstage/commit/1cffd6f): Made `@yarnpkg/cli`, `@yarnpkg/core`, and `@yarnpkg/plugin-patch` optional peer dependencies. `@yarnpkg/core@4.9.2` was published with a dependency on a patch file that only exists in the Yarn repository, which made installation fail for all projects depending on this module. To use the `pm verify-patches` command until this is fixed upstream, add these packages as `devDependencies` in your root `package.json`, together with the resolution `"@yarnpkg/core/got": "npm:^11.8.6"`. They will become regular dependencies again once a fixed version of `@yarnpkg/core` is published.

#### 0.1.4

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.1.3

##### Patch Changes

- [`84cfb88`](https://github.com/backstage/backstage/commit/84cfb88): Added a conservative `--fix` mode to `backstage-cli pm verify-patches` that can
  update project-owned Backstage package patches when an automated release
  upgrade leaves them pinned to older versions. The repair requires Yarn 3 or
  later.
- [`673a35d`](https://github.com/backstage/backstage/commit/673a35d): Fixed `backstage-cli pm verify-patches` failing to load unless projects installed the Yarn CLI package separately.

#### 0.1.3-next.2

##### Patch Changes

- [`84cfb88`](https://github.com/backstage/backstage/commit/84cfb88): Added a conservative `--fix` mode to `backstage-cli pm verify-patches` that can
  update project-owned Backstage package patches when an automated release
  upgrade leaves them pinned to older versions. The repair requires Yarn 3 or
  later.

#### 0.1.3-next.0

##### Patch Changes

- [`673a35d`](https://github.com/backstage/backstage/commit/673a35d): Fixed `backstage-cli pm verify-patches` failing to load unless projects installed the Yarn CLI package separately.

#### 0.1.1

##### Patch Changes

- [`de957f6`](https://github.com/backstage/backstage/commit/de957f6): Added `@backstage/cli-module-package-manager-yarn` with `backstage-cli pm
verify-patches` to validate Yarn patch references, local patch files,
  lockfile consistency, and patched Backstage package versions against the
  selected Backstage release. The command is included in
  `@backstage/cli-defaults`.
- [`ce2a9c2`](https://github.com/backstage/backstage/commit/ce2a9c2): The `pm verify-patches` command now reports root-level Yarn resolutions that no longer match any dependency request in the lockfile.
- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Yarn tooling dependencies to versions that avoid known security vulnerabilities.

#### 0.1.1-next.1

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Yarn tooling dependencies to versions that avoid known security vulnerabilities.

#### 0.1.1-next.0

##### Patch Changes

- [`de957f6`](https://github.com/backstage/backstage/commit/de957f6): Added `@backstage/cli-module-package-manager-yarn` with `backstage-cli pm
verify-patches` to validate Yarn patch references, local patch files,
  lockfile consistency, and patched Backstage package versions against the
  selected Backstage release. The command is included in
  `@backstage/cli-defaults`.

### `@backstage/cli-module-plugin-analyzer` (new, [0.1.0-next.0](../../changelogs/@backstage/cli-module-plugin-analyzer.md#010-next0))

#### 0.1.0-next.0

##### Minor Changes

- [`7c64d87`](https://github.com/backstage/backstage/commit/7c64d87): Added an opt-in CLI module to measure the eager size of frontend feature entry points and check a repository-wide compressed byte budget with per-package overrides in CI. Over-budget entries show the feature's own size and its largest dependencies, with a representative import path for each traceable dependency. Use `--output json` for a machine-readable report.

### `@backstage/cli-module-scaffolder` (new, [0.2.2-next.1](../../changelogs/@backstage/cli-module-scaffolder.md#022-next1))

#### 0.2.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands take their main input as a positional argument: an entity or template reference, a file path (or `-` for standard input) for `catalog validate` and `template dry-run`, a URL for `catalog register`, and the search terms for `search` and `docs search`. Repeatable `key=value` flags are used for filters, template values, and secrets, and comma-separated lists for `--fields`. Unknown flags are rejected.

  The commands that list results, `catalog list`, `template list`, `search`, and `docs search`, support `--output human` (the default) or `--output json`, along with `--limit` and `--cursor` for paging. Each command prints a single page. Human output shows how many results were shown and, when more are available, prints the `--cursor` value to continue from. All other commands always print JSON. `catalog validate` checks every entity in a multi-document YAML file and prints a JSON array with one result per entity. `catalog validate` and `template dry-run` exit with a non-zero code when the input is invalid, while connection and authentication problems are reported as errors.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

#### 0.2.0-next.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands support human-readable and JSON output, positional entity and template references, repeatable `key=value` filters and inputs, comma-separated fields and search types, and file-based catalog entity and template input.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

### `@backstage/cli-module-search` (new, [0.2.2-next.1](../../changelogs/@backstage/cli-module-search.md#022-next1))

#### 0.2.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands take their main input as a positional argument: an entity or template reference, a file path (or `-` for standard input) for `catalog validate` and `template dry-run`, a URL for `catalog register`, and the search terms for `search` and `docs search`. Repeatable `key=value` flags are used for filters, template values, and secrets, and comma-separated lists for `--fields`. Unknown flags are rejected.

  The commands that list results, `catalog list`, `template list`, `search`, and `docs search`, support `--output human` (the default) or `--output json`, along with `--limit` and `--cursor` for paging. Each command prints a single page. Human output shows how many results were shown and, when more are available, prints the `--cursor` value to continue from. All other commands always print JSON. `catalog validate` checks every entity in a multi-document YAML file and prints a JSON array with one result per entity. `catalog validate` and `template dry-run` exit with a non-zero code when the input is invalid, while connection and authentication problems are reported as errors.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

#### 0.2.0-next.0

##### Minor Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands support human-readable and JSON output, positional entity and template references, repeatable `key=value` filters and inputs, comma-separated fields and search types, and file-based catalog entity and template input.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

### `@backstage/frontend-adapter-react-router-v6` (new, [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v6.md#021-next0))

#### 0.2.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `ReactRouterV6PageRouter` for page-scoped React Router v6 routing with app-owned history; React Router v6 is a peer dependency. Render it inside a lazily loaded page or sub-page component to support relative links, nested routes, and route parameters. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-react-router-v6) for setup and nesting examples.

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.

#### 0.2.0-next.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `ReactRouterV6PageRouter` for page-scoped React Router v6 routing with app-owned history; React Router v6 is a peer dependency. Render it inside a lazily loaded page or sub-page component to support relative links, nested routes, and route parameters. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-react-router-v6) for setup and nesting examples.

### `@backstage/frontend-adapter-react-router-v7` (new, [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v7.md#021-next0))

#### 0.2.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `ReactRouterV7PageRouter` for page-scoped React Router v7 routing with app-owned history; React Router v7 is a peer dependency. Render it inside a lazily loaded page or sub-page component to support relative links, nested routes, and route parameters. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-react-router-v7) for setup and nesting examples.

##### Patch Changes

- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.

#### 0.2.0-next.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `ReactRouterV7PageRouter` for page-scoped React Router v7 routing with app-owned history; React Router v7 is a peer dependency. Render it inside a lazily loaded page or sub-page component to support relative links, nested routes, and route parameters. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-react-router-v7) for setup and nesting examples.

### `@backstage/frontend-adapter-tanstack-router` (new, [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-tanstack-router.md#021-next0))

#### 0.2.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `TanStackPageRouter` for page-scoped TanStack routing with app-owned history, including `createTanStackPageRouter` and `TanStackPageContent` for plugin-owned route trees; `@tanstack/react-router` and `@tanstack/history` are peer dependencies. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [TanStack page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-tanstack-router) for setup, navigation blockers, and custom history requirements.

##### Patch Changes

- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.

#### 0.2.0-next.0

##### Minor Changes

- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): Added `TanStackPageRouter` for page-scoped TanStack routing with app-owned history, including `createTanStackPageRouter` and `TanStackPageContent` for plugin-owned route trees; `@tanstack/react-router` and `@tanstack/history` are peer dependencies. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [TanStack page router guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#use-tanstack-router) for setup, navigation blockers, and custom history requirements.

### `@backstage/plugin-scaffolder-backend-module-workspace-database` (new, [0.1.3-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-workspace-database.md#013-next1))

#### 0.1.2

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.

#### 0.1.0

##### Minor Changes

- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added task recovery feature with new `scaffolder.taskRecovery` config section. When enabled, tasks that crash or timeout are automatically recovered and resume from the last completed step, task secrets are retained until the task reaches a terminal state so recovery can continue, and completed step outputs are persisted. Enabling recovery applies to all scaffolder tasks, so actions used by those tasks should be idempotent or use checkpoints. When recovery is disabled (the default), the previous behavior is unchanged: secrets are cleared as soon as a task is claimed and retries re-run every step. The new config consolidates previous experimental flags (`EXPERIMENTAL_recoverTasks`, `EXPERIMENTAL_workspaceSerialization`, `EXPERIMENTAL_recoverTasksTimeout`) which remain supported as fallbacks. The legacy workspace provider setting continues to select a provider only when `EXPERIMENTAL_workspaceSerialization` is `true`.

  Workspace serialization for task recovery now requires installing a separate workspace provider module, including when you use the legacy configuration. For development, use `@backstage/plugin-scaffolder-backend-module-workspace-database` (50 MB limit, not recommended for production). On first startup, that module migrates existing database workspace snapshots from the legacy task storage. For production, use `@backstage/plugin-scaffolder-backend-module-gcp` or a similar external storage provider. The scaffolder rejects a configured provider that has not been installed and registered.

  Enabling crash recovery does not keep completed task event streams open; normal task completion remains terminal for event-stream clients.

#### 0.1.0-next.0

##### Minor Changes

- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added task recovery feature with new `scaffolder.taskRecovery` config section. When enabled, tasks that crash or timeout are automatically recovered and resume from the last completed step, task secrets are retained until the task reaches a terminal state so recovery can continue, and completed step outputs are persisted. Enabling recovery applies to all scaffolder tasks, so actions used by those tasks should be idempotent or use checkpoints. When recovery is disabled (the default), the previous behavior is unchanged: secrets are cleared as soon as a task is claimed and retries re-run every step. The new config consolidates previous experimental flags (`EXPERIMENTAL_recoverTasks`, `EXPERIMENTAL_workspaceSerialization`, `EXPERIMENTAL_recoverTasksTimeout`) which remain supported as fallbacks. The legacy workspace provider setting continues to select a provider only when `EXPERIMENTAL_workspaceSerialization` is `true`.

  Workspace serialization for task recovery now requires installing a separate workspace provider module, including when you use the legacy configuration. For development, use `@backstage/plugin-scaffolder-backend-module-workspace-database` (50 MB limit, not recommended for production). On first startup, that module migrates existing database workspace snapshots from the legacy task storage. For production, use `@backstage/plugin-scaffolder-backend-module-gcp` or a similar external storage provider. The scaffolder rejects a configured provider that has not been installed and registered.

  Enabling crash recovery does not keep completed task event streams open; normal task completion remains terminal for event-stream clients.

### `@backstage/plugin-techdocs-backend-module-zensical` (new, [0.1.3-next.0](../../changelogs/@backstage/plugin-techdocs-backend-module-zensical.md#013-next0))

#### 0.1.2

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.1.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): New module that adds [Zensical](https://zensical.org) as an experimental TechDocs documentation engine. Opt entities in with the `backstage.io/techdocs-engine: zensical` annotation, or set `techdocs.generator.defaultEngine: zensical`. See [Zensical Engine](https://backstage.io/docs/features/techdocs/engines-zensical) for setup and configuration.

##### Patch Changes

- [`bc73976`](https://github.com/backstage/backstage/commit/bc73976): Restricts `markdown_extensions` in `mkdocs.yml` to known extension names before documentation generation, in both the MkDocs and Zensical engines. Extension names outside the permitted set are removed from the configuration with a warning. Allow additional extensions, for example from a custom build image, with the new `techdocs.generator.mkdocs.dangerouslyAllowAdditionalExtensions` configuration, or the `--dangerouslyAllowAdditionalExtensions` flag when using the TechDocs CLI.

#### 0.1.0-next.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): New module that adds [Zensical](https://zensical.org) as an experimental TechDocs documentation engine. Opt entities in with the `backstage.io/techdocs-engine: zensical` annotation, or set `techdocs.generator.defaultEngine: zensical`. See [Zensical Engine](https://backstage.io/docs/features/techdocs/engines-zensical) for setup and configuration.

## Breaking changes

### `@backstage/backend-defaults` (0.17.8 → [0.20.0-next.2](../../changelogs/@backstage/backend-defaults.md#0200-next2))

#### 0.20.0-next.2

##### Patch Changes

- [`9c800c1`](https://github.com/backstage/backstage/commit/9c800c1): The auth key store and the scheduler now find their database migrations when dependencies are not hoisted, so a backend installed with pnpm without hoisting or with its global virtual store starts again.
- [`e540019`](https://github.com/backstage/backstage/commit/e540019): Plugin-to-plugin tokens now include an `iss` (issuer) claim set to the external base URL of the issuing plugin. Backends on older versions ignore the claim.
- [`411a942`](https://github.com/backstage/backstage/commit/411a942): Added an experimental `auth.experimentalUserIdentityProofIssuer` configuration option to the auth backend. When enabled, the limited user tokens that backends send along with on-behalf-of requests include an `iss` (issuer) claim set to the external base URL of the auth backend. Only enable the option once every backend in your deployment has been upgraded to a version of `@backstage/backend-defaults` that supports it, otherwise on-behalf-of requests from backends running older versions will fail.

  User tokens issued by the auth backend also include a `uipc` claim, which lists the claims that make up the limited user token. Backends use it to create limited user tokens for on-behalf-of requests, and fall back to the previous set of claims for user tokens from older auth backends.

- [`8ba64d8`](https://github.com/backstage/backstage/commit/8ba64d8): Tightened how backends fetch signing keys for plugin-to-plugin tokens. The check that a calling plugin publishes signing keys no longer follows redirects, requires a `200` response, and times out after 5 seconds, matching the rules used when fetching the keys themselves. The limit on how often unknown signing keys can trigger a key refresh now applies separately to each key set location, so that tokens from one issuer can't exhaust it for others.
- [`de7d93e`](https://github.com/backstage/backstage/commit/de7d93e): The scheduler now reports task runs that it aborted according to why it aborted them, instead of treating every error thrown after an abort as a task failure:

  - Runs stopped by a shutdown or a cancellation are no longer logged as errors. Errors that a task throws after being stopped this way are only logged at debug level. Runs stopped by a shutdown are no longer recorded as failed, and cancelled runs are recorded with a cancellation error, for both local and distributed tasks.
  - Runs that time out are logged as a warning and recorded with a timeout error. This now also applies to tasks that ignore the abort signal and finish after their timeout, which were previously reported as successful.
  - Task metrics use a new `aborted` result for runs stopped by a shutdown or a cancellation.
  - Task timeouts longer than about 24 days no longer abort the task almost immediately.

- [`6bd5ba7`](https://github.com/backstage/backstage/commit/6bd5ba7): Fixed the Redis cache store hanging forever after a dropped connection. Connection errors are now reported through the cache error handler, and the store reconnects instead of leaving all later cache calls waiting.
- [`b7df711`](https://github.com/backstage/backstage/commit/b7df711): Added a `backend.auth.strictIssuerValidation` configuration option. When enabled, backends reject user and plugin tokens unless their issuer exactly matches the external base URL of the issuing plugin, as returned by the discovery service. Enable `auth.experimentalUserIdentityProofIssuer` in the auth backend before enabling this option, since limited user tokens without an issuer are rejected.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.
- [`a93c0fa`](https://github.com/backstage/backstage/commit/a93c0fa): User and plugin token verification warnings now report diagnostics such as verification error codes without logging token contents, including custom claims and delegated user tokens.

#### 0.20.0-next.1

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): The default backend logger no longer depends on Winston. Added `DefaultRootLoggerService` and `DefaultRootAuditorService`, which continue to accept Winston 3 formats and transports. The existing Winston-named classes are deprecated aliases for the new implementations, and their option types remain available for existing custom implementations.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. The separate auditor's default formatter also no longer performs this interpolation. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

##### Patch Changes

- [`29cc4de`](https://github.com/backstage/backstage/commit/29cc4de): Azure Blob Storage URLs are now matched against integrations by exact account host, so an integration no longer claims URLs of a storage account whose name merely ends with the configured account name.
- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): The GitHub and Bitbucket URL readers now reject URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences, including in their default branch and commit lookups.

#### 0.19.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.19.0

##### Minor Changes

- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Add support for the new WebSocket routing APIs.

  Existing server upgrade listeners can coexist during migration and receive unmatched upgrades. Multiple listeners produce a warning; migrate custom upgrade handling to the router API to avoid handling the same socket twice. Installing a plugin that registers a WebSocket route, such as signals, activates the server-level upgrade listener. Upgrades handled only through Express, such as the Kubernetes proxy, must migrate to this API; otherwise, unmatched upgrades receive 404 responses when this is the only server-level listener.

- [`3beb656`](https://github.com/backstage/backstage/commit/3beb656): **BREAKING**: Request logs from the root HTTP router no longer include a `date` field, and no longer repeat the date at the start of the message. JSON logs, used when `NODE_ENV` is `production`, now include a `timestamp` field on every log line instead. Update any log pipelines or dashboards that read `date` or parse the date out of the message to use `timestamp`.

  If you override the root logger with a custom JSON format, use `format.combine(format.timestamp(), format.json())` to keep the `timestamp` field.

##### Patch Changes

- [`f81ca4e`](https://github.com/backstage/backstage/commit/f81ca4e): The AWS S3 URL reader no longer assumes the configured `roleArn` a second time when the matching account under `aws.accounts` already provides credentials for that exact role, for example through a web identity token file. Previously the role had to trust itself for this setup to work. The role is still assumed explicitly when the integration sets an `externalId`.
- [`392710f`](https://github.com/backstage/backstage/commit/392710f): The Azure DevOps URL reader now warns at startup when a personal access token is configured for Azure DevOps Services. Global personal access tokens [stop working on January 27, 2027](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/), and organization-scoped tokens are now deprecated in favor of Microsoft Entra ID credentials. Errors from rejected credentials are also clearer.
- [`80cc892`](https://github.com/backstage/backstage/commit/80cc892): Removed the runtime dependency on `@backstage/cli-node`, which was only used for types. Backends no longer install the CLI tooling packages through `@backstage/backend-defaults`.
- [`5eb2381`](https://github.com/backstage/backstage/commit/5eb2381): Updated a documentation link for `DefaultRootHttpRouter` to point to the `coreServices.rootHttpRouter` service reference.
- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`fbd2535`](https://github.com/backstage/backstage/commit/fbd2535): Fixed a connection and memory leak in the GitHub URL reader, where every failed request with a large error response body, such as the error pages served during a GitHub Enterprise outage, left its connection open indefinitely.
- [`da22423`](https://github.com/backstage/backstage/commit/da22423): Ensures that the limited user cookie issued for a request always represents the user authenticated on that request. A previously issued cookie belonging to a different user is now replaced during the cookie refresh, instead of being reused.
- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.
- [`9fc68ae`](https://github.com/backstage/backstage/commit/9fc68ae): Fixed the `valkey` cache store sharing keys between plugins. Two plugins that cached a value under the same key could read and overwrite each other's entries. Keys are now stored under the plugin namespace, the same way the `redis` store does it. Cache entries now use new key names, so existing entries are no longer read and are rebuilt as plugins write new values. Old entries stay in Valkey until their TTL expires. Entries without a TTL, and the per-plugin key index sets that the old layout created, stay until you remove them manually.

#### 0.19.0-next.2

##### Minor Changes

- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Add support for the new WebSocket routing APIs.

  Existing server upgrade listeners can coexist during migration and receive unmatched upgrades. Multiple listeners produce a warning; migrate custom upgrade handling to the router API to avoid handling the same socket twice. Installing a plugin that registers a WebSocket route, such as signals, activates the server-level upgrade listener. Upgrades handled only through Express, such as the Kubernetes proxy, must migrate to this API; otherwise, unmatched upgrades receive 404 responses when this is the only server-level listener.

##### Patch Changes

- [`5eb2381`](https://github.com/backstage/backstage/commit/5eb2381): Updated a documentation link for `DefaultRootHttpRouter` to point to the `coreServices.rootHttpRouter` service reference.
- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.18.2-next.1

##### Patch Changes

- [`f81ca4e`](https://github.com/backstage/backstage/commit/f81ca4e): The AWS S3 URL reader no longer assumes the configured `roleArn` a second time when the matching account under `aws.accounts` already provides credentials for that exact role, for example through a web identity token file. Previously the role had to trust itself for this setup to work. The role is still assumed explicitly when the integration sets an `externalId`.
- [`9fc68ae`](https://github.com/backstage/backstage/commit/9fc68ae): Fixed the `valkey` cache store sharing keys between plugins. Two plugins that cached a value under the same key could read and overwrite each other's entries. Keys are now stored under the plugin namespace, the same way the `redis` store does it. Cache entries now use new key names, so existing entries are no longer read and are rebuilt as plugins write new values. Old entries stay in Valkey until their TTL expires. Entries without a TTL, and the per-plugin key index sets that the old layout created, stay until you remove them manually.

#### 0.18.2-next.0

##### Patch Changes

- [`80cc892`](https://github.com/backstage/backstage/commit/80cc892): Removed the runtime dependency on `@backstage/cli-node`, which was only used for types. Backends no longer install the CLI tooling packages through `@backstage/backend-defaults`.
- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.18.1

##### Patch Changes

- [`c478470`](https://github.com/backstage/backstage/commit/c478470): Added a service-authenticated action registry status endpoint that reports whether a plugin provides actions without exposing action metadata.
- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Backends created with `createBackend` now provide the experimental connections service by default. Custom backends can install `connectionsServiceFactory` from `@backstage/backend-defaults/alpha`.
- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Added an `instanceId` option to `createBackend`, allowing deployments to use an externally provided backend instance identifier. Each backend instance uses a random UUID by default.
- [`1939ded`](https://github.com/backstage/backstage/commit/1939ded): Added bounded retries for transient failures while initializing Cloud SQL database connections.
- [`a6bc5e4`](https://github.com/backstage/backstage/commit/a6bc5e4): Stopped issuing periodic per-plugin database keepalive queries by default and changed the default minimum PostgreSQL and MySQL connection pool size to zero. Idle connections can now be retired after the configured timeout, while explicitly configured pool minimums are preserved. Set `backend.database.keepalive: true` to continue issuing the periodic queries.
- [`bd1ff39`](https://github.com/backstage/backstage/commit/bd1ff39): Fixed AWS RDS IAM authentication tokens being reused after their signing credentials expire, which could cause database connection failures when using temporary AWS credentials.
- [`6887ecc`](https://github.com/backstage/backstage/commit/6887ecc): Updated dependency `infinispan` to `^0.16.0`.
- [`495ef24`](https://github.com/backstage/backstage/commit/495ef24): Added support for `backend.logger.redactAllowlist` configuration option, which allows specific secret values to pass through log redaction when they are known to be safe to log.

#### 0.18.1-next.3

##### Patch Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Backends created with `createBackend` now provide the experimental connections service by default. Custom backends can install `connectionsServiceFactory` from `@backstage/backend-defaults/alpha`.
- [`bd1ff39`](https://github.com/backstage/backstage/commit/bd1ff39): Fixed AWS RDS IAM authentication tokens being reused after their signing credentials expire, which could cause database connection failures when using temporary AWS credentials.

#### 0.18.1-next.2

##### Patch Changes

- [`a6bc5e4`](https://github.com/backstage/backstage/commit/a6bc5e4): Stopped issuing periodic per-plugin database keepalive queries by default and changed the default minimum PostgreSQL and MySQL connection pool size to zero. Idle connections can now be retired after the configured timeout, while explicitly configured pool minimums are preserved. Set `backend.database.keepalive: true` to continue issuing the periodic queries.

#### 0.18.1-next.1

##### Patch Changes

- [`c478470`](https://github.com/backstage/backstage/commit/c478470): Added a service-authenticated action registry status endpoint that reports whether a plugin provides actions without exposing action metadata.
- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Added an `instanceId` option to `createBackend`, allowing deployments to use an externally provided backend instance identifier. Each backend instance uses a random UUID by default.
- [`1939ded`](https://github.com/backstage/backstage/commit/1939ded): Added bounded retries for transient failures while initializing Cloud SQL database connections.
- [`6887ecc`](https://github.com/backstage/backstage/commit/6887ecc): Updated dependency `infinispan` to `^0.16.0`.

#### 0.18.0

##### Minor Changes

- [`2e07985`](https://github.com/backstage/backstage/commit/2e07985): Add schemaPrefix configuration for pluginDivisionMode: schema. Allows prefixing PostgreSQL schema names to avoid conflicts with existing schemas.

##### Patch Changes

- [`fe6ace6`](https://github.com/backstage/backstage/commit/fe6ace6): Fixed `AwsS3UrlReader` and `AwsCodeCommitUrlReader` to resolve account-specific AWS credentials when an assume role ARN is configured, enabling support for `webIdentityTokenFile` and `accountDefaults` in environments without default AWS credentials.
- [`45d760b`](https://github.com/backstage/backstage/commit/45d760b): Improve action handling consistency.
- [`8d71644`](https://github.com/backstage/backstage/commit/8d71644): Reduced PostgreSQL connection churn during backend startup when many plugins initialize databases or schemas.
- [`416be1b`](https://github.com/backstage/backstage/commit/416be1b): Updated Harness URL reading to validate cross-origin redirect destinations
  against `backend.reading.allow`.
- [`c59472e`](https://github.com/backstage/backstage/commit/c59472e): Plugin route registration now rejects paths that differ only by letter casing,
  and HTTP credentials are resolved independently for each plugin service instance.
- [`5aac521`](https://github.com/backstage/backstage/commit/5aac521): Improved service credential handling during plugin-to-plugin delegation.
- [`61449ae`](https://github.com/backstage/backstage/commit/61449ae): Reduced PostgreSQL startup connections when multiple plugins share a database by reusing the database existence check.
- [`55f30b8`](https://github.com/backstage/backstage/commit/55f30b8): Reduced scheduler database polling overhead by batching readiness checks for global tasks registered by each plugin into one query per poll cycle on each backend instance.
- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved input validation and path handling for cloud storage URL readers.
- [`61d97c0`](https://github.com/backstage/backstage/commit/61d97c0): Improved input validation for cloud storage URL readers.
- [`e895def`](https://github.com/backstage/backstage/commit/e895def): Fixed handling of GitLab URLs for instances configured with a relative base path.
- [`f6f339e`](https://github.com/backstage/backstage/commit/f6f339e): Fixed redundant signing-key requests when concurrently authenticating the first incoming requests from a plugin. Concurrent requests now share the same key cache, including when retrying after an initial fetch failure.
- [`e13e278`](https://github.com/backstage/backstage/commit/e13e278): Updated URL reader allow list matching so configured paths match either the exact path or paths below it at a segment boundary.
- [`e3b587c`](https://github.com/backstage/backstage/commit/e3b587c): Improve authentication reliability during signing key rotation by performing budgeted JWKS reloads when a newly published key is requested during the remote key set cooldown.

#### 0.17.9-next.1

##### Patch Changes

- [`55f30b8`](https://github.com/backstage/backstage/commit/55f30b8): Reduced scheduler database polling overhead by batching readiness checks for global tasks registered by each plugin into one query per poll cycle on each backend instance.

#### 0.17.9-next.0

##### Patch Changes

- [`45d760b`](https://github.com/backstage/backstage/commit/45d760b): Improve action handling consistency.
- [`8d71644`](https://github.com/backstage/backstage/commit/8d71644): Reduced PostgreSQL connection churn during backend startup when many plugins initialize databases or schemas.
- [`416be1b`](https://github.com/backstage/backstage/commit/416be1b): Updated Harness URL reading to validate cross-origin redirect destinations
  against `backend.reading.allow`.
- [`5aac521`](https://github.com/backstage/backstage/commit/5aac521): Improved service credential handling during plugin-to-plugin delegation.
- [`61449ae`](https://github.com/backstage/backstage/commit/61449ae): Reduced PostgreSQL startup connections when multiple plugins share a database by reusing the database existence check.
- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved input validation and path handling for cloud storage URL readers.
- [`61d97c0`](https://github.com/backstage/backstage/commit/61d97c0): Improved input validation for cloud storage URL readers.
- [`e895def`](https://github.com/backstage/backstage/commit/e895def): Fixed handling of GitLab URLs for instances configured with a relative base path.
- [`e13e278`](https://github.com/backstage/backstage/commit/e13e278): Updated URL reader allow list matching so configured paths match either the exact path or paths below it at a segment boundary.
- [`e3b587c`](https://github.com/backstage/backstage/commit/e3b587c): Improve authentication reliability during signing key rotation by performing budgeted JWKS reloads when a newly published key is requested during the remote key set cooldown.

### `@backstage/backend-dynamic-feature-service` (0.8.6 → [0.9.0-next.2](../../changelogs/@backstage/backend-dynamic-feature-service.md#090-next2))

#### 0.9.0-next.2

##### Patch Changes

- [`c9dc2f4`](https://github.com/backstage/backstage/commit/c9dc2f4): Stopping the dynamic plugin scanner's change tracking now waits for its file watcher to close, and cancels a pending notification of root directory changes, so that subscribers are no longer called after tracking has stopped.

#### 0.9.0-next.1

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): Dynamic plugin logging now uses the default backend logger without a direct Winston dependency. Custom Winston 3 formats and transports remain supported. The dynamic-plugin logger's default production JSON output now includes timestamps, matching the regular backend logger, which already included them. Development logs already included timestamps.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

#### 0.8.9

##### Patch Changes

- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.
- [`c999b77`](https://github.com/backstage/backstage/commit/c999b77): Dynamic backend plugins can now require the packages they share with the backend when those packages are not in the root `node_modules`, as with the pnpm `isolated` node linker. They are found through the backend package and through this package. With the default pnpm hoisting, this includes the packages that pnpm hoists into `node_modules/.pnpm/node_modules`. With `hoist: false`, only the direct dependencies of the backend package and of this package are found. Everything that was searched before is still searched first, so a module that was found before is found in the same place. The exception is plugins inside the Backstage root on Windows, which did not search the root `node_modules` before, other than through `NODE_PATH`. It is now searched in the same order as on other platforms.

#### 0.8.9-next.2

##### Patch Changes

- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.

#### 0.8.9-next.0

##### Patch Changes

- [`c999b77`](https://github.com/backstage/backstage/commit/c999b77): Dynamic backend plugins can now require the packages they share with the backend when those packages are not in the root `node_modules`, as with the pnpm `isolated` node linker. They are found through the backend package and through this package. With the default pnpm hoisting, this includes the packages that pnpm hoists into `node_modules/.pnpm/node_modules`. With `hoist: false`, only the direct dependencies of the backend package and of this package are found. Everything that was searched before is still searched first, so a module that was found before is found in the same place. The exception is plugins inside the Backstage root on Windows, which did not search the root `node_modules` before, other than through `NODE_PATH`. It is now searched in the same order as on other platforms.

#### 0.8.8

##### Patch Changes

- [`786a8ea`](https://github.com/backstage/backstage/commit/786a8ea): Corrected the `schemaLocator` documentation to identify `dist/.config-schema.json` as the default dynamic-plugin config-schema path.
- [`b9c9dd2`](https://github.com/backstage/backstage/commit/b9c9dd2): Internal refactor of dynamic backend plugin alpha-to-main entrypoint loading. No intended behavior change.

#### 0.8.8-next.1

##### Patch Changes

- [`786a8ea`](https://github.com/backstage/backstage/commit/786a8ea): Corrected the `schemaLocator` documentation to identify `dist/.config-schema.json` as the default dynamic-plugin config-schema path.
- [`b9c9dd2`](https://github.com/backstage/backstage/commit/b9c9dd2): Internal refactor of dynamic backend plugin alpha-to-main entrypoint loading. No intended behavior change.

#### 0.8.7

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

#### 0.8.7-next.2

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

### `@backstage/backend-plugin-api` (1.10.0 → [1.12.1-next.2](../../changelogs/@backstage/backend-plugin-api.md#1121-next2))

#### 1.12.1-next.1

##### Patch Changes

- [`82a5c6f`](https://github.com/backstage/backstage/commit/82a5c6f): Simplified the `SchedulerServiceTaskFunction` type to a single signature that receives an abort signal. Task functions that ignore the signal are still accepted.

#### 1.12.0

##### Minor Changes

- [`a5337d0`](https://github.com/backstage/backstage/commit/a5337d0): The `coreServices` export is now a frozen plain object instead of a TypeScript namespace, and its type is described by the new `CoreServices` interface. Usage is unchanged, and every service reference keeps its existing type. The object can no longer be modified at runtime.
- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Add WebSocket upgrade routes to the HTTP router services. Routes require token authentication by default. The `unauthenticated` override leaves authentication to the handler. Cookie authentication is not supported. Browser clients can pass bearer tokens through the WebSocket protocol header.

  ```ts
  httpRouter.addWebSocketHandler({
    path: '/events',
    handler({ request, socket, head }) {
      webSocketServer.handleUpgrade(request, socket, head, connection => {
        webSocketServer.emit('connection', connection, request);
      });
    },
  });
  ```

  **BREAKING PRODUCERS**: Custom implementations of `HttpRouterService` and `RootHttpRouterService` must implement `addWebSocketHandler`.

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Added support for passing a file URL string, such as `import.meta.url`, to `resolvePackagePath` to resolve assets relative to the containing package without specifying its name. The nearest ancestor directory containing `package.json` is used as the package root.

##### Patch Changes

- [`2b61a53`](https://github.com/backstage/backstage/commit/2b61a53): Fixed detection of PostgreSQL unique constraint violations when the database returns localized error messages. Catalog ingestion can now fall back to individual entity updates when a provider delivers duplicate entity references in the same batch.

#### 1.12.0-next.1

##### Minor Changes

- [`a5337d0`](https://github.com/backstage/backstage/commit/a5337d0): The `coreServices` export is now a frozen plain object instead of a TypeScript namespace, and its type is described by the new `CoreServices` interface. Usage is unchanged, and every service reference keeps its existing type. The object can no longer be modified at runtime.
- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Add WebSocket upgrade routes to the HTTP router services. Routes require token authentication by default. The `unauthenticated` override leaves authentication to the handler. Cookie authentication is not supported. Browser clients can pass bearer tokens through the WebSocket protocol header.

  ```ts
  httpRouter.addWebSocketHandler({
    path: '/events',
    handler({ request, socket, head }) {
      webSocketServer.handleUpgrade(request, socket, head, connection => {
        webSocketServer.emit('connection', connection, request);
      });
    },
  });
  ```

  **BREAKING PRODUCERS**: Custom implementations of `HttpRouterService` and `RootHttpRouterService` must implement `addWebSocketHandler`.

#### 1.11.0

##### Minor Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): **BREAKING PRODUCERS**: Added an instance ID to the root instance metadata service. Custom implementations and mocks must now provide a globally unique ID that remains stable for the lifetime of the running backend instance.
- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Added experimental `declareConnection` and `connectionsServiceRef` exports to `@backstage/backend-plugin-api/alpha`. Plugins and modules can declare connection dependencies and request the connections service without importing private packages.

#### 1.11.0-next.2

##### Minor Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Added experimental `declareConnection` and `connectionsServiceRef` exports to `@backstage/backend-plugin-api/alpha`. Plugins and modules can declare connection dependencies and request the connections service without importing private packages.

#### 1.11.0-next.1

##### Minor Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): **BREAKING PRODUCERS**: Added an instance ID to the root instance metadata service. Custom implementations and mocks must now provide a globally unique ID that remains stable for the lifetime of the running backend instance.

### `@backstage/cli` (0.36.5 → [0.37.0-next.1](../../changelogs/@backstage/cli.md#0370-next1))

#### 0.37.0-next.1

##### Minor Changes

- [`925e21f`](https://github.com/backstage/backstage/commit/925e21f): **BREAKING**: Removed `@backstage/cli/config/nodeTransformHooks.mjs`. Load `@backstage/cli/config/nodeTransform.cjs` with `--require` instead of registering that file with `module.register()`.

##### Patch Changes

- [`593d627`](https://github.com/backstage/backstage/commit/593d627): The ESLint configuration created by `@backstage/cli/config/eslint-factory` now loads its shared configs and parser from the dependencies of `@backstage/cli`, and its plugins too when ESLint can't find them from the package being linted, so they no longer need to be hoisted to the root of the repository. ESLint can now load the configuration with strict `node_modules` layouts, such as pnpm without public hoisting, including when it runs outside of `backstage-cli`, for example in an editor.
- [`20dc8d3`](https://github.com/backstage/backstage/commit/20dc8d3): Updated the ESLint plugins and configs used by the lint configuration to versions that also support ESLint 10: `eslint-plugin-jest` to `^29.17.1`, `eslint-plugin-react-hooks` to `^7.1.1`, and `eslint-config-prettier` to `^10.1.8`. The set of enabled rules is unchanged, and the React Compiler rules from `eslint-plugin-react-hooks` are not turned on, but the newer versions report a few more cases in existing rules, so you may see new lint errors after upgrading. For example, `react-hooks/rules-of-hooks` now reports `use` inside a `try`/`catch` block, and `jest/no-export` now also reports `export *`, `export =`, and files that only contain a `describe`.
- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.

#### 0.36.9-next.0

##### Patch Changes

- [`928c181`](https://github.com/backstage/backstage/commit/928c181): Added support for CLI modules that register package commands with an `if` condition through `addPackageCommand`.

#### 0.36.8

##### Patch Changes

- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.36.8-next.2

##### Patch Changes

- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.36.8-next.1

##### Patch Changes

- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

#### 0.36.7

##### Patch Changes

- [`933e50e`](https://github.com/backstage/backstage/commit/933e50e): The ESLint configuration for packages with the `common-library` role now reports named imports from `lodash`, such as `import { trimEnd } from 'lodash'`. Common libraries are published with an ESM build, and these imports cause that build to fail when imported from ESM projects in Node.js. Use `import lodash from 'lodash'` instead.
- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Updated the test runner to use the latest Jest 30 releases.

#### 0.36.7-next.0

##### Patch Changes

- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Updated the test runner to use the latest Jest 30 releases.

#### 0.36.6

##### Patch Changes

- [`89743dc`](https://github.com/backstage/backstage/commit/89743dc): Replaced the deprecated dependency used by `repo list-deprecations` with the equivalent TypeScript ESLint rule.

#### 0.36.6-next.1

##### Patch Changes

- [`89743dc`](https://github.com/backstage/backstage/commit/89743dc): Replaced the deprecated dependency used by `repo list-deprecations` with the equivalent TypeScript ESLint rule.

### `@backstage/cli-module-build` (0.1.7 → [0.2.0-next.1](../../changelogs/@backstage/cli-module-build.md#020-next1))

#### 0.2.0-next.1

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.
- [`5ccf8f4`](https://github.com/backstage/backstage/commit/5ccf8f4): Fixed `backstage-cli package build` so it compiles TypeScript in `.mts` and `.cts` source files. Previously, TypeScript syntax in these files failed the build.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.

#### 0.2.0-next.0

##### Minor Changes

- [`a6a72ab`](https://github.com/backstage/backstage/commit/a6a72ab): **BREAKING**: Updated the frontend bundler to Rspack 2. The `LEGACY_WEBPACK_BUILD` fallback is unchanged. Production bundles are smaller, as Rspack 2 removes more unused code by default.

  Production CSS is now minified for the browsers in the app's `browserslist` configuration, rather than for all browsers that fully support ES6, which usually means fewer vendor prefixes and fallbacks. Production builds now always use the `production` environment of that configuration, or the one that `BROWSERSLIST_ENV` names, instead of picking it by `NODE_ENV`. Apps without a `browserslist` configuration are unaffected.

  The new Rspack dev server dropped the `path` and `logLevel` options of the `proxy` configuration in `package.json`. Rename `path` to `context`, and remove `logLevel`, which no longer has an effect. Both are still accepted for now and log a warning.

  The `EXPERIMENTAL_LAZY_COMPILATION` environment variable now enables lazy compilation in the frontend dev server. With Rspack it had no effect before. It still has no effect on module federation remotes.

  The error overlay of the frontend dev server is now rendered in an element with the ID `rspack-dev-server-client-overlay` instead of `webpack-dev-server-client-overlay`. Update any end-to-end tests that look for the overlay by its ID.

#### 0.1.10

##### Patch Changes

- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

- [`ed81712`](https://github.com/backstage/backstage/commit/ed81712): Fixed `backstage-cli package start` and `backstage-cli repo start` so the `--require` flag can be repeated again. `repo start` also forwards every `--require` from a backend package's `start` script, instead of only the last one.
- [`ed81712`](https://github.com/backstage/backstage/commit/ed81712): Added `--import` flag to `backstage-cli repo start` and `backstage-cli package start`. This flag can be specified multiple times and is forwarded to the underlying node process.
- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.
- [`20e14f5`](https://github.com/backstage/backstage/commit/20e14f5): Updated dependency `@types/react-dom` to `19.3.0`.
  Updated dependency `react` to `19.3.0`.
  Updated dependency `react-dom` to `19.3.0`.
  Updated dependency `react-refresh` to `^0.19.0`.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.10-next.2

##### Patch Changes

- [`ed81712`](https://github.com/backstage/backstage/commit/ed81712): Fixed `backstage-cli package start` and `backstage-cli repo start` so the `--require` flag can be repeated again. `repo start` also forwards every `--require` from a backend package's `start` script, instead of only the last one.
- [`ed81712`](https://github.com/backstage/backstage/commit/ed81712): Added `--import` flag to `backstage-cli repo start` and `backstage-cli package start`. This flag can be specified multiple times and is forwarded to the underlying node process.
- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.
- [`20e14f5`](https://github.com/backstage/backstage/commit/20e14f5): Updated dependency `@types/react-dom` to `19.3.0`.
  Updated dependency `react` to `19.3.0`.
  Updated dependency `react-dom` to `19.3.0`.
  Updated dependency `react-refresh` to `^0.19.0`.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.10-next.1

##### Patch Changes

- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

#### 0.1.9

##### Patch Changes

- [`cc4ef47`](https://github.com/backstage/backstage/commit/cc4ef47): Restored the default exclusion of `node_modules` from test coverage for this package.
- [`2ece167`](https://github.com/backstage/backstage/commit/2ece167): Updated dependency `webpack` to `~5.111.0`.
- [`f163298`](https://github.com/backstage/backstage/commit/f163298): Improved code splitting for frontend module federation remotes to reduce unnecessary downloads of unrelated lazy components from the same dependency scope. Shared dependencies and workspace code are extracted across lazy boundaries when the resulting shared chunk meets the size threshold. Regular application builds are unchanged.

#### 0.1.9-next.2

##### Patch Changes

- [`cc4ef47`](https://github.com/backstage/backstage/commit/cc4ef47): Restored the default exclusion of `node_modules` from test coverage for this package.
- [`f163298`](https://github.com/backstage/backstage/commit/f163298): Improved code splitting for frontend module federation remotes to reduce unnecessary downloads of unrelated lazy components from the same dependency scope. Shared dependencies and workspace code are extracted across lazy boundaries when the resulting shared chunk meets the size threshold. Regular application builds are unchanged.

#### 0.1.9-next.1

##### Patch Changes

- [`2ece167`](https://github.com/backstage/backstage/commit/2ece167): Updated dependency `webpack` to `~5.111.0`.

#### 0.1.8

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.
- [`96badbc`](https://github.com/backstage/backstage/commit/96badbc): Fixed a bug where plugin packages installed through feature discovery were loaded before the app's own code ran. This could cause bootstrap-order-sensitive setup code in the app, such as configuring MUI 5's class name prefix, to be skipped if a discovered plugin's dependencies loaded MUI 5 components first. Discovered plugin packages are now loaded after the app's own code instead.
- [`b2b7568`](https://github.com/backstage/backstage/commit/b2b7568): Significantly improve the performance of `build-workspace` when packaging many Backstage packages.
- [`277a125`](https://github.com/backstage/backstage/commit/277a125): Fixed declaration bundling of imports that use the `node:` built-in module prefix.

#### 0.1.8-next.2

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.
- [`96badbc`](https://github.com/backstage/backstage/commit/96badbc): Fixed a bug where plugin packages installed through feature discovery were loaded before the app's own code ran. This could cause bootstrap-order-sensitive setup code in the app, such as configuring MUI 5's class name prefix, to be skipped if a discovered plugin's dependencies loaded MUI 5 components first. Discovered plugin packages are now loaded after the app's own code instead.

#### 0.1.8-next.1

##### Patch Changes

- [`277a125`](https://github.com/backstage/backstage/commit/277a125): Fixed declaration bundling of imports that use the `node:` built-in module prefix.

#### 0.1.8-next.0

##### Patch Changes

- [`b2b7568`](https://github.com/backstage/backstage/commit/b2b7568): Significantly improve the performance of `build-workspace` when packaging many Backstage packages.

### `@backstage/cli-node` (0.3.4 → [0.4.0-next.1](../../changelogs/@backstage/cli-node.md#040-next1))

#### 0.4.0-next.1

##### Minor Changes

- [`925e21f`](https://github.com/backstage/backstage/commit/925e21f): **BREAKING**: `@backstage/cli-node/config/nodeTransformHooks.mjs` no longer exports `resolve` and `load`. The Node.js module transform registers its hooks exclusively with `module.registerHooks()`, and loading it requires that Node.js can `require()` ES modules, which is the default. `--no-require-module` makes the transform fail to load.

##### Patch Changes

- [`c97efda`](https://github.com/backstage/backstage/commit/c97efda): `backstage-cli auth` now keeps its tokens in the system credential store through `@napi-rs/keyring` instead of the archived `keytar` package. `@napi-rs/keyring` ships prebuilt binaries, so installs no longer build `keytar` or print its `fs.R_OK` deprecation warning on Node.js 24. Logins stored by earlier versions keep working on macOS. On Windows and Linux, logins that `keytar` stored aren't read, so run `backstage-cli auth login` again after upgrading. `backstage-cli auth logout` doesn't remove those earlier logins either, so log out before upgrading, or remove them afterwards with Windows Credential Manager or your Secret Service client. Tokens that earlier versions kept in files, because `keytar` couldn't be loaded, move to the credential store the first time they're read. On Linux, tokens go to the Secret Service (for example GNOME Keyring or KDE Wallet), or to files when no Secret Service is available. If `DBUS_SESSION_BUS_ADDRESS` points to a D-Bus session bus that accepts connections but never answers, such as a stale forwarded socket, `backstage-cli` commands that read, save or remove the stored login, including `auth login` and `auth logout`, hang, and neither Ctrl-C nor closing the terminal stops them. End them with `kill -9`, then unset the variable or point it to a working bus.

#### 0.3.7-next.0

##### Patch Changes

- [`928c181`](https://github.com/backstage/backstage/commit/928c181): CLI modules can now register `package` commands with `addPackageCommand` and an optional `if` condition, so that several modules can provide the same command and the right one is chosen for each package. At most one module can provide the command without `if`, which acts as the fallback for packages where no other module is enabled.

#### 0.3.6

##### Patch Changes

- [`4294614`](https://github.com/backstage/backstage/commit/4294614): Commands run through `runCli` now exit with the exit code they set, instead of always exiting with `0` on completion. For example, `catalog validate` and `template dry-run` now exit with a non-zero code when the input is invalid.
- [`a96b99c`](https://github.com/backstage/backstage/commit/a96b99c): The Node.js module transform now uses the synchronous `module.registerHooks()` API when it is available, which avoids the `module.register()` deprecation warning printed by Node.js 26. On older Node.js versions it continues to use `module.register()`.
- [`8069934`](https://github.com/backstage/backstage/commit/8069934): Fixed the Node.js module transform loading ES module JavaScript files from packages without a `"type"` field as CommonJS, which broke named imports such as `import { DefaultGithubCredentialsProvider } from '@backstage/integration'` during local development. The format of these files is now detected by Node.js, while TypeScript files in such packages are still treated as CommonJS.
- [`27b7aaa`](https://github.com/backstage/backstage/commit/27b7aaa): Support loading remote frontend features whose default export is a `FrontendFeatureLoader` and include that feature type in generated package metadata.
- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

#### 0.3.6-next.2

##### Patch Changes

- [`8069934`](https://github.com/backstage/backstage/commit/8069934): Fixed the Node.js module transform loading ES module JavaScript files from packages without a `"type"` field as CommonJS, which broke named imports such as `import { DefaultGithubCredentialsProvider } from '@backstage/integration'` during local development. The format of these files is now detected by Node.js, while TypeScript files in such packages are still treated as CommonJS.

#### 0.3.6-next.1

##### Patch Changes

- [`a96b99c`](https://github.com/backstage/backstage/commit/a96b99c): The Node.js module transform now uses the synchronous `module.registerHooks()` API when it is available, which avoids the `module.register()` deprecation warning printed by Node.js 26. On older Node.js versions it continues to use `module.register()`.
- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Switched the compilation target to ES2024, which all supported Node.js versions fully support. Package builds, app bundles, and the backend development server now compile code for ES2024, and the TypeScript `target` and `lib` options in `@backstage/cli/config/tsconfig.json` are set to `ES2024`. This requires TypeScript 5.9 or later, which is now the oldest supported version according to the [versioning policy](https://backstage.io/docs/overview/versioning-policy#typescript-releases).

  The `lib` change allows code to use ES2024 built-in APIs such as `Object.groupBy` and `Promise.withResolvers`. Backstage doesn't include polyfills, so frontend code that uses these APIs needs at least Chrome or Edge 119, Firefox 121, or Safari 17.4.

#### 0.3.6-next.0

##### Patch Changes

- [`4294614`](https://github.com/backstage/backstage/commit/4294614): Commands run through `runCli` now exit with the exit code they set, instead of always exiting with `0` on completion. For example, `catalog validate` and `template dry-run` now exit with a non-zero code when the input is invalid.

#### 0.3.5

##### Patch Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands take their main input as a positional argument: an entity or template reference, a file path (or `-` for standard input) for `catalog validate` and `template dry-run`, a URL for `catalog register`, and the search terms for `search` and `docs search`. Repeatable `key=value` flags are used for filters, template values, and secrets, and comma-separated lists for `--fields`. Unknown flags are rejected.

  The commands that list results, `catalog list`, `template list`, `search`, and `docs search`, support `--output human` (the default) or `--output json`, along with `--limit` and `--cursor` for paging. Each command prints a single page. Human output shows how many results were shown and, when more are available, prints the `--cursor` value to continue from. All other commands always print JSON. `catalog validate` checks every entity in a multi-document YAML file and prints a JSON array with one result per entity. `catalog validate` and `template dry-run` exit with a non-zero code when the input is invalid, while connection and authentication problems are reported as errors.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

- [`7c6ab3d`](https://github.com/backstage/backstage/commit/7c6ab3d): Commands run through `runCli` now wait for `stdout` and `stderr` to be flushed before exiting, so large command output is no longer truncated on platforms where writes to `stdout` and `stderr` are asynchronous.
- [`6dc6bc6`](https://github.com/backstage/backstage/commit/6dc6bc6): Fixed CLIs created with `runCli` silently exiting when the root or a command group is invoked without a subcommand. They now display help for that level and complete successfully.

  Help output now lists groups and commands in separate, alphabetically sorted sections. Group previews adapt to the terminal width, using 80 columns when unavailable. Nested groups expand breadth-first when space permits; unexpanded groups retain a trailing slash and truncated previews end in an ellipsis.

#### 0.3.5-next.1

##### Patch Changes

- [`7c6ab3d`](https://github.com/backstage/backstage/commit/7c6ab3d): Commands run through `runCli` now wait for `stdout` and `stderr` to be flushed before exiting, so large command output is no longer truncated on platforms where writes to `stdout` and `stderr` are asynchronous.
- [`6dc6bc6`](https://github.com/backstage/backstage/commit/6dc6bc6): Fixed CLIs created with `runCli` silently exiting when the root or a command group is invoked without a subcommand. They now display help for that level and complete successfully.

  Help output now lists groups and commands in separate, alphabetically sorted sections. Group previews adapt to the terminal width, using 80 columns when unavailable. Nested groups expand breadth-first when space permits; unexpanded groups retain a trailing slash and truncated previews end in an ellipsis.

#### 0.3.5-next.0

##### Patch Changes

- [`3d6721d`](https://github.com/backstage/backstage/commit/3d6721d): Add intent-based CLI modules for catalog, scaffolder, and search.

  New modules provide domain-oriented subcommands that talk directly to the corresponding plugins' REST APIs:

  - `@backstage/cli-module-catalog`: `catalog list`, `catalog get`, `catalog validate`, `catalog register`, `catalog unregister`
  - `@backstage/cli-module-scaffolder`: `template list`, `template execute`, `template dry-run`
  - `@backstage/cli-module-search`: `search`, `docs search`

  The commands support human-readable and JSON output, positional entity and template references, repeatable `key=value` filters and inputs, comma-separated fields and search types, and file-based catalog entity and template input.

  `@backstage/cli-node` now provides shared parsers for repeatable `key=value` inputs and comma-separated lists.

### `@backstage/connections` (0.3.0 → [0.5.0-next.0](../../changelogs/@backstage/connections.md#050-next0))

#### 0.5.0-next.0

##### Minor Changes

- [`714153c`](https://github.com/backstage/backstage/commit/714153c): All URL-based connection types now require `baseUrl` instead of `host`. Base URLs must use HTTP(S), retain context paths, and receive a trailing slash for resolving relative paths. Lookup and duplicate validation use the host parsed from `baseUrl`, including non-default ports. Update explicit `connections` configuration to use a full base URL; legacy `integrations` configuration is converted automatically, preserving configured base URLs and endpoints.

  Returned URL-based connections expose `baseUrl` instead of `host`. The singleton `aws` connection type and its account-based lookup are unchanged. Provider-specific API URL fields remain optional and do not receive an automatic fallback.

  Replaced `lookupStrategy` and `ConnectionLookupStrategy` with `getLookupIdentity` on connection type definitions. The callback returns `{ key: 'host', value }` for host matching, or `undefined` for type-only selection. Host-based and AWS query shapes are unchanged.

##### Patch Changes

- [`7cd2942`](https://github.com/backstage/backstage/commit/7cd2942): Added Argo CD, Datadog, Jenkins, Jira, PagerDuty, Snyk and SonarQube connection types with provider-specific authentication and configuration/consumption guides.

  Connections use an explicit instance URL for lookup and preserve installation context paths when resolving relative API requests. Independent API destinations can be configured where needed, including PagerDuty regional endpoints and Jira scoped-token gateways.

- [`e843f6c`](https://github.com/backstage/backstage/commit/e843f6c): Added a Grafana connection type for authenticated instance APIs, with service-account tokens and self-hosted basic authentication. Connections support Grafana Cloud stacks and self-hosted base URLs, including subpaths.

  Connections are identified by the instance base URL and can use a separate API base URL for backend requests. Both URL roots preserve installation paths and receive a trailing slash for relative requests.

#### 0.4.1

##### Patch Changes

- [`e3b418c`](https://github.com/backstage/backstage/commit/e3b418c): Fixed the `Connection` type so that `auth` is a union of method variants instead of an array when no specific auth method is provided.

#### 0.4.1-next.0

##### Patch Changes

- [`e3b418c`](https://github.com/backstage/backstage/commit/e3b418c): Fixed the `Connection` type so that `auth` is a union of method variants instead of an array when no specific auth method is provided.

#### 0.4.0

##### Minor Changes

- [`d86c47f`](https://github.com/backstage/backstage/commit/d86c47f): **BREAKING**: Cleaned up the public API surface with the following changes:

  - Renamed `ConnectionAuthValue` to `ConnectionAuth`
  - Renamed `LookupStrategy` to `ConnectionLookupStrategy`
  - Removed `ConnectionAuthMatch` (inlined as `{ plugins: string[] }`)
  - Removed `ConnectionAuthMethodKey` (inlined where used)
  - Broadened the `buildConnectionsFromConfig` logger option to accept any logger with `error`, `warn`, `info`, and `debug` methods
  - Moved `buildConnectionsFromConfig`, `ConfiguredConnection`, and `ConfiguredConnectionAuth` to a new `@backstage/connections/config` sub-path export
  - Removed `matchAuth` and `validate` from the public `ConnectionType` shape
  - Renamed `ConnectionType` to `ConnectionTypeDefinition` (the definition object describing a connection type's schemas and behavior)
  - Renamed `ConnectionTypeKey` to `ConnectionType` (the string union of registered connection type names)
  - Renamed `isConnectionTypeKey` to `isConnectionType`
  - Repurposed `ConnectionAuth` as a consumer-facing lookup type: `ConnectionAuth<'aws'>` resolves to the union of auth entry shapes, `ConnectionAuth<'github', 'token'>` narrows to a single method

- [`06cd10c`](https://github.com/backstage/backstage/commit/06cd10c): Removed the nonexistent `query` and `auth` properties from connection type descriptors, along with the unused `AuthValue` type. Query and returned authentication types remain inferred through `ConnectionsService.find`.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`9cf2287`](https://github.com/backstage/backstage/commit/9cf2287): Added support for calling `find` without `authMethods`, which returns connection info (type, title, and config fields) without any auth data. This is useful for consumers that only need connection metadata like API base URLs and don't handle authentication themselves.

#### 0.4.0-next.0

##### Minor Changes

- [`06cd10c`](https://github.com/backstage/backstage/commit/06cd10c): Removed the nonexistent `query` and `auth` properties from connection type descriptors, along with the unused `AuthValue` type. Query and returned authentication types remain inferred through `ConnectionsService.find`.

##### Patch Changes

- [`9cf2287`](https://github.com/backstage/backstage/commit/9cf2287): Added support for calling `find` without `authMethods`, which returns connection info (type, title, and config fields) without any auth data. This is useful for consumers that only need connection metadata like API base URLs and don't handle authentication themselves.

### `@backstage/core-compat-api` (0.5.14 → [0.6.1-next.1](../../changelogs/@backstage/core-compat-api.md#061-next1))

#### 0.6.0

##### Minor Changes

- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): **BREAKING**: `convertLegacyAppOptions` now rejects `components.Router`: remove plain `BrowserRouter` wrappers, move global providers to `AppRootWrapperBlueprint`, and use page router adapters for page-specific routing, with converted legacy pages receiving a scoped React Router v6 adapter automatically. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

##### Patch Changes

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated compatibility with the `FrontendPlugin` interface after removal of its deprecated `id` property, retaining support for older plugin instances.
- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Added support for the new icons API when rendering plugins in old-system apps, while continuing to provide the original icons API for older plugins. Legacy app context icon lookups continue to return components.

#### 0.6.0-next.2

##### Minor Changes

- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): **BREAKING**: `convertLegacyAppOptions` now rejects `components.Router`: remove plain `BrowserRouter` wrappers, move global providers to `AppRootWrapperBlueprint`, and use page router adapters for page-specific routing, with converted legacy pages receiving a scoped React Router v6 adapter automatically. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

#### 0.5.17-next.1

##### Patch Changes

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated compatibility with the `FrontendPlugin` interface after removal of its deprecated `id` property, retaining support for older plugin instances.
- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Added support for the new icons API when rendering plugins in old-system apps, while continuing to provide the original icons API for older plugins. Legacy app context icon lookups continue to return components.

#### 0.5.16

##### Patch Changes

- [`8747376`](https://github.com/backstage/backstage/commit/8747376): Declared the dependencies of internally bundled code so that the package works with strict `node_modules` layouts.

### `@backstage/core-plugin-api` (1.12.9 → [1.13.1-next.0](../../changelogs/@backstage/core-plugin-api.md#1131-next0))

#### 1.13.0

##### Minor Changes

- [`558c076`](https://github.com/backstage/backstage/commit/558c076): Exported the alpha `TranslationRefTuple` type for messages selected by calling a translation ref. Refs are now callable functions; treat them as opaque values.

  **BREAKING PRODUCERS**: Translation snapshots require `t` even when `ready` is false. Custom translation APIs must provide a translator using available messages and language fallbacks.

##### Patch Changes

- [`ca02018`](https://github.com/backstage/backstage/commit/ca02018): API reference IDs now use plugin ID validation for each dot-separated component.
  This accepts numeric dash groups and mixed case, including IDs such as
  `plugin.example-2.todos`.
- [`6540a44`](https://github.com/backstage/backstage/commit/6540a44): Preserved the legacy `useApi` hook's direct-value behavior when the frontend
  system's hook unwraps promise-valued APIs. The legacy hook continues returning
  promises unchanged.
- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated compatibility with the `FrontendPlugin` interface after removal of its deprecated `id` property, retaining support for older plugin instances.
- [`315f7bc`](https://github.com/backstage/backstage/commit/315f7bc): Made the legacy icon component and `withApis` compatibility APIs independent of `@backstage/frontend-plugin-api` so that they remain available to legacy frontend apps.

  Deprecated `withApis`. Wrap class components in a function component that uses `useApi` instead.

- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Updated `useApp` to support the new icons API. Its `getSystemIcon` and `getSystemIcons` methods continue to return icon components.

#### 1.12.12-next.1

##### Patch Changes

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated compatibility with the `FrontendPlugin` interface after removal of its deprecated `id` property, retaining support for older plugin instances.
- [`315f7bc`](https://github.com/backstage/backstage/commit/315f7bc): Made the legacy icon component and `withApis` compatibility APIs independent of `@backstage/frontend-plugin-api` so that they remain available to legacy frontend apps.

  Deprecated `withApis`. Wrap class components in a function component that uses `useApi` instead.

- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Updated `useApp` to support the new icons API. Its `getSystemIcon` and `getSystemIcons` methods continue to return icon components.

### `@backstage/eslint-plugin` (0.3.2 → [0.4.0-next.0](../../changelogs/@backstage/eslint-plugin.md#040-next0))

#### 0.4.0-next.0

##### Minor Changes

- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): **BREAKING**: The plugin now requires ESLint 8.57.1 or later.

  Added support for the ESLint flat config format, which also makes the plugin work with ESLint 9 and 10. Use the new `flat/recommended` config in your `eslint.config.js`:

  ```js
  const backstage = require('@backstage/eslint-plugin');

  module.exports = [backstage.configs['flat/recommended']];
  ```

  The `recommended` config for the legacy `.eslintrc` format is unchanged.

#### 0.3.4

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`245d9e3`](https://github.com/backstage/backstage/commit/245d9e3): Internal changes for TypeScript 7 compatibility. The rules work the same as before.

#### 0.3.4-next.1

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.3.4-next.0

##### Patch Changes

- [`245d9e3`](https://github.com/backstage/backstage/commit/245d9e3): Internal changes for TypeScript 7 compatibility. The rules work the same as before.

#### 0.3.3

##### Patch Changes

- [`914101d`](https://github.com/backstage/backstage/commit/914101d): The `no-mixed-plugin-imports` rule now also applies when the repository is checked out below a directory whose name starts with a dot, such as `~/.worktrees/my-repo`. Before, it silently reported nothing in such locations, because `includedFiles` was matched only against the absolute file path. Patterns are now matched against the path relative to the package directory as well.

### `@backstage/filter-predicates` (0.1.4 → [0.2.1](../../changelogs/@backstage/filter-predicates.md#021))

#### 0.2.0

##### Minor Changes

- [`11f608b`](https://github.com/backstage/backstage/commit/11f608b): **BREAKING**: The `FilterPredicate` type, the zod schemas and `parseFilterPredicate` now only accept objects at the root of a predicate. Primitive values such as `"component"` or `true` were previously accepted at the root, but no API that accepts filter predicates could match them in a meaningful way. Primitive values are still allowed as values to match against properties, and as the operand of `$contains` to match arrays of primitive values, for example `{ "metadata.tags": { "$contains": "java" } }`.

  A new `AnyFilterPredicate` type describes predicates that may also be primitive values at the root, which is equivalent to the previous `FilterPredicate` type. It is used for the operand of `$contains`, and is accepted by `evaluateFilterPredicate`.

#### 0.1.5

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`603e704`](https://github.com/backstage/backstage/commit/603e704): The JSON Schema exported for filter predicates can now be compiled by validators built on RE2 (for example Go's `regexp`, used by Amazon Bedrock AgentCore Gateway), which previously rejected the predicate key pattern and failed every call to tools such as `query-catalog-entities`. Accepted keys are unchanged, except that a key whose first character is U+2028 or U+2029 is no longer rejected.
- [`6dcb08a`](https://github.com/backstage/backstage/commit/6dcb08a): Reduced the frontend bundle size by letting bundlers tree-shake zod, which previously pulled every zod locale into the bundle. Takes effect on zod 4.5.0 and newer.

### `@backstage/frontend-app-api` (0.16.7 → [1.0.2-next.1](../../changelogs/@backstage/frontend-app-api.md#102-next1))

#### 1.0.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 1.0.1-next.0

##### Patch Changes

- [`fcca1d0`](https://github.com/backstage/backstage/commit/fcca1d0): Fixed sub-pages with an empty path not rendering for paths below them, such as a detail route inside an index tab. The catch-all route that every page gets is now ranked after the page's own sub-pages.

#### 1.0.0

##### Major Changes

- [`b3befd0`](https://github.com/backstage/backstage/commit/b3befd0): Released version 1.0 of this frontend framework package. Its public APIs are now stable under the [package versioning policy](https://backstage.io/docs/overview/versioning-policy/#package-versioning-policy). Alpha and beta APIs retain their existing stability levels.

##### Minor Changes

- [`8c6c842`](https://github.com/backstage/backstage/commit/8c6c842): **BREAKING**: Removed the deprecated `createSpecializedApp` and `CreateSpecializedAppOptions` exports. Use `prepareSpecializedApp(options).finalize()` and `PrepareSpecializedAppOptions` instead. For sign-in or asynchronous session preparation, render the bootstrap app and subscribe with `onFinalized()` instead of calling `finalize()`.

  Replace `advanced.apis` with `advanced.sessionState` from a previously finalized app to reuse its APIs, identity, and predicate context. Register custom APIs through `ApiBlueprint` extensions rather than passing an arbitrary API holder. Pass a supplied config API through the top-level `config` option. To reuse an identity supplied through the API holder, configure a sign-in page that calls `onSignInSuccess(identityApi)` and use the bootstrap/`onFinalized()` flow; an `ApiBlueprint` cannot override the app's identity proxy.

##### Patch Changes

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): Updated app options to use the `ExtensionFactoryMiddleware` type from `@backstage/frontend-app-api` instead of the deprecated export from `@backstage/frontend-plugin-api`. Middleware behavior is unchanged.
- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated plugin identity handling to use `pluginId`, while preserving support for older plugin instances that only expose `id`.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`c147b7a`](https://github.com/backstage/backstage/commit/c147b7a): Fixed disabled external route bindings falling back to their default targets during link resolution.

  Navigation analytics now use the most specific routed extension even when it has no route reference, including nested extensions with an empty path.

- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): The new frontend system now owns app history independently of page routing libraries, so page matching, route references, and navigation analytics use the same location and route hierarchy. Href creation and navigation require app-absolute paths starting with `/`, excluding the deployment basename, and custom factories for `coreApis.appHistory` must be available during initialization without an `if` predicate. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

  Query and state synchronization through direct browser history replacements stays silent across rerenders. In browsers with the Navigation API, third-party pushes and replacements that change the pathname or hash are still reported as navigation.

#### 0.17.0-next.2

##### Patch Changes

- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): The new frontend system now owns app history independently of page routing libraries, so page matching, route references, and navigation analytics use the same location and route hierarchy. Href creation and navigation require app-absolute paths starting with `/`, excluding the deployment basename, and custom `appHistoryApiRef` factories must be available during initialization without an `if` predicate. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

#### 0.17.0-next.1

##### Minor Changes

- [`8c6c842`](https://github.com/backstage/backstage/commit/8c6c842): **BREAKING**: Removed the deprecated `createSpecializedApp` and `CreateSpecializedAppOptions` exports. Use `prepareSpecializedApp(options).finalize()` and `PrepareSpecializedAppOptions` instead. For sign-in or asynchronous session preparation, render the bootstrap app and subscribe with `onFinalized()` instead of calling `finalize()`.

  Replace `advanced.apis` with `advanced.sessionState` from a previously finalized app to reuse its APIs, identity, and predicate context. Register custom APIs through `ApiBlueprint` extensions rather than passing an arbitrary API holder. Pass a supplied config API through the top-level `config` option. To reuse an identity supplied through the API holder, configure a sign-in page that calls `onSignInSuccess(identityApi)` and use the bootstrap/`onFinalized()` flow; an `ApiBlueprint` cannot override the app's identity proxy.

##### Patch Changes

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): Updated app options to use the `ExtensionFactoryMiddleware` type from `@backstage/frontend-app-api` instead of the deprecated export from `@backstage/frontend-plugin-api`. Middleware behavior is unchanged.
- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated plugin identity handling to use `pluginId`, while preserving support for older plugin instances that only expose `id`.
- [`c147b7a`](https://github.com/backstage/backstage/commit/c147b7a): Fixed disabled external route bindings falling back to their default targets during link resolution.

  Navigation analytics now use the most specific routed extension even when it has no route reference, including nested extensions with an empty path.

#### 0.16.9

##### Patch Changes

- [`0caa896`](https://github.com/backstage/backstage/commit/0caa896): Provided an implementation of `AppLifecycleApi` and updated the app preparation and finalization process to utilize this API.
- [`5b67e11`](https://github.com/backstage/backstage/commit/5b67e11): The permission check for extension `if` predicates during app startup now retries network failures and 5xx responses, for up to about 15 seconds, instead of failing the whole app on the first error. This helps when the frontend comes up before the permission backend, and when a request is dropped during sign-in.
- [`d810cc9`](https://github.com/backstage/backstage/commit/d810cc9): Improved link resolution performance by reusing route matches for recently visited locations.

#### 0.16.9-next.1

##### Patch Changes

- [`0caa896`](https://github.com/backstage/backstage/commit/0caa896): Provided an implementation of `AppLifecycleApi` and updated the app preparation and finalization process to utilize this API.
- [`d810cc9`](https://github.com/backstage/backstage/commit/d810cc9): Improved link resolution performance by reusing route matches for recently visited locations.

#### 0.16.8

##### Patch Changes

- [`52022b9`](https://github.com/backstage/backstage/commit/52022b9): Fixed `app.extensions` shorthand and `disabled` field to accept boolean-ish strings (`'true'`/`'false'`), so environment variable substitution can be used to toggle extensions, e.g. `${CATALOG_OVERVIEW_ENABLED}`.

#### 0.16.8-next.1

##### Patch Changes

- [`52022b9`](https://github.com/backstage/backstage/commit/52022b9): Fixed `app.extensions` shorthand and `disabled` field to accept boolean-ish strings (`'true'`/`'false'`), so environment variable substitution can be used to toggle extensions, e.g. `${CATALOG_OVERVIEW_ENABLED}`.

### `@backstage/frontend-plugin-api` (0.18.0 → [1.1.0-next.0](../../changelogs/@backstage/frontend-plugin-api.md#110-next0))

#### 1.1.0-next.0

##### Minor Changes

- [`8b7ece0`](https://github.com/backstage/backstage/commit/8b7ece0): Added an optional `preserveLocation` option to `IdentityApi.signOut` that requests that the app navigates back to the current location after signing out.

#### 1.0.0

##### Major Changes

- [`b3befd0`](https://github.com/backstage/backstage/commit/b3befd0): Released version 1.0 of this frontend framework package. Its public APIs are now stable under the [package versioning policy](https://backstage.io/docs/overview/versioning-policy/#package-versioning-policy). Alpha and beta APIs retain their existing stability levels.

##### Minor Changes

- [`5a539ca`](https://github.com/backstage/backstage/commit/5a539ca): **BREAKING**: The `pluginId` property of plugins passed as a `FrontendFeature` is now required. Plugins built against framework versions that predate `pluginId` must be rebuilt against a current version.
- [`6540a44`](https://github.com/backstage/backstage/commit/6540a44): **BREAKING**: `useApi` now unwraps promise-valued APIs, suspending while pending
  and throwing rejection reasons to an error boundary. Its return type is
  `Awaited<T>`. Existing consumers that intentionally used the promise returned by
  `useApi` must use a direct holder lookup instead.

  Declare lazy implementations with `ApiRef<Promise<MyApi>>`. API holders,
  factories, and dependencies keep their existing contracts and pass the declared
  value through unchanged.

  See the [Utility API documentation](https://backstage.io/docs/frontend-system/utility-apis/creating/#lazy-api-implementations)
  for lazy implementations, Suspense boundaries, and migration requirements.

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): **BREAKING**: Removed the deprecated `ExtensionFactoryMiddleware` type export. Import it from `@backstage/frontend-app-api` instead:

  ```diff
  -import type { ExtensionFactoryMiddleware } from '@backstage/frontend-plugin-api';
  +import type { ExtensionFactoryMiddleware } from '@backstage/frontend-app-api';
  ```

  Add `@backstage/frontend-app-api` as a dependency of your app package if it is not already declared. Middleware behavior is unchanged.

- [`0a552cf`](https://github.com/backstage/backstage/commit/0a552cf): **BREAKING**: Removed the `ExtensionAttachTo` type export. Use `Extension<unknown>['attachTo']` if you need to reference the attachment type.
- [`62268a9`](https://github.com/backstage/backstage/commit/62268a9): **BREAKING**: Removed the `AnalyticsImplementation` type and the deprecated `AnalyticsImplementationBlueprint` and `AnalyticsImplementationFactory` exports. Import them from `@backstage/plugin-app-react` instead. No changes to their usage are needed beyond updating the imports.
- [`86ff5a3`](https://github.com/backstage/backstage/commit/86ff5a3): Removed the deprecated `PageTab` and `PluginOptions` types. Use `PageLayoutTab` and `CreateFrontendPluginOptions` instead.
- [`8ae0b8e`](https://github.com/backstage/backstage/commit/8ae0b8e): **BREAKING**: Removed the deprecated `IconComponent` export. Use `IconElement` and pass `<MyIcon />` rather than `MyIcon` when working with icons in the new frontend system. Legacy integrations that still need a component type can import `IconComponent` from `@backstage/core-plugin-api`. Auth provider icons continue to accept components with the same optional `fontSize` prop.
- [`806a9cf`](https://github.com/backstage/backstage/commit/806a9cf): **BREAKING**: Removed the `/alpha` entry point. All of its exports are already available from `@backstage/frontend-plugin-api`; update imports to use the main entry point instead:

  ```diff
  -import { PluginWrapperBlueprint } from '@backstage/frontend-plugin-api/alpha';
  +import { PluginWrapperBlueprint } from '@backstage/frontend-plugin-api';
  ```

  The exported APIs retain the same behavior and identity. For the deprecated `pluginWrapperApiRef`, prefer `coreApis.internal.pluginWrapper` from the main entry point.

- [`dafdab8`](https://github.com/backstage/backstage/commit/dafdab8): **BREAKING**: Removed the deprecated `withApis` export. Wrap class components in a function component that uses `useApi` instead:

  ```tsx
  import { errorApiRef, useApi } from '@backstage/frontend-plugin-api';
  import { MyClassComponent, MyClassComponentProps } from './MyClassComponent';

  export function MyComponent(props: Omit<MyClassComponentProps, 'errorApi'>) {
    const errorApi = useApi(errorApiRef);
    return <MyClassComponent {...props} errorApi={errorApi} />;
  }
  ```

- [`0f2ffc9`](https://github.com/backstage/backstage/commit/0f2ffc9): **BREAKING**: Removed the `ProgressProps` type. Replace imports and usages of this type with its existing shape, `{}`. The `Progress` component and its props contract are unchanged.
- [`a5b3445`](https://github.com/backstage/backstage/commit/a5b3445): Added router-independent navigation and routing APIs: `RouterLink`, `AppHistoryApi` (also available as `coreApis.appHistory`), `useAppNavigate`, `useAppHref`, `useAppLocation`, `useAppSearchParams`, and `RouteResolutionApi.resolvePath` for matched routing ancestry. **BREAKING**: `useRouteRefParams` returns only parameters declared by the supplied route ref, with `undefined` for unmatched parameters, and no longer includes the splat `*`. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

  The stable public `/routing` entry point exposes `RoutingProvider`, `RoutingIntegration`, and `useRoutingIntegration` for router and component-library integrations. It has the same stability and compatibility guarantees as the main entry point; app history APIs, plugin navigation hooks, and route refs remain in the main entry point. `AppNavigate` describes the navigation function returned by `useAppNavigate`.

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): **BREAKING**: Removed the deprecated `FrontendPlugin.id` property from the public interface. Use `pluginId` instead. The runtime alias is retained for compatibility with older apps.
- [`7285912`](https://github.com/backstage/backstage/commit/7285912): **BREAKING PRODUCERS**: `TranslationSnapshot` now requires `t` even when `ready` is false. Custom `TranslationApi` implementations must provide a translator using available messages and language fallbacks.
- [`d84cf73`](https://github.com/backstage/backstage/commit/d84cf73): Removed the deprecated `DialogApi.show`, `DialogApi.showModal`, and `IconsApi.getIcon` methods. Use `DialogApi.open` with your own dialog presentation, and `IconsApi.icon` to retrieve icon elements.

  The API references now use `core.dialog.v2` and `core.icons.v2`. Upgrade `@backstage/plugin-app` alongside this package, and update custom API implementations to use the new references.

##### Patch Changes

- [`ca02018`](https://github.com/backstage/backstage/commit/ca02018): API reference IDs now use plugin ID validation for each dot-separated component.
  This accepts numeric dash groups and mixed case, including IDs such as
  `plugin.example-2.todos`.
- [`ac2de0f`](https://github.com/backstage/backstage/commit/ac2de0f): Fixed a "Type instantiation is excessively deep and possibly infinite" error from `createFrontendPlugin` in plugins with many extensions, in particular with TypeScript 5.9 and later. In rare cases, the extensions in the type of a plugin may be in a different order or include extensions that were missing before.
- [`d5e1d51`](https://github.com/backstage/backstage/commit/d5e1d51): Deprecated `AnyApiRef` and `AnyApiFactory`. Use `ApiRef` and `ApiFactory` without type arguments instead; their new defaults match the existing aliases. The deprecated aliases remain available for compatibility.
- [`d47986a`](https://github.com/backstage/backstage/commit/d47986a): Improved type inference for deeply nested and cyclic translation messages. Required replacement values and plural counts are inferred at any depth, and count interpolation requires a numeric value.
- [`8ca78a2`](https://github.com/backstage/backstage/commit/8ca78a2): Added `coreApis`, an object of core Utility API refs, with framework infrastructure APIs grouped under `coreApis.internal`: app lifecycle, OAuth requests, plugin header actions, plugin wrappers, and swappable components. The nested object is public. The deprecated Alert API is excluded in favor of Toast. The individual refs with object equivalents are deprecated in favor of their matching object members, while remaining compatible. Provider-specific authentication refs remain separate and are not deprecated.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`6928d62`](https://github.com/backstage/backstage/commit/6928d62): Fixed swappable components losing their mounted state when their props change. The resolved component remains stable while its props update.
- [`641ac02`](https://github.com/backstage/backstage/commit/641ac02): Added `coreExtensionData.titleTranslation` to provide a translation message selection alongside a static title. Consumers can opt in to translated titles. The selection must not require formatting values.
- [`7594fd4`](https://github.com/backstage/backstage/commit/7594fd4): Page and sub-page blueprints now accept typed translation message selections in their `title` parameter, using existing translation resources. Select a message by calling a translation ref, for example `myTranslationRef('page.title')`. TypeScript checks the key and rejects messages that require formatting values.

  Resolved translations take precedence over configured titles in every language, including the default language. Titles wait for the selected language on first load and retain resolved values during later loads or failures, preserving page state.

  `TranslationRef` values are now callable functions. Treat refs as opaque values rather than checking for plain objects or cloning them.

#### 0.19.0-next.2

##### Minor Changes

- [`a5b3445`](https://github.com/backstage/backstage/commit/a5b3445): Added router-independent navigation and routing APIs: `RouterLink`, `AppHistoryApi` with `useAppNavigate`, `useAppHref`, `useAppLocation`, `useAppSearchParams`, and `RouteResolutionApi.resolvePath` for matched routing ancestry. **BREAKING**: `useRouteRefParams` returns only parameters declared by the supplied route ref, with `undefined` for unmatched parameters, and no longer includes the splat `*`. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

#### 0.19.0-next.1

##### Minor Changes

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): **BREAKING**: Removed the deprecated `ExtensionFactoryMiddleware` type export. Import it from `@backstage/frontend-app-api` instead:

  ```diff
  -import type { ExtensionFactoryMiddleware } from '@backstage/frontend-plugin-api';
  +import type { ExtensionFactoryMiddleware } from '@backstage/frontend-app-api';
  ```

  Add `@backstage/frontend-app-api` as a dependency of your app package if it is not already declared. Middleware behavior is unchanged.

- [`62268a9`](https://github.com/backstage/backstage/commit/62268a9): **BREAKING**: Removed the deprecated `AnalyticsImplementationBlueprint` and `AnalyticsImplementationFactory` exports. Import them from `@backstage/plugin-app-react` instead. No changes to their usage are needed beyond updating the imports.
- [`86ff5a3`](https://github.com/backstage/backstage/commit/86ff5a3): Removed the deprecated `PageTab` and `PluginOptions` types. Use `PageLayoutTab` and `CreateFrontendPluginOptions` instead.
- [`dafdab8`](https://github.com/backstage/backstage/commit/dafdab8): **BREAKING**: Removed the deprecated `withApis` export. Wrap class components in a function component that uses `useApi` instead:

  ```tsx
  import { errorApiRef, useApi } from '@backstage/frontend-plugin-api';
  import { MyClassComponent, MyClassComponentProps } from './MyClassComponent';

  export function MyComponent(props: Omit<MyClassComponentProps, 'errorApi'>) {
    const errorApi = useApi(errorApiRef);
    return <MyClassComponent {...props} errorApi={errorApi} />;
  }
  ```

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): **BREAKING**: Removed the deprecated `FrontendPlugin.id` property from the public interface. Use `pluginId` instead. The runtime alias is retained for compatibility with older apps.
- [`d84cf73`](https://github.com/backstage/backstage/commit/d84cf73): Removed the deprecated `DialogApi.show`, `DialogApi.showModal`, and `IconsApi.getIcon` methods. Use `DialogApi.open` with your own dialog presentation, and `IconsApi.icon` to retrieve icon elements.

  The API references now use `core.dialog.v2` and `core.icons.v2`. Upgrade `@backstage/plugin-app` alongside this package, and update custom API implementations to use the new references.

#### 0.18.3-next.0

##### Patch Changes

- [`ac2de0f`](https://github.com/backstage/backstage/commit/ac2de0f): Fixed a "Type instantiation is excessively deep and possibly infinite" error from `createFrontendPlugin` in plugins with many extensions, in particular with TypeScript 5.9 and later. In rare cases, the extensions in the type of a plugin may be in a different order or include extensions that were missing before.
- [`8ca78a2`](https://github.com/backstage/backstage/commit/8ca78a2): Added `coreApis`, a namespace of core Utility API refs. The deprecated Alert API is excluded in favor of Toast. The individual refs with namespace equivalents are deprecated in favor of their `coreApis` equivalents, while remaining compatible. Provider-specific authentication refs remain separate and are not deprecated.

#### 0.18.2

##### Patch Changes

- [`a650c4f`](https://github.com/backstage/backstage/commit/a650c4f): Added `AppLifecycleApi` and `appLifecycleApiRef`, which let you check whether the app has been finalized and subscribe to changes in its lifecycle.
- [`a650c4f`](https://github.com/backstage/backstage/commit/a650c4f): The `useRouteRef` hook now resolves the route again once the app has been finalized, so that elements rendered before finalization, such as `app/root.elements` extensions, can link to pages instead of getting `undefined`.

#### 0.18.2-next.1

##### Patch Changes

- [`a650c4f`](https://github.com/backstage/backstage/commit/a650c4f): Added `AppLifecycleApi` and `appLifecycleApiRef`, which let you check whether the app has been finalized and subscribe to changes in its lifecycle.
- [`a650c4f`](https://github.com/backstage/backstage/commit/a650c4f): The `useRouteRef` hook now resolves the route again once the app has been finalized, so that elements rendered before finalization, such as `app/root.elements` extensions, can link to pages instead of getting `undefined`.

#### 0.18.1

##### Patch Changes

- [`024c0ef`](https://github.com/backstage/backstage/commit/024c0ef): Updated internal type imports to avoid circular declaration chunks in package builds.
- [`bd6cf43`](https://github.com/backstage/backstage/commit/bd6cf43): Fixed a bug where overriding a plugin extension with `withOverrides` moved the overridden extension to the end of the plugin's extension list. This caused overridden extensions to lose their original position, for example making an overridden sub page tab move to the end of the tabs on its page. Overridden extensions now keep their original order, while extensions that don't override an existing one are appended at the end.

#### 0.18.1-next.0

##### Patch Changes

- [`024c0ef`](https://github.com/backstage/backstage/commit/024c0ef): Updated internal type imports to avoid circular declaration chunks in package builds.

### `@backstage/frontend-test-utils` (0.6.3 → [1.0.1-next.2](../../changelogs/@backstage/frontend-test-utils.md#101-next2))

#### 1.0.1-next.2

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added `react-router-dom` (`^6.30.2`) as a peer dependency. Their dependencies already required it from the app, and declaring it lets package managers that don't hoist dependencies, such as pnpm, pass the app's copy on.

#### 1.0.1-next.0

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

#### 1.0.0

##### Major Changes

- [`b3befd0`](https://github.com/backstage/backstage/commit/b3befd0): Released version 1.0 of this frontend framework package. Its public APIs are now stable under the [package versioning policy](https://backstage.io/docs/overview/versioning-policy/#package-versioning-policy). Alpha and beta APIs retain their existing stability levels.

##### Minor Changes

- [`76b1c3d`](https://github.com/backstage/backstage/commit/76b1c3d): Removed the deprecated standalone mock API type exports and the non-deprecated `MockFetchApiOptions` export. Use the corresponding `mockApis` helpers to create instances and derive types as follows:

  | Removed type                 | Replacement type                                                     |
  | ---------------------------- | -------------------------------------------------------------------- |
  | `MockAlertApi`               | `ReturnType<typeof mockApis.alert>`                                  |
  | `MockAnalyticsApi`           | `ReturnType<typeof mockApis.analytics>`                              |
  | `MockConfigApi`              | `ReturnType<typeof mockApis.config>`                                 |
  | `MockErrorApi`               | `ReturnType<typeof mockApis.error>`                                  |
  | `MockFeatureFlagsApi`        | `ReturnType<typeof mockApis.featureFlags>`                           |
  | `MockFetchApi`               | `ReturnType<typeof mockApis.fetch>`                                  |
  | `MockPermissionApi`          | `ReturnType<typeof mockApis.permission>`                             |
  | `MockStorageApi`             | `ReturnType<typeof mockApis.storage>`                                |
  | `MockTranslationApi`         | `ReturnType<typeof mockApis.translation>`                            |
  | `MockErrorApiOptions`        | `NonNullable<Parameters<typeof mockApis.error>[0]>`                  |
  | `MockFetchApiOptions`        | `NonNullable<Parameters<typeof mockApis.fetch>[0]>`                  |
  | `MockFeatureFlagsApiOptions` | `NonNullable<Parameters<typeof mockApis.featureFlags>[0]>`           |
  | `ErrorWithContext`           | `ReturnType<ReturnType<typeof mockApis.error>['getErrors']>[number]` |

  Import `mockApis` from `@backstage/frontend-test-utils`. For example, use `mockApis.analytics()` to create an analytics mock and `ReturnType<typeof mockApis.analytics>` when you need an explicit instance type. Existing calls to the helpers require no changes. Inspection methods such as `getEvents`, `getErrors`, and `getAlerts`, along with legacy alert support, remain available.

- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Added the `renderAs: 'chrome'` option to `renderInTestApp` and mock utilities for navigation tests: `mockApis.appHistory()` and `mockApis.routeResolution()`. Page matching uses framework routing; wrap test elements in their page adapter when they need routing-library context. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [routing test guide](https://backstage.io/docs/frontend-system/building-plugins/testing#navigation-and-app-history) for examples.
- [`53ab1aa`](https://github.com/backstage/backstage/commit/53ab1aa): **BREAKING**: `renderInTestApp`, `renderTestApp` and `createExtensionTester` now throw for every error reported while creating the test app or extension tree, including the ones a real app only logs as warnings, such as `EXTENSION_IGNORED`. Previously `renderInTestApp` and `renderTestApp` ignored these errors, so a test could pass for an app that is broken. All three helpers accept a new `isExpectedError` option to allow specific errors.

  **Migration:** fix the reported error in the test setup. The error message names the code to allow if the error is expected:

  ```ts
  renderInTestApp(<MyComponent />, {
    isExpectedError: error =>
      error.code === 'EXTENSION_INPUT_DATA_IGNORED' &&
      error.context.node.spec.id === 'page:my-plugin',
  });
  ```

  A common one is `API_FACTORY_CONFLICT` from providing an API that another plugin owns, such as a `core.*` API passed in `extensions`. That override was always rejected, so remove it, or use the `apis` option to replace an API in a test.

- [`8ca78a2`](https://github.com/backstage/backstage/commit/8ca78a2): **BREAKING** Updated `renderInTestApp` and `renderTestApp` to provide default API implementations that are more suitable for testing. This may break existing tests that rely on the previous defaults:

  - **Toasts** are collected in memory instead of being displayed. Tests that assert on visible notifications need to provide an API implementation that forwards toasts to the UI, or assert on an explicitly supplied toast fake instead.
  - **Storage** is isolated in memory for each test app instead of using browser `localStorage`. Tests that seed or inspect `localStorage`, or rely on storage persisting between test apps, need to supply an explicit storage implementation.
  - **Errors** are collected without forwarding them to alerts or installing global error handlers. Error subscriptions no longer receive events from the default implementation. Tests that rely on these behaviors need an explicit error API implementation; tests can also supply a collecting error fake to assert on reported errors.
  - **Alerts** are collected and delivered to current subscribers, but earlier alerts are no longer replayed to new subscribers. Tests that rely on replay need an explicit alert API implementation.
  - **OAuth requests** use an in-memory coordinator with the same request coordination behavior as before.

  Explicit API overrides continue to take precedence over the defaults.

  Added `mockApis` helpers for all APIs in `coreApis`, including those grouped under `coreApis.internal`. These cover app state, dialogs, icons, OAuth requests, plugin wrappers and header actions, route resolution, swappable components, and toast notifications. Each `.mock()` helper provides typed Jest stubs without default behavior that can be registered directly with frontend test utilities.

  Added functional in-memory fakes for language, lifecycle, themes, icons, OAuth requests, plugin header actions, and toast notifications. Except for lifecycle, these can be supplied explicitly through the test app's `apis` option to configure behavior and inspect state. Use `TestApiProvider` for the lifecycle fake, since test apps manage their own lifecycle.

  Fixed storage fake isolation for nested buckets with the same name under different parents.

- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Removed the deprecated `show` and `showModal` methods from dialog test helpers, and `getIcon` from icons test helpers. Update tests to use `open` for dialogs and `icon` for icon elements.

##### Patch Changes

- [`6540a44`](https://github.com/backstage/backstage/commit/6540a44): `renderInTestApp` now handles suspended content with an empty fallback, so
  promise-valued APIs do not require a Suspense wrapper in each test. Use asynchronous
  queries such as `findByText` to await suspended content. Elements that do not
  suspend still render immediately. When a descendant suspends, the entire element
  waits unless an inner Suspense boundary
  isolates it. An inner boundary also controls its own fallback. Tests that relied
  on an ancestor boundary's loading UI may need updated assertions.

  Test API tuples for promise-valued refs accept both synchronous partial
  implementations and promises of partial implementations. Synchronous mocks render
  immediately and pass through unchanged. Use promise mocks to test loading,
  failures, or code that calls promise methods.

  Fixed test rendering helpers losing their test extensions when a plugin named
  `test` is included in `features`.

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`ec245df`](https://github.com/backstage/backstage/commit/ec245df): Added `apis` to the results of `renderInTestApp` and `renderTestApp`, providing access to the app's Utility APIs using API refs. The holder exposes the same instances used by components, including registered APIs and test overrides.

#### 0.7.0-next.2

##### Minor Changes

- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Added `router` and `renderAs: 'chrome'` options to `renderInTestApp`, an `appHistory` return value on `renderInTestApp` and `renderTestApp`, and mock utilities for navigation tests: `createMockAppHistory`, `createMockRouteResolutionApi`, `mockApis.appHistory()`, and `mockApis.routeResolution()`. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [routing test guide](https://backstage.io/docs/frontend-system/building-plugins/testing#navigation-and-app-history) for examples.

#### 0.7.0-next.1

##### Minor Changes

- [`76b1c3d`](https://github.com/backstage/backstage/commit/76b1c3d): Removed the deprecated standalone mock API type exports. Use the corresponding `mockApis` helpers to create instances and derive types as follows:

  | Removed type                 | Replacement type                                                     |
  | ---------------------------- | -------------------------------------------------------------------- |
  | `MockAlertApi`               | `ReturnType<typeof mockApis.alert>`                                  |
  | `MockAnalyticsApi`           | `ReturnType<typeof mockApis.analytics>`                              |
  | `MockConfigApi`              | `ReturnType<typeof mockApis.config>`                                 |
  | `MockErrorApi`               | `ReturnType<typeof mockApis.error>`                                  |
  | `MockFeatureFlagsApi`        | `ReturnType<typeof mockApis.featureFlags>`                           |
  | `MockFetchApi`               | `ReturnType<typeof mockApis.fetch>`                                  |
  | `MockPermissionApi`          | `ReturnType<typeof mockApis.permission>`                             |
  | `MockStorageApi`             | `ReturnType<typeof mockApis.storage>`                                |
  | `MockTranslationApi`         | `ReturnType<typeof mockApis.translation>`                            |
  | `MockErrorApiOptions`        | `NonNullable<Parameters<typeof mockApis.error>[0]>`                  |
  | `MockFeatureFlagsApiOptions` | `NonNullable<Parameters<typeof mockApis.featureFlags>[0]>`           |
  | `ErrorWithContext`           | `ReturnType<ReturnType<typeof mockApis.error>['getErrors']>[number]` |

  Import `mockApis` from `@backstage/frontend-test-utils`. For example, use `mockApis.analytics()` to create an analytics mock and `ReturnType<typeof mockApis.analytics>` when you need an explicit instance type. Existing calls to the helpers require no changes. Inspection methods such as `getEvents`, `getErrors`, and `getAlerts`, along with legacy alert support, remain available. `MockFetchApiOptions` remains exported for configuring `mockApis.fetch`.

- [`53ab1aa`](https://github.com/backstage/backstage/commit/53ab1aa): **BREAKING**: `renderInTestApp`, `renderTestApp` and `createExtensionTester` now throw for every error reported while creating the test app or extension tree, including the ones a real app only logs as warnings, such as `EXTENSION_IGNORED`. Previously `renderInTestApp` and `renderTestApp` ignored these errors, so a test could pass for an app that is broken. All three helpers accept a new `isExpectedError` option to allow specific errors.

  **Migration:** fix the reported error in the test setup. The error message names the code to allow if the error is expected:

  ```ts
  renderInTestApp(<MyComponent />, {
    isExpectedError: error =>
      error.code === 'EXTENSION_INPUT_DATA_IGNORED' &&
      error.context.node.spec.id === 'page:my-plugin',
  });
  ```

  A common one is `API_FACTORY_CONFLICT` from providing an API that another plugin owns, such as a `core.*` API passed in `extensions`. That override was always rejected, so remove it, or use the `apis` option to replace an API in a test.

- [`e3d50c4`](https://github.com/backstage/backstage/commit/e3d50c4): Removed the deprecated `show` and `showModal` methods from dialog test helpers, and `getIcon` from icons test helpers. Update tests to use `open` for dialogs and `icon` for icon elements.

#### 0.7.0-next.0

##### Minor Changes

- [`8ca78a2`](https://github.com/backstage/backstage/commit/8ca78a2): **BREAKING** Updated `renderInTestApp` and `renderTestApp` to provide default API implementations that are more suitable for testing. This may break existing tests that rely on the previous defaults:

  - **Toasts** are collected in memory instead of being displayed. Tests that assert on visible notifications need to provide an API implementation that forwards toasts to the UI, or assert on an explicitly supplied toast fake instead.
  - **Storage** is isolated in memory for each test app instead of using browser `localStorage`. Tests that seed or inspect `localStorage`, or rely on storage persisting between test apps, need to supply an explicit storage implementation.
  - **Errors** are collected without forwarding them to alerts or installing global error handlers. Error subscriptions no longer receive events from the default implementation. Tests that rely on these behaviors need an explicit error API implementation; tests can also supply a collecting error fake to assert on reported errors.
  - **Alerts** are collected and delivered to current subscribers, but earlier alerts are no longer replayed to new subscribers. Tests that rely on replay need an explicit alert API implementation.
  - **OAuth requests** use an in-memory coordinator with the same request coordination behavior as before.

  Explicit API overrides continue to take precedence over the defaults.

  Added `mockApis` helpers for all APIs in `coreApis`, including app state, dialogs, icons, OAuth requests, plugin wrappers and header actions, route resolution, swappable components, and toast notifications. Each `.mock()` helper provides typed Jest stubs without default behavior that can be registered directly with frontend test utilities.

  Added functional in-memory fakes for language, lifecycle, themes, icons, OAuth requests, plugin header actions, and toast notifications. Except for lifecycle, these can be supplied explicitly through the test app's `apis` option to configure behavior and inspect state. Use `TestApiProvider` for the lifecycle fake, since test apps manage their own lifecycle.

  Fixed storage fake isolation for nested buckets with the same name under different parents.

#### 0.6.5

##### Patch Changes

- [`8747376`](https://github.com/backstage/backstage/commit/8747376): Declared the dependencies of internally bundled code so that the package works with strict `node_modules` layouts.

#### 0.6.4

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

#### 0.6.4-next.1

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

### `@backstage/plugin-app` (0.5.2 → [0.6.2-next.2](../../changelogs/@backstage/plugin-app.md#062-next2))

#### 0.6.2-next.2

##### Patch Changes

- [`96b9610`](https://github.com/backstage/backstage/commit/96b9610): Declared runtime dependencies that were only available through hoisting, so these packages work with package managers that don't hoist dependencies, such as pnpm: `@remix-run/router` in `@backstage/plugin-app`, and `@babel/runtime`, `@codemirror/state` and `@codemirror/theme-one-dark` in `@backstage/plugin-scaffolder`, which `@uiw/react-codemirror` needs.
- [`093ceb5`](https://github.com/backstage/backstage/commit/093ceb5): Fixed the app remounting when it is finalized after sign-in. App root wrappers and everything below them mounted twice, so their effects, such as data fetching, ran twice during startup.

#### 0.6.2-next.1

##### Patch Changes

- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.

#### 0.6.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.6.1-next.0

##### Patch Changes

- [`3ab90f0`](https://github.com/backstage/backstage/commit/3ab90f0): The built-in default icons no longer trigger the warning about icons registered as `IconComponent`. The warning now only lists icons from icon bundles.
- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

#### 0.6.0

##### Minor Changes

- [`f9f794b`](https://github.com/backstage/backstage/commit/f9f794b): **BREAKING**: Icon bundles created with `IconBundleBlueprint` now accept only icon elements. Replace component values such as `icons: { user: MyIcon }` with `icons: { user: <MyIcon /> }`. For Material UI icons, use `<MyIcon fontSize="inherit" />`. Icons supplied through `convertLegacyAppOptions` continue to accept components and are converted automatically.
- [`cedb355`](https://github.com/backstage/backstage/commit/cedb355): The deprecated `DialogApi.show` and `DialogApi.showModal` methods now throw errors. Use `DialogApi.open` and provide your own dialog surface and dismissal handling.

  Added support for the new icons API while preserving `IconsApi.getIcon` for older plugins.

- [`86681bf`](https://github.com/backstage/backstage/commit/86681bf): Removed the ignored `anchorOrigin` option from the built-in alert display extension and toast display props. Remove this option from your extension configuration. Toasts continue to appear at the bottom center of the screen.
- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): Pages and sub-pages now share app-owned navigation and can use different routing libraries, with implicit React Router v6 compatibility for existing pages. **BREAKING**: Removed the `router` input from `app/root`; remove root router extensions, move global providers to `AppRootWrapperBlueprint`, and use page adapters where needed. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.
- [`24bde66`](https://github.com/backstage/backstage/commit/24bde66): Custom navigation components now receive `navItems` without the deprecated flat `items` collection.

##### Patch Changes

- [`9bac36e`](https://github.com/backstage/backstage/commit/9bac36e): Fixed the app remounting during finalization when root elements are added, for example ones deferred with an `if` predicate. Root elements are now keyed by their extension ID and rendered in a single fixed position, so adding one no longer moves the rest of the app in the React tree.
- [`edf309d`](https://github.com/backstage/backstage/commit/edf309d): Ensure dismissed toasts are marked as closed in `ToastApiForwarder` so they are not replayed when `ToastDisplay` remounts (such as during theme changes).
- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated plugin identity handling to use `pluginId`, while preserving support for older plugin instances that only expose `id`.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`ff23578`](https://github.com/backstage/backstage/commit/ff23578): Added support for translated titles in navigation, page headers, tabs, and breadcrumbs.
- [`8f36712`](https://github.com/backstage/backstage/commit/8f36712): Updated the app runtime to use the analytics implementation APIs from `@backstage/plugin-app-react`.

#### 0.6.0-next.2

##### Minor Changes

- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): Pages and sub-pages now share app-owned navigation and can use different routing libraries, with implicit React Router v6 compatibility for existing pages. **BREAKING**: Removed the `router` input from `app/root`; remove root router extensions, move global providers to `AppRootWrapperBlueprint`, and use page adapters where needed. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

##### Patch Changes

- [`9bac36e`](https://github.com/backstage/backstage/commit/9bac36e): Fixed the app remounting during finalization when root elements are added, for example ones deferred with an `if` predicate. Root elements are now keyed by their extension ID and rendered in a single fixed position, so adding one no longer moves the rest of the app in the React tree.

#### 0.6.0-next.1

##### Minor Changes

- [`cedb355`](https://github.com/backstage/backstage/commit/cedb355): The deprecated `DialogApi.show` and `DialogApi.showModal` methods now throw errors. Use `DialogApi.open` and provide your own dialog surface and dismissal handling.

  Added support for the new icons API while preserving `IconsApi.getIcon` for older plugins.

- [`86681bf`](https://github.com/backstage/backstage/commit/86681bf): Removed the ignored `anchorOrigin` option from the built-in alert display extension and toast display props. Remove this option from your extension configuration. Toasts continue to appear at the bottom center of the screen.
- [`24bde66`](https://github.com/backstage/backstage/commit/24bde66): Custom navigation components now receive `navItems` without the deprecated flat `items` collection.

##### Patch Changes

- [`e55a4a8`](https://github.com/backstage/backstage/commit/e55a4a8): Updated plugin identity handling to use `pluginId`, while preserving support for older plugin instances that only expose `id`.
- [`8f36712`](https://github.com/backstage/backstage/commit/8f36712): Updated the app runtime to use the analytics implementation APIs from `@backstage/plugin-app-react`.

#### 0.5.4

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.
- [`8747376`](https://github.com/backstage/backstage/commit/8747376): Declared the dependencies of internally bundled code so that the package works with strict `node_modules` layouts, and stopped loading the default API implementations just to install the default icons.
- [`1eeab07`](https://github.com/backstage/backstage/commit/1eeab07): Fixed long words in toast titles and descriptions overflowing the notification and overlapping the close button.

#### 0.5.4-next.1

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.
- [`1eeab07`](https://github.com/backstage/backstage/commit/1eeab07): Fixed long words in toast titles and descriptions overflowing the notification and overlapping the close button.

#### 0.5.3

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`f914343`](https://github.com/backstage/backstage/commit/f914343): Fixed toast text layout when the application does not define a global line height.

#### 0.5.3-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

#### 0.5.3-next.0

##### Patch Changes

- [`f914343`](https://github.com/backstage/backstage/commit/f914343): Fixed toast text layout when the application does not define a global line height.

### `@backstage/plugin-app-react` (0.2.6 → [0.3.1-next.0](../../changelogs/@backstage/plugin-app-react.md#031-next0))

#### 0.3.0

##### Minor Changes

- [`f9f794b`](https://github.com/backstage/backstage/commit/f9f794b): **BREAKING**: Icon bundles created with `IconBundleBlueprint` now accept only icon elements. Replace component values such as `icons: { user: MyIcon }` with `icons: { user: <MyIcon /> }`. For Material UI icons, use `<MyIcon fontSize="inherit" />`. Icons supplied through `convertLegacyAppOptions` continue to accept components and are converted automatically.
- [`5c29a89`](https://github.com/backstage/backstage/commit/5c29a89): **BREAKING**: Removed the deprecated flat `items` prop from custom navigation components. Use the `navItems` collection instead.

  Use `navItems.rest()` instead of iterating over `items`. Replace `item.to` with `item.href` and `item.text` with `item.title`. The `item.icon` value is a React element, so render it directly instead of using it as a component type.

- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): **BREAKING**: Removed `RouterBlueprint`; remove overrides that only install `BrowserRouter`, move global providers to `AppRootWrapperBlueprint`, and render routing adapters inside lazily loaded page components. For custom navigation, provide `AppHistoryApi` through an `ApiBlueprint` factory for `coreApis.appHistory` that is available during initialization without an `if` predicate. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

##### Patch Changes

- [`77c1622`](https://github.com/backstage/backstage/commit/77c1622): Added the `AnalyticsImplementation` type, moved from `@backstage/frontend-plugin-api`, alongside `AnalyticsImplementationBlueprint` and `AnalyticsImplementationFactory`.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.3.0-next.2

##### Minor Changes

- [`df2bcee`](https://github.com/backstage/backstage/commit/df2bcee): **BREAKING**: Removed `RouterBlueprint`; remove overrides that only install `BrowserRouter`, move global providers to `AppRootWrapperBlueprint`, and render routing adapters inside lazily loaded page components. For custom navigation, provide `AppHistoryApi` through an `ApiBlueprint` factory for `appHistoryApiRef` that is available during initialization without an `if` predicate. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.

#### 0.3.0-next.1

##### Minor Changes

- [`5c29a89`](https://github.com/backstage/backstage/commit/5c29a89): **BREAKING**: Removed the deprecated flat `items` prop from custom navigation components. Use the `navItems` collection instead.

  Use `navItems.rest()` instead of iterating over `items`. Replace `item.to` with `item.href` and `item.text` with `item.title`. The `item.icon` value is a React element, so render it directly instead of using it as a component type.

#### 0.2.7

##### Patch Changes

- [`40838dc`](https://github.com/backstage/backstage/commit/40838dc): Added an extension boundary around custom navigation content.

#### 0.2.7-next.1

##### Patch Changes

- [`40838dc`](https://github.com/backstage/backstage/commit/40838dc): Added an extension boundary around custom navigation content.

### `@backstage/plugin-auth-backend` (0.30.0 → [0.32.0-next.2](../../changelogs/@backstage/plugin-auth-backend.md#0320-next2))

#### 0.32.0-next.2

##### Minor Changes

- [`473953b`](https://github.com/backstage/backstage/commit/473953b): **BREAKING** An OpenID code exchange now returns a separate `id_token` with the client ID as its audience and the original nonce if supplied. If your client uses `id_token` to call Backstage APIs, use `access_token` instead. A code exchange with a scope that excludes `openid` now omits `id_token`. If you need an ID token, request the `openid` scope.

  **BREAKING** The auth backend now fails to start if a static client uses the ID `backstage`. Rename that client in both the Backstage configuration and the client application before upgrading.

##### Patch Changes

- [`411a942`](https://github.com/backstage/backstage/commit/411a942): Added an experimental `auth.experimentalUserIdentityProofIssuer` configuration option to the auth backend. When enabled, the limited user tokens that backends send along with on-behalf-of requests include an `iss` (issuer) claim set to the external base URL of the auth backend. Only enable the option once every backend in your deployment has been upgraded to a version of `@backstage/backend-defaults` that supports it, otherwise on-behalf-of requests from backends running older versions will fail.

  User tokens issued by the auth backend also include a `uipc` claim, which lists the claims that make up the limited user token. Backends use it to create limited user tokens for on-behalf-of requests, and fall back to the previous set of claims for user tokens from older auth backends.

- [`2dcc5be`](https://github.com/backstage/backstage/commit/2dcc5be): The auth backend now asks the discovery service for its external base URL each time it issues a token or serves its OpenID Connect metadata, instead of once at startup. Tokens and metadata therefore follow a discovery service whose URLs change over time. Setups with a fixed URL are unaffected.

#### 0.31.2-next.1

##### Patch Changes

- [`ecbec09`](https://github.com/backstage/backstage/commit/ecbec09): Made matching of the `allowedRedirectUriPatterns` and `allowedClientIdPatterns` configuration case-sensitive for URL paths, while the host part of a URL stays case-insensitive as required by URL semantics. Redirect URIs and client IDs that differ from a configured pattern only by path casing are now rejected. Wildcards keep working, including in the path, but the literal text of a pattern is matched case-sensitively too, so a pattern such as `https://app.example.com/oauth/*` no longer matches `https://app.example.com/OAUTH/...`.

#### 0.31.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.31.0

##### Minor Changes

- [`352ad44`](https://github.com/backstage/backstage/commit/352ad44): **BREAKING**: The deprecated experimental Dynamic Client Registration (DCR) support has been removed. Use Client ID Metadata Documents (CIMD) instead and remove `auth.experimentalDynamicClientRegistration` from your configuration. The database migration deletes registered clients and their authorization and offline sessions, invalidating existing DCR authorization codes and refresh tokens. Users must sign in again through a CIMD client. Already-issued user tokens remain valid until they expire. See the [migration guide](https://backstage.io/docs/ai/mcp-actions#migrating-from-dynamic-client-registration).
- [`9e22c4b`](https://github.com/backstage/backstage/commit/9e22c4b): Added support for pre-registered OAuth clients through the new `auth.staticClients` configuration. This allows integrations that support neither Client ID Metadata Documents nor Dynamic Client Registration to act on behalf of signed-in users using a fixed client ID, an optional client secret, and exact redirect URIs. All clients must use PKCE. Clients with a secret must also authenticate at the token endpoint.

  The token endpoint verifies client credentials for both authorization code and refresh token grants. Missing or incorrect credentials for confidential clients return `invalid_client` with HTTP 401. Public clients can identify themselves using HTTP Basic with an empty secret. Codes issued to a different client are rejected.

  Removing a configured client rejects its outstanding authorization codes and refresh tokens. HTTP Basic authentication supports form-encoded client IDs and secrets.

  PKCE now requires the `S256` challenge method for all clients, including existing CIMD clients. The `plain` method is no longer accepted or advertised. Update clients that use `plain` to generate SHA-256 challenges.

##### Patch Changes

- [`5fc15b7`](https://github.com/backstage/backstage/commit/5fc15b7): Fixed authorization-code exchanges to reject supplied client IDs that do not match the client that obtained the code. These requests return `invalid_grant` without consuming the code. Exchanges that omit `client_id` remain supported for older clients but now log a deprecation warning; a future release will require it.
- [`97ee785`](https://github.com/backstage/backstage/commit/97ee785): Allow Cursor clients to use Client ID Metadata Documents by default.
- [`8965c27`](https://github.com/backstage/backstage/commit/8965c27): User tokens issued by sign-in resolvers now always have the entity refs in their `sub` and `ent` claims in canonical form, for example `user:default/jane.doe` rather than `User:default/Jane.Doe`, and duplicate `ent` refs are removed. Previously, a custom sign-in resolver could issue valid but non-canonical refs, which then failed to match stored user info and offline sessions on case-sensitive databases.
- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`7db7c52`](https://github.com/backstage/backstage/commit/7db7c52): Respect the `auth.backstageTokenExpiration` configuration when issuing OAuth access and ID tokens from the OIDC service, instead of hard-coding a 1-hour expiry.
- [`fa0eb7a`](https://github.com/backstage/backstage/commit/fa0eb7a): Added a `POST /v1/offline-sessions/revoke` endpoint that lets other backend services revoke all offline sessions (refresh tokens) of a user. The endpoint only accepts service credentials, records an audit event, and is only available when `auth.experimentalRefreshToken.enabled` is set.
- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.31.0-next.2

##### Minor Changes

- [`352ad44`](https://github.com/backstage/backstage/commit/352ad44): **BREAKING**: The deprecated experimental Dynamic Client Registration (DCR) support has been removed. Use Client ID Metadata Documents (CIMD) instead and remove `auth.experimentalDynamicClientRegistration` from your configuration. The database migration deletes registered clients and their authorization and offline sessions, invalidating existing DCR authorization codes and refresh tokens. Users must sign in again through a CIMD client. Already-issued user tokens remain valid until they expire. See the [migration guide](https://backstage.io/docs/ai/mcp-actions#migrating-from-dynamic-client-registration).

##### Patch Changes

- [`5fc15b7`](https://github.com/backstage/backstage/commit/5fc15b7): Fixed authorization-code exchanges to reject supplied client IDs that do not match the client that obtained the code. These requests return `invalid_grant` without consuming the code. Exchanges that omit `client_id` remain supported for older clients but now log a deprecation warning; a future release will require it.
- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.30.3-next.1

##### Patch Changes

- [`97ee785`](https://github.com/backstage/backstage/commit/97ee785): Allow Cursor clients to use Client ID Metadata Documents by default.

#### 0.30.3-next.0

##### Patch Changes

- [`8965c27`](https://github.com/backstage/backstage/commit/8965c27): User tokens issued by sign-in resolvers now always have the entity refs in their `sub` and `ent` claims in canonical form, for example `user:default/jane.doe` rather than `User:default/Jane.Doe`, and duplicate `ent` refs are removed. Previously, a custom sign-in resolver could issue valid but non-canonical refs, which then failed to match stored user info and offline sessions on case-sensitive databases.
- [`fa0eb7a`](https://github.com/backstage/backstage/commit/fa0eb7a): Added a `POST /v1/offline-sessions/revoke` endpoint that lets other backend services revoke all offline sessions (refresh tokens) of a user. The endpoint only accepts service credentials, records an audit event, and is only available when `auth.experimentalRefreshToken.enabled` is set.
- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.30.1

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`08c5d9b`](https://github.com/backstage/backstage/commit/08c5d9b): Fixed inconsistent URL pattern matching in token revocation.

#### 0.30.1-next.0

##### Patch Changes

- [`08c5d9b`](https://github.com/backstage/backstage/commit/08c5d9b): Fixed inconsistent URL pattern matching in token revocation.

### `@backstage/plugin-auth-backend-module-atlassian-provider` (0.4.18 → [0.5.2-next.1](../../changelogs/@backstage/plugin-auth-backend-module-atlassian-provider.md#052-next1))

#### 0.5.0

##### Minor Changes

- [`d7cd08b`](https://github.com/backstage/backstage/commit/d7cd08b): **BREAKING**: Removed the `usernameMatchingUserEntityName` sign-in resolver, along with the `atlassianSignInResolvers` export that only contained it. Atlassian user profiles do not contain a username, so the resolver could never work in an Atlassian environment anyway. Use the `emailMatchingUserEntityProfileEmail` or `emailLocalPartMatchingUserEntityName` resolvers instead.

### `@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.19 → [0.5.0-next.1](../../changelogs/@backstage/plugin-auth-backend-module-aws-alb-provider.md#050-next1))

#### 0.5.0-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.5.0-next.0

##### Minor Changes

- [`9a7a088`](https://github.com/backstage/backstage/commit/9a7a088): **BREAKING**: The `awsalb` auth provider now requires the `signer` option to be set to the ARN of the ALB that signs the tokens. Configurations that use the provider without a `signer` are rejected at startup, and sign-in attempts are rejected if the token's signer does not match it.

#### 0.4.22

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.4.22-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

### `@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.4.18 → [0.5.4-next.2](../../changelogs/@backstage/plugin-auth-backend-module-cloudflare-access-provider.md#054-next2))

#### 0.5.4-next.2

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.5.4-next.1

##### Patch Changes

- [`f779de5`](https://github.com/backstage/backstage/commit/f779de5): The Cloudflare Access auth provider now caches the user identity information fetched from Cloudflare per access token rather than per user, and no longer than one minute or until the token expires. This makes sure that changes to the identity, such as group membership, are reflected when users sign in again with a new token.

#### 0.5.4-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.5.2

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.5.2-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.5.0

##### Minor Changes

- [`ed9034c`](https://github.com/backstage/backstage/commit/ed9034c): **BREAKING**: The Cloudflare Access provider now requires the application audience in its configuration. Before upgrading, set `auth.providers.cfaccess.audience` to the Audience (AUD) tag shown for your Backstage application in Cloudflare Zero Trust.

  ```yaml
  auth:
    providers:
      cfaccess:
        teamName: example
        audience: ${AUTH_CFACCESS_AUDIENCE}
  ```

### `@backstage/plugin-auth-node` (0.7.5 → [0.8.0-next.1](../../changelogs/@backstage/plugin-auth-node.md#080-next1))

#### 0.8.0-next.1

##### Minor Changes

- [`1d25a94`](https://github.com/backstage/backstage/commit/1d25a94): **BREAKING**: Sign-in resolver factory option schemas must validate synchronously via Standard Schema and provide draft-07 metadata via Standard JSON Schema. If you author a resolver with Zod, use `zod@^4.2.0` and import `z` from `zod`. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.7.8

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.7.8-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.7.7

##### Patch Changes

- [`9724edd`](https://github.com/backstage/backstage/commit/9724edd): Hardened return URL validation in the OAuth redirect flow. Failed sign-in attempts now return to the configured app URL with the error message, including when the return URL is invalid.

#### 0.7.6

##### Patch Changes

- [`507e65a`](https://github.com/backstage/backstage/commit/507e65a): OAuth profile normalization now respects matching negative email verification information supplied by the provider.

### `@backstage/plugin-catalog-backend` (3.9.1 → [4.0.7-next.2](../../changelogs/@backstage/plugin-catalog-backend.md#407-next2))

#### 4.0.7-next.2

##### Patch Changes

- [`bc0e08e`](https://github.com/backstage/backstage/commit/bc0e08e): Deleting an entity now leaves an internal tombstone in place of its published row, as groundwork for future catalog change tracking. Deleted entities still disappear from all catalog APIs, but only once the deletion has been processed in the background, usually within seconds, rather than immediately. An entity that is deleted and later created again still gets a new `metadata.uid`.
- [`c95b71c`](https://github.com/backstage/backstage/commit/c95b71c): Made stitching of entities with very many relations or search rows much faster on PostgreSQL. It no longer depends on sorts in the database collation, which could take tens of seconds per stitch for an entity with a hundred thousand relations or more.

  Relations in stitched entities are now ordered by plain code unit comparison on every database, instead of by the database collation. Where this changes the order of an entity's relations, that entity is written once more on its next stitch.

#### 4.0.7-next.1

##### Patch Changes

- [`e849f62`](https://github.com/backstage/backstage/commit/e849f62): Made the total item count of sorted `queryEntities` requests faster when sorting by `metadata.name`, `metadata.uid` or `kind`. Every entity has exactly one search row for these fields, so the count now only looks for the rare entities whose value was too long to index, instead of checking every matching entity for a value. In measurements on PostgreSQL, broad counts were 2 to 4 times faster, with the same totals.
- [`413604e`](https://github.com/backstage/backstage/commit/413604e): Made sorted `queryEntities` pages after the first much faster on PostgreSQL. The cursor condition now also bounds the sort value on its own, so the ordered scan starts at the cursor instead of at the first value and discarding everything before it. In the measured workloads, late pages of small and medium size were 3 to 150 times faster, and no longer got slower the further into the result set they were. Paging through a large group of entities that share the same sort value can still get slower with depth, since the bound skips earlier sort values but not earlier entities within a tie.
- [`ecde8cd`](https://github.com/backstage/backstage/commit/ecde8cd): The `PUT /locations/:id` endpoint now requires the `catalog.location.delete` permission in addition to `catalog.location.create`. Updating a location that changes its target replaces the location and re-registers the entities that it holds, so it requires the same permissions as the equivalent delete and create operations. Make sure that your permission policies grant `catalog.location.delete` to users who need to update locations.

#### 4.0.7-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 4.0.5

##### Patch Changes

- Bumped version to account for a patch release.

#### 4.0.3

##### Patch Changes

- [`9c76a81`](https://github.com/backstage/backstage/commit/9c76a81): Documented that the `entities/by-query` endpoint currently applies only the first `orderField`; any additional order fields are ignored. Updated the OpenAPI spec parameter description and the Software Catalog API docs accordingly. No behavior change. Refs #17560.
- [`7d765b6`](https://github.com/backstage/backstage/commit/7d765b6): Improved repository validation for catalog entity placeholders. Placeholder-driven reads, including `$openapi` and `$asyncapi` document references, are now restricted to the entity's own repository on SCM hosts; cross-repository references are rejected.
- [`2c223ee`](https://github.com/backstage/backstage/commit/2c223ee): Fixed a `Item of type "refresh" was emitted after processing had completed` warning that could appear when one of several placeholders in an entity failed to resolve. Processing now waits for all placeholders to finish before reporting the first failure.
- [`c4b7cb1`](https://github.com/backstage/backstage/commit/c4b7cb1): The `entities/by-refs` endpoint now resolves entity references case-insensitively, matching `entities/by-name` and the documented entity reference contract where receivers treat refs case-insensitively. Previously, a ref whose casing differed from the stored lowercased ref returned `null`. Fixes #36743.
- [`3b97016`](https://github.com/backstage/backstage/commit/3b97016): Improved the performance of entity facets and total item counts on PostgreSQL when the filter contains `$any` or `$not` conditions, such as those produced by conditional permission policies for catalog entity reads.
- [`3b97016`](https://github.com/backstage/backstage/commit/3b97016): Entity filter predicates that combine `$all`, `$any` or `$not` with other keys in the same object, or that give `$all` or `$any` a non-array value, are now rejected with a 400 error. Previously the extra keys were silently ignored.
- [`cd5fa5f`](https://github.com/backstage/backstage/commit/cd5fa5f): Improved the performance of entity queries on PostgreSQL when a filter matches a field against a long list of values, such as the ownership claims used by conditional permission policies for catalog entity reads.
- [`eb5875d`](https://github.com/backstage/backstage/commit/eb5875d): Improved repository validation for catalog entity placeholders on Azure DevOps. Placeholder-driven reads on a configured Azure DevOps integration are now restricted to the entity's own repository on every Azure DevOps host shape, including legacy `{org}.visualstudio.com` hosts and Azure DevOps Server hosts, and targets that cannot be attributed to a repository are rejected as well.
- [`32e6642`](https://github.com/backstage/backstage/commit/32e6642): Adds internal publication bookkeeping as groundwork for future catalog change tracking. Existing catalog APIs and deletion behavior are unchanged.

  The PostgreSQL upgrade builds an index concurrently without rewriting existing entities, but still scans the catalog table. Large installations may need to prepare this index out of band before upgrading; see [Upgrading large installations](https://github.com/backstage/backstage/blob/master/plugins/catalog-backend/README.md#upgrading-large-installations).

- [`2a9f08b`](https://github.com/backstage/backstage/commit/2a9f08b): Match URL locations in catalog rules in canonical form.

  URL locations are now matched against catalog rules in a canonical form of the URL, so that rule decisions agree with how the location target is resolved when its content is fetched. URL patterns that relied on percent-encoded characters being matched as written, or on default ports being kept, no longer match and should be updated.

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`f7ce914`](https://github.com/backstage/backstage/commit/f7ce914): Fixed an issue where `/validate-entity` would not return after sending a 400 response on invalid entity validation, causing an unhandled `ERR_HTTP_HEADERS_SENT` error and triggering duplicate success/fail audit events.
- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.
- [`20746bc`](https://github.com/backstage/backstage/commit/20746bc): Location annotations on entities submitted to the validate-entity endpoint can no longer override the location of the request.

#### 4.0.3-next.2

##### Patch Changes

- [`c4b7cb1`](https://github.com/backstage/backstage/commit/c4b7cb1): The `entities/by-refs` endpoint now resolves entity references case-insensitively, matching `entities/by-name` and the documented entity reference contract where receivers treat refs case-insensitively. Previously, a ref whose casing differed from the stored lowercased ref returned `null`. Fixes #36743.
- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 4.0.3-next.1

##### Patch Changes

- [`9c76a81`](https://github.com/backstage/backstage/commit/9c76a81): Documented that the `entities/by-query` endpoint currently applies only the first `orderField`; any additional order fields are ignored. Updated the OpenAPI spec parameter description and the Software Catalog API docs accordingly. No behavior change. Refs #17560.
- [`3b97016`](https://github.com/backstage/backstage/commit/3b97016): Improved the performance of entity facets and total item counts on PostgreSQL when the filter contains `$any` or `$not` conditions, such as those produced by conditional permission policies for catalog entity reads.
- [`3b97016`](https://github.com/backstage/backstage/commit/3b97016): Entity filter predicates that combine `$all`, `$any` or `$not` with other keys in the same object, or that give `$all` or `$any` a non-array value, are now rejected with a 400 error. Previously the extra keys were silently ignored.
- [`f7ce914`](https://github.com/backstage/backstage/commit/f7ce914): Fixed an issue where `/validate-entity` would not return after sending a 400 response on invalid entity validation, causing an unhandled `ERR_HTTP_HEADERS_SENT` error and triggering duplicate success/fail audit events.

#### 4.0.3-next.0

##### Patch Changes

- [`7d765b6`](https://github.com/backstage/backstage/commit/7d765b6): Improved repository validation for catalog entity placeholders. Placeholder-driven reads, including `$openapi` and `$asyncapi` document references, are now restricted to the entity's own repository on SCM hosts; cross-repository references are rejected.
- [`2a9f08b`](https://github.com/backstage/backstage/commit/2a9f08b): Match URL locations in catalog rules in canonical form.

  URL locations are now matched against catalog rules in a canonical form of the URL, so that rule decisions agree with how the location target is resolved when its content is fetched. URL patterns that relied on percent-encoded characters being matched as written, or on default ports being kept, no longer match and should be updated.

#### 4.0.2

##### Patch Changes

- Bumped version to account for a patch release.

#### 4.0.1

##### Patch Changes

- [`589dcef`](https://github.com/backstage/backstage/commit/589dcef): Fixed an issue where successfully processed entities could remain unavailable if stitch scheduling was interrupted.
- [`a08e746`](https://github.com/backstage/backstage/commit/a08e746): Improved large entity provider mutations by yielding to the event loop while preparing database changes.
- [`aa6e7c6`](https://github.com/backstage/backstage/commit/aa6e7c6): Reduce repeated work for entities that fail stitching by gradually increasing retry delays with jitter. Failed entities remain eligible for recovery, and new stitching requests reset their failure count.
- [`d7cc6e5`](https://github.com/backstage/backstage/commit/d7cc6e5): Reject non-positive stitching polling intervals and lease durations at startup to prevent continuous polling and immediate lease expiry. Configuration errors identify the setting that needs correction.
- [`727d53f`](https://github.com/backstage/backstage/commit/727d53f): Improve responsiveness to other requests while reading large sets of entities with field selection, without reducing page sizes.

  Like full-entity responses, projected list responses may now be streamed without a `Content-Length` or automatically generated `ETag` header.

- [`11f608b`](https://github.com/backstage/backstage/commit/11f608b): Entity and location queries with a primitive value at the root of the filter predicate are now rejected with an "Invalid query" error, rather than "Query must be an object".
- [`e783f4b`](https://github.com/backstage/backstage/commit/e783f4b): Fixed catalog processing error messages to report stable processor names in minified builds.
- [`7c376ff`](https://github.com/backstage/backstage/commit/7c376ff): Improved the performance and planner stability of orphan entity cleanup on large PostgreSQL catalogs. Orphan deletion and updates to related entities are now atomic, so a failed cleanup does not leave related entities waiting indefinitely for updated relations. Cleanup also preserves entities when a new reference is committed while it waits to delete them.
- [`a69d971`](https://github.com/backstage/backstage/commit/a69d971): Improved the reliability of deferred stitching. Pending stitching work is no longer lost when entities are deleted and re-added, and updated instances prevent timed-out stitching attempts from overwriting or removing work taken over by another updated instance. During rolling upgrades from older versions, instances may still perform redundant stitching. On MySQL, protection against overlapping writes remains best-effort.
- [`476f042`](https://github.com/backstage/backstage/commit/476f042): Fixed entities disappearing from filtered and sorted catalog queries after a database error during stitching. The final entity and its search index rows are now written together, so a failure part way through is rolled back and retried in full. Previously the entity could be left with a search index that no longer matched it, and because the entity itself looked up to date, every later stitch attempt skipped it. Such an entity stayed readable by direct lookup while missing from list queries that filter or sort, until it was next edited.

  PostgreSQL and MySQL deadlocks trigger prompt, bounded retries of the entire write transaction, skipping the write if newer stitching work has superseded it. If retries are exhausted, queued work remains available for recovery after the stitching timeout.

#### 4.0.1-next.3

##### Patch Changes

- [`aa6e7c6`](https://github.com/backstage/backstage/commit/aa6e7c6): Reduce repeated work for entities that fail stitching by gradually increasing retry delays with jitter. Failed entities remain eligible for recovery, and new stitching requests reset their failure count.
- [`d7cc6e5`](https://github.com/backstage/backstage/commit/d7cc6e5): Reject non-positive stitching polling intervals and lease durations at startup to prevent continuous polling and immediate lease expiry. Configuration errors identify the setting that needs correction.
- [`7c376ff`](https://github.com/backstage/backstage/commit/7c376ff): Improved the performance and planner stability of orphan entity cleanup on large PostgreSQL catalogs. Orphan deletion and updates to related entities are now atomic, so a failed cleanup does not leave related entities waiting indefinitely for updated relations. Cleanup also preserves entities when a new reference is committed while it waits to delete them.

#### 4.0.1-next.2

##### Patch Changes

- [`589dcef`](https://github.com/backstage/backstage/commit/589dcef): Fixed an issue where successfully processed entities could remain unavailable if stitch scheduling was interrupted.
- [`a69d971`](https://github.com/backstage/backstage/commit/a69d971): Improved the reliability of deferred stitching. Pending stitching work is no longer lost when entities are deleted and re-added, and updated instances prevent timed-out stitching attempts from overwriting or removing work taken over by another updated instance. During rolling upgrades from older versions, instances may still perform redundant stitching. On MySQL, protection against overlapping writes remains best-effort.
- [`476f042`](https://github.com/backstage/backstage/commit/476f042): Fixed entities disappearing from filtered and sorted catalog queries after a database error during stitching. The final entity and its search index rows are now written together, so a failure part way through is rolled back and retried in full. Previously the entity could be left with a search index that no longer matched it, and because the entity itself looked up to date, every later stitch attempt skipped it. Such an entity stayed readable by direct lookup while missing from list queries that filter or sort, until it was next edited.

  PostgreSQL and MySQL deadlocks trigger prompt, bounded retries of the entire write transaction, skipping the write if newer stitching work has superseded it. If retries are exhausted, queued work remains available for recovery after the stitching timeout.

#### 4.0.1-next.0

##### Patch Changes

- [`a08e746`](https://github.com/backstage/backstage/commit/a08e746): Improved large entity provider mutations by yielding to the event loop while preparing database changes.
- [`727d53f`](https://github.com/backstage/backstage/commit/727d53f): Improve responsiveness to other requests while reading large sets of entities with field selection, without reducing page sizes.

  Like full-entity responses, projected list responses may now be streamed without a `Content-Length` or automatically generated `ETag` header.

- [`e783f4b`](https://github.com/backstage/backstage/commit/e783f4b): Fixed catalog processing error messages to report stable processor names in minified builds.

#### 4.0.0

##### Major Changes

- [`b0d8a53`](https://github.com/backstage/backstage/commit/b0d8a53): **BREAKING**: Removed the deprecated `CodeOwnersProcessor` and `AnnotateScmSlugEntityProcessor` exports. To retain their behavior, install and register the corresponding community backend module:

  - `CodeOwnersProcessor`: [`@backstage-community/plugin-catalog-backend-module-codeowners`](https://github.com/backstage/community-plugins/tree/main/workspaces/catalog/plugins/catalog-backend-module-codeowners)
  - `AnnotateScmSlugEntityProcessor`: [`@backstage-community/plugin-catalog-backend-module-annotate-scm-slug`](https://github.com/backstage/community-plugins/tree/main/workspaces/catalog/plugins/catalog-backend-module-annotate-scm-slug)

  Add the module to your backend with `backend.add(import('<module-package>'))` and remove the custom registration of the old processor. For explicit processor configuration, follow the replacement module's documentation.

- [`b0d8a53`](https://github.com/backstage/backstage/commit/b0d8a53): **BREAKING**: Removed the deprecated `catalog.stitchingStrategy.mode` configuration setting and its startup warnings. Remove this key from your configuration, whether it is set to `immediate` or `deferred`. Stitching continues to run asynchronously via the worker queue. The `catalog.stitchingStrategy.pollingInterval` and `catalog.stitchingStrategy.stitchTimeout` settings remain supported and should be kept if you use them.
- [`d2cf99f`](https://github.com/backstage/backstage/commit/d2cf99f): **BREAKING**: Removed the deprecated `catalog.enableRelationsCompatibility` config option and its associated compatibility layer. Entity relations are now always returned in the standard format with only `targetRef`. If you were relying on the `target` field in relations, update your code to use `targetRef` instead.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`f5119cc`](https://github.com/backstage/backstage/commit/f5119cc): Improved PostgreSQL catalog query planning by correcting entity cardinality statistics for the search table.
- [`72c16f5`](https://github.com/backstage/backstage/commit/72c16f5): Use stable PostgreSQL array parameters for `$in` filter predicates.
- [`78656f8`](https://github.com/backstage/backstage/commit/78656f8): Fixed catalog model relations to inherit the source entity namespace when no default namespace is configured, as documented. Explicit namespaces in entity references and explicitly configured default namespaces continue to take precedence.
- [`7761a50`](https://github.com/backstage/backstage/commit/7761a50): Improved path validation for catalog entity placeholders.
- [`49b41f6`](https://github.com/backstage/backstage/commit/49b41f6): Fixed a bug where catalog entities could fail to process when catalog model sources are enabled and the catalog mixes `backstage.io/v1alpha1` and `backstage.io/v1beta1` for the same kind.
- [`4b922b3`](https://github.com/backstage/backstage/commit/4b922b3): The `catalog:query-catalog-entities` action now accepts `limit` and `offset` when they are passed as strings, coercing them to numbers before validation. Previously the action failed with a validation error when a client sent these pagination arguments as strings, which is common for MCP/LLM clients.
- [`fda0ef1`](https://github.com/backstage/backstage/commit/fda0ef1): Correct catalog property permission matching.
- [`ff327e0`](https://github.com/backstage/backstage/commit/ff327e0): Apply catalog location analysis permissions consistently when using a custom location analyzer.
- [`05e2005`](https://github.com/backstage/backstage/commit/05e2005): Fixed PostgreSQL catalog migrations sometimes failing during search index deduplication when using a database connection pool.
- [`7629e5e`](https://github.com/backstage/backstage/commit/7629e5e): Use stable PostgreSQL array parameters for batched refresh state lookups and updates.
- [`c26a19b`](https://github.com/backstage/backstage/commit/c26a19b): Improved catalog database performance stability for large PostgreSQL installations with frequent entity updates.
- [`e363ae2`](https://github.com/backstage/backstage/commit/e363ae2): Allowed location type restrictions are now applied consistently during catalog processing.

#### 4.0.0-next.1

##### Major Changes

- [`d2cf99f`](https://github.com/backstage/backstage/commit/d2cf99f): **BREAKING**: Removed the deprecated `catalog.enableRelationsCompatibility` config option and its associated compatibility layer. Entity relations are now always returned in the standard format with only `targetRef`. If you were relying on the `target` field in relations, update your code to use `targetRef` instead.

##### Patch Changes

- [`f5119cc`](https://github.com/backstage/backstage/commit/f5119cc): Improved PostgreSQL catalog query planning by correcting entity cardinality statistics for the search table.
- [`72c16f5`](https://github.com/backstage/backstage/commit/72c16f5): Use stable PostgreSQL array parameters for `$in` filter predicates.
- [`7629e5e`](https://github.com/backstage/backstage/commit/7629e5e): Use stable PostgreSQL array parameters for batched refresh state lookups and updates.

#### 3.9.2-next.0

##### Patch Changes

- [`7761a50`](https://github.com/backstage/backstage/commit/7761a50): Improved path validation for catalog entity placeholders.
- [`fda0ef1`](https://github.com/backstage/backstage/commit/fda0ef1): Correct catalog property permission matching.
- [`e363ae2`](https://github.com/backstage/backstage/commit/e363ae2): Allowed location type restrictions are now applied consistently during catalog processing.

### `@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.7.15 → [0.9.2-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-incremental-ingestion.md#092-next2))

#### 0.9.1

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`7baaad7`](https://github.com/backstage/backstage/commit/7baaad7): Fixed incremental ingestion getting stuck when a provider emits the same entity more than once in a single page or event. Since the previous release, this made every attempt to ingest that page fail on PostgreSQL with `ON CONFLICT DO UPDATE command cannot affect row a second time`, so the provider never got past it. Now only the last copy of each entity is kept. A warning names the provider and some of the repeated entity refs, at most once every 10 minutes per provider.

  Providers should still emit each entity at most once per page. If the copies differ and arrive in a different order on each run, the stored entity can change on every run.

#### 0.9.1-next.1

##### Patch Changes

- [`7baaad7`](https://github.com/backstage/backstage/commit/7baaad7): Fixed incremental ingestion getting stuck when a provider emits the same entity more than once in a single page or event. Since the previous release, this made every attempt to ingest that page fail on PostgreSQL with `ON CONFLICT DO UPDATE command cannot affect row a second time`, so the provider never got past it. Now only the last copy of each entity is kept. A warning names the provider and some of the repeated entity refs, at most once every 10 minutes per provider.

  Providers should still emit each entity at most once per page. If the copies differ and arrive in a different order on each run, the stored entity can change on every run.

#### 0.9.0

##### Minor Changes

- [`e003123`](https://github.com/backstage/backstage/commit/e003123): Added a `source_key` column and a `UNIQUE(source_key, entity_ref)` constraint to the `ingestion_mark_entities` table, enabling a single native upsert instead of a select-then-update-or-insert sequence per ingestion mark.
  This significantly reduces the number of database round trips during ingestion.

  As part of this change, the table's `ref` column is renamed to `entity_ref` to standardize its naming with the rest of the table's columns.
  This rename means the migration cannot be applied as part of a rolling, zero-downtime upgrade, which is fine since incremental ingestion providers are designed to run sequentially on a single Backstage backend instance.

#### 0.9.0-next.0

##### Minor Changes

- [`e003123`](https://github.com/backstage/backstage/commit/e003123): Added a `source_key` column and a `UNIQUE(source_key, entity_ref)` constraint to the `ingestion_mark_entities` table, enabling a single native upsert instead of a select-then-update-or-insert sequence per ingestion mark.
  This significantly reduces the number of database round trips during ingestion.

  As part of this change, the table's `ref` column is renamed to `entity_ref` to standardize its naming with the rest of the table's columns.
  This rename means the migration cannot be applied as part of a rolling, zero-downtime upgrade, which is fine since incremental ingestion providers are designed to run sequentially on a single Backstage backend instance.

#### 0.8.0

##### Minor Changes

- [`305e2f7`](https://github.com/backstage/backstage/commit/305e2f7): **BREAKING**: The incremental ingestion administrative routes now enforce separate read and manage permissions. Installations with custom permission policies must add decisions for the new permissions.

#### 0.8.0-next.1

##### Minor Changes

- [`305e2f7`](https://github.com/backstage/backstage/commit/305e2f7): **BREAKING**: The incremental ingestion administrative routes now enforce separate read and manage permissions. Installations with custom permission policies must add decisions for the new permissions.

### `@backstage/plugin-catalog-backend-module-ldap` (0.12.8 → [0.13.1-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-ldap.md#0131-next1))

#### 0.13.0

##### Minor Changes

- [`f9a84cb`](https://github.com/backstage/backstage/commit/f9a84cb): The LDAP org entity provider now reads users and groups in parallel by default. Set `disableParallelReads: true` to use one connection and read sequentially. Parallel reads open two binds and two connections per refresh. Directories with per-client connection limits may notice the extra load after upgrading.

  The org entity provider and `LdapOrgReaderProcessor` request only the attributes used by configured mappings. LDAP connections are closed after each refresh.

  **BREAKING**: Searches no longer request `['*', '+']` by default. This applies to both the org entity provider and `LdapOrgReaderProcessor`. When options.attributes is not explicitly configured, attributes required by map (including custom map.\* overrides and membership mappings) are requested automatically. When options.attributes is explicitly configured, the provided list is used as-is and must include all attributes required by mappings, vendor configuration, and custom transformers. Custom transformers that access other attributes from LDAP entries may now find those attributes missing.

  If your transformers rely on additional LDAP attributes, include them in `options.attributes` or use `['*', '+']` to request all attributes:

  ```diff
   catalog:
     providers:
       ldapOrg:
         default:
           users:
             options:
  +            attributes: ['*', '+']
           groups:
             options:
  +            attributes: ['*', '+']
  ```

#### 0.12.10

##### Patch Changes

- [`916e5b2`](https://github.com/backstage/backstage/commit/916e5b2): Improved the performance of LDAP organization ingestion, especially for large directories, without changing the resulting catalog entities.
- [`1a20364`](https://github.com/backstage/backstage/commit/1a20364): Improved large LDAP organization refreshes by yielding to the event loop while resolving relations.

#### 0.12.10-next.0

##### Patch Changes

- [`916e5b2`](https://github.com/backstage/backstage/commit/916e5b2): Improved the performance of LDAP organization ingestion, especially for large directories, without changing the resulting catalog entities.
- [`1a20364`](https://github.com/backstage/backstage/commit/1a20364): Improved large LDAP organization refreshes by yielding to the event loop while resolving relations.

#### 0.12.9

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-catalog-react` (3.2.2 → [4.0.1-next.2](../../changelogs/@backstage/plugin-catalog-react.md#401-next2))

#### 4.0.1-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 4.0.1-next.1

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Migrated entity peek-ahead previews to Backstage UI, removing their Material UI v5 dependency. Previews retain delayed opening on hover and support keyboard navigation into their content. Email actions now link directly to the mail client.

  **BREAKING PRODUCERS**: Removed the unused `entityPeekAheadPopover.entityCardActionsAriaLabel` and `entityPeekAheadPopover.emailCardAction.subTitle` translation keys. Remove these entries from custom translations; the details action uses `entityPeekAheadPopover.entityCardActionsTitle`, and email link destinations are no longer translated.

#### 4.0.0

##### Minor Changes

- [`d4f458e`](https://github.com/backstage/backstage/commit/d4f458e): Added support for translated entity content titles through `EntityContentBlueprint`.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 3.3.0

##### Minor Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): Added `getCatalogQuery` to `EntityFilter`, which lets filters express their backend constraints as a filter predicate. This supports logical operators such as `$any` and `$not`, as well as matchers like `$hasPrefix`, that cannot be expressed with `getCatalogFilters`. All builtin filters now implement it, and `getCatalogFilters` is deprecated. If a filter implements both, only `getCatalogQuery` is used.

  The `EntityListProvider` and related components combine the predicates of all active filters into a `query`, and send it to the catalog backend alongside a `filter` built from any remaining legacy filters. When not paginating, entities are now fetched using `streamEntities` instead of `getEntities`, since the latter does not support predicate queries. Tests that mock `getEntities` to provide entities to an `EntityListProvider` need to mock `streamEntities` instead.

  This requires a catalog backend from Backstage release 1.49 or later, which added support for predicate queries.

  Since entities are now fetched using `queryEntities` also when not paginating, an `EntityOrderFilter` that orders by a field that some entities lack now excludes those entities from the result, consistent with paginated mode. Previously they were placed last.

  Some builtin filters became more precise as part of this change:

  - `EntityTagFilter` with multiple tags now requires all of them on the backend, matching its frontend behavior.
  - `EntityUserFilter.starred` matches the full starred entity refs rather than just their names, and the starred count is computed by the backend.

##### Patch Changes

- [`c162b94`](https://github.com/backstage/backstage/commit/c162b94): Fixed the catalog entity list re-writing the URL on every render, which spammed `history.replaceState` and crashed Safari with a `SecurityError`. The URL is now only updated when it actually changes.

#### 3.3.0-next.2

##### Minor Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): Added `getCatalogQuery` to `EntityFilter`, which lets filters express their backend constraints as a filter predicate. This supports logical operators such as `$any` and `$not`, as well as matchers like `$hasPrefix`, that cannot be expressed with `getCatalogFilters`. All builtin filters now implement it, and `getCatalogFilters` is deprecated. If a filter implements both, only `getCatalogQuery` is used.

  The `EntityListProvider` and related components combine the predicates of all active filters into a `query`, and send it to the catalog backend alongside a `filter` built from any remaining legacy filters. When not paginating, entities are now fetched using `streamEntities` instead of `getEntities`, since the latter does not support predicate queries. Tests that mock `getEntities` to provide entities to an `EntityListProvider` need to mock `streamEntities` instead.

  This requires a catalog backend from Backstage release 1.49 or later, which added support for predicate queries.

  Since entities are now fetched using `queryEntities` also when not paginating, an `EntityOrderFilter` that orders by a field that some entities lack now excludes those entities from the result, consistent with paginated mode. Previously they were placed last.

  Some builtin filters became more precise as part of this change:

  - `EntityTagFilter` with multiple tags now requires all of them on the backend, matching its frontend behavior.
  - `EntityUserFilter.starred` matches the full starred entity refs rather than just their names, and the starred count is computed by the backend.

#### 3.2.4-next.1

##### Patch Changes

- [`c162b94`](https://github.com/backstage/backstage/commit/c162b94): Fixed the catalog entity list re-writing the URL on every render, which spammed `history.replaceState` and crashed Safari with a `SecurityError`. The URL is now only updated when it actually changes.

#### 3.2.3

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`a7b14b5`](https://github.com/backstage/backstage/commit/a7b14b5): Fixed `EntityOwnerPicker` crashing with `Entity reference "<name>" had missing or empty kind` when the `owners` query parameter contains humanized entity refs, as produced by the `OwnershipCard` links in `@backstage/plugin-org`.

  Query parameters were stored as-is in the initial state and only converted to full entity refs by an effect, which runs after the first render. That first render passed the raw value to the entity presentation API, whose `parseEntityRef` call rejects a ref without a kind. The same raw value was also sent to `catalogApi.getEntitiesByRefs` on mount, and made the option checkboxes render unselected until the effect ran.

  The query parameters are now normalized through `EntityOwnerFilter` when the state is initialized, matching what the existing effect already did and what the `filters` code path already produced.

- [`bf7e890`](https://github.com/backstage/backstage/commit/bf7e890): Added the missing Material UI dependency used by catalog popovers.

#### 3.2.3-next.1

##### Patch Changes

- [`bf7e890`](https://github.com/backstage/backstage/commit/bf7e890): Added the missing Material UI dependency used by catalog popovers.

### `@backstage/plugin-events-backend-module-azure` (0.2.34 → [0.3.1-next.0](../../changelogs/@backstage/plugin-events-backend-module-azure.md#031-next0))

#### 0.3.0

##### Minor Changes

- [`70fd46d`](https://github.com/backstage/backstage/commit/70fd46d): **BREAKING** Webhook events modules now require a webhook secret by default. Requests to the `/api/events/http/github`, `/api/events/http/gitlab`, and `/api/events/http/azureDevOps` endpoints are rejected with HTTP 403 when no webhook secret is configured, instead of being accepted without validation. To continue accepting unauthenticated events, for example in development environments, set the module's new `dangerouslyAllowUnauthenticatedEvents` option to `true`. In addition, the `createGitlabTokenValidator` function from `@backstage/plugin-events-backend-module-gitlab` now requires a `logger` argument.

### `@backstage/plugin-events-backend-module-github` (0.4.15 → [0.5.1-next.1](../../changelogs/@backstage/plugin-events-backend-module-github.md#051-next1))

#### 0.5.0

##### Minor Changes

- [`70fd46d`](https://github.com/backstage/backstage/commit/70fd46d): **BREAKING** Webhook events modules now require a webhook secret by default. Requests to the `/api/events/http/github`, `/api/events/http/gitlab`, and `/api/events/http/azureDevOps` endpoints are rejected with HTTP 403 when no webhook secret is configured, instead of being accepted without validation. To continue accepting unauthenticated events, for example in development environments, set the module's new `dangerouslyAllowUnauthenticatedEvents` option to `true`. In addition, the `createGitlabTokenValidator` function from `@backstage/plugin-events-backend-module-gitlab` now requires a `logger` argument.

### `@backstage/plugin-events-backend-module-gitlab` (0.3.15 → [0.4.1-next.0](../../changelogs/@backstage/plugin-events-backend-module-gitlab.md#041-next0))

#### 0.4.0

##### Minor Changes

- [`70fd46d`](https://github.com/backstage/backstage/commit/70fd46d): **BREAKING** Webhook events modules now require a webhook secret by default. Requests to the `/api/events/http/github`, `/api/events/http/gitlab`, and `/api/events/http/azureDevOps` endpoints are rejected with HTTP 403 when no webhook secret is configured, instead of being accepted without validation. To continue accepting unauthenticated events, for example in development environments, set the module's new `dangerouslyAllowUnauthenticatedEvents` option to `true`. In addition, the `createGitlabTokenValidator` function from `@backstage/plugin-events-backend-module-gitlab` now requires a `logger` argument.

### `@backstage/plugin-kubernetes-backend` (0.21.10 → [0.22.0-next.1](../../changelogs/@backstage/plugin-kubernetes-backend.md#0220-next1))

#### 0.22.0-next.1

##### Minor Changes

- [`c6af8ac`](https://github.com/backstage/backstage/commit/c6af8ac): Added audit logging for kubernetes-backend routes. The plugin now emits auditor events for cluster list, cluster proxy, entity workload queries, custom resource queries, and the deprecated services endpoint. Administrators can filter audit logs by `eventId` values `cluster-fetch` and `resource-fetch`, and by `queryType` in event metadata.

  **BREAKING**: `KubernetesProxyOptions` now requires `AuditorService`.

#### 0.21.16-next.0

##### Patch Changes

- [`c60748e`](https://github.com/backstage/backstage/commit/c60748e): Resource types that return a 404 from the Kubernetes API (for example, custom resource definitions not installed on a cluster) are now silently skipped instead of surfacing as errors in the UI. Other error codes (401, 403, 5xx) continue to be reported normally.

#### 0.21.15

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.21.13

##### Patch Changes

- [`68abde4`](https://github.com/backstage/backstage/commit/68abde4): Allow AWS Kubernetes clusters to select credentials from a configured AWS account without assuming another role. Set `kubernetes.io/aws-account-id` in the cluster's auth metadata to use that account's credentials directly, including credentials obtained through web identity federation.
- [`0915584`](https://github.com/backstage/backstage/commit/0915584): Kubernetes proxy: stop forwarding the caller's `Authorization` and `Cookie` headers to the target cluster. Upstream requests now carry only credentials from the configured auth strategy or the `Backstage-Kubernetes-Authorization` header.

#### 0.21.13-next.1

##### Patch Changes

- [`68abde4`](https://github.com/backstage/backstage/commit/68abde4): Allow AWS Kubernetes clusters to select credentials from a configured AWS account without assuming another role. Set `kubernetes.io/aws-account-id` in the cluster's auth metadata to use that account's credentials directly, including credentials obtained through web identity federation.

#### 0.21.12

##### Patch Changes

- [`66f8cf8`](https://github.com/backstage/backstage/commit/66f8cf8): Replace deprecated `createPermissionIntegrationRouter` API call with `permissionsRegistry`
- [`b3292fc`](https://github.com/backstage/backstage/commit/b3292fc): Declare the existing per-cluster `assumeRole` and `externalId` options in the configuration schema so schema-generated configuration forms can expose AWS IAM role authentication settings. External IDs are marked as secrets.

#### 0.21.12-next.2

##### Patch Changes

- [`b3292fc`](https://github.com/backstage/backstage/commit/b3292fc): Declare the existing per-cluster `assumeRole` and `externalId` options in the configuration schema so schema-generated configuration forms can expose AWS IAM role authentication settings. External IDs are marked as secrets.

#### 0.21.11

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`1d7b704`](https://github.com/backstage/backstage/commit/1d7b704): Reject unsupported service account authentication in catalog-provided cluster definitions.
- [`b11c9b4`](https://github.com/backstage/backstage/commit/b11c9b4): Improved entity resolution on the deprecated services endpoint.
- [`5268d63`](https://github.com/backstage/backstage/commit/5268d63): Migrated tests from MSW v1 to MSW v2.
- [`ad8f2a8`](https://github.com/backstage/backstage/commit/ad8f2a8): Added actions to get kubernetes clusters and entity resources
- [`28bdf75`](https://github.com/backstage/backstage/commit/28bdf75): Improved handling of Kubernetes resource response data.
- [`97a7e8e`](https://github.com/backstage/backstage/commit/97a7e8e): The catalog cluster locator now validates Kubernetes API server URLs to block SSRF targets (non-public addresses, cloud metadata endpoints, and non-HTTPS URLs by default). Operators may list trusted hostnames in `dangerouslyAllowClusterUrls` on the catalog locator method to permit HTTP or non-public addresses for those hosts only (for example local minikube). Catalog entities cannot use the `serviceAccount` auth provider, cannot enable TLS verification skipping unless `dangerouslyAllowSkipTLSVerify` is set on the locator method, and only permitted annotations are passed through as auth metadata. Kubernetes API fetches no longer follow HTTP redirects automatically.
- [`d9a57de`](https://github.com/backstage/backstage/commit/d9a57de): Add `KubernetesWatcher` interface for streaming Kubernetes resource changes via an async iterator. The watcher is separated from `KubernetesFetcher` because watching is a long-lived streaming connection that only works with server-side auth providers. Watch supports all event types (ADDED, MODIFIED, DELETED, BOOKMARK, ERROR) with errors yielded as data rather than thrown.

#### 0.21.11-next.2

##### Patch Changes

- [`5268d63`](https://github.com/backstage/backstage/commit/5268d63): Migrated tests from MSW v1 to MSW v2.
- [`97a7e8e`](https://github.com/backstage/backstage/commit/97a7e8e): The catalog cluster locator now validates Kubernetes API server URLs to block SSRF targets (non-public addresses, cloud metadata endpoints, and non-HTTPS URLs by default). Operators may list trusted hostnames in `dangerouslyAllowClusterUrls` on the catalog locator method to permit HTTP or non-public addresses for those hosts only (for example local minikube). Catalog entities cannot use the `serviceAccount` auth provider, cannot enable TLS verification skipping unless `dangerouslyAllowSkipTLSVerify` is set on the locator method, and only permitted annotations are passed through as auth metadata. Kubernetes API fetches no longer follow HTTP redirects automatically.

#### 0.21.11-next.1

##### Patch Changes

- [`1d7b704`](https://github.com/backstage/backstage/commit/1d7b704): Reject unsupported service account authentication in catalog-provided cluster definitions.
- [`28bdf75`](https://github.com/backstage/backstage/commit/28bdf75): Improved handling of Kubernetes resource response data.

### `@backstage/plugin-kubernetes-node` (0.4.7 → [0.4.11-next.1](../../changelogs/@backstage/plugin-kubernetes-node.md#0411-next1))

#### 0.4.11-next.1

##### Patch Changes

- [`ccf47c0`](https://github.com/backstage/backstage/commit/ccf47c0): **BREAKING**: The `catalogRelation` service locator now matches catalog-sourced clusters by the full entity ref of their `kubernetes-cluster` resource, instead of assuming the resource lives in the component's namespace. This fixes clusters in other namespaces not being found and same-named clusters being mixed up.

  This only affects components whose `dependsOn` relation points to a cluster in a different namespace using a short ref, for example `resource:prod` from a component in `team-a` for a cluster in `default`. Update these to the full ref, such as `resource:default/prod`. Setups where components and clusters share a namespace, including everything in `default`, and clusters not sourced from the catalog are unaffected.

  `ClusterDetails` gains an optional `entityRef` field.

#### 0.4.8

##### Patch Changes

- [`5268d63`](https://github.com/backstage/backstage/commit/5268d63): Migrated tests from MSW v1 to MSW v2.
- [`d9a57de`](https://github.com/backstage/backstage/commit/d9a57de): Add `KubernetesWatcher` interface for streaming Kubernetes resource changes via an async iterator. The watcher is separated from `KubernetesFetcher` because watching is a long-lived streaming connection that only works with server-side auth providers. Watch supports all event types (ADDED, MODIFIED, DELETED, BOOKMARK, ERROR) with errors yielded as data rather than thrown.

#### 0.4.8-next.2

##### Patch Changes

- [`5268d63`](https://github.com/backstage/backstage/commit/5268d63): Migrated tests from MSW v1 to MSW v2.

#### 0.4.8-next.0

##### Patch Changes

- [`d9a57de`](https://github.com/backstage/backstage/commit/d9a57de): Add `KubernetesWatcher` interface for streaming Kubernetes resource changes via an async iterator. The watcher is separated from `KubernetesFetcher` because watching is a long-lived streaming connection that only works with server-side auth providers. Watch supports all event types (ADDED, MODIFIED, DELETED, BOOKMARK, ERROR) with errors yielded as data rather than thrown.

### `@backstage/plugin-kubernetes-react` (0.5.23 → [0.7.0-next.2](../../changelogs/@backstage/plugin-kubernetes-react.md#070-next2))

#### 0.7.0-next.2

##### Minor Changes

- [`98a1dda`](https://github.com/backstage/backstage/commit/98a1dda): Add Microsoft Entra ID auth provider supporting custom Enterprise App scope

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.6.2

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.6.1

##### Patch Changes

- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 0.6.1-next.1

##### Patch Changes

- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 0.6.0

##### Minor Changes

- [`cfba1bc`](https://github.com/backstage/backstage/commit/cfba1bc): **BREAKING PRODUCERS:** The `FixDialog`, `ContainerCard`, and `PodLogs` components no longer accept an implicit `children` prop. This aligns them with ADR006. If you were passing children to these components, remove them as they were never rendered.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`c0ebaa7`](https://github.com/backstage/backstage/commit/c0ebaa7): chore(deps): bump `js-yaml` from 4.3.1 to 4.3.2
- [`83f34f2`](https://github.com/backstage/backstage/commit/83f34f2): The pod exec terminal now loads `@xterm/xterm` and its stylesheet when a terminal is opened, instead of including them in the initial bundle.

#### 0.6.0-next.2

##### Minor Changes

- [`cfba1bc`](https://github.com/backstage/backstage/commit/cfba1bc): **BREAKING PRODUCERS:** The `FixDialog`, `ContainerCard`, and `PodLogs` components no longer accept an implicit `children` prop. This aligns them with ADR006. If you were passing children to these components, remove them as they were never rendered.

#### 0.5.24-next.1

##### Patch Changes

- [`83f34f2`](https://github.com/backstage/backstage/commit/83f34f2): The pod exec terminal now loads `@xterm/xterm` and its stylesheet when a terminal is opened, instead of including them in the initial bundle.

### `@backstage/plugin-scaffolder-backend-module-gcp` (0.2.24 → [0.3.1-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-gcp.md#031-next2))

#### 0.3.0

##### Minor Changes

- [`44d5ba2`](https://github.com/backstage/backstage/commit/44d5ba2): **BREAKING**: The backend's Google Cloud credentials now require the `storage.objects.list` permission on the configured task recovery bucket, in addition to the existing object permissions. Grant this permission before upgrading.

  Fixed task recovery workspace saves failing with Google Cloud Storage rate limit errors when template steps finish in quick succession. Each snapshot is saved to a separate object, and recovery continues to support snapshots from older versions.

#### 0.3.0-next.0

##### Minor Changes

- [`44d5ba2`](https://github.com/backstage/backstage/commit/44d5ba2): **BREAKING**: The backend's Google Cloud credentials now require the `storage.objects.list` permission on the configured task recovery bucket, in addition to the existing object permissions. Grant this permission before upgrading.

  Fixed task recovery workspace saves failing with Google Cloud Storage rate limit errors when template steps finish in quick succession. Each snapshot is saved to a separate object, and recovery continues to support snapshots from older versions.

#### 0.2.25

##### Patch Changes

- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added new config path `scaffolder.taskRecovery.gcsBucket.name` for GCS workspace provider. The previous `EXPERIMENTAL_workspaceSerializationGcpBucketName` config is still supported as a fallback. Workspace upload failures are now propagated so that a task does not record a completed step without its corresponding workspace.

#### 0.2.25-next.0

##### Patch Changes

- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added new config path `scaffolder.taskRecovery.gcsBucket.name` for GCS workspace provider. The previous `EXPERIMENTAL_workspaceSerializationGcpBucketName` config is still supported as a fallback. Workspace upload failures are now propagated so that a task does not record a completed step without its corresponding workspace.

### `@backstage/plugin-scaffolder-backend-module-github` (0.9.13 → [0.10.5-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-github.md#0105-next2))

#### 0.10.4

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.10.2

##### Patch Changes

- [`1368ad3`](https://github.com/backstage/backstage/commit/1368ad3): Added a `github:repo:rulesets:create` action that creates a ruleset in a GitHub repository. Rules and bypass actors are written in the same format as the GitHub REST API, so any rule type that GitHub supports can be used in templates.
- [`6c43d4f`](https://github.com/backstage/backstage/commit/6c43d4f): Validates the `targetPath` input of the `gitlab:repo:push`, `publish:gitlab:merge-request` and `publish:github:pull-request` scaffolder actions, and the `filesToDelete` entries of `publish:github:pull-request`. The values must be relative paths within the target repository; absolute paths and paths containing `..` segments are now rejected, so changes are only applied inside the intended subdirectory of the repository.

#### 0.10.0

##### Minor Changes

- [`aced3e4`](https://github.com/backstage/backstage/commit/aced3e4): **BREAKING**: Removed unused inputs from the `github:repo:create` action schema. The following inputs were previously accepted but silently ignored, and have now been removed: `blockCreations`, `branch`, `bypassPullRequestAllowances`, `defaultBranch`, `dismissStaleReviews`, `gitAuthorEmail`, `gitAuthorName`, `gitCommitMessage`, `protectDefaultBranch`, `protectEnforceAdmins`, `requireBranchesToBeUpToDate`, `requireCodeOwnerReviews`, `requiredApprovingReviewCount`, `requiredCommitSigning`, `requiredConversationResolution`, `requiredLinearHistory`, `requiredStatusCheckContexts`, `requireLastPushApproval`, `restrictions`, and `sourcePath`. If your templates pass any of these to `github:repo:create`, remove them. Most of these inputs are supported by the `github:repo:push` action for branch protection, git authoring, and content publishing.

##### Patch Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for GitHub mutation actions when `scaffolder.requireScmUserCredentials` is enabled.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

#### 0.9.14-next.1

##### Patch Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for GitHub mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

### `@backstage/plugin-scaffolder-backend-module-sentry` (0.3.7 → [0.4.3-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-sentry.md#043-next1))

#### 0.4.0

##### Minor Changes

- [`52b5c79`](https://github.com/backstage/backstage/commit/52b5c79): **BREAKING**: Restrict Sentry API requests to the configured API base URL. Move custom action-level `apiBaseUrl` values to `scaffolder.sentry.apiBaseUrl` before upgrading.

### `@backstage/plugin-search-backend-module-elasticsearch` (1.8.7 → [2.0.3-next.0](../../changelogs/@backstage/plugin-search-backend-module-elasticsearch.md#203-next0))

#### 2.0.2

##### Patch Changes

- [`8da9c23`](https://github.com/backstage/backstage/commit/8da9c23): Internal changes for TypeScript 7 compatibility. There are no changes to behavior or the public API.

#### 2.0.2-next.0

##### Patch Changes

- [`8da9c23`](https://github.com/backstage/backstage/commit/8da9c23): Internal changes for TypeScript 7 compatibility. There are no changes to behavior or the public API.

#### 2.0.1

##### Patch Changes

- [`2153e90`](https://github.com/backstage/backstage/commit/2153e90): Fixed search queries intermittently failing with a 500 error when a collator finished indexing. The index that the search alias pointed to before the rotation is no longer deleted immediately, so queries already running against it can complete. It is instead removed during the next indexing run for that document type. Note that this means the previous index is now retained between runs, so search storage usage per document type is roughly doubled.

  Also improved error reporting for failed search queries. An index that disappears while a query is running is now reported as a missing index, and other query failures now include the underlying cause in the logs instead of `undefined`.

#### 2.0.0

##### Major Changes

- [`3753c36`](https://github.com/backstage/backstage/commit/3753c36): **BREAKING**: Upgraded the Elasticsearch client to version 8, requiring at least version 8.19 - the only 8.x release line still under support, [following the end of life of Elasticsearch 7.x and earlier 8.x lines](https://endoflife.date/elasticsearch). Elasticsearch 7.x clusters are no longer supported.

  If you use the `elastic` provider or connect to a plain Elasticsearch node, make sure your cluster is running Elasticsearch 8.19 or later before upgrading. The `aws` and `opensearch` providers keep using the OpenSearch client and are unaffected. Existing TLS settings continue to work without any configuration changes.

  The methods of the `ElasticSearchClientWrapper` now return a normalized response that exposes `body`, `statusCode`, `headers` and `warnings` for both providers, instead of the client specific response types. Code that relies on the raw client types or reads the `meta` property of a response needs to be adjusted.

##### Patch Changes

- [`fe6ace6`](https://github.com/backstage/backstage/commit/fe6ace6): Added optional `accountId` config to `search.elasticsearch` for resolving account-specific AWS credentials, enabling support for `webIdentityTokenFile` and `accountDefaults` when using AWS OpenSearch.
- [`b11c9b4`](https://github.com/backstage/backstage/commit/b11c9b4): Fixed a bug where an empty document type list could result in querying all indices instead of returning empty results.

#### 1.8.8-next.0

##### Patch Changes

- [`b11c9b4`](https://github.com/backstage/backstage/commit/b11c9b4): Fixed a bug where an empty document type list could result in querying all indices instead of returning empty results.

### `@backstage/plugin-techdocs-node` (1.15.4 → [2.3.1-next.2](../../changelogs/@backstage/plugin-techdocs-node.md#231-next2))

#### 2.3.1-next.2

##### Patch Changes

- [`f3efb83`](https://github.com/backstage/backstage/commit/f3efb83): Updated the default TechDocs container image to `spotify/techdocs:v1.3.0`, which includes `mkdocs-techdocs-core` v2.

#### 2.3.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): Added a new `@backstage/plugin-techdocs-node/alpha` entry point with building blocks for implementing additional documentation engines in separate modules: `createDockerContainerRunner`, `createOrUpdateMetadata`, `storeEtagMetadata`, `runCommand`, `validateInputDirectory`, `patchIndexPreBuild`, and the `mkdocs.yml` helpers `MKDOCS_SCHEMA`, `validateMkdocsYaml` and `sanitizeMkdocsYml`. These are alpha and may change in minor releases.

##### Patch Changes

- [`686d3cb`](https://github.com/backstage/backstage/commit/686d3cb): Fixed TechDocs served from Azure Blob Storage or Google Cloud Storage keeping storage connections open when a browser navigates away before a file is fully loaded. Errors that occur while streaming a file from Azure Blob Storage are now also logged and handled, instead of being left unhandled.
- [`bc73976`](https://github.com/backstage/backstage/commit/bc73976): Restricts `markdown_extensions` in `mkdocs.yml` to known extension names before documentation generation, in both the MkDocs and Zensical engines. Extension names outside the permitted set are removed from the configuration with a warning. Allow additional extensions, for example from a custom build image, with the new `techdocs.generator.mkdocs.dangerouslyAllowAdditionalExtensions` configuration, or the `--dangerouslyAllowAdditionalExtensions` flag when using the TechDocs CLI.
- [`2e98895`](https://github.com/backstage/backstage/commit/2e98895): Fixed TechDocs served from AWS S3 leaking S3 connections when a browser navigates away before a file is fully loaded. Over time the connection pool was exhausted and all TechDocs pages failed to load with `Socket timed out without establishing a connection` errors until the backend was restarted.

#### 2.2.2-next.2

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.2.1-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.2.0-next.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): Added a new `@backstage/plugin-techdocs-node/alpha` entry point with building blocks for implementing additional documentation engines in separate modules: `createDockerContainerRunner`, `createOrUpdateMetadata`, `storeEtagMetadata`, `runCommand`, `validateInputDirectory`, `patchIndexPreBuild`, and the `mkdocs.yml` helpers `MKDOCS_SCHEMA`, `validateMkdocsYaml` and `sanitizeMkdocsYml`. These are alpha and may change in minor releases.

##### Patch Changes

- [`686d3cb`](https://github.com/backstage/backstage/commit/686d3cb): Fixed TechDocs served from Azure Blob Storage or Google Cloud Storage keeping storage connections open when a browser navigates away before a file is fully loaded. Errors that occur while streaming a file from Azure Blob Storage are now also logged and handled, instead of being left unhandled.
- [`2e98895`](https://github.com/backstage/backstage/commit/2e98895): Fixed TechDocs served from AWS S3 leaking S3 connections when a browser navigates away before a file is fully loaded. Over time the connection pool was exhausted and all TechDocs pages failed to load with `Socket timed out without establishing a connection` errors until the backend was restarted.

#### 2.1.0

##### Minor Changes

- [`4d4f987`](https://github.com/backstage/backstage/commit/4d4f987): Add engine abstraction layer for multi-engine TechDocs support. Introduces `--engine` flag, engine config map, generator registry with `backstage.io/techdocs-engine` annotation support, `engine` field in `techdocs_metadata.json`, `serve:raw` command, and live-reload adapter interface. MkDocs remains the default with no behavior change.

  The built-in generator is now registered under `mkdocs`; the previous `techdocs` key is kept as an alias, so existing `generators.register('techdocs', ...)` calls continue to work. The CLI's `--engine` flag takes precedence over the `backstage.io/techdocs-engine` annotation for all commands, and `serve:mkdocs` and the `--mkdocs-parameter-*` flags now print deprecation warnings.

##### Patch Changes

- [`9fc5387`](https://github.com/backstage/backstage/commit/9fc5387): Improved handling of mapping-style Markdown extension configuration.
- [`0fd5fe5`](https://github.com/backstage/backstage/commit/0fd5fe5): Fixed TechDocs allowing `custom_icons` paths in `mkdocs.yml` that resolve outside the documentation input directory. A `custom_icons` option with such a path is now removed from the configuration with a warning.
- [`8a37336`](https://github.com/backstage/backstage/commit/8a37336): Fixed TechDocs generation rejecting `mkdocs.yml` files that use the emoji indexes and generators or the `pymdownx.superfences` custom fence formats documented by mkdocs-material, pymdown-extensions and mkdocs-mermaid2.
- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 2.0.3-next.2

##### Patch Changes

- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 2.0.3-next.1

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.0.2-next.1

##### Patch Changes

- [`9fc5387`](https://github.com/backstage/backstage/commit/9fc5387): Improved handling of mapping-style Markdown extension configuration.
- [`0fd5fe5`](https://github.com/backstage/backstage/commit/0fd5fe5): Fixed TechDocs allowing `custom_icons` paths in `mkdocs.yml` that resolve outside the documentation input directory. A `custom_icons` option with such a path is now removed from the configuration with a warning.
- [`8a37336`](https://github.com/backstage/backstage/commit/8a37336): Fixed TechDocs generation rejecting `mkdocs.yml` files that use the emoji indexes and generators or the `pymdownx.superfences` custom fence formats documented by mkdocs-material, pymdown-extensions and mkdocs-mermaid2.

#### 2.0.0

##### Major Changes

- [`62d1a6f`](https://github.com/backstage/backstage/commit/62d1a6f): **BREAKING**: TechDocs generation now removes MkDocs plugins outside the built-in allowlist and logs a warning before continuing the build. To retain additional plugins, review and add them to `techdocs.generator.mkdocs.dangerouslyAllowAdditionalPlugins`, or supply them through `dangerouslyAllowAdditionalPlugins` when creating the generator directly. Plugins configured through `defaultPlugins` are also permitted. Generation stops if the MkDocs configuration cannot be read, parsed, or updated.

##### Minor Changes

- [`ee97130`](https://github.com/backstage/backstage/commit/ee97130): Added support for `techdocs.generator.pullOptions` when pulling the TechDocs generator Docker image from private registries that require authentication.

##### Patch Changes

- [`1711594`](https://github.com/backstage/backstage/commit/1711594): Fixed local TechDocs generation when temporary source paths resolve through filesystem aliases.
- [`c0ebaa7`](https://github.com/backstage/backstage/commit/c0ebaa7): chore(deps): bump `js-yaml` from 4.3.1 to 4.3.2
- [`e58d265`](https://github.com/backstage/backstage/commit/e58d265): Updated TechDocs generation to reject source trees containing symlinks that resolve outside the source directory.
- [`d13ad29`](https://github.com/backstage/backstage/commit/d13ad29): Improved MkDocs configuration handling for additional templates.
- [`e582b56`](https://github.com/backstage/backstage/commit/e582b56): Fixed AWS S3 publishing to paginate existing objects in order to properly remove all stale TechDocs files.
- [`2233af2`](https://github.com/backstage/backstage/commit/2233af2): Improved MkDocs configuration sanitization to cover additional nested configuration keys and theme options.
- [`4441911`](https://github.com/backstage/backstage/commit/4441911): Improved MkDocs configuration file handling.
- [`45cbd0a`](https://github.com/backstage/backstage/commit/45cbd0a): Improved validation of MkDocs configuration values during TechDocs generation.
- [`030331b`](https://github.com/backstage/backstage/commit/030331b): Improved file validation in the local TechDocs publisher during the publish step.

#### 1.16.0-next.1

##### Patch Changes

- [`1711594`](https://github.com/backstage/backstage/commit/1711594): Fixed local TechDocs generation when temporary source paths resolve through filesystem aliases.
- [`e582b56`](https://github.com/backstage/backstage/commit/e582b56): Fixed AWS S3 publishing to paginate existing objects in order to properly remove all stale TechDocs files.

#### 1.16.0-next.0

##### Minor Changes

- [`ee97130`](https://github.com/backstage/backstage/commit/ee97130): Added support for `techdocs.generator.pullOptions` when pulling the TechDocs generator Docker image from private registries that require authentication.

##### Patch Changes

- [`e58d265`](https://github.com/backstage/backstage/commit/e58d265): Updated TechDocs generation to reject source trees containing symlinks that resolve outside the source directory.
- [`d13ad29`](https://github.com/backstage/backstage/commit/d13ad29): Improved MkDocs configuration handling for additional templates.
- [`2233af2`](https://github.com/backstage/backstage/commit/2233af2): Improved MkDocs configuration sanitization to cover additional nested configuration keys and theme options.
- [`4441911`](https://github.com/backstage/backstage/commit/4441911): Improved MkDocs configuration file handling.
- [`45cbd0a`](https://github.com/backstage/backstage/commit/45cbd0a): Improved validation of MkDocs configuration values during TechDocs generation.
- [`030331b`](https://github.com/backstage/backstage/commit/030331b): Improved file validation in the local TechDocs publisher during the publish step.

### `@backstage/ui` (0.17.1 → [0.20.1-next.0](../../changelogs/@backstage/ui.md#0201-next0))

#### 0.20.1-next.0

##### Patch Changes

- [`3e7b88d`](https://github.com/backstage/backstage/commit/3e7b88d): Added support for resizing BUI table columns with a pointer or keyboard through the new `isResizable` column option.

  When composing a table from primitives, wrap `TableRoot` in the exported `ResizableTableContainer` to use resizable columns.

  **Affected components:** Table

- [`e553e0b`](https://github.com/backstage/backstage/commit/e553e0b): Added `PreviewTrigger` for interactive popovers that open on hover, keyboard focus, or long press, with configurable opening and closing delays.

  **Affected components:** Popover, PreviewTrigger

#### 0.20.0

##### Minor Changes

- [`f4d8adf`](https://github.com/backstage/backstage/commit/f4d8adf): **BREAKING**: Backstage UI now uses explicit routing integration and React Aria's native link behavior: standalone apps that relied on automatic React Router integration must supply `BUIProvider` with a `useNavigation` hook, React Router is no longer a peer dependency, and `routerOptions` now supports only the router-neutral `replace` and `state` fields. **BREAKING**: Link targets using `javascript:`, `data:`, or `vbscript:` become inert `about:blank` links with a console warning. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [BUI routing migration guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#migrate-backstage-ui-routing) for integration requirements.

  Affected components: BUIProvider, ButtonLink, Card, Combobox, Header, Link, List, Menu, PluginHeader, SearchAutocomplete, Select, Table, Tabs, TagGroup

##### Patch Changes

- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.
- [`724657a`](https://github.com/backstage/backstage/commit/724657a): `Header` tabs no longer make the page scroll horizontally when they do not fit. The tabs now stay in a single row that scrolls on its own, with a visible scrollbar. When more tabs are hidden on a side, that edge of the row fades out. The fade is removed while a tab has keyboard focus. The row scrolls to show the active tab when the page loads and whenever the active tab changes. With a mouse or other precise pointer, a scroll button also appears on each side that has hidden tabs. Small touch screens show only the fade. The buttons respect the reduced motion setting. Screen readers do not announce them, because every tab is still reachable with the keyboard.

  **Affected components:** Header

- [`065d1e3`](https://github.com/backstage/backstage/commit/065d1e3): Fixed `useTable` in complete mode showing an empty page labelled "NaN - NaN of N" when `paginationOptions` switched from `type: 'none'` to paged pagination after mount.

  **Affected components:** `useTable`

#### 0.20.0-next.0

##### Minor Changes

- [`f4d8adf`](https://github.com/backstage/backstage/commit/f4d8adf): **BREAKING**: Backstage UI now uses explicit routing integration and React Aria's native link behavior: standalone apps that relied on automatic React Router integration must supply `BUIProvider` with a `useNavigation` hook, React Router is no longer a peer dependency, and `routerOptions` now supports only the router-neutral `replace` and `state` fields. **BREAKING**: Link targets using `javascript:`, `data:`, or `vbscript:` become inert `about:blank` links with a console warning. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps and the [BUI routing migration guide](https://backstage.io/docs/frontend-system/building-plugins/page-routers#migrate-backstage-ui-routing) for integration requirements.

  Affected components: BUIProvider, ButtonLink, Card, Combobox, Header, Link, List, Menu, PluginHeader, SearchAutocomplete, Select, Table, Tabs, TagGroup

##### Patch Changes

- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.
- [`065d1e3`](https://github.com/backstage/backstage/commit/065d1e3): Fixed `useTable` in complete mode showing an empty page labelled "NaN - NaN of N" when `paginationOptions` switched from `type: 'none'` to paged pagination after mount.

  **Affected components:** `useTable`

#### 0.19.0

##### Minor Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to React Aria Components 1.22.0, React Aria 3.53.0, and React Stately 3.51.0. Existing Checkbox, Radio, and Switch implementations are retained.

  **Migration:**

  `MenuSection` no longer accepts `disabledKeys`. Move `disabledKeys` to `Menu` or set `isDisabled` on the affected `MenuItem` components.

  Programmatic clicks on Checkbox and Switch labels no longer toggle their selection. Target the input when activating these controls programmatically, and use a full pointer interaction when simulating label clicks in tests.

  **Affected components:** Checkbox, Menu, Switch

##### Patch Changes

- [`46659eb`](https://github.com/backstage/backstage/commit/46659eb): The `--bui-bg-app` token now follows the page's `color-scheme` until a theme mode is set. While the app loads, the page background then matches a dark theme instead of showing as light. Browsers without `light-dark()` support keep the light value until the theme mode is set, as before.
- [`6c9ed14`](https://github.com/backstage/backstage/commit/6c9ed14): Fixed `Combobox` keyboard selection while filtering. With `search`, or with `items` and no `search`, the arrow keys now move through the matching options only, and Enter selects the highlighted one. Screen readers also announce the number of matching options. As with a `Combobox` without `search`, opening the list with the button or on focus shows every option until the user types. With `search.filter`, Escape and blur now restore the label of the selected option even when the filter excludes it. In that case, the number of options announced to screen readers still counts the hidden selected option.

  **Affected components:** Combobox

- [`b313f2d`](https://github.com/backstage/backstage/commit/b313f2d): Added a `theme` CSS cascade layer between `components` and `utilities`. BUI leaves it empty: put your app's brand overrides in `@layer theme` to win over component styles without raising specificity, while utility props still take precedence. Existing styles are unaffected.

  If your app already declares its own layer named `theme`, its rules now sit below BUI's utility classes instead of above them.

#### 0.19.0-next.0

##### Minor Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to React Aria Components 1.22.0, React Aria 3.53.0, and React Stately 3.51.0. Existing Checkbox, Radio, and Switch implementations are retained.

  **Migration:**

  `MenuSection` no longer accepts `disabledKeys`. Move `disabledKeys` to `Menu` or set `isDisabled` on the affected `MenuItem` components.

  Programmatic clicks on Checkbox and Switch labels no longer toggle their selection. Target the input when activating these controls programmatically, and use a full pointer interaction when simulating label clicks in tests.

  **Affected components:** Checkbox, Menu, Switch

##### Patch Changes

- [`6c9ed14`](https://github.com/backstage/backstage/commit/6c9ed14): Fixed `Combobox` keyboard selection while filtering. With `search`, or with `items` and no `search`, the arrow keys now move through the matching options only, and Enter selects the highlighted one. Screen readers also announce the number of matching options. As with a `Combobox` without `search`, opening the list with the button or on focus shows every option until the user types. With `search.filter`, Escape and blur now restore the label of the selected option even when the filter excludes it. In that case, the number of options announced to screen readers still counts the hidden selected option.

  **Affected components:** Combobox

#### 0.18.0

##### Minor Changes

- [`d07e99e`](https://github.com/backstage/backstage/commit/d07e99e): Updated BUI links to use the hosting application's client-side router, including relative destinations and the application's configured router base path, while preserving native browser navigation where required.

  **BREAKING**: Anchor-based components no longer accept the React Aria `render` prop. BUI now owns the underlying anchor so routing behavior remains consistent across application and plugin package versions.

  ListRow, Tag, and table Row now retain client-side navigation when application and plugin packages load separate React Aria copies. Their existing modifier-key, target, download, and link-metadata behavior is unchanged.

  **Migration:**

  Remove `render` props from ButtonLink, ComboboxItem, Link, MenuItem, MenuListBoxItem, SearchAutocompleteItem, SelectItem, and Tab. BUI now selects and renders the appropriate anchor or router link automatically.

  **Affected components:** ButtonLink, Card, ComboboxItem, Header, Link, ListRow, MenuItem, MenuListBoxItem, Row, SearchAutocompleteItem, SelectItem, Tab, Tag

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

  **Affected components:** Avatar

- [`f914343`](https://github.com/backstage/backstage/commit/f914343): Prevent BUI styles from overriding document and native control line heights while preserving BUI component typography.
- [`947c612`](https://github.com/backstage/backstage/commit/947c612): Fixed `TablePagination` page-size controls to stay synchronized with controlled values and handle empty option lists without crashing.

  **Affected components:** `TablePagination`

- [`c435198`](https://github.com/backstage/backstage/commit/c435198): Fixed an issue where using `PluginHeader` with `FullPage` caused the page to be unexpectedly scrollable. The `--bui-header-height` CSS variable now correctly accounts for the header's `margin-bottom`, preventing the layout from overflowing the viewport.
- [`c0b26db`](https://github.com/backstage/backstage/commit/c0b26db): Open `Combobox` suggestions when the input receives focus by default.

  **Affected components:** Combobox

- [`0dd80f7`](https://github.com/backstage/backstage/commit/0dd80f7): Fixed pagination state handling in `useTable`, including initial offsets, shrinking complete datasets, controlled loading transitions, valid zero and empty cursors, cached error recovery, immediately resolving reloads, and unnecessary reloads when controlled callback identities change.

  **Affected components:** `useTable`

#### 0.18.0-next.2

##### Patch Changes

- [`0dd80f7`](https://github.com/backstage/backstage/commit/0dd80f7): Fixed pagination state handling in `useTable`, including initial offsets, shrinking complete datasets, controlled loading transitions, valid zero and empty cursors, cached error recovery, immediately resolving reloads, and unnecessary reloads when controlled callback identities change.

  **Affected components:** `useTable`

#### 0.18.0-next.1

##### Minor Changes

- [`d07e99e`](https://github.com/backstage/backstage/commit/d07e99e): Updated BUI links to use the hosting application's client-side router, including relative destinations and the application's configured router base path, while preserving native browser navigation where required.

  **BREAKING**: Anchor-based components no longer accept the React Aria `render` prop. BUI now owns the underlying anchor so routing behavior remains consistent across application and plugin package versions.

  ListRow, Tag, and table Row now retain client-side navigation when application and plugin packages load separate React Aria copies. Their existing modifier-key, target, download, and link-metadata behavior is unchanged.

  **Migration:**

  Remove `render` props from ButtonLink, ComboboxItem, Link, MenuItem, MenuListBoxItem, SearchAutocompleteItem, SelectItem, and Tab. BUI now selects and renders the appropriate anchor or router link automatically.

  **Affected components:** ButtonLink, Card, ComboboxItem, Header, Link, ListRow, MenuItem, MenuListBoxItem, Row, SearchAutocompleteItem, SelectItem, Tab, Tag

#### 0.17.2-next.0

##### Patch Changes

- [`f914343`](https://github.com/backstage/backstage/commit/f914343): Prevent BUI styles from overriding document and native control line heights while preserving BUI component typography.

## Major version bumps

### `@backstage/frontend-dev-utils` (0.1.5 → [1.0.1-next.1](../../changelogs/@backstage/frontend-dev-utils.md#101-next1))

#### 1.0.0

##### Major Changes

- [`b3befd0`](https://github.com/backstage/backstage/commit/b3befd0): Released version 1.0 of this frontend framework package. Its public APIs are now stable under the [package versioning policy](https://backstage.io/docs/overview/versioning-policy/#package-versioning-policy). Alpha and beta APIs retain their existing stability levels.

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-scaffolder-node` (0.13.6 → [2.0.0-next.2](../../changelogs/@backstage/plugin-scaffolder-node.md#200-next2))

#### 2.0.0-next.2

##### Patch Changes

- [`5123ab0`](https://github.com/backstage/backstage/commit/5123ab0): Replace the LGPL-3.0 licensed `@isomorphic-git/pgp-plugin` dependency used for git commit signing with the MIT-licensed `@isomorphic-pgp/sign-and-verify`. No behavior change.
- [`041f8bd`](https://github.com/backstage/backstage/commit/041f8bd): Saving a task workspace now fails with an error when the workspace directory is missing or contains files that can't be read. Previously this could hang indefinitely.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.

#### 1.0.2-next.1

##### Patch Changes

- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): The `fetchContents` helper used behind `fetch:plain` and `fetch:template` now rejects fetched trees that contain a `.git` directory, matched case-insensitively. The repository initialization used by scaffolder publish actions now replaces any pre-existing `.git` directory in the source path instead of reusing it.

#### 1.0.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.13.7

##### Patch Changes

- [`3bb3710`](https://github.com/backstage/backstage/commit/3bb3710): Added optional cancellation support when waiting to claim a scaffolder task.
- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added task recovery feature with new `scaffolder.taskRecovery` config section. When enabled, tasks that crash or timeout are automatically recovered and resume from the last completed step, task secrets are retained until the task reaches a terminal state so recovery can continue, and completed step outputs are persisted. Enabling recovery applies to all scaffolder tasks, so actions used by those tasks should be idempotent or use checkpoints. When recovery is disabled (the default), the previous behavior is unchanged: secrets are cleared as soon as a task is claimed and retries re-run every step. The new config consolidates previous experimental flags (`EXPERIMENTAL_recoverTasks`, `EXPERIMENTAL_workspaceSerialization`, `EXPERIMENTAL_recoverTasksTimeout`) which remain supported as fallbacks. The legacy workspace provider setting continues to select a provider only when `EXPERIMENTAL_workspaceSerialization` is `true`.

  Workspace serialization for task recovery now requires installing a separate workspace provider module, including when you use the legacy configuration. For development, use `@backstage/plugin-scaffolder-backend-module-workspace-database` (50 MB limit, not recommended for production). On first startup, that module migrates existing database workspace snapshots from the legacy task storage. For production, use `@backstage/plugin-scaffolder-backend-module-gcp` or a similar external storage provider. The scaffolder rejects a configured provider that has not been installed and registered.

  Enabling crash recovery does not keep completed task event streams open; normal task completion remains terminal for event-stream clients.

#### 0.13.7-next.2

##### Patch Changes

- [`3bb3710`](https://github.com/backstage/backstage/commit/3bb3710): Added optional cancellation support when waiting to claim a scaffolder task.

#### 0.13.7-next.0

##### Patch Changes

- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added task recovery feature with new `scaffolder.taskRecovery` config section. When enabled, tasks that crash or timeout are automatically recovered and resume from the last completed step, task secrets are retained until the task reaches a terminal state so recovery can continue, and completed step outputs are persisted. Enabling recovery applies to all scaffolder tasks, so actions used by those tasks should be idempotent or use checkpoints. When recovery is disabled (the default), the previous behavior is unchanged: secrets are cleared as soon as a task is claimed and retries re-run every step. The new config consolidates previous experimental flags (`EXPERIMENTAL_recoverTasks`, `EXPERIMENTAL_workspaceSerialization`, `EXPERIMENTAL_recoverTasksTimeout`) which remain supported as fallbacks. The legacy workspace provider setting continues to select a provider only when `EXPERIMENTAL_workspaceSerialization` is `true`.

  Workspace serialization for task recovery now requires installing a separate workspace provider module, including when you use the legacy configuration. For development, use `@backstage/plugin-scaffolder-backend-module-workspace-database` (50 MB limit, not recommended for production). On first startup, that module migrates existing database workspace snapshots from the legacy task storage. For production, use `@backstage/plugin-scaffolder-backend-module-gcp` or a similar external storage provider. The scaffolder rejects a configured provider that has not been installed and registered.

  Enabling crash recovery does not keep completed task event streams open; normal task completion remains terminal for event-stream clients.

### `@backstage/plugin-scaffolder-react` (2.0.3 → [3.1.0-next.2](../../changelogs/@backstage/plugin-scaffolder-react.md#310-next2))

#### 3.1.0-next.2

##### Patch Changes

- [`60d4ce3`](https://github.com/backstage/backstage/commit/60d4ce3): Fixed the BUI ObjectFieldTemplate so that a description defined on a Scaffolder parameter step is rendered, matching MUI theme behavior.
- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Removed the `react-router` peer dependency. The package now uses `react-router-dom` like the other Backstage plugins, so apps no longer need to provide `react-router` separately.

#### 3.1.0-next.1

##### Minor Changes

- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): The review step now masks a field whenever any parameter step marks it as a password or secret, or sets a review mask for it. This includes steps hidden by a `when` condition, and no longer depends on which step declares the field first.

  Custom review step components now also receive the complete form state as `schemaFormState` and all parameter steps, including hidden ones, as `allSteps`. Forward these to `ReviewState` as `schemaFormState` and `maskSchemas` to keep the same masking behavior as the built-in review step. The steps passed to custom review step components are now typed with their `title`, so they can be passed to `ReviewState` as `schemas` without a type error. Code that builds these props by hand, for example in tests, now needs to include a `title` for each step.

#### 3.0.0

##### Minor Changes

- [`3fe82f6`](https://github.com/backstage/backstage/commit/3fe82f6): Added a `ScaffolderTemplateFilterBlueprint` that lets apps filter the new frontend system's template list using identity, catalog, or other viewer-specific state.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): The scaffolder wizard now shows or hides parameter steps based on their `when` condition, and values from hidden steps are left out of the submitted parameters.

##### Patch Changes

- [`1c461ca`](https://github.com/backstage/backstage/commit/1c461ca): Fixed BUI array item headings to use the item schema title and honor an explicit item `ui:title` without adding a numeric suffix. Untitled items retain the numbered fallback.
- [`e8c4fb9`](https://github.com/backstage/backstage/commit/e8c4fb9): Improved screen reader support in the BUI scaffolder form theme: array item controls include the item name in their labels.
- [`818fbd6`](https://github.com/backstage/backstage/commit/818fbd6): The BUI form theme now renders a multi-select dropdown for array fields with unique `enum` items, and focus/blur events now report the selected values correctly.
- [`70bbe4b`](https://github.com/backstage/backstage/commit/70bbe4b): The review step now applies `ui:backstage.review.mask`, `ui:backstage.review.show: false`, `ui:widget: password` and `ui:field: Secret` to fields and items nested inside arrays and inside objects with `ui:backstage.review.explode: false`. Previously these nested values were shown in clear text.

#### 3.0.0-next.2

##### Patch Changes

- [`e8c4fb9`](https://github.com/backstage/backstage/commit/e8c4fb9): Improved screen reader support in the BUI scaffolder form theme: array item controls include the item name in their labels.
- [`818fbd6`](https://github.com/backstage/backstage/commit/818fbd6): The BUI form theme now renders a multi-select dropdown for array fields with unique `enum` items, and focus/blur events now report the selected values correctly.

#### 3.0.0-next.1

##### Minor Changes

- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): The scaffolder wizard now shows or hides parameter steps based on their `when` condition, and values from hidden steps are left out of the submitted parameters.

#### 3.0.0-next.0

##### Minor Changes

- [`3fe82f6`](https://github.com/backstage/backstage/commit/3fe82f6): Added a `ScaffolderTemplateFilterBlueprint` that lets apps filter the new frontend system's template list using identity, catalog, or other viewer-specific state.

##### Patch Changes

- [`1c461ca`](https://github.com/backstage/backstage/commit/1c461ca): Fixed BUI array item headings to use the item schema title and honor an explicit item `ui:title` without adding a numeric suffix. Untitled items retain the numbered fallback.

#### 2.1.0

##### Minor Changes

- [`5ff93bf`](https://github.com/backstage/backstage/commit/5ff93bf): Added functionality to register a Template Outputs Component in the new frontend system.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`ffaca06`](https://github.com/backstage/backstage/commit/ffaca06): Fixed several issues with scaffolder task event stream reconnection: retry timers are now properly cancelled on cleanup, concurrent reconnect attempts are guarded against, and tab visibility changes reconnect the stream using the last seen event cursor without re-fetching the task.
- [`7c1019c`](https://github.com/backstage/backstage/commit/7c1019c): Fixed the scaffolder wizard not scrolling to the top on step change when the app uses the new frontend system (no `<main>` element).

#### 2.1.0-next.1

##### Patch Changes

- [`7c1019c`](https://github.com/backstage/backstage/commit/7c1019c): Fixed the scaffolder wizard not scrolling to the top on step change when the app uses the new frontend system (no `<main>` element).

#### 2.1.0-next.0

##### Minor Changes

- [`5ff93bf`](https://github.com/backstage/backstage/commit/5ff93bf): Added functionality to register a Template Outputs Component in the new frontend system.

## 0.x minor version bumps

### `@backstage/plugin-catalog-backend-module-github` (0.13.5 → [0.14.4-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-github.md#0144-next2))

#### 0.14.4-next.1

##### Patch Changes

- [`3cf98c0`](https://github.com/backstage/backstage/commit/3cf98c0): Catalog location URLs and refresh keys built by the GitHub entity provider now percent-encode the committed file paths and branch names, including the repository's default branch, that they are constructed from, and file paths or branch names that contain `.` or `..` segments are ignored.

#### 0.14.4-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.14.2

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`d926160`](https://github.com/backstage/backstage/commit/d926160): Added `fetchEmailForGithubApps` config option to the GitHub org entity providers (`GithubOrgEntityProvider` and `GithubMultiOrgEntityProvider`). When enabled, the provider requests the public email field from the GitHub GraphQL API even when using a GitHub App for authentication. By default, the public email is only requested with personal access tokens due to a historical GitHub API limitation that may no longer apply to all instances. If the GitHub instance does not support this, the user sync will fail — only enable it after confirming your GitHub App can access user emails.

#### 0.14.2-next.2

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`d926160`](https://github.com/backstage/backstage/commit/d926160): Added `fetchEmailForGithubApps` config option to the GitHub org entity providers (`GithubOrgEntityProvider` and `GithubMultiOrgEntityProvider`). When enabled, the provider requests the public email field from the GitHub GraphQL API even when using a GitHub App for authentication. By default, the public email is only requested with personal access tokens due to a historical GitHub API limitation that may no longer apply to all instances. If the GitHub instance does not support this, the user sync will fail — only enable it after confirming your GitHub App can access user emails.

#### 0.14.0

##### Minor Changes

- [`6ecff59`](https://github.com/backstage/backstage/commit/6ecff59): The GitHub multi-org entity provider now logs a clear warning and aborts ingestion when no GitHub App installation is found for an org, instead of failing with a confusing rate-limit or authentication error. This prevents silent deletion of existing catalog entities.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

#### 0.14.0-next.0

##### Minor Changes

- [`6ecff59`](https://github.com/backstage/backstage/commit/6ecff59): The GitHub multi-org entity provider now logs a clear warning and aborts ingestion when no GitHub App installation is found for an org, instead of failing with a confusing rate-limit or authentication error. This prevents silent deletion of existing catalog entities.

### `@backstage/plugin-catalog-graph` (0.6.7 → [0.7.0-next.2](../../changelogs/@backstage/plugin-catalog-graph.md#070-next2))

#### 0.7.0-next.2

##### Minor Changes

- [`b9c77f7`](https://github.com/backstage/backstage/commit/b9c77f7): The catalog graph page is migrated to Backstage UI. The filter panel now uses Backstage UI form controls, the kinds and relations filters are searchable multi-select dropdowns, and the maximum depth filter applies its value when the field loses focus or Enter is pressed. On the new frontend system the graph now fills the available height below the plugin header.

  Theme style overrides for the catalog graph page and its filters, through `PluginCatalogGraphCatalogGraphPage`, `PluginCatalogGraphMaxDepthFilter`, `PluginCatalogGraphSelectedKindsFilter`, `PluginCatalogGraphSelectedRelationsFilter` and `PluginCatalogGraphSwitchFilter`, no longer have an effect.

##### Patch Changes

- [`65ad345`](https://github.com/backstage/backstage/commit/65ad345): On the new frontend system, the catalog graph page now shows its root entities as a breadcrumb in the plugin header, and the entity crumb links to the first root entity. The page shows a warning when a root entity cannot be found, and shows only a short explanation, without the filters and graph, when no root entity is selected.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.6.10

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.6.9

##### Patch Changes

- [`cc7eccf`](https://github.com/backstage/backstage/commit/cc7eccf): The catalog graph page in the new frontend system no longer renders its own legacy header, and instead uses the page header provided by the app. Apps that use the old frontend system are not affected.

#### 0.6.8

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-events-node` (0.4.25 → [0.5.1-next.0](../../changelogs/@backstage/plugin-events-node.md#051-next0))

#### 0.5.0

##### Minor Changes

- [`a70aaea`](https://github.com/backstage/backstage/commit/a70aaea): The requests passed to request validators now include the parsed query string. The request rejection details now also
  support an optional `contentType` option for the provided payload, defaulting to `application/json` but also allowing
  `text/plain`.

#### 0.5.0-next.1

##### Minor Changes

- [`a70aaea`](https://github.com/backstage/backstage/commit/a70aaea): The requests passed to request validators now include the parsed query string. The request rejection details now also
  support an optional `contentType` option for the provided payload, defaulting to `application/json` but also allowing
  `text/plain`.

### `@backstage/plugin-kubernetes-common` (0.9.12 → [0.10.0-next.0](../../changelogs/@backstage/plugin-kubernetes-common.md#0100-next0))

#### 0.10.0-next.0

##### Minor Changes

- [`98a1dda`](https://github.com/backstage/backstage/commit/98a1dda): Add Microsoft Entra ID auth provider supporting custom Enterprise App scope

#### 0.9.15

##### Patch Changes

- [`68abde4`](https://github.com/backstage/backstage/commit/68abde4): Allow AWS Kubernetes clusters to select credentials from a configured AWS account without assuming another role. Set `kubernetes.io/aws-account-id` in the cluster's auth metadata to use that account's credentials directly, including credentials obtained through web identity federation.
- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `kubernetes-models` and `@kubernetes-models/apimachinery` to dev dependencies, since they are only used for types. Backends no longer install `kubernetes-models` through `@backstage/plugin-kubernetes-common`.

#### 0.9.15-next.1

##### Patch Changes

- [`68abde4`](https://github.com/backstage/backstage/commit/68abde4): Allow AWS Kubernetes clusters to select credentials from a configured AWS account without assuming another role. Set `kubernetes.io/aws-account-id` in the cluster's auth metadata to use that account's credentials directly, including credentials obtained through web identity federation.

#### 0.9.15-next.0

##### Patch Changes

- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `kubernetes-models` and `@kubernetes-models/apimachinery` to dev dependencies, since they are only used for types. Backends no longer install `kubernetes-models` through `@backstage/plugin-kubernetes-common`.

#### 0.9.13

##### Patch Changes

- [`d9a57de`](https://github.com/backstage/backstage/commit/d9a57de): Add `KubernetesWatcher` interface for streaming Kubernetes resource changes via an async iterator. The watcher is separated from `KubernetesFetcher` because watching is a long-lived streaming connection that only works with server-side auth providers. Watch supports all event types (ADDED, MODIFIED, DELETED, BOOKMARK, ERROR) with errors yielded as data rather than thrown.

#### 0.9.13-next.0

##### Patch Changes

- [`d9a57de`](https://github.com/backstage/backstage/commit/d9a57de): Add `KubernetesWatcher` interface for streaming Kubernetes resource changes via an async iterator. The watcher is separated from `KubernetesFetcher` because watching is a long-lived streaming connection that only works with server-side auth providers. Watch supports all event types (ADDED, MODIFIED, DELETED, BOOKMARK, ERROR) with errors yielded as data rather than thrown.

### `@backstage/plugin-notifications` (0.5.20 → [0.6.3-next.2](../../changelogs/@backstage/plugin-notifications.md#063-next2))

#### 0.6.2

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`555d6ff`](https://github.com/backstage/backstage/commit/555d6ff): Updated custom notification icons to use the element-based icons API. Missing icons still fall back to the notification severity icon.

#### 0.6.2-next.1

##### Patch Changes

- [`555d6ff`](https://github.com/backstage/backstage/commit/555d6ff): Updated custom notification icons to use the element-based icons API. Missing icons still fall back to the notification severity icon.

#### 0.6.1

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.
- [`298f908`](https://github.com/backstage/backstage/commit/298f908): Replaced the unmaintained `react-relative-time` dependency with an internal component based on `luxon`.

#### 0.6.1-next.1

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.

#### 0.6.0

##### Minor Changes

- [`cd4a9c7`](https://github.com/backstage/backstage/commit/cd4a9c7): Added an unread notifications home page card and NFS home widget.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`b31afcf`](https://github.com/backstage/backstage/commit/b31afcf): Fixed circular dependency warnings when building the notification settings UI.

#### 0.5.21-next.1

##### Patch Changes

- [`b31afcf`](https://github.com/backstage/backstage/commit/b31afcf): Fixed circular dependency warnings when building the notification settings UI.

### `@backstage/plugin-org` (0.7.8 → [0.8.2-next.2](../../changelogs/@backstage/plugin-org.md#082-next2))

#### 0.8.2-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.8.1

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.8.0

##### Minor Changes

- [`1557a8c`](https://github.com/backstage/backstage/commit/1557a8c): Added a swappable `UserAvatar` component and wired org plugin surfaces to use it for user profile pictures.

#### 0.8.0-next.1

##### Minor Changes

- [`1557a8c`](https://github.com/backstage/backstage/commit/1557a8c): Added a swappable `UserAvatar` component and wired org plugin surfaces to use it for user profile pictures.

#### 0.7.9

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`fe0ec65`](https://github.com/backstage/backstage/commit/fe0ec65): Fixed ownership card catalog links to filter by stable entity references instead of display titles.

### `@backstage/plugin-scaffolder-backend-module-gitlab` (0.11.10 → [0.12.5-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitlab.md#0125-next2))

#### 0.12.5-next.2

##### Patch Changes

- [`82bab42`](https://github.com/backstage/backstage/commit/82bab42): `gitlab:group:ensureExists`: allow owner to be an existing GitLab user namespace when no subgroups are requested (updating the `groupId` output description to clarify it can also hold the user namespace id), and fail with a descriptive error if subgroups are specified under a personal namespace.

#### 0.12.5-next.1

##### Patch Changes

- [`91f7410`](https://github.com/backstage/backstage/commit/91f7410): Fixed `publish:gitlab:merge-request` failing with `The branch creation failed because the branch already exists at: ...` when a scaffolder task is retried with experimental task recovery enabled. A retried task now reuses the branch and the merge request that its first attempt created, instead of failing at a step that had already done its job, and it no longer tries to create a branch that was deleted in between. The step keeps the outputs of the original run, so the following steps still see the original merge request. A task that is not being retried is unaffected, including the error you get for a branch that the task did not create itself.

#### 0.12.5-next.0

##### Patch Changes

- [`bd97c92`](https://github.com/backstage/backstage/commit/bd97c92): Added an optional `squash` input to the `publish:gitlab:merge-request` action to control whether commits are squashed when the merge request is merged. When omitted, the GitLab project's squash setting is respected.

#### 0.12.4

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.12.2

##### Patch Changes

- [`ae86338`](https://github.com/backstage/backstage/commit/ae86338): Added GitLab branch autocompletion to RepoBranchPicker using user SCM credentials.
- [`6c43d4f`](https://github.com/backstage/backstage/commit/6c43d4f): Validates the `targetPath` input of the `gitlab:repo:push`, `publish:gitlab:merge-request` and `publish:github:pull-request` scaffolder actions, and the `filesToDelete` entries of `publish:github:pull-request`. The values must be relative paths within the target repository; absolute paths and paths containing `..` segments are now rejected, so changes are only applied inside the intended subdirectory of the repository.
- [`ed8e58f`](https://github.com/backstage/backstage/commit/ed8e58f): Fixed `publish:gitlab:merge-request` and `gitlab:repo:push` failing with "A file with this name already exists" when `commitAction` is `auto` and the repository file list cannot be fetched, for example when the request times out on a large repository. The actions now check each file individually in that case, instead of treating every file as new.

#### 0.12.2-next.0

##### Patch Changes

- [`ae86338`](https://github.com/backstage/backstage/commit/ae86338): Added GitLab branch autocompletion to RepoBranchPicker using user SCM credentials.
- [`ed8e58f`](https://github.com/backstage/backstage/commit/ed8e58f): Fixed `publish:gitlab:merge-request` and `gitlab:repo:push` failing with "A file with this name already exists" when `commitAction` is `auto` and the repository file list cannot be fetched, for example when the request times out on a large repository. The actions now check each file individually in that case, instead of treating every file as new.

#### 0.12.1

##### Patch Changes

- [`06128be`](https://github.com/backstage/backstage/commit/06128be): Throw a `ConflictError` with a clear message when `publish:gitlab` is called and the target repository already exists, instead of letting the GitLab API return a `GitbeakerRequestError` with a raw JSON body such as `{"name":["has already been taken"]}`.
- [`fe51d40`](https://github.com/backstage/backstage/commit/fe51d40): Added a secure `variableKey` input to `gitlab:projectAccessToken:create` and `gitlab:projectDeployToken:create` actions. When provided, the generated token is stored directly as a masked GitLab CI/CD variable instead of being exposed in task outputs and checkpoint state. The raw token outputs are now deprecated when `variableKey` is not used.

#### 0.12.1-next.2

##### Patch Changes

- [`06128be`](https://github.com/backstage/backstage/commit/06128be): Throw a `ConflictError` with a clear message when `publish:gitlab` is called and the target repository already exists, instead of letting the GitLab API return a `GitbeakerRequestError` with a raw JSON body such as `{"name":["has already been taken"]}`.

#### 0.12.0

##### Minor Changes

- [`5c14f42`](https://github.com/backstage/backstage/commit/5c14f42): The `gitlab:issues:create` action now accepts a full project path (e.g. `group/sub-group/project`) for `projectId`, and `projectId` is optional — when omitted the project is derived from `repoUrl` (matching the behaviour of `gitlab:merge-request`).

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for GitLab mutation actions when `scaffolder.requireScmUserCredentials` is enabled.
- [`20595f0`](https://github.com/backstage/backstage/commit/20595f0): The `gitlab:projectVariable:create` action no longer includes the variable value in its checkpoint key, preventing secret values from being persisted in scaffolder task state. The `gitlab:pipeline:trigger` action has been refactored so that the temporary pipeline trigger token is never serialized into checkpoint state.
- [`4740660`](https://github.com/backstage/backstage/commit/4740660): Sped up `publish:gitlab:merge-request` and `gitlab:repo:push` by drastically reducing the number
  of GitLab API requests they make.

  Under the default `commitAction: 'auto'`, both actions previously downloaded the contents of every
  file already present on the target branch in order to work out which ones had actually changed.
  That information is available from the repository listing they already fetch, so the comparison is
  now done locally and those per-file requests are gone. The listing itself is also fetched in larger
  pages.

  For a merge request against a repository of a few hundred files this cuts the number of requests
  from roughly 300 to under ten, taking a step that took 5-15 seconds against a self-hosted GitLab
  down to about 3 seconds. Which files are created, updated or skipped is unchanged, including for
  repositories using git sha256 object format.

- [`3c7c082`](https://github.com/backstage/backstage/commit/3c7c082): Fixed `gitlab:repo:push` failing with `400 Bad request - Provide at least one action` when the workspace has no file changes to commit (e.g. re-running a template against an already up-to-date branch). The action now detects an empty action list, skips the commit API call, and logs a warning whenever `allowEmpty` is not true (covering both the default of unset and an explicit `false`). The `commitHash` output is omitted in this no-op case and is now declared optional. Pass `allowEmpty: true` to retain the previous behavior of forwarding an empty commit to GitLab.
- [`cd77db3`](https://github.com/backstage/backstage/commit/cd77db3): Added an `autoMerge` boolean input to the `publish:gitlab:merge-request` scaffolder action. When set to `true`, the merge request is automatically merged once all merge checks succeed, using GitLab's auto-merge feature.

#### 0.11.11-next.2

##### Patch Changes

- [`20595f0`](https://github.com/backstage/backstage/commit/20595f0): The `gitlab:projectVariable:create` action no longer includes the variable value in its checkpoint key, preventing secret values from being persisted in scaffolder task state. The `gitlab:pipeline:trigger` action has been refactored so that the temporary pipeline trigger token is never serialized into checkpoint state.
- [`4740660`](https://github.com/backstage/backstage/commit/4740660): Sped up `publish:gitlab:merge-request` and `gitlab:repo:push` by drastically reducing the number
  of GitLab API requests they make.

  Under the default `commitAction: 'auto'`, both actions previously downloaded the contents of every
  file already present on the target branch in order to work out which ones had actually changed.
  That information is available from the repository listing they already fetch, so the comparison is
  now done locally and those per-file requests are gone. The listing itself is also fetched in larger
  pages.

  For a merge request against a repository of a few hundred files this cuts the number of requests
  from roughly 300 to under ten, taking a step that took 5-15 seconds against a self-hosted GitLab
  down to about 3 seconds. Which files are created, updated or skipped is unchanged, including for
  repositories using git sha256 object format.

#### 0.11.11-next.1

##### Patch Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for GitLab mutation actions when `scaffolder.requireScmUserCredentials` is enabled.
- [`cd77db3`](https://github.com/backstage/backstage/commit/cd77db3): Added an `autoMerge` boolean input to the `publish:gitlab:merge-request` scaffolder action. When set to `true`, the merge request is automatically merged once all merge checks succeed, using GitLab's auto-merge feature.

## 0.0.x patch version bumps

### `@backstage/plugin-kubernetes-cluster` (0.0.40 → [0.0.44-next.2](../../changelogs/@backstage/plugin-kubernetes-cluster.md#0044-next2))

#### 0.0.44-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.0.43

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `kubernetes-models` and `@kubernetes-models/apimachinery` to dev dependencies, since they are only used for types. Backends no longer install `kubernetes-models` through `@backstage/plugin-kubernetes-common`.

#### 0.0.43-next.0

##### Patch Changes

- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `kubernetes-models` and `@kubernetes-models/apimachinery` to dev dependencies, since they are only used for types. Backends no longer install `kubernetes-models` through `@backstage/plugin-kubernetes-common`.

### `@backstage/plugin-signals` (0.0.34 → [0.0.38-next.2](../../changelogs/@backstage/plugin-signals.md#0038-next2))

#### 0.0.38-next.2

##### Patch Changes

- [`75d2ebd`](https://github.com/backstage/backstage/commit/75d2ebd): Removed the unused dependency on `@material-ui/core`.

#### 0.0.37

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.0.36

##### Patch Changes

- [`b8e865b`](https://github.com/backstage/backstage/commit/b8e865b): The signals client now shares one WebSocket connection across simultaneous subscriptions and does not connect or retry when no identity token is available.

#### 0.0.36-next.1

##### Patch Changes

- [`b8e865b`](https://github.com/backstage/backstage/commit/b8e865b): The signals client now shares one WebSocket connection across simultaneous subscriptions and does not connect or retry when no identity token is available.

### `@backstage/plugin-signals-react` (0.0.25 → [0.0.29-next.1](../../changelogs/@backstage/plugin-signals-react.md#0029-next1))

#### 0.0.29-next.1

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`75d2ebd`](https://github.com/backstage/backstage/commit/75d2ebd): Removed the unused dependency on `@material-ui/core`.

#### 0.0.28

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/release-manifests` (0.0.14 → [0.0.16](../../changelogs/@backstage/release-manifests.md#0016))

#### 0.0.16

##### Patch Changes

- [`b8777d1`](https://github.com/backstage/backstage/commit/b8777d1): Updated the `requirements` example in the README to the Node.js 24 and 26 range.

#### 0.0.15

##### Patch Changes

- [`5834faa`](https://github.com/backstage/backstage/commit/5834faa): Release manifests now include requirements such as supported Node.js versions when that information is available from the release.

## 0.x patch version bumps

### `@backstage/backend-openapi-utils` (0.7.1 → [0.7.5-next.1](../../changelogs/@backstage/backend-openapi-utils.md#075-next1))

#### 0.7.5-next.1

##### Patch Changes

- [`aeee239`](https://github.com/backstage/backstage/commit/aeee239): Updated dependency `mockttp` to `^4.7.0`. This removes `@graphql-tools/utils` 8.x from the dependency tree, which is affected by CVE-2026-104852.

#### 0.7.4

##### Patch Changes

- [`5695308`](https://github.com/backstage/backstage/commit/5695308): Fixed response validation so that an empty response body for a JSON response now reports that the body is required but missing, instead of failing with a JSON parse error when the response schema declares required properties.

#### 0.7.4-next.1

##### Patch Changes

- [`5695308`](https://github.com/backstage/backstage/commit/5695308): Fixed response validation so that an empty response body for a JSON response now reports that the body is required but missing, instead of failing with a JSON parse error when the response schema declares required properties.

#### 0.7.3

##### Patch Changes

- [`812225c`](https://github.com/backstage/backstage/commit/812225c): Fixed the OpenAPI validation test server wrapper to support `supertest` 7.3 by returning a standard server address for the validation proxy.

#### 0.7.3-next.2

##### Patch Changes

- [`812225c`](https://github.com/backstage/backstage/commit/812225c): Fixed the OpenAPI validation test server wrapper to support `supertest` 7.3 by returning a standard server address for the validation proxy.

#### 0.7.2

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`bf1f82d`](https://github.com/backstage/backstage/commit/bf1f82d): Added the required OpenAPI types dependency for Swagger Parser.

#### 0.7.2-next.0

##### Patch Changes

- [`bf1f82d`](https://github.com/backstage/backstage/commit/bf1f82d): Added the required OpenAPI types dependency for Swagger Parser.

### `@backstage/cli-common` (0.3.0 → [0.3.3](../../changelogs/@backstage/cli-common.md#033))

#### 0.3.1

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/cli-defaults` (0.1.5 → [0.1.9-next.1](../../changelogs/@backstage/cli-defaults.md#019-next1))

#### 0.1.9-next.1

##### Patch Changes

- [`8d864de`](https://github.com/backstage/backstage/commit/8d864de): Added the missing dependency on `@backstage/cli-node`, which the published types import.

#### 0.1.6

##### Patch Changes

- [`de957f6`](https://github.com/backstage/backstage/commit/de957f6): Added `@backstage/cli-module-package-manager-yarn` with `backstage-cli pm
verify-patches` to validate Yarn patch references, local patch files,
  lockfile consistency, and patched Backstage package versions against the
  selected Backstage release. The command is included in
  `@backstage/cli-defaults`.

#### 0.1.6-next.1

##### Patch Changes

- [`de957f6`](https://github.com/backstage/backstage/commit/de957f6): Added `@backstage/cli-module-package-manager-yarn` with `backstage-cli pm
verify-patches` to validate Yarn patch references, local patch files,
  lockfile consistency, and patched Backstage package versions against the
  selected Backstage release. The command is included in
  `@backstage/cli-defaults`.

### `@backstage/cli-module-actions` (0.1.3 → [0.1.6-next.1](../../changelogs/@backstage/cli-module-actions.md#016-next1))

#### 0.1.4

##### Patch Changes

- [`d73df15`](https://github.com/backstage/backstage/commit/d73df15): The `actions list` command now returns partial results when some plugin sources fail, instead of failing entirely. Failed sources are reported as warnings.

### `@backstage/cli-module-auth` (0.1.4 → [0.1.7-next.1](../../changelogs/@backstage/cli-module-auth.md#017-next1))

#### 0.1.7-next.1

##### Patch Changes

- [`c97efda`](https://github.com/backstage/backstage/commit/c97efda): `backstage-cli auth` now keeps its tokens in the system credential store through `@napi-rs/keyring` instead of the archived `keytar` package. `@napi-rs/keyring` ships prebuilt binaries, so installs no longer build `keytar` or print its `fs.R_OK` deprecation warning on Node.js 24. Logins stored by earlier versions keep working on macOS. On Windows and Linux, logins that `keytar` stored aren't read, so run `backstage-cli auth login` again after upgrading. `backstage-cli auth logout` doesn't remove those earlier logins either, so log out before upgrading, or remove them afterwards with Windows Credential Manager or your Secret Service client. Tokens that earlier versions kept in files, because `keytar` couldn't be loaded, move to the credential store the first time they're read. On Linux, tokens go to the Secret Service (for example GNOME Keyring or KDE Wallet), or to files when no Secret Service is available. If `DBUS_SESSION_BUS_ADDRESS` points to a D-Bus session bus that accepts connections but never answers, such as a stale forwarded socket, `backstage-cli` commands that read, save or remove the stored login, including `auth login` and `auth logout`, hang, and neither Ctrl-C nor closing the terminal stops them. End them with `kill -9`, then unset the variable or point it to a working bus.

#### 0.1.6

##### Patch Changes

- [`4d94005`](https://github.com/backstage/backstage/commit/4d94005): Fixed `auth logout` so that it revokes the refresh token on the server. Previously the revocation request was rejected because it did not identify the CLI client, which left the session valid until it expired.
- [`5fc15b7`](https://github.com/backstage/backstage/commit/5fc15b7): Fixed `auth login` to include the CLI's client ID when exchanging authorization codes, supporting auth backends that enforce client ID binding.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.6-next.1

##### Patch Changes

- [`5fc15b7`](https://github.com/backstage/backstage/commit/5fc15b7): Fixed `auth login` to include the CLI's client ID when exchanging authorization codes, supporting auth backends that enforce client ID binding.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.6-next.0

##### Patch Changes

- [`4d94005`](https://github.com/backstage/backstage/commit/4d94005): Fixed `auth logout` so that it revokes the refresh token on the server. Previously the revocation request was rejected because it did not identify the CLI client, which left the session valid until it expired.

#### 0.1.5

##### Patch Changes

- [`2a83a41`](https://github.com/backstage/backstage/commit/2a83a41): Switched to version 4 of `zod` for internal validation.

### `@backstage/cli-module-info` (0.1.4 → [0.1.7-next.1](../../changelogs/@backstage/cli-module-info.md#017-next1))

#### 0.1.6

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.1.6-next.1

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

### `@backstage/cli-module-lint` (0.1.5 → [0.1.8-next.1](../../changelogs/@backstage/cli-module-lint.md#018-next1))

#### 0.1.8-next.1

##### Patch Changes

- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.

### `@backstage/cli-module-maintenance` (0.1.4 → [0.1.8-next.1](../../changelogs/@backstage/cli-module-maintenance.md#018-next1))

#### 0.1.8-next.1

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.
- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.

#### 0.1.5

##### Patch Changes

- [`89743dc`](https://github.com/backstage/backstage/commit/89743dc): Replaced the deprecated dependency used by `repo list-deprecations` with the equivalent TypeScript ESLint rule.

#### 0.1.5-next.0

##### Patch Changes

- [`89743dc`](https://github.com/backstage/backstage/commit/89743dc): Replaced the deprecated dependency used by `repo list-deprecations` with the equivalent TypeScript ESLint rule.

### `@backstage/cli-module-migrate` (0.2.1 → [0.2.4-next.1](../../changelogs/@backstage/cli-module-migrate.md#024-next1))

#### 0.2.4-next.1

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): The `migrate package-lint-configs` command now looks up the legacy ESLint configs in the project's own `@backstage/cli`, so it no longer fails when the package manager doesn't hoist `@backstage/cli`, such as with pnpm.

#### 0.2.3

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.2.3-next.2

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

### `@backstage/cli-module-new` (0.1.6 → [0.1.10-next.1](../../changelogs/@backstage/cli-module-new.md#0110-next1))

#### 0.1.9

##### Patch Changes

- [`b937434`](https://github.com/backstage/backstage/commit/b937434): Fixed `backstage-cli new` rewriting the entire `CODEOWNERS` file when an owner is provided. Existing content, including comments and formatting, is now preserved and a single repository-relative entry such as `/packages/my-lib/ @org/team` is appended, rather than an entry with an absolute filesystem path.
- [`c009ae4`](https://github.com/backstage/backstage/commit/c009ae4): The `frontend-plugin` template now declares package info: the generated `package.json` exports `./package.json`, and the plugin passes `info: { packageJson: () => import('../package.json') }` to `createFrontendPlugin`.
- [`500f8ff`](https://github.com/backstage/backstage/commit/500f8ff): Templates now depend on `@testing-library/react` 16 together with `@testing-library/dom` 10, which React Testing Library 16 requires as a peer dependency and which matches `@backstage/frontend-test-utils`.
- [`c584676`](https://github.com/backstage/backstage/commit/c584676): Template version hints are now treated as a minimum version within their caret range, that is the same major version, or the same minor version for `0.x` hints. When the lockfile already contains a range for a dependency that resolves to the hinted version or a newer compatible one, `backstage-cli new` reuses the highest such range instead of adding an older one, which avoids duplicate dependency versions.
- [`e769ccb`](https://github.com/backstage/backstage/commit/e769ccb): Fix an issue where creating a new package with the `cli-module` role would crash during the installation phase due to an unhandled role mapping.
- [`33894d6`](https://github.com/backstage/backstage/commit/33894d6): Fixed an issue where scaffolding templates on Windows could generate corrupted file names for files in subdirectories.

#### 0.1.9-next.2

##### Patch Changes

- [`b937434`](https://github.com/backstage/backstage/commit/b937434): Fixed `backstage-cli new` rewriting the entire `CODEOWNERS` file when an owner is provided. Existing content, including comments and formatting, is now preserved and a single repository-relative entry such as `/packages/my-lib/ @org/team` is appended, rather than an entry with an absolute filesystem path.
- [`c009ae4`](https://github.com/backstage/backstage/commit/c009ae4): The `frontend-plugin` template now declares package info: the generated `package.json` exports `./package.json`, and the plugin passes `info: { packageJson: () => import('../package.json') }` to `createFrontendPlugin`.
- [`500f8ff`](https://github.com/backstage/backstage/commit/500f8ff): Templates now depend on `@testing-library/react` 16 together with `@testing-library/dom` 10, which React Testing Library 16 requires as a peer dependency and which matches `@backstage/frontend-test-utils`.
- [`c584676`](https://github.com/backstage/backstage/commit/c584676): Template version hints are now treated as a minimum version within their caret range, that is the same major version, or the same minor version for `0.x` hints. When the lockfile already contains a range for a dependency that resolves to the hinted version or a newer compatible one, `backstage-cli new` reuses the highest such range instead of adding an older one, which avoids duplicate dependency versions.

#### 0.1.9-next.1

##### Patch Changes

- [`e769ccb`](https://github.com/backstage/backstage/commit/e769ccb): Fix an issue where creating a new package with the `cli-module` role would crash during the installation phase due to an unhandled role mapping.
- [`33894d6`](https://github.com/backstage/backstage/commit/33894d6): Fixed an issue where scaffolding templates on Windows could generate corrupted file names for files in subdirectories.

#### 0.1.8

##### Patch Changes

- [`e4597ce`](https://github.com/backstage/backstage/commit/e4597ce): Updated the `plugin-web-library` template to use `@backstage/ui` instead of the deprecated `@material-ui/core`.
- [`b717df2`](https://github.com/backstage/backstage/commit/b717df2): Switched to version 4 of `zod` for internal validation. Validation errors for invalid templates now use the updated, more descriptive `zod` wording.

#### 0.1.8-next.1

##### Patch Changes

- [`e4597ce`](https://github.com/backstage/backstage/commit/e4597ce): Updated the `plugin-web-library` template to use `@backstage/ui` instead of the deprecated `@material-ui/core`.

#### 0.1.7

##### Patch Changes

- [`33c8190`](https://github.com/backstage/backstage/commit/33c8190): Updated the frontend plugin templates to use MSW 2 for generated tests.
- [`4cba335`](https://github.com/backstage/backstage/commit/4cba335): Fixes published entry point configurations so it can be imported reliably in Jest/Node resolution.

#### 0.1.7-next.0

##### Patch Changes

- [`4cba335`](https://github.com/backstage/backstage/commit/4cba335): Fixes published entry point configurations so it can be imported reliably in Jest/Node resolution.

### `@backstage/cli-module-test-jest` (0.1.5 → [0.1.9-next.1](../../changelogs/@backstage/cli-module-test-jest.md#019-next1))

#### 0.1.9-next.1

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.

#### 0.1.8

##### Patch Changes

- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.8-next.1

##### Patch Changes

- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.

#### 0.1.7

##### Patch Changes

- [`8747376`](https://github.com/backstage/backstage/commit/8747376): `jest-cli`, `jest-runtime` and the default Node.js test environment are now loaded through the installed `jest` package, so tests also run with strict `node_modules` layouts. An unsupported Jest version, or a missing `jest`, now fails with a clear error instead of a module resolution error.
- [`824e835`](https://github.com/backstage/backstage/commit/824e835): Fixed `setupFilesAfterEnv` from the root `package.json` Jest configuration being shared between workspace packages, which caused each package's `src/setupTests` file to also be added to every other package.
- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Fixed CommonJS frontend test execution with ESM dependencies on Node.js 24.

#### 0.1.7-next.0

##### Patch Changes

- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Fixed CommonJS frontend test execution with ESM dependencies on Node.js 24.

#### 0.1.6

##### Patch Changes

- [`33c8190`](https://github.com/backstage/backstage/commit/33c8190): Made the test network request guard compatible with MSW 2 request handlers.

### `@backstage/core-components` (0.18.13 → [0.18.17-next.2](../../changelogs/@backstage/core-components.md#01817-next2))

#### 0.18.17-next.2

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): The published type declarations no longer import `@material-ui/styles`, which isn't a dependency, so they resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.18.17-next.1

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`113ef6e`](https://github.com/backstage/backstage/commit/113ef6e): Improved the rendering performance of sidebars with many items. Sidebar items now share their styles instead of each adding their own style sheets.
- [`393107a`](https://github.com/backstage/backstage/commit/393107a): Deprecated `Lifecycle`, `TrendLine`, `GaugeCard`, `FeatureCalloutCircular`, `SimpleStepper`, `SimpleStepperStep`, and their associated types. Existing behavior is unchanged.

  Use `Text` or `Badge` from `@backstage/ui` for lifecycle labels, a suitable charting library for trend visualizations, and compose a gauge with a card. Compose application-specific onboarding and workflows in place of the callout and stepper components.

#### 0.18.17-next.0

##### Patch Changes

- [`831ae9c`](https://github.com/backstage/backstage/commit/831ae9c): Updated dependency `linkify-react` to `4.4.0`.
  Updated dependency `linkifyjs` to `4.4.0`.

#### 0.18.16

##### Patch Changes

- [`1c75912`](https://github.com/backstage/backstage/commit/1c75912): Deprecated components with Backstage UI replacements or compositions: `Avatar`, `Link`, `LinkButton`, `Select`, `Content`, `BottomLink`, `HeaderActionMenu`, `HeaderLabel`, `HeaderTabs`, `ItemCardGrid`, `ItemCardHeader`, `TabbedCard`, `CardTab`, `SubvalueCell`, `CreateButton`, `ContentHeader`, `FavoriteToggle`, `FavoriteToggleIcon`, `HeaderIconLinkRow`, `IconLinkVertical`, and `OverflowTooltip`, along with their associated public types.

  Use the replacements from `@backstage/ui` described in each component's deprecation notice. These migrations require adapting props and composition, including external-link presentation, selection callbacks, document titles, and error boundaries where applicable. Existing exports and runtime behavior are unchanged.

- [`cac9654`](https://github.com/backstage/backstage/commit/cac9654): `MarkdownContent` now loads `react-markdown` and its `remark` and `rehype` plugins the first time it renders, instead of with the app. This keeps them out of the app's startup bundle. Markdown appears once the renderer has loaded, so tests that look for rendered markdown right after a synchronous `render` may need to use `findBy*` queries instead.
- [`7890ec2`](https://github.com/backstage/backstage/commit/7890ec2): Deprecated legacy page shells (`Page`, `PageWithHeader`, `Header`), routed tabs (`TabbedLayout`, `TabbedLayout.Route`, `RoutedTabs`), `AlertDisplay`, `AppIcon`, the named icon wrappers, and their associated public types for new frontend development. Existing exports and behavior remain available, including in migrated plugins.

  Use page and sub-page extensions and `PageLayout` from `@backstage/frontend-plugin-api` for framework-managed pages, or compose `@backstage/ui` headers and tabs with explicit routing for standalone layouts. Legacy themes, arbitrary header content, document titles, and focus behavior need deliberate migration. Rely on the new frontend app's existing alert/toast display. For app-customizable icons, use `useApi(coreApis.icons).icon(key)` from `@backstage/frontend-plugin-api` and render the returned element, handling missing icons as needed.

#### 0.18.16-next.1

##### Patch Changes

- [`cac9654`](https://github.com/backstage/backstage/commit/cac9654): `MarkdownContent` now loads `react-markdown` and its `remark` and `rehype` plugins the first time it renders, instead of with the app. This keeps them out of the app's startup bundle. Markdown appears once the renderer has loaded, so tests that look for rendered markdown right after a synchronous `render` may need to use `findBy*` queries instead.

#### 0.18.15

##### Patch Changes

- [`e415488`](https://github.com/backstage/backstage/commit/e415488): Stop clearing the selected provider from `localStorage` when a sign-in loader is cancelled. Only clear it when the loader actually fails. Memoize `getSignInProviders` so it does not recreate the providers object on every render.
- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.
- [`e859c29`](https://github.com/backstage/backstage/commit/e859c29): Added `defaultCloseDelayMs` option to `SubmenuOptions` to configure a delay before a submenu closes.

#### 0.18.15-next.3

##### Patch Changes

- [`e415488`](https://github.com/backstage/backstage/commit/e415488): Stop clearing the selected provider from `localStorage` when a sign-in loader is cancelled. Only clear it when the loader actually fails. Memoize `getSignInProviders` so it does not recreate the providers object on every render.

#### 0.18.15-next.2

##### Patch Changes

- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 0.18.15-next.1

##### Patch Changes

- [`e859c29`](https://github.com/backstage/backstage/commit/e859c29): Added `defaultCloseDelayMs` option to `SubmenuOptions` to configure a delay before a submenu closes.

#### 0.18.14

##### Patch Changes

- [`b80a9f3`](https://github.com/backstage/backstage/commit/b80a9f3): Added an `onCopyLog` prop to the `LogViewer` component that renders a copy button in the toolbar, allowing users to copy all log content to the clipboard.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`a15bac8`](https://github.com/backstage/backstage/commit/a15bac8): Added an optional `variant` prop to `CopyTextButton` to allow configuring its visual style (`primary`, `secondary`, or `tertiary`).
- [`c0ebaa7`](https://github.com/backstage/backstage/commit/c0ebaa7): chore(deps): bump `js-yaml` from 4.3.1 to 4.3.2
- [`bfb6497`](https://github.com/backstage/backstage/commit/bfb6497): Fixed `CopyTextButton` showing its tooltip on hover/focus instead of only after the user clicks to copy the text.
- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.
- [`f2b5407`](https://github.com/backstage/backstage/commit/f2b5407): Updated dependency `react-idle-timer` to `5.7.3`.
- [`d9a949e`](https://github.com/backstage/backstage/commit/d9a949e): Added support for rendering custom link elements inside `HeaderIconLinkRow`.

#### 0.18.14-next.1

##### Patch Changes

- [`b80a9f3`](https://github.com/backstage/backstage/commit/b80a9f3): Added an `onCopyLog` prop to the `LogViewer` component that renders a copy button in the toolbar, allowing users to copy all log content to the clipboard.
- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

### `@backstage/create-app` (0.9.1 → [0.9.5-next.2](../../changelogs/@backstage/create-app.md#095-next2))

#### 0.9.5-next.2

##### Patch Changes

- [`e1de555`](https://github.com/backstage/backstage/commit/e1de555): The default Search Lifecycle filter now loads options from catalog facets instead of hardcoding `experimental` and `production`, so only lifecycle values that exist in the catalog are offered.

#### 0.9.5-next.1

##### Patch Changes

- Bumped create-app version.

#### 0.9.5-next.0

##### Patch Changes

- Bumped create-app version.

#### 0.9.4

##### Patch Changes

- [`bdbbe91`](https://github.com/backstage/backstage/commit/bdbbe91): Bumped create-app version.
- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Bumped TypeScript in the app templates to `~5.9.0`.
- [`b8777d1`](https://github.com/backstage/backstage/commit/b8777d1): New apps now support Node.js 24 and 26, in line with the [versioning policy](https://backstage.io/docs/overview/versioning-policy#nodejs-releases). The `engines` field in the app template is set to `^24.15.0 || ^26.13.0`, and creating a new app now requires Node.js 24 (24.15.0 or later) or Node.js 26 (26.13.0 or later). 24.15.0 is the lowest version that all dependencies support, and 26.13.0 is the first Node.js 26 LTS release.

  To update an existing app, set `engines.node` in your root `package.json` to `^24.15.0 || ^26.13.0`, and update the Node.js version used in your CI workflows and `Dockerfile` if needed.

  If your `yarn.lock` resolves `avsc` to a version older than 5.7.8, run `yarn up -R avsc`. Those versions crash on load on Node.js 25 and later, which breaks Jest tests that import the AsyncAPI widget from `@backstage/plugin-api-docs`. If it resolves `node-gyp` to 12.3.0, run `yarn up -R node-gyp`, since that version can't download Node.js headers through a proxy on Node.js 26.

- [`77f9227`](https://github.com/backstage/backstage/commit/77f9227): New apps now declare support for light and dark color schemes and apply the stored theme choice before the app loads. The browser's default page background, scrollbars and form controls then match the theme during loading, instead of always starting out light. A new `public/theme.js` applies a stored light or dark choice, and the OS preference is used otherwise.

  To add this to an existing app, copy `packages/app/public/theme.js` from a newly created app, and add `<meta name="color-scheme" content="light dark" />` and `<script src="<%= publicPath %>/theme.js"></script>` to the `<head>` of `packages/app/public/index.html`.

#### 0.9.4-next.2

##### Patch Changes

- Bumped create-app version.

#### 0.9.4-next.1

##### Patch Changes

- [`04a54e2`](https://github.com/backstage/backstage/commit/04a54e2): Bumped TypeScript in the app templates to `~5.9.0`.
- [`b8777d1`](https://github.com/backstage/backstage/commit/b8777d1): New apps now support Node.js 24 and 26, in line with the [versioning policy](https://backstage.io/docs/overview/versioning-policy#nodejs-releases). The `engines` field in the app template is set to `^24.15.0 || ^26.13.0`, and creating a new app now requires Node.js 24 (24.15.0 or later) or Node.js 26 (26.13.0 or later). 24.15.0 is the lowest version that all dependencies support, and 26.13.0 is the first Node.js 26 LTS release.

  To update an existing app, set `engines.node` in your root `package.json` to `^24.15.0 || ^26.13.0`, and update the Node.js version used in your CI workflows and `Dockerfile` if needed.

  If your `yarn.lock` resolves `avsc` to a version older than 5.7.8, run `yarn up -R avsc`. Those versions crash on load on Node.js 25 and later, which breaks Jest tests that import the AsyncAPI widget from `@backstage/plugin-api-docs`. If it resolves `node-gyp` to 12.3.0, run `yarn up -R node-gyp`, since that version can't download Node.js headers through a proxy on Node.js 26.

#### 0.9.4-next.0

##### Patch Changes

- [`77f9227`](https://github.com/backstage/backstage/commit/77f9227): New apps now declare support for light and dark color schemes and apply the stored theme choice before the app loads. The browser's default page background, scrollbars and form controls then match the theme during loading, instead of always starting out light. A new `public/theme.js` applies a stored light or dark choice, and the OS preference is used otherwise.

  To add this to an existing app, copy `packages/app/public/theme.js` from a newly created app, and add `<meta name="color-scheme" content="light dark" />` and `<script src="<%= publicPath %>/theme.js"></script>` to the `<head>` of `packages/app/public/index.html`.

#### 0.9.3

##### Patch Changes

- [`2e0776c`](https://github.com/backstage/backstage/commit/2e0776c): Bumped create-app version.
- [`d4ef6c6`](https://github.com/backstage/backstage/commit/d4ef6c6): Bumped create-app version.
- [`fc94744`](https://github.com/backstage/backstage/commit/fc94744): Fixed default landing page configuration in the app template so the Home page path override is inside the existing `page:home` block.
- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Updated generated applications to use the latest Jest 30 release.
- [`bf3db11`](https://github.com/backstage/backstage/commit/bf3db11): Pinned Yarn core in newly generated apps to avoid installation failures from a broken upstream release.

#### 0.9.3-next.3

##### Patch Changes

- Bumped create-app version.

#### 0.9.3-next.2

##### Patch Changes

- Bumped create-app version.

#### 0.9.3-next.1

##### Patch Changes

- [`bf3db11`](https://github.com/backstage/backstage/commit/bf3db11): Pinned Yarn core in newly generated apps to avoid installation failures from a broken upstream release.

#### 0.9.3-next.0

##### Patch Changes

- [`36e3f24`](https://github.com/backstage/backstage/commit/36e3f24): Updated generated applications to use the latest Jest 30 release.

#### 0.9.2

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`1a8a90c`](https://github.com/backstage/backstage/commit/1a8a90c): Bumped create-app version.
- [`6eec9b5`](https://github.com/backstage/backstage/commit/6eec9b5): Bumped create-app version.
- [`c3150c3`](https://github.com/backstage/backstage/commit/c3150c3): Bumped create-app version.

#### 0.9.2-next.2

##### Patch Changes

- Bumped create-app version.

#### 0.9.2-next.1

##### Patch Changes

- Bumped create-app version.

#### 0.9.2-next.0

##### Patch Changes

- Bumped create-app version.

### `@backstage/frontend-defaults` (0.5.5 → [0.5.9-next.1](../../changelogs/@backstage/frontend-defaults.md#059-next1))

#### 0.5.8

##### Patch Changes

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): Updated app options to use the `ExtensionFactoryMiddleware` type from `@backstage/frontend-app-api` instead of the deprecated export from `@backstage/frontend-plugin-api`. Middleware behavior is unchanged.
- [`f747f16`](https://github.com/backstage/backstage/commit/f747f16): Removed the outdated warning that the frontend system is in alpha. This package remains on 0.x.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Apps now release their browser history listener when the React root is removed or a hot refresh replaces the app within the existing root. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for background on app-owned history.

#### 0.5.8-next.2

##### Patch Changes

- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Apps now release their browser history listener when the React root is removed or a hot refresh replaces the app within the existing root. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for background on app-owned history.

#### 0.5.8-next.1

##### Patch Changes

- [`d514e4d`](https://github.com/backstage/backstage/commit/d514e4d): Updated app options to use the `ExtensionFactoryMiddleware` type from `@backstage/frontend-app-api` instead of the deprecated export from `@backstage/frontend-plugin-api`. Middleware behavior is unchanged.

### `@backstage/frontend-dynamic-feature-loader` (0.1.15 → [0.1.19-next.1](../../changelogs/@backstage/frontend-dynamic-feature-loader.md#0119-next1))

#### 0.1.18

##### Patch Changes

- [`27b7aaa`](https://github.com/backstage/backstage/commit/27b7aaa): Support loading remote frontend features whose default export is a `FrontendFeatureLoader` and include that feature type in generated package metadata.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.

#### 0.1.18-next.2

##### Patch Changes

- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.

#### 0.1.16

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

#### 0.1.16-next.1

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

### `@backstage/integration-aws-node` (0.2.1 → [0.2.5-next.0](../../changelogs/@backstage/integration-aws-node.md#025-next0))

#### 0.2.4

##### Patch Changes

- [`f81ca4e`](https://github.com/backstage/backstage/commit/f81ca4e): Credential providers returned by `DefaultAwsCredentialsManager` now include a `roleArn` field with the ARN of the IAM role the credentials are for, when the account is configured to assume a role.

#### 0.2.4-next.0

##### Patch Changes

- [`f81ca4e`](https://github.com/backstage/backstage/commit/f81ca4e): Credential providers returned by `DefaultAwsCredentialsManager` now include a `roleArn` field with the ARN of the IAM role the credentials are for, when the account is configured to assume a role.

### `@backstage/module-federation-common` (0.1.4 → [0.1.8-next.0](../../changelogs/@backstage/module-federation-common.md#018-next0))

#### 0.1.8-next.0

##### Patch Changes

- [`a7a15d5`](https://github.com/backstage/backstage/commit/a7a15d5): Removed the React, React Router, Material UI and Emotion peer dependencies. The package only lists these libraries by name; the shared modules are imported and resolved from the app being built. Package managers no longer install them, or warn that they are missing, for the Backstage CLI.

#### 0.1.7

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).
- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.

#### 0.1.7-next.0

##### Patch Changes

- [`ed8f1ef`](https://github.com/backstage/backstage/commit/ed8f1ef): Updated dependency `@module-federation/sdk` to `~2.9.0`.
  Updated dependency `@module-federation/enhanced` to `~2.9.0`.
  Updated dependency `@module-federation/runtime` to `~2.9.0`.
  Updated dependency `@module-federation/runtime-core` to `~2.9.0`.

#### 0.1.5

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

#### 0.1.5-next.0

##### Patch Changes

- [`064c2de`](https://github.com/backstage/backstage/commit/064c2de): Updated the Module Federation dependencies to versions that avoid known security vulnerabilities.

### `@backstage/plugin-api-docs` (0.14.4 → [0.14.10-next.2](../../changelogs/@backstage/plugin-api-docs.md#01410-next2))

#### 0.14.10-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.14.10-next.1

##### Patch Changes

- [`6aa16db`](https://github.com/backstage/backstage/commit/6aa16db): The API definition card now shows its error message with Backstage UI, and the API type title no longer uses Material UI. The package no longer depends on `@material-ui/lab`.

#### 0.14.9

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.14.7

##### Patch Changes

- [`a44c5eb`](https://github.com/backstage/backstage/commit/a44c5eb): The AsyncAPI definition widget no longer resolves external references by default. References to whole external documents still render, with a placeholder naming the document that was not loaded; references that point into an external document (using a `#` fragment) fail to render with an error naming the reference. To resolve external references — for example to reach internal schema registries that require authentication — provide the `resolvers` prop to enable external reference resolution.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.14.5

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`4b643e3`](https://github.com/backstage/backstage/commit/4b643e3): Migrate plugin-api-docs to the configSchema API to remove the deprecated config.schema usage.

### `@backstage/plugin-api-docs-module-protoc-gen-doc` (0.1.11 → [0.1.12](../../changelogs/@backstage/plugin-api-docs-module-protoc-gen-doc.md#0112))

#### 0.1.12

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-app-backend` (0.5.17 → [0.5.21-next.1](../../changelogs/@backstage/plugin-app-backend.md#0521-next1))

#### 0.5.20

##### Patch Changes

- [`11f4455`](https://github.com/backstage/backstage/commit/11f4455): Documented that if your package manager doesn't hoist workspace packages, for example pnpm with `hoistWorkspacePackages: false`, you need to add the app package to the `dependencies` of the root `package.json`.
- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`2fea3e2`](https://github.com/backstage/backstage/commit/2fea3e2): Reduced startup database traffic and memory usage when checking for previously cached static assets.

#### 0.5.20-next.0

##### Patch Changes

- [`11f4455`](https://github.com/backstage/backstage/commit/11f4455): Documented that if your package manager doesn't hoist workspace packages, for example pnpm with `hoistWorkspacePackages: false`, you need to add the app package to the `dependencies` of the root `package.json`.
- [`2fea3e2`](https://github.com/backstage/backstage/commit/2fea3e2): Reduced startup database traffic and memory usage when checking for previously cached static assets.

#### 0.5.19

##### Patch Changes

- [`a18df8f`](https://github.com/backstage/backstage/commit/a18df8f): Added optional `app.publicConfig` allowlists for config key paths and extension IDs exposed to unauthenticated users of protected apps. Authenticated users retain access to all frontend-visible configuration, and existing behavior is unchanged unless filtering is enabled.
- [`c55505e`](https://github.com/backstage/backstage/commit/c55505e): Fix protected app sign-in returning a 404 when an authenticated browser repeats the sign-in handoff for the same user.

#### 0.5.19-next.2

##### Patch Changes

- [`c55505e`](https://github.com/backstage/backstage/commit/c55505e): Fix protected app sign-in returning a 404 when an authenticated browser repeats the sign-in handoff for the same user.

### `@backstage/plugin-app-module-user-settings` (0.1.1 → [0.1.5-next.2](../../changelogs/@backstage/plugin-app-module-user-settings.md#015-next2))

#### 0.1.5-next.2

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added peer dependencies on `react`, `react-dom` and `react-router-dom`, and an optional peer dependency on `@types/react`. The package's dependencies already required them from the app.

#### 0.1.2

##### Patch Changes

- [`4cba335`](https://github.com/backstage/backstage/commit/4cba335): Fixes published entry point configurations so it can be imported reliably in Jest/Node resolution.

#### 0.1.2-next.0

##### Patch Changes

- [`4cba335`](https://github.com/backstage/backstage/commit/4cba335): Fixes published entry point configurations so it can be imported reliably in Jest/Node resolution.

### `@backstage/plugin-app-visualizer` (0.2.7 → [0.2.11-next.1](../../changelogs/@backstage/plugin-app-visualizer.md#0211-next1))

#### 0.2.10

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.2.9

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.
- [`13adaa1`](https://github.com/backstage/backstage/commit/13adaa1): Updated internal React component names to improve debugging and tooling compatibility.

#### 0.2.9-next.2

##### Patch Changes

- [`4e7a710`](https://github.com/backstage/backstage/commit/4e7a710): Updated React Aria dependencies to the October 2026 release.

#### 0.2.9-next.1

##### Patch Changes

- [`13adaa1`](https://github.com/backstage/backstage/commit/13adaa1): Updated internal React component names to improve debugging and tooling compatibility.

### `@backstage/plugin-auth` (0.1.11 → [0.1.15-next.1](../../changelogs/@backstage/plugin-auth.md#0115-next1))

#### 0.1.14

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-auth-backend-module-auth0-provider` (0.4.4 → [0.4.9-next.2](../../changelogs/@backstage/plugin-auth-backend-module-auth0-provider.md#049-next2))

#### 0.4.9-next.1

##### Patch Changes

- [`7637e40`](https://github.com/backstage/backstage/commit/7637e40): The Auth0 provider now includes the configured domain in the cache key used for profiles fetched during token refresh, so that environments pointing at different Auth0 tenants no longer share cached profile entries.

#### 0.4.9-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.4.7

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.4.7-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

### `@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.23 → [0.2.27-next.1](../../changelogs/@backstage/plugin-auth-backend-module-azure-easyauth-provider.md#0227-next1))

#### 0.2.27-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.2.26

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.2.26-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.2.24

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.18 → [0.3.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-provider.md#0322-next1))

#### 0.3.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.18 → [0.2.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-server-provider.md#0222-next1))

#### 0.2.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.18 → [0.4.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-gcp-iap-provider.md#0422-next1))

#### 0.4.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.4.20

##### Patch Changes

- [`b96ec9e`](https://github.com/backstage/backstage/commit/b96ec9e): Cache Google IAP public verification keys according to the response cache headers to reduce repeated key requests during authentication.

#### 0.4.20-next.0

##### Patch Changes

- [`b96ec9e`](https://github.com/backstage/backstage/commit/b96ec9e): Cache Google IAP public verification keys according to the response cache headers to reduce repeated key requests during authentication.

### `@backstage/plugin-auth-backend-module-github-provider` (0.5.6 → [0.5.10-next.1](../../changelogs/@backstage/plugin-auth-backend-module-github-provider.md#0510-next1))

#### 0.5.10-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.5.7

##### Patch Changes

- [`211a61a`](https://github.com/backstage/backstage/commit/211a61a): Deprecated the GitHub username sign-in resolver in favor of the stable user ID resolver. GitHub user ID catalog lookups now require an exact match and handle candidates that differ only by letter casing.

### `@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.6 → [0.4.10-next.1](../../changelogs/@backstage/plugin-auth-backend-module-gitlab-provider.md#0410-next1))

#### 0.4.10-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-google-provider` (0.3.18 → [0.3.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-google-provider.md#0322-next1))

#### 0.3.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-guest-provider` (0.2.22 → [0.2.26-next.1](../../changelogs/@backstage/plugin-auth-backend-module-guest-provider.md#0226-next1))

#### 0.2.24

##### Patch Changes

- [`c2ea521`](https://github.com/backstage/backstage/commit/c2ea521): Change visibility to auth.providers.guest configuration key to be visible by frontend plugins to align with other authentication providers.

#### 0.2.24-next.0

##### Patch Changes

- [`c2ea521`](https://github.com/backstage/backstage/commit/c2ea521): Change visibility to auth.providers.guest configuration key to be visible by frontend plugins to align with other authentication providers.

### `@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.18 → [0.3.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-microsoft-provider.md#0322-next1))

#### 0.3.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.3.21

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.21-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.19

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.18 → [0.4.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-provider.md#0422-next1))

#### 0.4.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.2 → [0.3.6-next.1](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-proxy-provider.md#036-next1))

#### 0.3.6-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

#### 0.3.5

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.5-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.3

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-auth-backend-module-oidc-provider` (0.4.20 → [0.4.24-next.1](../../changelogs/@backstage/plugin-auth-backend-module-oidc-provider.md#0424-next1))

#### 0.4.23

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.4.23-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.4.21

##### Patch Changes

- [`a818233`](https://github.com/backstage/backstage/commit/a818233): Omit email addresses from the default OIDC profile unless the identity provider marks them as verified.

#### 0.4.21-next.1

##### Patch Changes

- [`a818233`](https://github.com/backstage/backstage/commit/a818233): Omit email addresses from the default OIDC profile unless the identity provider marks them as verified.

### `@backstage/plugin-auth-backend-module-okta-provider` (0.2.18 → [0.2.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-okta-provider.md#0222-next1))

#### 0.2.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.18 → [0.3.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-onelogin-provider.md#0322-next1))

#### 0.3.22-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-openshift-provider` (0.1.10 → [0.1.14-next.1](../../changelogs/@backstage/plugin-auth-backend-module-openshift-provider.md#0114-next1))

#### 0.1.14-next.1

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

### `@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.17 → [0.3.21-next.1](../../changelogs/@backstage/plugin-auth-backend-module-pinniped-provider.md#0321-next1))

#### 0.3.20

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.20-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.3.18

##### Patch Changes

- [`623e9d4`](https://github.com/backstage/backstage/commit/623e9d4): Prevented an unavailable Pinniped supervisor during provider startup from causing an unhandled promise rejection before the first authentication request.

### `@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.17 → [0.5.21-next.1](../../changelogs/@backstage/plugin-auth-backend-module-vmware-cloud-provider.md#0521-next1))

#### 0.5.20

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

#### 0.5.20-next.0

##### Patch Changes

- [`918ca98`](https://github.com/backstage/backstage/commit/918ca98): Updated dependency `jose` to `^6.1.0`. Existing ES256 token issuance and verification are unchanged. ML-DSA algorithms can be used when the runtime supports them.

### `@backstage/plugin-auth-react` (0.1.30 → [0.1.34-next.1](../../changelogs/@backstage/plugin-auth-react.md#0134-next1))

#### 0.1.34-next.1

##### Patch Changes

- [`54bc2c7`](https://github.com/backstage/backstage/commit/54bc2c7): The retry button that `CookieAuthRefreshProvider` shows when a cookie refresh fails now uses Backstage UI. The package no longer depends on Material UI.

#### 0.1.33

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-bitbucket-cloud-common` (0.3.12 → [0.3.16-next.1](../../changelogs/@backstage/plugin-bitbucket-cloud-common.md#0316-next1))

#### 0.3.15

##### Patch Changes

- [`ed1cb3e`](https://github.com/backstage/backstage/commit/ed1cb3e): Added `BitbucketCloudClient.searchWorkspaceCode` and the `CodeSearch` types for the workspace code search API of Bitbucket Cloud (`POST /2.0/workspaces/{workspace}/codesearch`). This API needs a credential that identifies a user, with the scopes `read:repository:bitbucket` and `read:workspace:bitbucket`. Bitbucket Cloud rejects app passwords, legacy OAuth consumers, and API keys for this API with `BitbucketCloudApiError` status `403`.

  Added `BitbucketCloudClient.repositorySourceFileExists`, `BitbucketCloudClient.listRepositorySource`, and `BitbucketCloudApiError` so callers can fall back to the Bitbucket Cloud source API when workspace code search is unavailable.

  Deprecated `BitbucketCloudClient.searchCode`, because Bitbucket Cloud removes the endpoint that it uses on 2026-11-15.

#### 0.3.14

##### Patch Changes

- [`0c9d72c`](https://github.com/backstage/backstage/commit/0c9d72c): Update Bitbucket Cloud Authentication logic to support bearer API token

#### 0.3.14-next.1

##### Patch Changes

- [`0c9d72c`](https://github.com/backstage/backstage/commit/0c9d72c): Update Bitbucket Cloud Authentication logic to support bearer API token

#### 0.3.13

##### Patch Changes

- [`0c1b8ee`](https://github.com/backstage/backstage/commit/0c1b8ee): Updated the OpenAPI generator tooling to avoid known security vulnerabilities.

#### 0.3.13-next.1

##### Patch Changes

- [`0c1b8ee`](https://github.com/backstage/backstage/commit/0c1b8ee): Updated the OpenAPI generator tooling to avoid known security vulnerabilities.

### `@backstage/plugin-catalog-backend-module-ai-model` (0.1.3 → [0.1.7-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-ai-model.md#017-next1))

#### 0.1.6

##### Patch Changes

- [`f74cd6a`](https://github.com/backstage/backstage/commit/f74cd6a): Document how to declare relation pairs for custom kinds when using the catalog model layer.

#### 0.1.6-next.1

##### Patch Changes

- [`f74cd6a`](https://github.com/backstage/backstage/commit/f74cd6a): Document how to declare relation pairs for custom kinds when using the catalog model layer.

### `@backstage/plugin-catalog-backend-module-aws` (0.4.27 → [0.4.31-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-aws.md#0431-next2))

#### 0.4.28

##### Patch Changes

- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved handling of AWS S3 object keys when creating catalog locations.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

#### 0.4.28-next.1

##### Patch Changes

- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved handling of AWS S3 object keys when creating catalog locations.

### `@backstage/plugin-catalog-backend-module-azure` (0.3.21 → [0.3.26-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-azure.md#0326-next2))

#### 0.3.26-next.1

##### Patch Changes

- [`38fefdd`](https://github.com/backstage/backstage/commit/38fefdd): Catalog locations constructed by the Azure DevOps catalog module — the entity provider, the `azure-discovery` location processor, and the webhook-driven SCM events — now encode the repository file path as a URL query parameter value. Previously, file names containing characters that are special in a URL query string (such as `&`, `#`, or `=`) could produce a location URL that points at a different file or branch than the one that was discovered. Because the `azure-discovery` processor emitted its locations without any encoding before, locations of that processor for files or branches whose names contain spaces, `+`, or non-ASCII characters change once on upgrade.

#### 0.3.26-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.3.22

##### Patch Changes

- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved handling of Azure Blob Storage blob names when creating catalog locations.

#### 0.3.22-next.0

##### Patch Changes

- [`8b3c83e`](https://github.com/backstage/backstage/commit/8b3c83e): Improved handling of Azure Blob Storage blob names when creating catalog locations.

### `@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.14 → [0.5.18-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-cloud.md#0518-next2))

#### 0.5.17

##### Patch Changes

- [`ed1cb3e`](https://github.com/backstage/backstage/commit/ed1cb3e): The Bitbucket Cloud entity provider now finds catalog files with the workspace code search API of Bitbucket Cloud, because Bitbucket Cloud removes the old code search API on 2026-11-15. The provider finds the same locations for the same configuration.

  The new API needs a credential that identifies a user, for example an Atlassian account email as `username` with an API `token`. The token needs the scopes `read:repository:bitbucket` and `read:workspace:bitbucket`. The old API did not need `read:workspace:bitbucket`. Bitbucket Cloud rejects app passwords, legacy OAuth consumers, and API keys for this API. An API token without `read:workspace:bitbucket` is also rejected with `403`. When that happens, or when code search is not enabled, the provider checks catalog files with the source API instead. Adding `read:workspace:bitbucket` to the API token restores workspace code search.

### `@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.14 → [0.5.18-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-server.md#0518-next2))

#### 0.5.15

##### Patch Changes

- [`989db63`](https://github.com/backstage/backstage/commit/989db63): Aligned event-driven catalog updates with the repository filters configured for the Bitbucket Server provider.

### `@backstage/plugin-catalog-backend-module-gitea` (0.1.15 → [0.1.19-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-gitea.md#0119-next2))

#### 0.1.17

##### Patch Changes

- [`f181c5f`](https://github.com/backstage/backstage/commit/f181c5f): Fixed the Gitea entity provider registering catalog-info.yaml locations against a hardcoded 'main' branch instead of each repository's actual default branch.

#### 0.1.17-next.2

##### Patch Changes

- [`f181c5f`](https://github.com/backstage/backstage/commit/f181c5f): Fixed the Gitea entity provider registering catalog-info.yaml locations against a hardcoded 'main' branch instead of each repository's actual default branch.

### `@backstage/plugin-catalog-backend-module-github-org` (0.3.25 → [0.3.29-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-github-org.md#0329-next1))

#### 0.3.28

##### Patch Changes

- [`d926160`](https://github.com/backstage/backstage/commit/d926160): Added `fetchEmailForGithubApps` config option to the GitHub org entity providers (`GithubOrgEntityProvider` and `GithubMultiOrgEntityProvider`). When enabled, the provider requests the public email field from the GitHub GraphQL API even when using a GitHub App for authentication. By default, the public email is only requested with personal access tokens due to a historical GitHub API limitation that may no longer apply to all instances. If the GitHub instance does not support this, the user sync will fail — only enable it after confirming your GitHub App can access user emails.

#### 0.3.28-next.2

##### Patch Changes

- [`d926160`](https://github.com/backstage/backstage/commit/d926160): Added `fetchEmailForGithubApps` config option to the GitHub org entity providers (`GithubOrgEntityProvider` and `GithubMultiOrgEntityProvider`). When enabled, the provider requests the public email field from the GitHub GraphQL API even when using a GitHub App for authentication. By default, the public email is only requested with personal access tokens due to a historical GitHub API limitation that may no longer apply to all instances. If the GitHub instance does not support this, the user sync will fail — only enable it after confirming your GitHub App can access user emails.

### `@backstage/plugin-catalog-backend-module-gitlab` (0.8.7 → [0.8.12-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab.md#0812-next2))

#### 0.8.12-next.1

##### Patch Changes

- [`42d01b4`](https://github.com/backstage/backstage/commit/42d01b4): Added a `skipReposMarkedForDeletion` option to the GitLab discovery provider (and the legacy `GitLabDiscoveryProcessor`). When set to `true`, projects that GitLab has marked for deletion (i.e. that report a non-empty `marked_for_deletion_on` value) are skipped during discovery. Defaults to `false`, so existing catalogs are unaffected.

  Enabling this option causes the discovery API call to omit `simple=true`, since the deletion marker is not returned in the simple GitLab project response.

#### 0.8.11

##### Patch Changes

- [`d586214`](https://github.com/backstage/backstage/commit/d586214): GitLab discovery entity provider: catalog locations and refresh keys resulting from push events are now derived from the project record fetched from the GitLab API, instead of fields of the event payload. Committed file paths that do not resolve within the project itself are ignored.
- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `@gitbeaker/rest` to dev dependencies, since it is only used for types.

#### 0.8.11-next.2

##### Patch Changes

- Bumped version to account for a patch release.

#### 0.8.10-next.0

##### Patch Changes

- [`ca14116`](https://github.com/backstage/backstage/commit/ca14116): Moved `@gitbeaker/rest` to dev dependencies, since it is only used for types.

#### 0.8.8

##### Patch Changes

- [`348bea1`](https://github.com/backstage/backstage/commit/348bea1): Fixed `GitlabDiscoveryEntityProvider` to only process push events targeting the configured branch.
- [`b7db066`](https://github.com/backstage/backstage/commit/b7db066): Fixed a scope validation issue in GitLab organization discovery.

#### 0.8.8-next.1

##### Patch Changes

- [`b7db066`](https://github.com/backstage/backstage/commit/b7db066): Fixed a scope validation issue in GitLab organization discovery.

### `@backstage/plugin-catalog-backend-module-msgraph` (0.10.5 → [0.10.9-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph.md#0109-next1))

#### 0.10.6

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`7ac10da`](https://github.com/backstage/backstage/commit/7ac10da): Fixed accumulating abort listeners on `MicrosoftGraphClient`.

#### 0.10.6-next.0

##### Patch Changes

- [`7ac10da`](https://github.com/backstage/backstage/commit/7ac10da): Fixed accumulating abort listeners on `MicrosoftGraphClient`.

### `@backstage/plugin-catalog-backend-module-puppetdb` (0.2.25 → [0.2.29-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-puppetdb.md#0229-next1))

#### 0.2.26

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-catalog-backend-module-unprocessed` (0.6.15 → [0.6.19-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-unprocessed.md#0619-next1))

#### 0.6.19-next.1

##### Patch Changes

- [`bc0e08e`](https://github.com/backstage/backstage/commit/bc0e08e): Pending and failed entities are now listed correctly when an entity has been deleted and created again.
- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.

#### 0.6.19-next.0

##### Patch Changes

- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

#### 0.6.18

##### Patch Changes

- [`af39b90`](https://github.com/backstage/backstage/commit/af39b90): Fixed pending entities being returned without their entity ID and entity ref.

#### 0.6.18-next.0

##### Patch Changes

- [`af39b90`](https://github.com/backstage/backstage/commit/af39b90): Fixed pending entities being returned without their entity ID and entity ref.

### `@backstage/plugin-catalog-import` (0.13.17 → [0.13.21-next.1](../../changelogs/@backstage/plugin-catalog-import.md#01321-next1))

#### 0.13.20

##### Patch Changes

- [`63d6533`](https://github.com/backstage/backstage/commit/63d6533): The pull request preview card in the import flow now uses Backstage UI components.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.13.19

##### Patch Changes

- [`3a0ac14`](https://github.com/backstage/backstage/commit/3a0ac14): The catalog import page in the new frontend system no longer renders its own legacy header, and instead uses the page header provided by the app. Apps that use the old frontend system are not affected.

#### 0.13.18

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`5d6a62b`](https://github.com/backstage/backstage/commit/5d6a62b): Fixed the owner selected in the import stepper being written to the generated `catalog-info.yaml` as a display name instead of an entity reference. Groups are still suggested by their display name, but selecting one now sets a valid `spec.owner`, for example picking `My Team` results in `my-team`.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

#### 0.13.18-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-catalog-unprocessed-entities` (0.2.34 → [0.2.38-next.1](../../changelogs/@backstage/plugin-catalog-unprocessed-entities.md#0238-next1))

#### 0.2.38-next.0

##### Patch Changes

- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

#### 0.2.37

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.2.35

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

#### 0.2.35-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-config-schema` (0.1.83 → [0.1.87-next.2](../../changelogs/@backstage/plugin-config-schema.md#0187-next2))

#### 0.1.87-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.1.86

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-devtools` (0.1.42 → [0.1.46-next.1](../../changelogs/@backstage/plugin-devtools.md#0146-next1))

#### 0.1.46-next.1

##### Patch Changes

- [`0ef6b91`](https://github.com/backstage/backstage/commit/0ef6b91): Fixed README example to add new devtools tab by using SubPageBlueprints where it incorrectly used DevToolsContentBlueprint

#### 0.1.46-next.0

##### Patch Changes

- [`4f96aa9`](https://github.com/backstage/backstage/commit/4f96aa9): Migrated the scheduled tasks page in DevTools from Material UI to Backstage UI. You can still type a plugin ID that isn't in the configured list. Permission-denied indicators are keyboard accessible, and empty plugin results are exposed as status updates.
- [`578799a`](https://github.com/backstage/backstage/commit/578799a): Migrate ExternalDependenciesContent to use the Backstage UI (BUI) Table component

#### 0.1.45

##### Patch Changes

- [`ca1165d`](https://github.com/backstage/backstage/commit/ca1165d): Fixed an issue in `ScheduledTasksContent` where actual backend error messages (such as network or authorization errors) were discarded in favor of a hardcoded "No scheduled tasks found" message, and ensured the loading indicator is displayed while switching plugins.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.1.45-next.2

##### Patch Changes

- [`ca1165d`](https://github.com/backstage/backstage/commit/ca1165d): Fixed an issue in `ScheduledTasksContent` where actual backend error messages (such as network or authorization errors) were discarded in favor of a hardcoded "No scheduled tasks found" message, and ensured the loading indicator is displayed while switching plugins.

#### 0.1.44

##### Patch Changes

- [`cde2e67`](https://github.com/backstage/backstage/commit/cde2e67): Migrated `InfoContent` component from Material UI to Backstage UI (BUI).

#### 0.1.43

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`38441ff`](https://github.com/backstage/backstage/commit/38441ff): Migrate to toastApi from deprecated alertApi

#### 0.1.43-next.2

##### Patch Changes

- [`38441ff`](https://github.com/backstage/backstage/commit/38441ff): Migrate to toastApi from deprecated alertApi

#### 0.1.43-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-devtools-react` (0.2.5 → [0.2.9-next.0](../../changelogs/@backstage/plugin-devtools-react.md#029-next0))

#### 0.2.8

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-events-backend` (0.6.5 → [0.6.9-next.0](../../changelogs/@backstage/plugin-events-backend.md#069-next0))

#### 0.6.8

##### Patch Changes

- [`a1ca033`](https://github.com/backstage/backstage/commit/a1ca033): Fixed the database event bus listener connection inheriting the trace context of the request that first opened it. Its keepalive queries are now recorded as separate root spans instead of being attached to that request's trace for as long as the connection stays open.
- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`a70aaea`](https://github.com/backstage/backstage/commit/a70aaea): The requests passed to request validators now include the parsed query string. The request rejection details now also
  support an optional `contentType` option for the provided payload, defaulting to `application/json` but also allowing
  `text/plain`.

#### 0.6.8-next.1

##### Patch Changes

- [`a70aaea`](https://github.com/backstage/backstage/commit/a70aaea): The requests passed to request validators now include the parsed query string. The request rejection details now also
  support an optional `contentType` option for the provided payload, defaulting to `application/json` but also allowing
  `text/plain`.

#### 0.6.8-next.0

##### Patch Changes

- [`a1ca033`](https://github.com/backstage/backstage/commit/a1ca033): Fixed the database event bus listener connection inheriting the trace context of the request that first opened it. Its keepalive queries are now recorded as separate root spans instead of being attached to that request's trace for as long as the connection stays open.

#### 0.6.7

##### Patch Changes

- [`02fd3bf`](https://github.com/backstage/backstage/commit/02fd3bf): Improve database event cleanup under large backlogs and speed up reading events for subscriptions with many retained events.

#### 0.6.7-next.2

##### Patch Changes

- [`02fd3bf`](https://github.com/backstage/backstage/commit/02fd3bf): Improve database event cleanup under large backlogs and speed up reading events for subscriptions with many retained events.

### `@backstage/plugin-events-backend-module-google-pubsub` (0.2.6 → [0.2.10-next.0](../../changelogs/@backstage/plugin-events-backend-module-google-pubsub.md#0210-next0))

#### 0.2.9

##### Patch Changes

- [`b03427c`](https://github.com/backstage/backstage/commit/b03427c): Updated dependency `@google-cloud/pubsub` to `^6.3.2`. The new version requires Node.js 22 or later, which matches the Node.js versions that Backstage supports.

#### 0.2.9-next.1

##### Patch Changes

- [`b03427c`](https://github.com/backstage/backstage/commit/b03427c): Updated dependency `@google-cloud/pubsub` to `^6.3.2`. The new version requires Node.js 22 or later, which matches the Node.js versions that Backstage supports.

### `@backstage/plugin-home` (0.9.9 → [0.9.13-next.2](../../changelogs/@backstage/plugin-home.md#0913-next2))

#### 0.9.12

##### Patch Changes

- [`0f93c60`](https://github.com/backstage/backstage/commit/0f93c60): The World Clock home page widget now uses Backstage UI components and styles instead of Material UI.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.9.10

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`bca8281`](https://github.com/backstage/backstage/commit/bca8281): Fix clock configuration handling and use lazy initialization for the clocks state.

#### 0.9.10-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-home-react` (0.1.41 → [0.1.45-next.2](../../changelogs/@backstage/plugin-home-react.md#0145-next2))

#### 0.1.45-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.1.44

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.1.42

##### Patch Changes

- [`cd4a9c7`](https://github.com/backstage/backstage/commit/cd4a9c7): Fixed `CardExtension` to avoid requiring app context when a custom `Renderer` is provided.

### `@backstage/plugin-kubernetes` (0.12.22 → [0.12.26-next.2](../../changelogs/@backstage/plugin-kubernetes.md#01226-next2))

#### 0.12.26-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.12.25

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.12.23

##### Patch Changes

- [`83f34f2`](https://github.com/backstage/backstage/commit/83f34f2): The Kubernetes entity content no longer loads its UI until the tab is opened, keeping it out of the initial bundle. Tab visibility is now an entity filter predicate that can be overridden through app config, and entities with an empty Kubernetes annotation now show the tab where previously it was hidden.

#### 0.12.23-next.1

##### Patch Changes

- [`83f34f2`](https://github.com/backstage/backstage/commit/83f34f2): The Kubernetes entity content no longer loads its UI until the tab is opened, keeping it out of the initial bundle. Tab visibility is now an entity filter predicate that can be overridden through app config, and entities with an empty Kubernetes annotation now show the tab where previously it was hidden.

### `@backstage/plugin-mcp-actions-backend` (0.2.1 → [0.2.5-next.1](../../changelogs/@backstage/plugin-mcp-actions-backend.md#025-next1))

#### 0.2.4

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`9e22c4b`](https://github.com/backstage/backstage/commit/9e22c4b): OAuth discovery metadata is now also served when pre-registered clients are configured with `auth.staticClients`.

#### 0.2.4-next.2

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1

#### 0.2.2

##### Patch Changes

- [`4a27653`](https://github.com/backstage/backstage/commit/4a27653): The default MCP server at `/api/mcp-actions/v1` is now always exposed. Previously, configuring `mcpActions.servers` replaced it, so the default endpoint was no longer served once a single named server was added. Named servers are now subsets of the default one, which continues to expose every registered action, so the same action can be exposed both there and on as many named servers as you like.

#### 0.2.2-next.1

##### Patch Changes

- [`4a27653`](https://github.com/backstage/backstage/commit/4a27653): The default MCP server at `/api/mcp-actions/v1` is now always exposed. Previously, configuring `mcpActions.servers` replaced it, so the default endpoint was no longer served once a single named server was added. Named servers are now subsets of the default one, which continues to expose every registered action, so the same action can be exposed both there and on as many named servers as you like.

### `@backstage/plugin-mui-to-bui` (0.2.10 → [0.2.14-next.1](../../changelogs/@backstage/plugin-mui-to-bui.md#0214-next1))

#### 0.2.13

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.2.12

##### Patch Changes

- [`701eaf4`](https://github.com/backstage/backstage/commit/701eaf4): The text now points to the main documentation instead of repeating information here.

#### 0.2.12-next.1

##### Patch Changes

- [`701eaf4`](https://github.com/backstage/backstage/commit/701eaf4): The text now points to the main documentation instead of repeating information here.

### `@backstage/plugin-notifications-backend` (0.6.8 → [0.6.12-next.1](../../changelogs/@backstage/plugin-notifications-backend.md#0612-next1))

#### 0.6.11

##### Patch Changes

- [`c0ea056`](https://github.com/backstage/backstage/commit/c0ea056): Fixed broadcast notifications losing their saved status when marked as read or unread, and losing their read status when saved or unsaved.
- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.

#### 0.6.11-next.1

##### Patch Changes

- [`c0ea056`](https://github.com/backstage/backstage/commit/c0ea056): Fixed broadcast notifications losing their saved status when marked as read or unread, and losing their read status when saved or unsaved.

#### 0.6.10

##### Patch Changes

- [`8ba34e8`](https://github.com/backstage/backstage/commit/8ba34e8): Persist notification payload metadata for user notifications and broadcasts, and return it when reading notifications. Re-sending a scoped notification replaces its metadata, or clears it when the new payload omits metadata.

#### 0.6.10-next.2

##### Patch Changes

- [`8ba34e8`](https://github.com/backstage/backstage/commit/8ba34e8): Persist notification payload metadata for user notifications and broadcasts, and return it when reading notifications. Re-sending a scoped notification replaces its metadata, or clears it when the new payload omits metadata.

#### 0.6.9

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-notifications-backend-module-email` (0.3.24 → [0.3.28-next.1](../../changelogs/@backstage/plugin-notifications-backend-module-email.md#0328-next1))

#### 0.3.28-next.1

##### Patch Changes

- [`9a54851`](https://github.com/backstage/backstage/commit/9a54851): The default email template now HTML-escapes notification descriptions and links, so markup in a notification is shown as text instead of being rendered in the email body. Line breaks in descriptions are kept. Custom template renderers still receive the raw notification data and must escape values themselves.

#### 0.3.26

##### Patch Changes

- [`663abaf`](https://github.com/backstage/backstage/commit/663abaf): Updated `nodemailer` to version 10 to address security vulnerabilities in older releases.

#### 0.3.26-next.1

##### Patch Changes

- [`663abaf`](https://github.com/backstage/backstage/commit/663abaf): Updated `nodemailer` to version 10 to address security vulnerabilities in older releases.

#### 0.3.25

##### Patch Changes

- [`041656a`](https://github.com/backstage/backstage/commit/041656a): chore(deps): bump `nodemailer` from 9.0.4 to 9.1.1
- [`2a19159`](https://github.com/backstage/backstage/commit/2a19159): Hardened notification email delivery with format validation and optional `allowedEmailDomains`. Invalid or disallowed addresses are skipped; `allowlistEmailAddresses` and `denylistEmailAddresses` match case-insensitively, allowlist still overrides the domain list, and denied addresses win last.
- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

#### 0.3.25-next.1

##### Patch Changes

- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

#### 0.3.25-next.0

##### Patch Changes

- [`2a19159`](https://github.com/backstage/backstage/commit/2a19159): Hardened notification email delivery with format validation and optional `allowedEmailDomains`. Invalid or disallowed addresses are skipped; `allowlistEmailAddresses` and `denylistEmailAddresses` match case-insensitively, allowlist still overrides the domain list, and denied addresses win last.

### `@backstage/plugin-notifications-backend-module-slack` (0.4.5 → [0.4.9-next.1](../../changelogs/@backstage/plugin-notifications-backend-module-slack.md#049-next1))

#### 0.4.8

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.

#### 0.4.6

##### Patch Changes

- [`0325d26`](https://github.com/backstage/backstage/commit/0325d26): chore(deps-dev): bump `@faker-js/faker` from 10.4.0 to 10.5.0
- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

#### 0.4.6-next.1

##### Patch Changes

- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

### `@backstage/plugin-notifications-node` (0.2.29 → [0.2.33-next.0](../../changelogs/@backstage/plugin-notifications-node.md#0233-next0))

#### 0.2.30

##### Patch Changes

- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

#### 0.2.30-next.1

##### Patch Changes

- [`80a548a`](https://github.com/backstage/backstage/commit/80a548a): Added `resolveNotificationLink` utility function that resolves relative notification links to absolute URLs using a provided base URL. This can be used by notification processor modules to ensure links are absolute before forwarding them to external systems.

### `@backstage/plugin-org-react` (0.1.53 → [0.1.57-next.1](../../changelogs/@backstage/plugin-org-react.md#0157-next1))

#### 0.1.56

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-permission-react` (0.5.4 → [0.5.8-next.1](../../changelogs/@backstage/plugin-permission-react.md#058-next1))

#### 0.5.8-next.1

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added `react-router-dom` (`^6.30.2`) as a peer dependency. Their dependencies already required it from the app, and declaring it lets package managers that don't hoist dependencies, such as pnpm, pass the app's copy on.

#### 0.5.7

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-proxy-backend` (0.6.17 → [0.6.21-next.1](../../changelogs/@backstage/plugin-proxy-backend.md#0621-next1))

#### 0.6.21-next.1

##### Patch Changes

- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.

#### 0.6.18

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`42580a2`](https://github.com/backstage/backstage/commit/42580a2): Improved request path handling in the proxy-backend.
- [`9df9292`](https://github.com/backstage/backstage/commit/9df9292): Ensure HTTP proxy requests consistently apply their configured credential requirements.

#### 0.6.18-next.0

##### Patch Changes

- [`42580a2`](https://github.com/backstage/backstage/commit/42580a2): Improved request path handling in the proxy-backend.

### `@backstage/plugin-scaffolder-backend-module-azure` (0.2.25 → [0.2.29-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-azure.md#0229-next2))

#### 0.2.26

##### Patch Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Azure DevOps mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

#### 0.2.26-next.1

##### Patch Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Azure DevOps mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.10 → [0.3.14-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-cloud.md#0314-next2))

#### 0.3.11

##### Patch Changes

- [`40c64a0`](https://github.com/backstage/backstage/commit/40c64a0): Fixed a security issue in pull request workspace handling.
- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Bitbucket Cloud mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

#### 0.3.11-next.1

##### Patch Changes

- [`40c64a0`](https://github.com/backstage/backstage/commit/40c64a0): Fixed a security issue in pull request workspace handling.
- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Bitbucket Cloud mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.25 → [0.2.29-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-server.md#0229-next2))

#### 0.2.26

##### Patch Changes

- [`40c64a0`](https://github.com/backstage/backstage/commit/40c64a0): Fixed a security issue in pull request workspace handling.
- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Bitbucket Server mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

#### 0.2.26-next.1

##### Patch Changes

- [`40c64a0`](https://github.com/backstage/backstage/commit/40c64a0): Fixed a security issue in pull request workspace handling.
- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added support for requiring user-provided credentials for Bitbucket Server mutation actions when `scaffolder.requireScmUserCredentials` is enabled.

### `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.25 → [0.3.29-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-confluence-to-markdown.md#0329-next2))

#### 0.3.28

##### Patch Changes

- [`076f478`](https://github.com/backstage/backstage/commit/076f478): Fixed the Confluence to Markdown action leaking a file handle for every attachment it downloaded. A download that failed partway through also left the scaffolder step hanging. It now fails with the underlying error.

#### 0.3.26

##### Patch Changes

- [`6e11531`](https://github.com/backstage/backstage/commit/6e11531): Improve handling of imported Confluence attachments
- [`3026628`](https://github.com/backstage/backstage/commit/3026628): Validate repository file paths before transforming Confluence content.

#### 0.3.26-next.1

##### Patch Changes

- [`6e11531`](https://github.com/backstage/backstage/commit/6e11531): Improve handling of imported Confluence attachments
- [`3026628`](https://github.com/backstage/backstage/commit/3026628): Validate repository file paths before transforming Confluence content.

### `@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.26 → [0.3.30-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-cookiecutter.md#0330-next2))

#### 0.3.30-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.25 → [0.4.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-yeoman.md#0429-next1))

#### 0.4.29-next.1

##### Patch Changes

- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.
- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Moved `@backstage/plugin-scaffolder-node-test-utils` to the development dependencies, since only the tests use it.

### `@backstage/plugin-scaffolder-node-test-utils` (0.3.14 → [0.3.18-next.1](../../changelogs/@backstage/plugin-scaffolder-node-test-utils.md#0318-next1))

#### 0.3.17

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/plugin-search-backend-module-catalog` (0.3.18 → [0.3.22-next.1](../../changelogs/@backstage/plugin-search-backend-module-catalog.md#0322-next1))

#### 0.3.19

##### Patch Changes

- [`979c255`](https://github.com/backstage/backstage/commit/979c255): Improved catalog indexing performance by using cursor pagination for TechDocs and avoiding unused total item counts in search collators.

#### 0.3.19-next.0

##### Patch Changes

- [`979c255`](https://github.com/backstage/backstage/commit/979c255): Improved catalog indexing performance by using cursor pagination for TechDocs and avoiding unused total item counts in search collators.

### `@backstage/plugin-search-backend-module-explore` (0.3.17 → [0.3.21-next.0](../../changelogs/@backstage/plugin-search-backend-module-explore.md#0321-next0))

#### 0.3.19

##### Patch Changes

- [`33ff9ed`](https://github.com/backstage/backstage/commit/33ff9ed): Updated dependency `@backstage-community/plugin-explore-common` to `^0.14.0`.

#### 0.3.19-next.1

##### Patch Changes

- [`33ff9ed`](https://github.com/backstage/backstage/commit/33ff9ed): Updated dependency `@backstage-community/plugin-explore-common` to `^0.14.0`.

### `@backstage/plugin-search-backend-module-pg` (0.5.58 → [0.5.62-next.0](../../changelogs/@backstage/plugin-search-backend-module-pg.md#0562-next0))

#### 0.5.61

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`39cda0c`](https://github.com/backstage/backstage/commit/39cda0c): Avoid recomputing full-text search `tsvector` data for unchanged documents during indexing.

#### 0.5.61-next.1

##### Patch Changes

- [`39cda0c`](https://github.com/backstage/backstage/commit/39cda0c): Avoid recomputing full-text search `tsvector` data for unchanged documents during indexing.

#### 0.5.60

##### Patch Changes

- [`7535616`](https://github.com/backstage/backstage/commit/7535616): Fixed PostgreSQL search highlighting when configured delimiters or selection tags contain punctuation that requires quoting.

#### 0.5.60-next.0

##### Patch Changes

- [`7535616`](https://github.com/backstage/backstage/commit/7535616): Fixed PostgreSQL search highlighting when configured delimiters or selection tags contain punctuation that requires quoting.

### `@backstage/plugin-search-backend-module-techdocs` (0.4.17 → [0.4.21-next.1](../../changelogs/@backstage/plugin-search-backend-module-techdocs.md#0421-next1))

#### 0.4.18

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`979c255`](https://github.com/backstage/backstage/commit/979c255): Improved catalog indexing performance by using cursor pagination for TechDocs and avoiding unused total item counts in search collators.

#### 0.4.18-next.0

##### Patch Changes

- [`979c255`](https://github.com/backstage/backstage/commit/979c255): Improved catalog indexing performance by using cursor pagination for TechDocs and avoiding unused total item counts in search collators.

### `@backstage/plugin-signals-backend` (0.3.18 → [0.3.22-next.0](../../changelogs/@backstage/plugin-signals-backend.md#0322-next0))

#### 0.3.21

##### Patch Changes

- [`bcb1697`](https://github.com/backstage/backstage/commit/bcb1697): Register WebSocket upgrades through the framework router so the first connection works without a prior HTTP request. Preserve user-only authentication and existing token-as-protocol clients, while keeping only the health endpoint public over HTTP.

#### 0.3.21-next.2

##### Patch Changes

- [`bcb1697`](https://github.com/backstage/backstage/commit/bcb1697): Register WebSocket upgrades through the framework router so the first connection works without a prior HTTP request. Preserve user-only authentication and existing token-as-protocol clients, while keeping only the health endpoint public over HTTP.

#### 0.3.20

##### Patch Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Use the backend instance ID to identify the event subscription, allowing deployments to control how Signals instances fan out events.
- [`3873113`](https://github.com/backstage/backstage/commit/3873113): The signals WebSocket endpoint now requires a valid user identity token. The token can appear anywhere in the requested WebSocket protocols. Connections without a token, with an invalid token, or with a non-user (service) token are rejected, and unauthenticated guest connections are no longer accepted.

#### 0.3.20-next.2

##### Patch Changes

- [`3873113`](https://github.com/backstage/backstage/commit/3873113): The signals WebSocket endpoint now requires a valid user identity token. The token can appear anywhere in the requested WebSocket protocols. Connections without a token, with an invalid token, or with a non-user (service) token are rejected, and unauthenticated guest connections are no longer accepted.

#### 0.3.20-next.1

##### Patch Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Use the backend instance ID to identify the event subscription, allowing deployments to control how Signals instances fan out events.

#### 0.3.19

##### Patch Changes

- [`0ae9229`](https://github.com/backstage/backstage/commit/0ae9229): Fixed WebSocket upgrade error responses to prevent load balancers from returning 502 when authentication fails. Error responses now use valid HTTP headers, ensuring the actual error status (401 or 500) is delivered to the client instead of being masked.

### `@backstage/plugin-techdocs-common` (0.1.1 → [0.1.3](../../changelogs/@backstage/plugin-techdocs-common.md#013))

#### 0.1.2

##### Patch Changes

- [`45b0b89`](https://github.com/backstage/backstage/commit/45b0b89): Added a new `techdocs.actions.read` permission, available from the `/alpha` entry point, which controls access to the TechDocs actions registered with the Actions Registry.

### `@backstage/plugin-user-settings` (0.9.6 → [0.9.10-next.2](../../changelogs/@backstage/plugin-user-settings.md#0910-next2))

#### 0.9.9

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 0.9.7

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

#### 0.9.7-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-user-settings-backend` (0.4.6 → [0.4.10-next.1](../../changelogs/@backstage/plugin-user-settings-backend.md#0410-next1))

#### 0.4.9

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.

### `@backstage/repo-tools` (0.19.0 → [0.19.4-next.2](../../changelogs/@backstage/repo-tools.md#0194-next2))

#### 0.19.4-next.2

##### Patch Changes

- [`8c817ed`](https://github.com/backstage/backstage/commit/8c817ed): OpenAPI generation no longer fails on duplicate or unused imports in generated server and client code. Imports in generated files are now organized with TypeScript before ESLint fixes are applied.
- [`ee283d0`](https://github.com/backstage/backstage/commit/ee283d0): The `knip-reports` command no longer reports `@backstage/eslint-plugin`, `eslint-plugin-import`, `eslint-plugin-jest` and `eslint-plugin-unused-imports` as unused dependencies. The ESLint configuration of `@backstage/cli` loads these plugins in a way that knip can't detect.
- [`9c800c1`](https://github.com/backstage/backstage/commit/9c800c1): The OpenAPI schema commands now find their bundled templates and the OpenAPI generator when dependencies are not hoisted, for example when installed with pnpm without hoisting or with its global virtual store.
- [`63779d8`](https://github.com/backstage/backstage/commit/63779d8): SQL reports now include the triggers of each table and the functions that the migrations create, and the check that each migration can be reverted now also covers them.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.

#### 0.19.4-next.1

##### Patch Changes

- [`4eb8f95`](https://github.com/backstage/backstage/commit/4eb8f95): Fixed `--exclude` package filtering so passing multiple exclude patterns (for example comma-separated or repeated `--exclude` flags in `api-reports`) excludes packages matching any of the patterns instead of none.
- [`a694f64`](https://github.com/backstage/backstage/commit/a694f64): Clarified the `repo schema openapi lint` error message for query parameters to state that `allowReserved: true` is required.

#### 0.19.4-next.0

##### Patch Changes

- [`cc9871a`](https://github.com/backstage/backstage/commit/cc9871a): `package schema openapi generate` now writes an `.openapi-manifest.json` file into each generated directory, and `repo schema openapi validate` uses it to report generated server and client code that is out of date with its `openapi.yaml` or has been edited by hand, along with the command that fixes it. Directories without a manifest, or generated with a different generator version, only produce a warning.
- [`33532db`](https://github.com/backstage/backstage/commit/33532db): The OpenAPI `generate` commands no longer run Prettier on generated code, so the output stays as emitted by the generator. Add `**/src/schema/openapi/generated/**` to your `.prettierignore` to keep your formatter from rewriting it.

#### 0.19.3

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`11437a9`](https://github.com/backstage/backstage/commit/11437a9): The `type-deps` command now fails with a clear error when no packages with built type declarations are found, instead of silently passing. Make sure to build all packages before running it.
- [`7d58727`](https://github.com/backstage/backstage/commit/7d58727): The peer dependency checks now expect React 18 for frontend packages, following the removal of React 17 support across the workspace. The old frontend system core packages continue to allow React 17.
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.
- [`5eb2381`](https://github.com/backstage/backstage/commit/5eb2381): The generated API reference documentation no longer overwrites pages when a package exports declarations whose names only differ in case, or that share a name but are of different kinds, for example a variable and an interface or namespace. One of them keeps the existing page, and the others get a page with their kind added to the filename, for example `-interface` or `-namespace`, or a number if they are of the same kind.
- [`fbb676e`](https://github.com/backstage/backstage/commit/fbb676e): The `package schema openapi generate` command now exits with a non-zero code when client or server generation fails, for example when linting the generated code fails. Previously the failure was logged but the command still exited with code 0. Watch mode is unaffected and keeps watching after a failed generation.
- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): The peer dependency check no longer enforces a shared `react-router-dom` version, so packages can declare their own supported major version. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for background on the routing changes this supports.

#### 0.19.3-next.1

##### Patch Changes

- [`1892d2f`](https://github.com/backstage/backstage/commit/1892d2f): chore(deps): bump `minimatch` from 10.2.6 to 11.0.1
- [`9120c46`](https://github.com/backstage/backstage/commit/9120c46): Updated dependency `glob` to `^14.0.0`.
- [`5eb2381`](https://github.com/backstage/backstage/commit/5eb2381): The generated API reference documentation no longer overwrites pages when a package exports declarations whose names only differ in case, or that share a name but are of different kinds, for example a variable and an interface or namespace. One of them keeps the existing page, and the others get a page with their kind added to the filename, for example `-interface` or `-namespace`, or a number if they are of the same kind.
- [`1fba2bb`](https://github.com/backstage/backstage/commit/1fba2bb): The peer dependency check no longer enforces a shared `react-router-dom` version, so packages can declare their own supported major version. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for background on the routing changes this supports.

#### 0.19.2

##### Patch Changes

- [`b8c8132`](https://github.com/backstage/backstage/commit/b8c8132): CLI API reports now support help output with separate groups and commands sections, including commands nested within groups.
- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.
- [`466bbea`](https://github.com/backstage/backstage/commit/466bbea): Fixed CLI report generation failing when the `FORCE_COLOR` environment variable is set.
- [`dec6175`](https://github.com/backstage/backstage/commit/dec6175): When an API, CLI, SQL, or knip report is out of date in CI, the error output now shows a diff of the changes that need to be committed instead of printing the full expected report.
- [`a281164`](https://github.com/backstage/backstage/commit/a281164): Updated SQL report generation to support newer Knex releases.

#### 0.19.2-next.3

##### Patch Changes

- [`dec6175`](https://github.com/backstage/backstage/commit/dec6175): When an API, CLI, SQL, or knip report is out of date in CI, the error output now shows a diff of the changes that need to be committed instead of printing the full expected report.

#### 0.19.2-next.2

##### Patch Changes

- [`b8c8132`](https://github.com/backstage/backstage/commit/b8c8132): CLI API reports now support help output with separate groups and commands sections, including commands nested within groups.
- [`76ac6ed`](https://github.com/backstage/backstage/commit/76ac6ed): Updated dependency `js-yaml` to `^5.0.0`.

#### 0.19.2-next.0

##### Patch Changes

- [`a281164`](https://github.com/backstage/backstage/commit/a281164): Updated SQL report generation to support newer Knex releases.

#### 0.19.1

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`c0ebaa7`](https://github.com/backstage/backstage/commit/c0ebaa7): chore(deps): bump `js-yaml` from 4.3.1 to 4.3.2
- [`bf1f82d`](https://github.com/backstage/backstage/commit/bf1f82d): Added the required OpenAPI types dependency for Swagger Parser.
- [`0c1b8ee`](https://github.com/backstage/backstage/commit/0c1b8ee): Updated the OpenAPI generator tooling to avoid known security vulnerabilities.

#### 0.19.1-next.1

##### Patch Changes

- [`0c1b8ee`](https://github.com/backstage/backstage/commit/0c1b8ee): Updated the OpenAPI generator tooling to avoid known security vulnerabilities.

#### 0.19.1-next.0

##### Patch Changes

- [`bf1f82d`](https://github.com/backstage/backstage/commit/bf1f82d): Added the required OpenAPI types dependency for Swagger Parser.

### `@backstage/theme` (0.7.3 → [0.7.5-next.0](../../changelogs/@backstage/theme.md#075-next0))

#### 0.7.5-next.0

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 0.7.4

##### Patch Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

## Other minor version bumps

### `@backstage/app-defaults` (1.7.11 → [1.8.1-next.2](../../changelogs/@backstage/app-defaults.md#181-next2))

#### 1.8.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/backend-app-api` (1.7.3 → [1.9.1-next.0](../../changelogs/@backstage/backend-app-api.md#191-next0))

#### 1.9.1-next.0

##### Patch Changes

- [`057b255`](https://github.com/backstage/backstage/commit/057b255): Fixed repeated shutdown signals causing the backend to exit before cleanup finishes. Process shutdown also waits for an explicit `backend.stop()` that is already in progress.

#### 1.9.0

##### Minor Changes

- [`1c93987`](https://github.com/backstage/backstage/commit/1c93987): Add optional `beginAt` timestamps to `PluginStartupResult` and `ModuleStartupResult` in the `BackendStartupResult` returned by `backend.start()`. The new timestamp marks when a plugin's or module's init function was invoked, i.e. after its dependencies were resolved. Together with the existing `resultAt` this makes it possible to see how long each individual plugin's or module's init function took, separate from time spent waiting for other plugins to initialize. It is undefined when a plugin or module failed before reaching initialization.

#### 1.9.0-next.0

##### Minor Changes

- [`1c93987`](https://github.com/backstage/backstage/commit/1c93987): Add optional `beginAt` timestamps to `PluginStartupResult` and `ModuleStartupResult` in the `BackendStartupResult` returned by `backend.start()`. The new timestamp marks when a plugin's or module's init function was invoked, i.e. after its dependencies were resolved. Together with the existing `resultAt` this makes it possible to see how long each individual plugin's or module's init function took, separate from time spent waiting for other plugins to initialize. It is undefined when a plugin or module failed before reaching initialization.

#### 1.8.0

##### Minor Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Added an `instanceId` option to `createSpecializedBackend`. Each backend instance uses a random UUID by default.

##### Patch Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Updated undeclared-connection errors to direct plugin authors to `declareConnection` from `@backstage/backend-plugin-api/alpha`.

#### 1.8.0-next.2

##### Patch Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Updated undeclared-connection errors to direct plugin authors to `declareConnection` from `@backstage/backend-plugin-api/alpha`.

#### 1.8.0-next.1

##### Minor Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Added an `instanceId` option to `createSpecializedBackend`. Each backend instance uses a random UUID by default.

### `@backstage/backend-test-utils` (1.11.6 → [1.13.0-next.2](../../changelogs/@backstage/backend-test-utils.md#1130-next2))

#### 1.13.0-next.2

##### Minor Changes

- [`4d72f49`](https://github.com/backstage/backstage/commit/4d72f49): PostgreSQL test IDs such as `POSTGRES_18` now use a matching installation of `embedded-postgres` or a versioned npm alias such as `embedded-postgres-18`. Configured connection strings take precedence, and Docker remains the fallback for other versions. When tests run as root, the embedded server runs as an existing unprivileged user.

##### Patch Changes

- [`9a0f1af`](https://github.com/backstage/backstage/commit/9a0f1af): Test databases created by `TestDatabases` now close idle connections after a quarter of a second instead of five seconds. Test files that create many databases no longer keep large numbers of idle connections open, which could exceed the database server's connection limit and fail tests with errors such as `sorry, too many clients already`.

#### 1.12.0

##### Minor Changes

- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Support WebSocket upgrade route registration in HTTP router service mocks and test backends.
- [`a5337d0`](https://github.com/backstage/backstage/commit/a5337d0): The `mockServices` export is now a frozen plain object instead of a TypeScript namespace, and its type is described by the new `MockServices` interface. Usage is unchanged: you can still call each mock service directly, use its `factory` and `mock` helpers, and refer to types such as `mockServices.rootConfig.Options`.

  Both `mockServices` and each of its services are frozen, so they can no longer be modified at runtime, for example with `jest.spyOn(mockServices.urlReader, 'mock')`. The mocks and factories they create are not affected.

##### Patch Changes

- [`ee1c5af`](https://github.com/backstage/backstage/commit/ee1c5af): `registerMswTestHooks` now also fails tests on unhandled requests when used with msw 3.

#### 1.12.0-next.2

##### Minor Changes

- [`250e4c3`](https://github.com/backstage/backstage/commit/250e4c3): Support WebSocket upgrade route registration in HTTP router service mocks and test backends.
- [`a5337d0`](https://github.com/backstage/backstage/commit/a5337d0): The `mockServices` export is now a frozen plain object instead of a TypeScript namespace, and its type is described by the new `MockServices` interface. Usage is unchanged: you can still call each mock service directly, use its `factory` and `mock` helpers, and refer to types such as `mockServices.rootConfig.Options`.

  Both `mockServices` and each of its services are frozen, so they can no longer be modified at runtime, for example with `jest.spyOn(mockServices.urlReader, 'mock')`. The mocks and factories they create are not affected.

#### 1.11.8

##### Patch Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Test backends now provide the default experimental connections service for plugins and modules that declare connection dependencies.
- [`7728fcd`](https://github.com/backstage/backstage/commit/7728fcd): Improved test database cleanup reliability by shutting down independent database engines and removing their logical databases concurrently.
- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Updated the root instance metadata service mock to provide an instance ID.

#### 1.11.8-next.2

##### Patch Changes

- [`f6054ac`](https://github.com/backstage/backstage/commit/f6054ac): Test backends now provide the default experimental connections service for plugins and modules that declare connection dependencies.

#### 1.11.8-next.1

##### Patch Changes

- [`e956084`](https://github.com/backstage/backstage/commit/e956084): Updated the root instance metadata service mock to provide an instance ID.

#### 1.11.8-next.0

##### Patch Changes

- [`7728fcd`](https://github.com/backstage/backstage/commit/7728fcd): Improved test database cleanup reliability by shutting down independent database engines and removing their logical databases concurrently.

#### 1.11.7

##### Patch Changes

- [`05d03ee`](https://github.com/backstage/backstage/commit/05d03ee): Increased the test database cleanup timeout to 60 seconds to reduce timeout failures when using Docker.

### `@backstage/dev-utils` (1.1.26 → [1.2.1-next.2](../../changelogs/@backstage/dev-utils.md#121-next2))

#### 1.2.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@backstage/errors` (1.3.1 → [1.4.0](../../changelogs/@backstage/errors.md#140))

#### 1.4.0

##### Minor Changes

- [`d368d89`](https://github.com/backstage/backstage/commit/d368d89): Added static type guards such as `AuthenticationError.is(value)` and `ResponseError.is(value)` to narrow unknown errors by name and basic shape across package copies.

  Added an `isErrorWithName(value, name)` helper for implementing custom error guards. `CustomErrorBase` and `ForwardedError` have no public `is` guard; forwarded errors are recognized by their preserved error names.

#### 1.3.2

##### Patch Changes

- [`603898f`](https://github.com/backstage/backstage/commit/603898f): Fixed `serializeError` so that stack traces are stripped from all nested error causes when stacks are not requested, not just the first-level cause.

### `@backstage/integration` (2.1.1 → [2.4.0-next.1](../../changelogs/@backstage/integration.md#240-next1))

#### 2.4.0-next.1

##### Minor Changes

- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): SCM URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences are now rejected by the SCM URL helpers, and the Bitbucket Cloud and Server default branch lookups now apply the same validation.

##### Patch Changes

- [`b053d1b`](https://github.com/backstage/backstage/commit/b053d1b): Gitea location URLs are now rejected when their repository path contains traversal sequences or URL query and fragment delimiters.
- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`42de49e`](https://github.com/backstage/backstage/commit/42de49e): When `allowedInstallationOwners` is configured for a GitHub App, installations owned by other accounts are now left out when enumerating the app's installations. This makes the enumeration consistent with how the list is already enforced when installation tokens are issued, so that consumers deriving organizations from the app's installations, such as catalog providers, only see the allowed ones.
- [`c6ca344`](https://github.com/backstage/backstage/commit/c6ca344): When `allowedInstallationOwners` is configured for a GitHub App, the `publicAccess` token fallback now only mints its token from an installation owned by one of the allowed accounts, instead of using the first available installation. This makes the fallback consistent with how the list is already enforced when installation tokens are issued, so that the fallback is always served by an installation within the allow list.

#### 2.3.1-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.2.0

##### Minor Changes

- [`2b201b6`](https://github.com/backstage/backstage/commit/2b201b6): Added a `ClientCertificate` credential kind for the Azure DevOps integration. Configure `clientId`, `tenantId` and either `clientCertificate` (PEM including the private key) or `clientCertificatePath` to authenticate an App Registration with a certificate instead of a client secret.

##### Patch Changes

- [`f56086a`](https://github.com/backstage/backstage/commit/f56086a): Fixed GitHub app credentials failing for every owner with `Cannot read properties of null (reading 'account')` when the list of app installations returned by GitHub contained null entries. Those entries are now ignored.

#### 2.1.4-next.0

##### Patch Changes

- [`f56086a`](https://github.com/backstage/backstage/commit/f56086a): Fixed GitHub app credentials failing for every owner with `Cannot read properties of null (reading 'account')` when the list of app installations returned by GitHub contained null entries. Those entries are now ignored.

#### 2.1.3

##### Patch Changes

- [`1f603db`](https://github.com/backstage/backstage/commit/1f603db): Azure DevOps repository files now resolve to an edit URL when used by integrations such as TechDocs.
- [`7d17e72`](https://github.com/backstage/backstage/commit/7d17e72): Fixed Azure DevOps file and archive downloads to use the requested branch or tag, including when checking whether a repository tree has changed. Branches and tags with the same name are now distinguished.
- [`4bd3c42`](https://github.com/backstage/backstage/commit/4bd3c42): Bitbucket Cloud OAuth access tokens returned by `getBitbucketCloudOAuthToken` are now cached separately for each set of OAuth client credentials. Previously a single token was cached globally, which could cause the wrong token to be used when more than one Bitbucket Cloud integration was configured or when OAuth credentials were rotated.
- [`933e50e`](https://github.com/backstage/backstage/commit/933e50e): Fixed importing this package from ECMAScript module (ESM) projects, which failed since 2.1.0 with an error saying that `lodash` does not provide an export named `trimEnd`.
- [`0c9d72c`](https://github.com/backstage/backstage/commit/0c9d72c): Update Bitbucket Cloud Authentication logic to support bearer API token

#### 2.1.3-next.1

##### Patch Changes

- [`0c9d72c`](https://github.com/backstage/backstage/commit/0c9d72c): Update Bitbucket Cloud Authentication logic to support bearer API token

#### 2.1.3-next.0

##### Patch Changes

- [`1f603db`](https://github.com/backstage/backstage/commit/1f603db): Azure DevOps repository files now resolve to an edit URL when used by integrations such as TechDocs.
- [`4bd3c42`](https://github.com/backstage/backstage/commit/4bd3c42): Bitbucket Cloud OAuth access tokens returned by `getBitbucketCloudOAuthToken` are now cached separately for each set of OAuth client credentials. Previously a single token was cached globally, which could cause the wrong token to be used when more than one Bitbucket Cloud integration was configured or when OAuth credentials were rotated.

#### 2.1.2

##### Patch Changes

- [`23705f3`](https://github.com/backstage/backstage/commit/23705f3): Fixed an issue where reading or downloading files from Bitbucket Server could fail when the branch name contained special characters such as an ampersand or a plus sign. The branch name is now correctly encoded in the request URL.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`7150117`](https://github.com/backstage/backstage/commit/7150117): Updated internal Azure DevOps imports to avoid a circular module dependency.
- [`e592bc5`](https://github.com/backstage/backstage/commit/e592bc5): Fixed an issue where reading files from GitLab could fail when the branch name contained special characters such as an ampersand or a plus sign. The branch name is now correctly encoded in the request URL.
- [`e895def`](https://github.com/backstage/backstage/commit/e895def): Fixed handling of GitLab URLs for instances configured with a relative base path.

#### 2.1.2-next.0

##### Patch Changes

- [`7150117`](https://github.com/backstage/backstage/commit/7150117): Updated internal Azure DevOps imports to avoid a circular module dependency.
- [`e895def`](https://github.com/backstage/backstage/commit/e895def): Fixed handling of GitLab URLs for instances configured with a relative base path.

### `@backstage/integration-react` (1.2.21 → [1.3.1-next.2](../../changelogs/@backstage/integration-react.md#131-next2))

#### 1.3.1-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 1.3.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`4c662c9`](https://github.com/backstage/backstage/commit/4c662c9): Removed this package's direct Material UI v4 dependencies. SCM integrations without a registered system icon now use a Remix code icon as the fallback.

### `@backstage/plugin-catalog` (2.0.8 → [2.1.1-next.2](../../changelogs/@backstage/plugin-catalog.md#211-next2))

#### 2.1.1-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`629e6fc`](https://github.com/backstage/backstage/commit/629e6fc): Fixed an issue where `<EntitySwitch>` with async conditions, such as `hasCatalogProcessingErrors`, could repeatedly call the catalog and leave the page stuck in a loading state. Conditions are now only evaluated again when the entity or the conditions themselves change, not on every re-render of the parent. When the entity is refreshed, the current content stays visible while async conditions are evaluated again, rather than being unmounted.

#### 2.1.1-next.1

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Removed the unnecessary Material UI v5 utility dependency from legacy catalog table action labels, preserving their accessibility using Material UI v4.

#### 2.1.0

##### Minor Changes

- [`d4f458e`](https://github.com/backstage/backstage/commit/d4f458e): Added support for translated entity content titles through `EntityContentBlueprint`.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`0da6298`](https://github.com/backstage/backstage/commit/0da6298): Entity page tabs now generate app-absolute links from the entity route, so they work correctly when navigation comes from outside the page router.
- [`57111dc`](https://github.com/backstage/backstage/commit/57111dc): Migrated the `EntityNotFound` component from Material UI to Backstage UI.
- [`9d0a31b`](https://github.com/backstage/backstage/commit/9d0a31b): Removed an unused `use-sync-external-store` dependency, which is no longer needed now that React 18 is the minimum supported version.
- [`118d84a`](https://github.com/backstage/backstage/commit/118d84a): Updated catalog tabs to render icon elements through the current frontend icon API.

#### 2.0.11-next.2

##### Patch Changes

- [`0da6298`](https://github.com/backstage/backstage/commit/0da6298): Entity page tabs now generate app-absolute links from the entity route, so they work correctly when navigation comes from outside the page router.

#### 2.0.11-next.1

##### Patch Changes

- [`118d84a`](https://github.com/backstage/backstage/commit/118d84a): Updated catalog tabs to render icon elements through the current frontend icon API.

#### 2.0.10

##### Patch Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): The catalog export button now respects filters that implement `getCatalogQuery`.
- [`13adaa1`](https://github.com/backstage/backstage/commit/13adaa1): Updated internal React component names to improve debugging and tooling compatibility.
- [`a7a1274`](https://github.com/backstage/backstage/commit/a7a1274): Use EntityDisplayName for hierarchy links in BUI entity header in order to display titles

#### 2.0.10-next.3

##### Patch Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): The catalog export button now respects filters that implement `getCatalogQuery`.

#### 2.0.10-next.1

##### Patch Changes

- [`13adaa1`](https://github.com/backstage/backstage/commit/13adaa1): Updated internal React component names to improve debugging and tooling compatibility.
- [`a7a1274`](https://github.com/backstage/backstage/commit/a7a1274): Use EntityDisplayName for hierarchy links in BUI entity header in order to display titles

#### 2.0.9

##### Patch Changes

- [`8e0e3c4`](https://github.com/backstage/backstage/commit/8e0e3c4): Fixed a regression where the About card's field labels (OWNER, SYSTEM, TAGS, etc.) lost their vertical gap above the value.
- [`e3781a3`](https://github.com/backstage/backstage/commit/e3781a3): Fixed circular dependency warnings when building the catalog plugin.
- [`d9a949e`](https://github.com/backstage/backstage/commit/d9a949e): Fixed the About card to safely show and hide filtered icon links when navigating between entities, without initializing hidden links.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`4611178`](https://github.com/backstage/backstage/commit/4611178): Add support for legacy props in catalog entity card exports by widening the public TypeScript prop types. This ensures compatibility for consumers still using legacy properties such as `variant` and `columns`.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`acc6666`](https://github.com/backstage/backstage/commit/acc6666): Fixed entity context menus to report errors from contributed items without disrupting the menu.

#### 2.0.9-next.2

##### Patch Changes

- [`4611178`](https://github.com/backstage/backstage/commit/4611178): Add support for legacy props in catalog entity card exports by widening the public TypeScript prop types. This ensures compatibility for consumers still using legacy properties such as `variant` and `columns`.
- [`acc6666`](https://github.com/backstage/backstage/commit/acc6666): Fixed entity context menus to report errors from contributed items without disrupting the menu.

#### 2.0.9-next.1

##### Patch Changes

- [`e3781a3`](https://github.com/backstage/backstage/commit/e3781a3): Fixed circular dependency warnings when building the catalog plugin.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-catalog-common` (1.1.10 → [1.2.2](../../changelogs/@backstage/plugin-catalog-common.md#122))

#### 1.2.0

##### Minor Changes

- [`305e2f7`](https://github.com/backstage/backstage/commit/305e2f7): Added permissions for reading and managing catalog ingestion providers.

### `@backstage/plugin-scaffolder` (1.38.2 → [1.41.1-next.2](../../changelogs/@backstage/plugin-scaffolder.md#1411-next2))

#### 1.41.1-next.2

##### Patch Changes

- [`96b9610`](https://github.com/backstage/backstage/commit/96b9610): Declared runtime dependencies that were only available through hoisting, so these packages work with package managers that don't hoist dependencies, such as pnpm: `@remix-run/router` in `@backstage/plugin-app`, and `@babel/runtime`, `@codemirror/state` and `@codemirror/theme-one-dark` in `@backstage/plugin-scaffolder`, which `@uiw/react-codemirror` needs.

#### 1.41.0

##### Minor Changes

- [`3fe82f6`](https://github.com/backstage/backstage/commit/3fe82f6): Added a `ScaffolderTemplateFilterBlueprint` that lets apps filter the new frontend system's template list using identity, catalog, or other viewer-specific state.
- [`ae86338`](https://github.com/backstage/backstage/commit/ae86338): Added GitLab branch autocompletion to RepoBranchPicker using user SCM credentials.
- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`111c6ce`](https://github.com/backstage/backstage/commit/111c6ce): Keep the task button bar at the user's chosen visibility when a task completes, so log visibility and start-over controls remain accessible. Action availability continues to depend on task state and permissions.

#### 1.41.0-next.0

##### Minor Changes

- [`3fe82f6`](https://github.com/backstage/backstage/commit/3fe82f6): Added a `ScaffolderTemplateFilterBlueprint` that lets apps filter the new frontend system's template list using identity, catalog, or other viewer-specific state.
- [`ae86338`](https://github.com/backstage/backstage/commit/ae86338): Added GitLab branch autocompletion to RepoBranchPicker using user SCM credentials.

##### Patch Changes

- [`111c6ce`](https://github.com/backstage/backstage/commit/111c6ce): Keep the task button bar at the user's chosen visibility when a task completes, so log visibility and start-over controls remain accessible. Action availability continues to depend on task state and permissions.

#### 1.40.0

##### Minor Changes

- [`d0cc453`](https://github.com/backstage/backstage/commit/d0cc453): Added a `Featured Templates` homepage widget that displays templates tagged with a configurable catalog tag, defaulting to `featured`.

#### 1.40.0-next.2

##### Minor Changes

- [`d0cc453`](https://github.com/backstage/backstage/commit/d0cc453): Added a `Featured Templates` homepage widget that displays templates tagged with a configurable catalog tag, defaulting to `featured`.

#### 1.39.0

##### Minor Changes

- [`1b99861`](https://github.com/backstage/backstage/commit/1b99861): The `sub-page:scaffolder/templates` extension now accepts a `templateFilter` field that lets you filter which templates are shown on the template list page.
- [`e060bd4`](https://github.com/backstage/backstage/commit/e060bd4): Added new `ui:options` to `RepoUrlPicker` for per-template customization: `ownerLabel`, `ownerDescription`, `repoLabel`, `repoDescription` to override field labels, and `disableRepoAutocomplete` to render a plain text input instead of the autocomplete dropdown.
- [`5ff93bf`](https://github.com/backstage/backstage/commit/5ff93bf): Added functionality to register a Template Outputs Component in the new frontend system.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`cfba1bc`](https://github.com/backstage/backstage/commit/cfba1bc): Updated internal type definitions. No changes to runtime behavior or public API.

#### 1.39.0-next.2

##### Patch Changes

- [`cfba1bc`](https://github.com/backstage/backstage/commit/cfba1bc): Updated internal type definitions. No changes to runtime behavior or public API.

#### 1.39.0-next.0

##### Minor Changes

- [`5ff93bf`](https://github.com/backstage/backstage/commit/5ff93bf): Added functionality to register a Template Outputs Component in the new frontend system.

### `@backstage/plugin-scaffolder-backend` (4.1.0 → [4.3.2-next.2](../../changelogs/@backstage/plugin-scaffolder-backend.md#432-next2))

#### 4.3.2-next.1

##### Patch Changes

- [`5bf43af`](https://github.com/backstage/backstage/commit/5bf43af): Fixed matching of action input values in scaffolder permission policies, including identifiers that are provided as arrays of values, such as the path of the `gitlab:group:ensureExists` action. Conditional policies now apply to every identifier that the array denotes, including the parent groups that `gitlab:group:ensureExists` ensures along the way, so allow-list policies for that action need to allow those parent groups as well. Inputs that denote no identifiers at all, such as an empty array, are now rejected.
- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): Scaffolder template, fetch and rename actions no longer place their output inside a `.git` directory of the task workspace, matched case-insensitively, so repository metadata there is always provided by the scaffolder's own git operations.
- [`bc1cc91`](https://github.com/backstage/backstage/commit/bc1cc91): The `get-scaffolder-task-logs` action no longer fails its own output validation for a task that went through task recovery. The `recovered` event carries no `message`, so the field is now optional in the action's output schema.

#### 4.3.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 4.3.1-next.0

##### Patch Changes

- [`c85c174`](https://github.com/backstage/backstage/commit/c85c174): Fixed a memory leak in the task event stream endpoint. If a client disconnected before the stream was opened, the backend kept polling the task events and writing them to the closed connection. For tasks that use `EXPERIMENTAL_recovery`, this continued for the lifetime of the process and memory grew until the backend ran out of memory.

#### 4.3.0

##### Minor Changes

- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): Added support for `when` conditions on parameter steps. Steps whose condition evaluates to false are skipped during validation, and their values are removed before the task runs. Also updated Nunjitsu to 0.7.0, with no change to existing templating behavior.

##### Patch Changes

- [`6a0de59`](https://github.com/backstage/backstage/commit/6a0de59): Backend plugins now locate their database migrations relative to their own package directory, without requiring the package to be resolvable by name.
- [`2fac95b`](https://github.com/backstage/backstage/commit/2fac95b): Group the Software Templates API documentation by functionality instead of placing all endpoints under "Untagged".
- [`eda8ede`](https://github.com/backstage/backstage/commit/eda8ede): Check the host that relative fetch URLs resolve to when user credentials are required.

  When `scaffolder.requireScmUserCredentials` is enabled, the fetch actions now apply the user-credential requirement to the host that the fetch URL resolves to, rather than the host of the template location. This makes the requirement effective also for fetch URLs that are not parseable as absolute URLs on their own.

- [`e318672`](https://github.com/backstage/backstage/commit/e318672): Fixed matching of action input values in scaffolder permission policies, including identifiers that are provided either as numbers or as strings.
- [`be5074c`](https://github.com/backstage/backstage/commit/be5074c): Preserve public task log values when rendering without secrets omits an earlier object field, while continuing to redact secret-derived keys and values.
- [`62eaba9`](https://github.com/backstage/backstage/commit/62eaba9): Fixed custom task permission rules registered by backend modules being ignored when authorizing task access and filtering task lists.

#### 4.3.0-next.1

##### Minor Changes

- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): Added support for `when` conditions on parameter steps. Steps whose condition evaluates to false are skipped during validation, and their values are removed before the task runs. Also updated Nunjitsu to 0.7.0, with no change to existing templating behavior.

##### Patch Changes

- [`2fac95b`](https://github.com/backstage/backstage/commit/2fac95b): Group the Software Templates API documentation by functionality instead of placing all endpoints under "Untagged".

#### 4.2.2-next.0

##### Patch Changes

- [`be5074c`](https://github.com/backstage/backstage/commit/be5074c): Preserve public task log values when rendering without secrets omits an earlier object field, while continuing to redact secret-derived keys and values.
- [`62eaba9`](https://github.com/backstage/backstage/commit/62eaba9): Fixed custom task permission rules registered by backend modules being ignored when authorizing task access and filtering task lists.

#### 4.2.1

##### Patch Changes

- [`6e08d65`](https://github.com/backstage/backstage/commit/6e08d65): Fixes a regression where scaffolder step values consisting of a singular template statement block (ex. `if: "{% if parameters.foo == 'bar' %}true{% else %}false{% endif %}"`), were rendered as the strings `"true"` and `"false"` instead of their boolean values. This caused steps with `if` conditions to always run.

  Step values with a single statement block that renders nothing, such as `{% if false %}x{% endif %}`, are once again left out of the action input instead of being passed as an empty string.

  Updated `nunjitsu` to `^0.6.2`.

#### 4.2.0

##### Minor Changes

- [`09f42dd`](https://github.com/backstage/backstage/commit/09f42dd): export workspace:template\* actions by default
- [`1a705ca`](https://github.com/backstage/backstage/commit/1a705ca): Applied `templateDryRunPermission` to inline Software Template dry runs and the corresponding backend action. Permission policies that deny unknown permissions must explicitly allow `scaffolder.template.dry-run` to retain existing dry-run access.
- [`e95b649`](https://github.com/backstage/backstage/commit/e95b649): Added task recovery feature with new `scaffolder.taskRecovery` config section. When enabled, tasks that crash or timeout are automatically recovered and resume from the last completed step, task secrets are retained until the task reaches a terminal state so recovery can continue, and completed step outputs are persisted. Enabling recovery applies to all scaffolder tasks, so actions used by those tasks should be idempotent or use checkpoints. When recovery is disabled (the default), the previous behavior is unchanged: secrets are cleared as soon as a task is claimed and retries re-run every step. The new config consolidates previous experimental flags (`EXPERIMENTAL_recoverTasks`, `EXPERIMENTAL_workspaceSerialization`, `EXPERIMENTAL_recoverTasksTimeout`) which remain supported as fallbacks. The legacy workspace provider setting continues to select a provider only when `EXPERIMENTAL_workspaceSerialization` is `true`.

  Workspace serialization for task recovery now requires installing a separate workspace provider module, including when you use the legacy configuration. For development, use `@backstage/plugin-scaffolder-backend-module-workspace-database` (50 MB limit, not recommended for production). On first startup, that module migrates existing database workspace snapshots from the legacy task storage. For production, use `@backstage/plugin-scaffolder-backend-module-gcp` or a similar external storage provider. The scaffolder rejects a configured provider that has not been installed and registered.

  Enabling crash recovery does not keep completed task event streams open; normal task completion remains terminal for event-stream clients.

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added the `scaffolder.requireScmUserCredentials` configuration option to require user-provided credentials for supported SCM mutation and fetch actions.

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`7fba55a`](https://github.com/backstage/backstage/commit/7fba55a): Removed user entity references from scaffolder task count metrics to avoid exposing user identities and creating high-cardinality metric labels.
- [`b1256aa`](https://github.com/backstage/backstage/commit/b1256aa): Respect task read permission decisions when listing scaffolder tasks.
- [`15fa029`](https://github.com/backstage/backstage/commit/15fa029): Restrict task list ordering to supported fields.
- [`be0a75a`](https://github.com/backstage/backstage/commit/be0a75a): Exclude internal task data from task responses.
- [`2bf1392`](https://github.com/backstage/backstage/commit/2bf1392): Software template inline conditionals without an `else` branch now render an empty string when their condition is false, matching Nunjucks behavior.
- [`3bb3710`](https://github.com/backstage/backstage/commit/3bb3710): Improved task worker resilience by backing off repeated database claim failures, containing unexpected task execution errors, and preventing new work from being claimed during graceful shutdown.
- [`beaa3db`](https://github.com/backstage/backstage/commit/beaa3db): Reject Scaffolder steps where `each` resolves to a primitive value instead of an array or object.
- [`f389dd2`](https://github.com/backstage/backstage/commit/f389dd2): Improve denied scaffolder action error handling.
- [`2eebeb7`](https://github.com/backstage/backstage/commit/2eebeb7): Ensure task failure details use the configured log redactions.
- [`84ebbb9`](https://github.com/backstage/backstage/commit/84ebbb9): Fixed log redaction for transformed secret values used to iterate Scaffolder steps.
- [`b4172dd`](https://github.com/backstage/backstage/commit/b4172dd): Restrict task retries to terminal states.
- [`c1a30ef`](https://github.com/backstage/backstage/commit/c1a30ef): Restored support for intrinsic string, number, array, `Map`, and `Set` methods in software templates.
- [`ee9c48d`](https://github.com/backstage/backstage/commit/ee9c48d): Fixed matching of action input values in scaffolder permission policies.
- [`79f0b91`](https://github.com/backstage/backstage/commit/79f0b91): Fixed the scaffolder task worker silently giving up after a transient failure. A single error while picking up a task, such as a dropped database connection, would stop the backend from running any further software templates for the rest of its lifetime. New tasks stayed queued indefinitely with no error shown to the user and no failing health check, and the only way to recover was to restart the backend. Picking up tasks is now retried instead.

#### 4.2.0-next.2

##### Patch Changes

- [`3bb3710`](https://github.com/backstage/backstage/commit/3bb3710): Improved task worker resilience by backing off repeated database claim failures, containing unexpected task execution errors, and preventing new work from being claimed during graceful shutdown.

#### 4.2.0-next.1

##### Minor Changes

- [`bbba6b5`](https://github.com/backstage/backstage/commit/bbba6b5): Added the `scaffolder.requireScmUserCredentials` configuration option to require user-provided credentials for supported SCM mutation and fetch actions.

##### Patch Changes

- [`7fba55a`](https://github.com/backstage/backstage/commit/7fba55a): Removed user entity references from scaffolder task count metrics to avoid exposing user identities and creating high-cardinality metric labels.
- [`b1256aa`](https://github.com/backstage/backstage/commit/b1256aa): Respect task read permission decisions when listing scaffolder tasks.
- [`15fa029`](https://github.com/backstage/backstage/commit/15fa029): Restrict task list ordering to supported fields.
- [`be0a75a`](https://github.com/backstage/backstage/commit/be0a75a): Exclude internal task data from task responses.
- [`f389dd2`](https://github.com/backstage/backstage/commit/f389dd2): Improve denied scaffolder action error handling.
- [`2eebeb7`](https://github.com/backstage/backstage/commit/2eebeb7): Ensure task failure details use the configured log redactions.
- [`84ebbb9`](https://github.com/backstage/backstage/commit/84ebbb9): Fixed log redaction for transformed secret values used to iterate Scaffolder steps.
- [`b4172dd`](https://github.com/backstage/backstage/commit/b4172dd): Restrict task retries to terminal states.
- [`ee9c48d`](https://github.com/backstage/backstage/commit/ee9c48d): Fixed matching of action input values in scaffolder permission policies.
- [`79f0b91`](https://github.com/backstage/backstage/commit/79f0b91): Fixed the scaffolder task worker silently giving up after a transient failure. A single error while picking up a task, such as a dropped database connection, would stop the backend from running any further software templates for the rest of its lifetime. New tasks stayed queued indefinitely with no error shown to the user and no failing health check, and the only way to recover was to restart the backend. Picking up tasks is now retried instead.

### `@backstage/plugin-scaffolder-common` (2.2.3 → [2.4.1-next.1](../../changelogs/@backstage/plugin-scaffolder-common.md#241-next1))

#### 2.4.1-next.1

##### Patch Changes

- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): Improved the performance of resolving which parameter steps are visible in templates with many `when` conditions.

#### 2.4.0

##### Minor Changes

- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): Added support for `when` conditions on parameter steps, allowing templates to show or hide wizard steps based on earlier answers, for example `${{ parameters.cloudProvider === 'AWS' }}`. Also added the alpha `resolveParameterSteps` and `filterHiddenStepValues` helpers for working out which steps are visible and removing values from hidden steps.

#### 2.4.0-next.0

##### Minor Changes

- [`ff0ef74`](https://github.com/backstage/backstage/commit/ff0ef74): Added support for `when` conditions on parameter steps, allowing templates to show or hide wizard steps based on earlier answers, for example `${{ parameters.cloudProvider === 'AWS' }}`. Also added the alpha `resolveParameterSteps` and `filterHiddenStepValues` helpers for working out which steps are visible and removing values from hidden steps.

#### 2.3.0

##### Minor Changes

- [`1a705ca`](https://github.com/backstage/backstage/commit/1a705ca): Added `templateDryRunPermission`, which allows permission policies to control who can submit inline Software Template dry runs.

##### Patch Changes

- [`be0a75a`](https://github.com/backstage/backstage/commit/be0a75a): Exclude internal task data from task responses.
- [`ffaca06`](https://github.com/backstage/backstage/commit/ffaca06): Fixed a connection leak in the scaffolder event stream where unsubscribing did not abort the underlying SSE connection. Also changed unexpected server disconnects to signal an error instead of silently completing, enabling consumers to retry.

#### 2.3.0-next.1

##### Patch Changes

- [`be0a75a`](https://github.com/backstage/backstage/commit/be0a75a): Exclude internal task data from task responses.

#### 2.3.0-next.0

##### Minor Changes

- [`1a705ca`](https://github.com/backstage/backstage/commit/1a705ca): Added `templateDryRunPermission`, which allows permission policies to control who can submit inline Software Template dry runs.

### `@backstage/plugin-search` (1.7.7 → [1.8.1-next.2](../../changelogs/@backstage/plugin-search.md#181-next2))

#### 1.8.1-next.2

##### Patch Changes

- [`e1de555`](https://github.com/backstage/backstage/commit/e1de555): The default Search Lifecycle filter now loads options from catalog facets instead of hardcoding `experimental` and `production`, so only lifecycle values that exist in the catalog are offered.

#### 1.8.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 1.7.8

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

#### 1.7.8-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.

### `@backstage/plugin-search-react` (1.11.7 → [1.12.1-next.2](../../changelogs/@backstage/plugin-search-react.md#1121-next2))

#### 1.12.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`6c8a6b1`](https://github.com/backstage/backstage/commit/6c8a6b1): Fixed `SearchFilter.Autocomplete` with `multiple` clearing the typed text on every keystroke once a value was selected.

#### 1.11.10-next.1

##### Patch Changes

- [`6c8a6b1`](https://github.com/backstage/backstage/commit/6c8a6b1): Fixed `SearchFilter.Autocomplete` with `multiple` clearing the typed text on every keystroke once a value was selected.

### `@backstage/plugin-techdocs` (1.18.0 → [1.20.1-next.2](../../changelogs/@backstage/plugin-techdocs.md#1201-next2))

#### 1.20.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`9a1d5cf`](https://github.com/backstage/backstage/commit/9a1d5cf): Fixed the TechDocs table of contents drifting to the right on wide screens. It now stays aligned with the right edge of the documentation content.

#### 1.19.1-next.0

##### Patch Changes

- [`9a1d5cf`](https://github.com/backstage/backstage/commit/9a1d5cf): Fixed the TechDocs table of contents drifting to the right on wide screens. It now stays aligned with the right edge of the documentation content.

#### 1.19.0

##### Minor Changes

- [`4a5b52d`](https://github.com/backstage/backstage/commit/4a5b52d): TechDocs now uses the default `NotFoundErrorPage` when documentation is missing, instead of its own TechDocs-specific page.

  This means if you have provided an override to the `NotFoundErrorPage` component it will now be used within TechDocs when documentation is missing as well.

  One thing to note is that the default not found page shows "PAGE NOT FOUND" rather than "Documentation not found".

- [`80a0da9`](https://github.com/backstage/backstage/commit/80a0da9): Added `withoutFeedbackLink` prop to `page:techdocs/reader` and `entity-content:techdocs` extensions, which can be set to `true` to disable the feedback button in the rendered documentation.

##### Patch Changes

- [`24fd0e8`](https://github.com/backstage/backstage/commit/24fd0e8): Fixed TechDocs addons silently not rendering in apps using the new frontend system, on both the standalone documentation reader page and the entity documentation tab.
- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): Migrated the `TechDocsPicker` filter from the deprecated `getCatalogFilters` to `getCatalogQuery`.

#### 1.19.0-next.2

##### Patch Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): Migrated the `TechDocsPicker` filter from the deprecated `getCatalogFilters` to `getCatalogQuery`.

#### 1.19.0-next.1

##### Minor Changes

- [`4a5b52d`](https://github.com/backstage/backstage/commit/4a5b52d): TechDocs now uses the default `NotFoundErrorPage` when documentation is missing, instead of its own TechDocs-specific page.

  This means if you have provided an override to the `NotFoundErrorPage` component it will now be used within TechDocs when documentation is missing as well.

  One thing to note is that the default not found page shows "PAGE NOT FOUND" rather than "Documentation not found".

#### 1.19.0-next.0

##### Minor Changes

- [`80a0da9`](https://github.com/backstage/backstage/commit/80a0da9): Added `withoutFeedbackLink` prop to `page:techdocs/reader` and `entity-content:techdocs` extensions, which can be set to `true` to disable the feedback button in the rendered documentation.

##### Patch Changes

- [`24fd0e8`](https://github.com/backstage/backstage/commit/24fd0e8): Fixed TechDocs addons silently not rendering in apps using the new frontend system, on both the standalone documentation reader page and the entity documentation tab.

#### 1.18.1

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`9cb79f5`](https://github.com/backstage/backstage/commit/9cb79f5): Use the catalog presentation API for TechDocs document titles and owner labels so entity display names are consistent with the rest of Backstage.

#### 1.18.1-next.1

##### Patch Changes

- [`d421187`](https://github.com/backstage/backstage/commit/d421187): Reduced the initial app bundle size by loading page and optional UI implementations only when their extensions render.
- [`9cb79f5`](https://github.com/backstage/backstage/commit/9cb79f5): Use the catalog presentation API for TechDocs document titles and owner labels so entity display names are consistent with the rest of Backstage.

### `@backstage/plugin-techdocs-addons-test-utils` (2.0.8 → [2.1.1-next.1](../../changelogs/@backstage/plugin-techdocs-addons-test-utils.md#211-next1))

#### 2.1.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 2.0.9

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

#### 2.0.9-next.1

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

### `@backstage/plugin-techdocs-backend` (2.2.4 → [2.4.4-next.2](../../changelogs/@backstage/plugin-techdocs-backend.md#244-next2))

#### 2.4.3

##### Patch Changes

- [`4d7a3fe`](https://github.com/backstage/backstage/commit/4d7a3fe): Clarified in the config schema which `techdocs.generator.mkdocs` settings also apply to the Zensical engine: `legacyCopyReadmeMdToIndexMd`, `dangerouslyAllowAdditionalKeys` and `dangerouslyAllowAdditionalPlugins`.
- [`bc73976`](https://github.com/backstage/backstage/commit/bc73976): Restricts `markdown_extensions` in `mkdocs.yml` to known extension names before documentation generation, in both the MkDocs and Zensical engines. Extension names outside the permitted set are removed from the configuration with a warning. Allow additional extensions, for example from a custom build image, with the new `techdocs.generator.mkdocs.dangerouslyAllowAdditionalExtensions` configuration, or the `--dangerouslyAllowAdditionalExtensions` flag when using the TechDocs CLI.

#### 2.4.3-next.2

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.4.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 2.4.1-next.0

##### Patch Changes

- [`4d7a3fe`](https://github.com/backstage/backstage/commit/4d7a3fe): Clarified in the config schema which `techdocs.generator.mkdocs` settings also apply to the Zensical engine: `legacyCopyReadmeMdToIndexMd`, `dangerouslyAllowAdditionalKeys` and `dangerouslyAllowAdditionalPlugins`.

#### 2.4.0

##### Minor Changes

- [`4d4f987`](https://github.com/backstage/backstage/commit/4d4f987): Add engine abstraction layer for multi-engine TechDocs support. Introduces `--engine` flag, engine config map, generator registry with `backstage.io/techdocs-engine` annotation support, `engine` field in `techdocs_metadata.json`, `serve:raw` command, and live-reload adapter interface. MkDocs remains the default with no behavior change.

  The built-in generator is now registered under `mkdocs`; the previous `techdocs` key is kept as an alias, so existing `generators.register('techdocs', ...)` calls continue to work. The CLI's `--engine` flag takes precedence over the `backstage.io/techdocs-engine` annotation for all commands, and `serve:mkdocs` and the `--mkdocs-parameter-*` flags now print deprecation warnings.

- [`45b0b89`](https://github.com/backstage/backstage/commit/45b0b89): Added a `get-techdocs-metadata` action to the TechDocs backend plugin, registered with the Actions Registry Service (alpha).

##### Patch Changes

- [`685aee1`](https://github.com/backstage/backstage/commit/685aee1): Fixed TechDocs asset caching on reused HTTP connections to avoid listener leaks and cross-request response corruption. Existing cached assets are refreshed automatically.

#### 2.4.0-next.2

##### Minor Changes

- [`45b0b89`](https://github.com/backstage/backstage/commit/45b0b89): Added a `get-techdocs-metadata` action to the TechDocs backend plugin, registered with the Actions Registry Service (alpha).

##### Patch Changes

- [`685aee1`](https://github.com/backstage/backstage/commit/685aee1): Fixed TechDocs asset caching on reused HTTP connections to avoid listener leaks and cross-request response corruption. Existing cached assets are refreshed automatically.

#### 2.3.0

##### Minor Changes

- [`ee97130`](https://github.com/backstage/backstage/commit/ee97130): Added support for `techdocs.generator.pullOptions` when pulling the TechDocs generator Docker image from private registries that require authentication.
- [`62d1a6f`](https://github.com/backstage/backstage/commit/62d1a6f): Added `techdocs.generator.mkdocs.dangerouslyAllowAdditionalPlugins` configuration option, allowing operators to extend the set of permitted MkDocs plugins during TechDocs generation.

##### Patch Changes

- [`932986c`](https://github.com/backstage/backstage/commit/932986c): Improve validation of TechDocs static content paths.
- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`1b0e277`](https://github.com/backstage/backstage/commit/1b0e277): Improved path validation for TechDocs content serving.

#### 2.3.0-next.0

##### Minor Changes

- [`ee97130`](https://github.com/backstage/backstage/commit/ee97130): Added support for `techdocs.generator.pullOptions` when pulling the TechDocs generator Docker image from private registries that require authentication.

##### Patch Changes

- [`932986c`](https://github.com/backstage/backstage/commit/932986c): Improve validation of TechDocs static content paths.
- [`1b0e277`](https://github.com/backstage/backstage/commit/1b0e277): Improved path validation for TechDocs content serving.

### `@backstage/plugin-techdocs-module-addons-contrib` (1.1.39 → [1.2.1-next.1](../../changelogs/@backstage/plugin-techdocs-module-addons-contrib.md#121-next1))

#### 1.2.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 1.1.40

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`10d2720`](https://github.com/backstage/backstage/commit/10d2720): Keep the TechDocs LightBox addon's image viewer out of an app's initial bundle by loading it with the first documentation page.

### `@backstage/plugin-techdocs-react` (1.3.14 → [1.5.1-next.1](../../changelogs/@backstage/plugin-techdocs-react.md#151-next1))

#### 1.5.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

#### 1.4.0

##### Minor Changes

- [`4d4f987`](https://github.com/backstage/backstage/commit/4d4f987): Add engine abstraction layer for multi-engine TechDocs support. Introduces `--engine` flag, engine config map, generator registry with `backstage.io/techdocs-engine` annotation support, `engine` field in `techdocs_metadata.json`, `serve:raw` command, and live-reload adapter interface. MkDocs remains the default with no behavior change.

  The built-in generator is now registered under `mkdocs`; the previous `techdocs` key is kept as an alias, so existing `generators.register('techdocs', ...)` calls continue to work. The CLI's `--engine` flag takes precedence over the `backstage.io/techdocs-engine` annotation for all commands, and `serve:mkdocs` and the `--mkdocs-parameter-*` flags now print deprecation warnings.

##### Patch Changes

- [`f624dc6`](https://github.com/backstage/backstage/commit/f624dc6): Fixed Material UI styles for TechDocs addons in module-federated applications.
- [`450dd64`](https://github.com/backstage/backstage/commit/450dd64): Isolated TechDocs addons in individual Suspense boundaries so that a lazy addon no longer hides the surrounding reader while it loads.
- [`7a4f545`](https://github.com/backstage/backstage/commit/7a4f545): Prevented TechDocs content from briefly appearing before page styles load.

#### 1.3.16-next.2

##### Patch Changes

- [`450dd64`](https://github.com/backstage/backstage/commit/450dd64): Isolated TechDocs addons in individual Suspense boundaries so that a lazy addon no longer hides the surrounding reader while it loads.

#### 1.3.16-next.1

##### Patch Changes

- [`f624dc6`](https://github.com/backstage/backstage/commit/f624dc6): Fixed Material UI styles for TechDocs addons in module-federated applications.
- [`7a4f545`](https://github.com/backstage/backstage/commit/7a4f545): Prevented TechDocs content from briefly appearing before page styles load.

#### 1.3.15

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/test-utils` (1.7.21 → [1.8.1-next.2](../../changelogs/@backstage/test-utils.md#181-next2))

#### 1.8.1-next.0

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

#### 1.8.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

##### Patch Changes

- [`ee1c5af`](https://github.com/backstage/backstage/commit/ee1c5af): `registerMswTestHooks` now also fails tests on unhandled requests when used with msw 3.

#### 1.7.22

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

#### 1.7.22-next.1

##### Patch Changes

- [`279fdf6`](https://github.com/backstage/backstage/commit/279fdf6): Declared the DOM Testing Library dependency required by React Testing Library.

### `@backstage/version-bridge` (1.0.12 → [1.1.0](../../changelogs/@backstage/version-bridge.md#110))

#### 1.1.0

##### Minor Changes

- [`4bbc7a9`](https://github.com/backstage/backstage/commit/4bbc7a9): Removed explicit support for React 17: the peer dependency range for `react`, `react-dom` and `@types/react` is now `^18.0.0`. React 17 is no longer tested or guaranteed to work, although it may continue to work in some cases. See the [migration guide](https://backstage.io/docs/frontend-system/architecture/migrations#157).

### `@techdocs/cli` (1.11.4 → [1.15.1-next.1](../../changelogs/@techdocs/cli.md#1151-next1))

#### 1.15.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): Add Zensical support to `serve`, `serve:raw` and `generate` via `--engine zensical` (or the `backstage.io/techdocs-engine` annotation in `catalog-info.yaml`), including live reload in the preview app. The default `--docker-image` is now chosen per engine instead of always being `spotify/techdocs`, and matches the image the TechDocs backend uses for that engine, so MkDocs previews now use `spotify/techdocs:v1.2.8` instead of `latest`. Passing `--docker-image` explicitly behaves as before.

  The `serve` flags `--mkdocs-port`, `--mkdocs-config-file-name` and `--mkdocs-parameter-*` are deprecated in favor of `--engine-port`, `--config-file-name` and `--parameter-*`. If both the old and new flag are given, the new one wins and the warning says the old one is ignored.

##### Patch Changes

- [`bc73976`](https://github.com/backstage/backstage/commit/bc73976): Restricts `markdown_extensions` in `mkdocs.yml` to known extension names before documentation generation, in both the MkDocs and Zensical engines. Extension names outside the permitted set are removed from the configuration with a warning. Allow additional extensions, for example from a custom build image, with the new `techdocs.generator.mkdocs.dangerouslyAllowAdditionalExtensions` configuration, or the `--dangerouslyAllowAdditionalExtensions` flag when using the TechDocs CLI.

#### 1.14.2-next.1

##### Patch Changes

- Bumped version to account for a patch release.

#### 1.14.1-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 1.14.0-next.0

##### Minor Changes

- [`a4604d2`](https://github.com/backstage/backstage/commit/a4604d2): Add Zensical support to `serve`, `serve:raw` and `generate` via `--engine zensical` (or the `backstage.io/techdocs-engine` annotation in `catalog-info.yaml`), including live reload in the preview app. The default `--docker-image` is now chosen per engine instead of always being `spotify/techdocs`, and matches the image the TechDocs backend uses for that engine, so MkDocs previews now use `spotify/techdocs:v1.2.8` instead of `latest`. Passing `--docker-image` explicitly behaves as before.

  The `serve` flags `--mkdocs-port`, `--mkdocs-config-file-name` and `--mkdocs-parameter-*` are deprecated in favor of `--engine-port`, `--config-file-name` and `--parameter-*`. If both the old and new flag are given, the new one wins and the warning says the old one is ignored.

#### 1.13.0

##### Minor Changes

- [`4d4f987`](https://github.com/backstage/backstage/commit/4d4f987): Add engine abstraction layer for multi-engine TechDocs support. Introduces `--engine` flag, engine config map, generator registry with `backstage.io/techdocs-engine` annotation support, `engine` field in `techdocs_metadata.json`, `serve:raw` command, and live-reload adapter interface. MkDocs remains the default with no behavior change.

  The built-in generator is now registered under `mkdocs`; the previous `techdocs` key is kept as an alias, so existing `generators.register('techdocs', ...)` calls continue to work. The CLI's `--engine` flag takes precedence over the `backstage.io/techdocs-engine` annotation for all commands, and `serve:mkdocs` and the `--mkdocs-parameter-*` flags now print deprecation warnings.

#### 1.12.0

##### Minor Changes

- [`57205a0`](https://github.com/backstage/backstage/commit/57205a0): Added a `--dangerouslyAllowAdditionalKeys` option to `techdocs-cli generate`
- [`c4976e0`](https://github.com/backstage/backstage/commit/c4976e0): The `generate` command now automatically computes a sha256 content hash of the generated site output and stores it as the etag in `techdocs_metadata.json` when no `--etag` value is explicitly provided.

  Added `--skip-if-unchanged` flag to `publish` that compares the local etag against the remote etag before uploading. When they match, the publish step is skipped entirely. This avoids redundant uploads in CI pipelines when docs haven't changed between builds.

##### Patch Changes

- [`de92fae`](https://github.com/backstage/backstage/commit/de92fae): Fixed an issue where `techdocs-cli serve` would silently stop detecting documentation changes and no longer refresh the browser when the Python environment (TechDocs container image or local) contains `click` 8.3.x. The CLI now explicitly enables MkDocs live reload when serving.
- [`4441911`](https://github.com/backstage/backstage/commit/4441911): Improved MkDocs configuration file handling.

#### 1.11.5-next.1

##### Patch Changes

- [`4441911`](https://github.com/backstage/backstage/commit/4441911): Improved MkDocs configuration file handling.

## Other patch version bumps

### `@backstage/catalog-client` (1.16.1 → [1.16.4](../../changelogs/@backstage/catalog-client.md#1164))

#### 1.16.4

##### Patch Changes

- [`9c76a81`](https://github.com/backstage/backstage/commit/9c76a81): Documented that the `entities/by-query` endpoint currently applies only the first `orderField`; any additional order fields are ignored. Updated the OpenAPI spec parameter description and the Software Catalog API docs accordingly. No behavior change. Refs #17560.

#### 1.16.3

##### Patch Changes

- [`6c74f3f`](https://github.com/backstage/backstage/commit/6c74f3f): Fixed the conversion of legacy filters that happens when a request has both a `filter` and a `query`, so that it matches the semantics of the legacy filter query parameter. Empty filters no longer turn into a predicate that matches nothing, empty records no longer match everything, and string values take precedence over `CATALOG_FILTER_EXISTS` for the same key.
- [`aeb9393`](https://github.com/backstage/backstage/commit/aeb9393): The `InMemoryCatalogClient` test utility now matches entities the same way as the catalog backend. Both `filter` and `query` are evaluated against the same search rows that the backend builds for its search table, instead of `query` being evaluated against raw entity JSON. This affects `getEntities`, `getEntitiesByRefs`, `queryEntities`, `streamEntities`, and `getEntityFacets`.

  This fixes several cases where the fake returned different results than a real catalog, which may change the outcome of existing tests:

  - Relation shorthand such as `{ 'relations.hasMember': 'user:default/alice' }` now works in `query`, including with `$in`, `$hasPrefix`, `$exists`, `$contains`, and logical operators.
  - Field keys are matched case-insensitively in both `filter` and `query`. For example, `{ 'spec.dependsOn': ... }` previously never matched in `filter`, and `{ 'METADATA.NAME': ... }` never matched in `query`.
  - Entities without a `metadata.namespace` now match `{ 'metadata.namespace': 'default' }` in `query`.
  - Values longer than 200 characters can no longer be matched by value, but still satisfy `$exists: true`, as in the backend.
  - `metadata.name`, `metadata.namespace`, and `metadata.uid` always satisfy `$exists: true`, even when the entity has no value for them.
  - Predicates that the backend does not support are now rejected up front with an `InputError`, even when no entities would be evaluated. For example, an object `$contains` on any field other than `relations`, or a `relations` `$contains` without a `type`.
  - Entities that have keys differing only in casing, such as `spec.foo` and `spec.Foo`, now cause an `InputError` when matched, since the backend refuses to store such entities.

- [`e844921`](https://github.com/backstage/backstage/commit/e844921): `streamEntities` no longer asks the catalog backend to compute the total number of matching items, since that count is never part of the streamed result. This also applies to the catalog service in `@backstage/plugin-catalog-node`, which delegates to the client. The `totalItems` option of `StreamEntitiesRequest` is now deprecated and ignored.

#### 1.16.2

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/catalog-model` (1.10.0 → [1.10.3](../../changelogs/@backstage/catalog-model.md#1103))

#### 1.10.2

##### Patch Changes

- [`f487744`](https://github.com/backstage/backstage/commit/f487744): Switched to version 4 of `zod` for internal validation. Error messages for invalid catalog model layer operations now use the updated `zod` wording.

  This package no longer pulls in version 3 of `zod`. If your own packages use `zod` without declaring it as a dependency, they may now get version 4 instead, so make sure to add it to their `package.json` explicitly.

#### 1.10.1

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.
- [`61809fe`](https://github.com/backstage/backstage/commit/61809fe): Allow independently registered catalog model sources to share identical layers, while reporting a clear error for conflicting layers with the same ID.
- [`78656f8`](https://github.com/backstage/backstage/commit/78656f8): Fixed several issues in the alpha catalog model layer system. Schema updates now preserve sibling field validation when changing a property named `type`, support deleting inherited fields and constraints, and retain literal JSON values in `const` and `default`. Kind schemas without an explicit root type retain their fields, and invalid combined schemas are rejected during model compilation. Empty kind descriptions and reverse relation titles are now applied correctly.

### `@backstage/config` (1.3.8 → [1.3.11](../../changelogs/@backstage/config.md#1311))

#### 1.3.10

##### Patch Changes

- [`e156078`](https://github.com/backstage/backstage/commit/e156078): Reading a number from a configuration value that is an empty or whitespace-only string now fails with a clear conversion error, instead of silently returning `0`. Numeric strings, including ones with surrounding whitespace such as `'  42  '`, continue to be parsed as expected.

#### 1.3.9

##### Patch Changes

- [`1134d4b`](https://github.com/backstage/backstage/commit/1134d4b): Fixed reading a duration from configuration so that an all-zero ISO 8601 duration (such as `PT0S`) now yields a consistent zero value instead of an empty result.

### `@backstage/config-loader` (1.11.2 → [1.11.5](../../changelogs/@backstage/config-loader.md#1115))

#### 1.11.4

##### Patch Changes

- [`e5b7381`](https://github.com/backstage/backstage/commit/e5b7381): Config schemas now compile in roughly half the time, by skipping Ajv's code optimizer. The compiled validators only run a few times per process, so the optimized code never paid for itself. This speeds up backend startup, which compiles the full config schema, for example to find the secret config values to redact from logs.

### `@backstage/core-app-api` (1.20.4 → [1.20.9-next.2](../../changelogs/@backstage/core-app-api.md#1209-next2))

#### 1.20.9-next.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

#### 1.20.9-next.1

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.

#### 1.20.9-next.0

##### Patch Changes

- Bumped version to account for a patch release.

#### 1.20.8-next.0

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

#### 1.20.7

##### Patch Changes

- [`9c97ff4`](https://github.com/backstage/backstage/commit/9c97ff4): Fixed the OAuth "Login Required" popup (`OAuthRequestDialog`) appearing after a transient network failure during a background token refresh — for example right after the machine wakes from sleep, when the session has not actually expired.
- [`25297de`](https://github.com/backstage/backstage/commit/25297de): Fixed translation subscriptions failing when an abandoned language load rejects after switching to a language whose translations are already available.
- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Backstage UI links and collections now use client-side navigation at their consuming route scope, and apps with a custom `Router` that provides no React Router context render without failing at startup. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.
- [`7285912`](https://github.com/backstage/backstage/commit/7285912): Translation snapshots now provide `t` while resources are loading, using available messages and language fallbacks. Check `ready` before rendering to wait for the selected language.
- [`8688124`](https://github.com/backstage/backstage/commit/8688124): Fix unexpected sign-in prompts when multiple tabs refresh a session at the same time with an auth provider that rotates refresh tokens. Refresh requests are coordinated across tabs in browsers that support the Web Locks API.

#### 1.20.7-next.2

##### Patch Changes

- [`25297de`](https://github.com/backstage/backstage/commit/25297de): Fixed translation subscriptions failing when an abandoned language load rejects after switching to a language whose translations are already available.
- [`2aa14e3`](https://github.com/backstage/backstage/commit/2aa14e3): Backstage UI links and collections now use client-side navigation at their consuming route scope, and apps with a custom `Router` that provides no React Router context render without failing at startup. See the [1.57 migration notes](https://backstage.io/docs/frontend-system/architecture/migrations#157) for detailed migration steps.
- [`8688124`](https://github.com/backstage/backstage/commit/8688124): Fix unexpected sign-in prompts when multiple tabs refresh a session at the same time with an auth provider that rotates refresh tokens. Refresh requests are coordinated across tabs in browsers that support the Web Locks API.

#### 1.20.7-next.1

##### Patch Changes

- [`9c97ff4`](https://github.com/backstage/backstage/commit/9c97ff4): Fixed the OAuth "Login Required" popup (`OAuthRequestDialog`) appearing after a transient network failure during a background token refresh — for example right after the machine wakes from sleep, when the session has not actually expired.

#### 1.20.5

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

### `@backstage/plugin-search-backend` (2.1.6 → [2.1.10-next.0](../../changelogs/@backstage/plugin-search-backend.md#2110-next0))

#### 2.1.7

##### Patch Changes

- [`b11c9b4`](https://github.com/backstage/backstage/commit/b11c9b4): Fixed a bug where the search engine could receive an unfiltered query when no document types were permitted.

#### 2.1.7-next.0

##### Patch Changes

- [`b11c9b4`](https://github.com/backstage/backstage/commit/b11c9b4): Fixed a bug where the search engine could receive an unfiltered query when no document types were permitted.

### `@backstage/plugin-search-backend-node` (1.4.7 → [1.4.11-next.0](../../changelogs/@backstage/plugin-search-backend-node.md#1411-next0))

#### 1.4.8

##### Patch Changes

- [`736d84e`](https://github.com/backstage/backstage/commit/736d84e): Use locale-insensitive Unicode casing for consistent string handling across environments.

## Excluded dependency updates

- `@backstage/cli-module-config` (0.1.6 → [0.1.10-next.1](../../changelogs/@backstage/cli-module-config.md#0110-next1))
- `@backstage/cli-module-github` (0.1.4 → [0.1.7-next.1](../../changelogs/@backstage/cli-module-github.md#017-next1))
- `@backstage/cli-module-translations` (0.1.4 → [0.1.7-next.1](../../changelogs/@backstage/cli-module-translations.md#017-next1))
- `@backstage/plugin-app-node` (0.1.48 → [0.1.52-next.0](../../changelogs/@backstage/plugin-app-node.md#0152-next0))
- `@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.17 → [0.5.21-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-backstage-openapi.md#0521-next1))
- `@backstage/plugin-catalog-backend-module-gcp` (0.3.22 → [0.3.26-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gcp.md#0326-next1))
- `@backstage/plugin-catalog-backend-module-gerrit` (0.3.17 → [0.3.21-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-gerrit.md#0321-next2))
- `@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.24 → [0.2.28-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab-org.md#0228-next1))
- `@backstage/plugin-catalog-backend-module-logs` (0.1.25 → [0.1.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-logs.md#0129-next0))
- `@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.3 → [0.1.7-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph-incremental.md#017-next1))
- `@backstage/plugin-catalog-backend-module-openapi` (0.2.25 → [0.2.29-next.2](../../changelogs/@backstage/plugin-catalog-backend-module-openapi.md#0229-next2))
- `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.23 → [0.2.27-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-scaffolder-entity-model.md#0227-next1))
- `@backstage/plugin-catalog-node` (2.2.4 → [4.0.0-next.1](../../changelogs/@backstage/plugin-catalog-node.md#400-next1))
- `@backstage/plugin-catalog-unprocessed-entities-common` (0.0.16 → [0.0.19](../../changelogs/@backstage/plugin-catalog-unprocessed-entities-common.md#0019))
- `@backstage/plugin-devtools-backend` (0.5.20 → [0.5.24-next.0](../../changelogs/@backstage/plugin-devtools-backend.md#0524-next0))
- `@backstage/plugin-devtools-common` (0.1.25 → [0.1.28](../../changelogs/@backstage/plugin-devtools-common.md#0128))
- `@backstage/plugin-events-backend-module-aws-sqs` (0.4.25 → [0.4.29-next.0](../../changelogs/@backstage/plugin-events-backend-module-aws-sqs.md#0429-next0))
- `@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.34 → [0.2.38-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-cloud.md#0238-next0))
- `@backstage/plugin-events-backend-module-bitbucket-server` (0.1.15 → [0.1.19-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-server.md#0119-next0))
- `@backstage/plugin-events-backend-module-gerrit` (0.2.34 → [0.2.38-next.0](../../changelogs/@backstage/plugin-events-backend-module-gerrit.md#0238-next0))
- `@backstage/plugin-events-backend-module-kafka` (0.3.7 → [0.3.11-next.0](../../changelogs/@backstage/plugin-events-backend-module-kafka.md#0311-next0))
- `@backstage/plugin-events-backend-test-utils` (0.1.58 → [0.1.62-next.0](../../changelogs/@backstage/plugin-events-backend-test-utils.md#0162-next0))
- `@backstage/plugin-gateway-backend` (1.1.8 → [1.1.12-next.0](../../changelogs/@backstage/plugin-gateway-backend.md#1112-next0))
- `@backstage/plugin-notifications-common` (0.2.3 → [0.2.6](../../changelogs/@backstage/plugin-notifications-common.md#026))
- `@backstage/plugin-permission-backend` (0.7.15 → [0.7.19-next.1](../../changelogs/@backstage/plugin-permission-backend.md#0719-next1))
- `@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.22 → [0.2.26-next.1](../../changelogs/@backstage/plugin-permission-backend-module-allow-all-policy.md#0226-next1))
- `@backstage/plugin-permission-common` (0.9.10 → [0.9.13](../../changelogs/@backstage/plugin-permission-common.md#0913))
- `@backstage/plugin-permission-node` (0.11.3 → [0.11.7-next.0](../../changelogs/@backstage/plugin-permission-node.md#0117-next0))
- `@backstage/plugin-proxy-node` (0.1.18 → [0.1.22-next.0](../../changelogs/@backstage/plugin-proxy-node.md#0122-next0))
- `@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.24 → [0.2.28-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-gerrit.md#0228-next2))
- `@backstage/plugin-scaffolder-backend-module-gitea` (0.2.24 → [0.2.28-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitea.md#0228-next2))
- `@backstage/plugin-scaffolder-backend-module-notifications` (0.1.25 → [0.1.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-notifications.md#0129-next1))
- `@backstage/plugin-scaffolder-backend-module-rails` (0.5.24 → [0.5.28-next.2](../../changelogs/@backstage/plugin-scaffolder-backend-module-rails.md#0528-next2))
- `@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.23 → [0.3.27-next.0](../../changelogs/@backstage/plugin-search-backend-module-stack-overflow-collator.md#0327-next0))
- `@backstage/plugin-search-common` (1.2.24 → [1.2.27](../../changelogs/@backstage/plugin-search-common.md#1227))
- `@backstage/plugin-signals-node` (0.2.4 → [0.2.8-next.0](../../changelogs/@backstage/plugin-signals-node.md#028-next0))
