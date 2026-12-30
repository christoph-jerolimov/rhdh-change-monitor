# RHDH Release next (Backstage 1.59.0-next.1)

## Compared to 1.54.7 (RHDH 2.1)

17 added, 0 removed, 210 upgraded, 0 unchanged.

⚠️ Need extra attention: 11 major, 38 0.x minor, 5 0.0.x patch.

### ⚠️ Major version bumps

| Package | 1.54.7 | 1.59.0-next.1 |
| --- | --- | --- |
| `@backstage/frontend-app-api` | **0.16.7** | **1.0.3-next.1** |
| `@backstage/frontend-dev-utils` | **0.1.5** | **1.0.2-next.1** |
| `@backstage/frontend-plugin-api` | **0.18.0** | **1.1.1-next.0** |
| `@backstage/frontend-test-utils` | **0.6.3** | **1.0.2-next.1** |
| `@backstage/plugin-catalog-backend` | **3.9.1** | **4.1.1-next.1** |
| `@backstage/plugin-catalog-node` | **2.2.4** | **5.0.0-next.1** |
| `@backstage/plugin-catalog-react` | **3.2.2** | **4.1.1-next.1** |
| `@backstage/plugin-scaffolder-node` | **0.13.6** | **3.0.0-next.1** |
| `@backstage/plugin-scaffolder-react` | **2.0.3** | **3.1.1-next.1** |
| `@backstage/plugin-search-backend-module-elasticsearch` | **1.8.7** | **2.0.4-next.1** |
| `@backstage/plugin-techdocs-node` | **1.15.4** | **2.4.1-next.1** |

### 🆕 Added packages

| Package | Version |
| --- | --- |
| `@backstage/backend-openapi-test-utils` | 0.0.2-next.0 |
| `@backstage/cli-module-ai` | 0.1.2-next.1 |
| `@backstage/cli-module-catalog` | 0.2.3-next.1 |
| `@backstage/cli-module-eslint` | 0.1.2-next.1 |
| `@backstage/cli-module-oxlint` | 0.1.2-next.0 |
| `@backstage/cli-module-package-manager-yarn` | 0.1.7-next.0 |
| `@backstage/cli-module-plugin-analyzer` | 0.1.1-next.1 |
| `@backstage/cli-module-report-api` | 0.1.0-next.1 |
| `@backstage/cli-module-scaffolder` | 0.2.3-next.1 |
| `@backstage/cli-module-search` | 0.2.3-next.1 |
| `@backstage/frontend-adapter-react-router-v6` | 0.2.2-next.0 |
| `@backstage/frontend-adapter-react-router-v7` | 0.2.2-next.0 |
| `@backstage/frontend-adapter-tanstack-router` | 0.3.1-next.0 |
| `@backstage/plugin-scaffolder-backend-module-workspace-database` | 0.1.4-next.0 |
| `@backstage/plugin-techdocs-backend-module-zensical` | 0.1.4-next.1 |
| `@backstage/repo-tools-defaults` | 0.0.1-next.1 |
| `@backstage/ui-devx` | 0.1.1-next.0 |

### Version bumps

| Package | 1.54.7 | 1.59.0-next.1 | Type |
| --- | --- | --- | --- |
| `@backstage/app-defaults` | 1.7.11 | 1.8.2-next.1 | Minor |
| `@backstage/backend-app-api` | 1.7.3 | 1.9.2-next.1 | Minor |
| `@backstage/backend-defaults` | 0.17.8 | 0.20.1-next.1 | Minor ⚠️ |
| `@backstage/backend-dev-utils` | 0.1.7 | 0.1.8 | Patch |
| `@backstage/backend-dynamic-feature-service` | 0.8.6 | 0.9.1-next.1 | Minor ⚠️ |
| `@backstage/backend-openapi-utils` | 0.7.1 | 0.8.1-next.1 | Minor ⚠️ |
| `@backstage/backend-plugin-api` | 1.10.0 | 1.13.0-next.1 | Minor |
| `@backstage/backend-test-utils` | 1.11.6 | 1.14.0-next.1 | Minor |
| `@backstage/catalog-client` | 1.16.1 | 1.16.6-next.0 | Patch |
| `@backstage/catalog-model` | 1.10.0 | 1.10.5-next.0 | Patch |
| `@backstage/cli` | 0.36.5 | 0.37.1-next.1 | Minor ⚠️ |
| `@backstage/cli-common` | 0.3.0 | 0.4.1-next.1 | Minor ⚠️ |
| `@backstage/cli-defaults` | 0.1.5 | 0.1.10-next.0 | Patch |
| `@backstage/cli-module-actions` | 0.1.3 | 0.1.7-next.1 | Patch |
| `@backstage/cli-module-auth` | 0.1.4 | 0.1.8-next.1 | Patch |
| `@backstage/cli-module-build` | 0.1.7 | 0.2.1-next.1 | Minor ⚠️ |
| `@backstage/cli-module-config` | 0.1.6 | 0.1.11-next.1 | Patch |
| `@backstage/cli-module-github` | 0.1.4 | 0.1.8-next.0 | Patch |
| `@backstage/cli-module-info` | 0.1.4 | 0.1.8-next.0 | Patch |
| `@backstage/cli-module-lint` | 0.1.5 | 0.2.1-next.0 | Minor ⚠️ |
| `@backstage/cli-module-maintenance` | 0.1.4 | 0.1.9-next.1 | Patch |
| `@backstage/cli-module-migrate` | 0.2.1 | 0.2.5-next.1 | Patch |
| `@backstage/cli-module-new` | 0.1.6 | 0.1.11-next.1 | Patch |
| `@backstage/cli-module-test-jest` | 0.1.5 | 0.1.10-next.1 | Patch |
| `@backstage/cli-module-translations` | 0.1.4 | 0.1.8-next.0 | Patch |
| `@backstage/cli-node` | 0.3.4 | 0.5.0-next.1 | Minor ⚠️ |
| `@backstage/config` | 1.3.8 | 1.3.13-next.0 | Patch |
| `@backstage/config-loader` | 1.11.2 | 1.11.7-next.1 | Patch |
| `@backstage/connections` | 0.3.0 | 0.5.1-next.0 | Minor ⚠️ |
| `@backstage/core-app-api` | 1.20.4 | 1.20.10-next.1 | Patch |
| `@backstage/core-compat-api` | 0.5.14 | 0.6.2-next.1 | Minor ⚠️ |
| `@backstage/core-components` | 0.18.13 | 0.18.18-next.1 | Patch |
| `@backstage/core-plugin-api` | 1.12.9 | 1.13.2-next.0 | Minor |
| `@backstage/create-app` | 0.9.1 | 0.9.6-next.1 | Patch |
| `@backstage/dev-utils` | 1.1.26 | 1.2.2-next.1 | Minor |
| `@backstage/e2e-test-utils` | 0.1.2 | 0.1.3 | Patch |
| `@backstage/errors` | 1.3.1 | 1.4.2-next.0 | Minor |
| `@backstage/eslint-plugin` | 0.3.2 | 0.4.1-next.0 | Minor ⚠️ |
| `@backstage/filter-predicates` | 0.1.4 | 0.2.3-next.0 | Minor ⚠️ |
| `@backstage/frontend-app-api` | **0.16.7** | **1.0.3-next.1** | Major ⚠️ |
| `@backstage/frontend-defaults` | 0.5.5 | 0.5.10-next.1 | Patch |
| `@backstage/frontend-dev-utils` | **0.1.5** | **1.0.2-next.1** | Major ⚠️ |
| `@backstage/frontend-dynamic-feature-loader` | 0.1.15 | 0.1.20-next.0 | Patch |
| `@backstage/frontend-plugin-api` | **0.18.0** | **1.1.1-next.0** | Major ⚠️ |
| `@backstage/frontend-test-utils` | **0.6.3** | **1.0.2-next.1** | Major ⚠️ |
| `@backstage/integration` | 2.1.1 | 2.4.1-next.0 | Minor |
| `@backstage/integration-aws-node` | 0.2.1 | 0.2.6-next.0 | Patch |
| `@backstage/integration-react` | 1.2.21 | 1.3.2-next.0 | Minor |
| `@backstage/module-federation-common` | 0.1.4 | 0.1.9-next.0 | Patch |
| `@backstage/plugin-api-docs` | 0.14.4 | 0.14.11-next.1 | Patch |
| `@backstage/plugin-api-docs-module-protoc-gen-doc` | 0.1.11 | 0.1.12 | Patch |
| `@backstage/plugin-app` | 0.5.2 | 0.6.3-next.1 | Minor ⚠️ |
| `@backstage/plugin-app-backend` | 0.5.17 | 0.5.22-next.1 | Patch |
| `@backstage/plugin-app-module-user-settings` | 0.1.1 | 0.1.6-next.1 | Patch |
| `@backstage/plugin-app-node` | 0.1.48 | 0.1.53-next.0 | Patch |
| `@backstage/plugin-app-react` | 0.2.6 | 0.3.2-next.0 | Minor ⚠️ |
| `@backstage/plugin-app-visualizer` | 0.2.7 | 0.2.12-next.1 | Patch |
| `@backstage/plugin-auth` | 0.1.11 | 0.1.16-next.1 | Patch |
| `@backstage/plugin-auth-backend` | 0.30.0 | 0.32.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-auth-backend-module-atlassian-provider` | 0.4.18 | 0.5.3-next.0 | Minor ⚠️ |
| `@backstage/plugin-auth-backend-module-auth0-provider` | 0.4.4 | 0.4.10-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-aws-alb-provider` | 0.4.19 | 0.5.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-auth-backend-module-azure-easyauth-provider` | 0.2.23 | 0.2.28-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-bitbucket-provider` | 0.3.18 | 0.3.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-bitbucket-server-provider` | 0.2.18 | 0.2.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-cloudflare-access-provider` | 0.4.18 | 0.5.5-next.1 | Minor ⚠️ |
| `@backstage/plugin-auth-backend-module-gcp-iap-provider` | 0.4.18 | 0.4.23-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-github-provider` | 0.5.6 | 0.5.11-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-gitlab-provider` | 0.4.6 | 0.4.11-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-google-provider` | 0.3.18 | 0.3.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-guest-provider` | 0.2.22 | 0.2.27-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-microsoft-provider` | 0.3.18 | 0.3.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-oauth2-provider` | 0.4.18 | 0.4.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` | 0.3.2 | 0.3.7-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-oidc-provider` | 0.4.20 | 0.4.25-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-okta-provider` | 0.2.18 | 0.2.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-onelogin-provider` | 0.3.18 | 0.3.23-next.0 | Patch |
| `@backstage/plugin-auth-backend-module-openshift-provider` | 0.1.10 | 0.1.15-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-pinniped-provider` | 0.3.17 | 0.3.22-next.1 | Patch |
| `@backstage/plugin-auth-backend-module-vmware-cloud-provider` | 0.5.17 | 0.5.22-next.1 | Patch |
| `@backstage/plugin-auth-node` | 0.7.5 | 0.8.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-auth-react` | 0.1.30 | 0.1.35-next.1 | Patch |
| `@backstage/plugin-bitbucket-cloud-common` | 0.3.12 | 0.3.17-next.0 | Patch |
| `@backstage/plugin-catalog` | 2.0.8 | 2.2.1-next.1 | Minor |
| `@backstage/plugin-catalog-backend` | **3.9.1** | **4.1.1-next.1** | Major ⚠️ |
| `@backstage/plugin-catalog-backend-module-ai-model` | 0.1.3 | 0.1.8-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-aws` | 0.4.27 | 0.4.32-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-azure` | 0.3.21 | 0.3.27-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-backstage-openapi` | 0.5.17 | 0.5.22-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-bitbucket-cloud` | 0.5.14 | 0.5.19-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-bitbucket-server` | 0.5.14 | 0.5.19-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-gcp` | 0.3.22 | 0.3.27-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-gerrit` | 0.3.17 | 0.3.22-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-gitea` | 0.1.15 | 0.1.20-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-github` | 0.13.5 | 0.14.5-next.1 | Minor ⚠️ |
| `@backstage/plugin-catalog-backend-module-github-org` | 0.3.25 | 0.3.30-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-gitlab` | 0.8.7 | 0.8.13-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-gitlab-org` | 0.2.24 | 0.2.29-next.0 | Patch |
| `@backstage/plugin-catalog-backend-module-incremental-ingestion` | 0.7.15 | 0.9.3-next.1 | Minor ⚠️ |
| `@backstage/plugin-catalog-backend-module-ldap` | 0.12.8 | 0.13.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-catalog-backend-module-logs` | 0.1.25 | 0.1.30-next.0 | Patch |
| `@backstage/plugin-catalog-backend-module-msgraph` | 0.10.5 | 0.10.10-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-msgraph-incremental` | 0.1.3 | 0.1.8-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-openapi` | 0.2.25 | 0.2.30-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-puppetdb` | 0.2.25 | 0.2.30-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` | 0.2.23 | 0.2.28-next.1 | Patch |
| `@backstage/plugin-catalog-backend-module-unprocessed` | 0.6.15 | 0.6.20-next.1 | Patch |
| `@backstage/plugin-catalog-common` | 1.1.10 | 1.2.4-next.0 | Minor |
| `@backstage/plugin-catalog-graph` | 0.6.7 | 0.7.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-catalog-import` | 0.13.17 | 0.13.22-next.1 | Patch |
| `@backstage/plugin-catalog-node` | **2.2.4** | **5.0.0-next.1** | Major ⚠️ |
| `@backstage/plugin-catalog-react` | **3.2.2** | **4.1.1-next.1** | Major ⚠️ |
| `@backstage/plugin-catalog-unprocessed-entities` | 0.2.34 | 0.2.39-next.1 | Patch |
| `@backstage/plugin-catalog-unprocessed-entities-common` | 0.0.16 | 0.0.21-next.0 | Patch ⚠️ |
| `@backstage/plugin-config-schema` | 0.1.83 | 0.1.88-next.1 | Patch |
| `@backstage/plugin-devtools` | 0.1.42 | 0.1.47-next.1 | Patch |
| `@backstage/plugin-devtools-backend` | 0.5.20 | 0.5.25-next.1 | Patch |
| `@backstage/plugin-devtools-common` | 0.1.25 | 0.1.30-next.0 | Patch |
| `@backstage/plugin-devtools-react` | 0.2.5 | 0.2.10-next.0 | Patch |
| `@backstage/plugin-events-backend` | 0.6.5 | 0.6.10-next.1 | Patch |
| `@backstage/plugin-events-backend-module-aws-sqs` | 0.4.25 | 0.4.30-next.1 | Patch |
| `@backstage/plugin-events-backend-module-azure` | 0.2.34 | 0.3.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-events-backend-module-bitbucket-cloud` | 0.2.34 | 0.2.39-next.0 | Patch |
| `@backstage/plugin-events-backend-module-bitbucket-server` | 0.1.15 | 0.1.20-next.0 | Patch |
| `@backstage/plugin-events-backend-module-gerrit` | 0.2.34 | 0.2.39-next.0 | Patch |
| `@backstage/plugin-events-backend-module-github` | 0.4.15 | 0.5.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-events-backend-module-gitlab` | 0.3.15 | 0.4.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-events-backend-module-google-pubsub` | 0.2.6 | 0.2.11-next.1 | Patch |
| `@backstage/plugin-events-backend-module-kafka` | 0.3.7 | 0.3.12-next.1 | Patch |
| `@backstage/plugin-events-backend-test-utils` | 0.1.58 | 0.1.63-next.0 | Patch |
| `@backstage/plugin-events-node` | 0.4.25 | 0.5.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-gateway-backend` | 1.1.8 | 1.1.13-next.0 | Patch |
| `@backstage/plugin-home` | 0.9.9 | 0.9.14-next.1 | Patch |
| `@backstage/plugin-home-react` | 0.1.41 | 0.1.46-next.1 | Patch |
| `@backstage/plugin-kubernetes` | 0.12.22 | 0.12.27-next.1 | Patch |
| `@backstage/plugin-kubernetes-backend` | 0.21.10 | 0.22.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-kubernetes-cluster` | 0.0.40 | 0.0.45-next.1 | Patch ⚠️ |
| `@backstage/plugin-kubernetes-common` | 0.9.12 | 0.10.1-next.0 | Minor ⚠️ |
| `@backstage/plugin-kubernetes-node` | 0.4.7 | 0.4.12-next.1 | Patch |
| `@backstage/plugin-kubernetes-react` | 0.5.23 | 0.7.1-next.1 | Minor ⚠️ |
| `@backstage/plugin-mcp-actions-backend` | 0.2.1 | 0.2.6-next.1 | Patch |
| `@backstage/plugin-mui-to-bui` | 0.2.10 | 0.2.15-next.1 | Patch |
| `@backstage/plugin-notifications` | 0.5.20 | 0.6.4-next.1 | Minor ⚠️ |
| `@backstage/plugin-notifications-backend` | 0.6.8 | 0.6.13-next.1 | Patch |
| `@backstage/plugin-notifications-backend-module-email` | 0.3.24 | 0.3.29-next.1 | Patch |
| `@backstage/plugin-notifications-backend-module-slack` | 0.4.5 | 0.4.10-next.1 | Patch |
| `@backstage/plugin-notifications-common` | 0.2.3 | 0.2.8-next.0 | Patch |
| `@backstage/plugin-notifications-node` | 0.2.29 | 0.2.34-next.1 | Patch |
| `@backstage/plugin-org` | 0.7.8 | 0.8.3-next.1 | Minor ⚠️ |
| `@backstage/plugin-org-react` | 0.1.53 | 0.1.58-next.1 | Patch |
| `@backstage/plugin-permission-backend` | 0.7.15 | 0.7.20-next.1 | Patch |
| `@backstage/plugin-permission-backend-module-allow-all-policy` | 0.2.22 | 0.2.27-next.1 | Patch |
| `@backstage/plugin-permission-common` | 0.9.10 | 0.9.15-next.0 | Patch |
| `@backstage/plugin-permission-node` | 0.11.3 | 0.11.8-next.1 | Patch |
| `@backstage/plugin-permission-react` | 0.5.4 | 0.5.9-next.0 | Patch |
| `@backstage/plugin-proxy-backend` | 0.6.17 | 0.6.22-next.1 | Patch |
| `@backstage/plugin-proxy-node` | 0.1.18 | 0.1.23-next.0 | Patch |
| `@backstage/plugin-scaffolder` | 1.38.2 | 1.41.2-next.1 | Minor |
| `@backstage/plugin-scaffolder-backend` | 4.1.0 | 4.3.3-next.1 | Minor |
| `@backstage/plugin-scaffolder-backend-module-azure` | 0.2.25 | 0.2.30-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` | 0.3.10 | 0.3.15-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-bitbucket-server` | 0.2.25 | 0.2.30-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` | 0.3.25 | 0.3.30-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-cookiecutter` | 0.3.26 | 0.3.31-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-gcp` | 0.2.24 | 0.3.2-next.1 | Minor ⚠️ |
| `@backstage/plugin-scaffolder-backend-module-gerrit` | 0.2.24 | 0.2.29-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-gitea` | 0.2.24 | 0.2.29-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-github` | 0.9.13 | 0.10.6-next.1 | Minor ⚠️ |
| `@backstage/plugin-scaffolder-backend-module-gitlab` | 0.11.10 | 0.13.0-next.1 | Minor ⚠️ |
| `@backstage/plugin-scaffolder-backend-module-notifications` | 0.1.25 | 0.1.30-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-rails` | 0.5.24 | 0.5.29-next.1 | Patch |
| `@backstage/plugin-scaffolder-backend-module-sentry` | 0.3.7 | 0.4.4-next.1 | Minor ⚠️ |
| `@backstage/plugin-scaffolder-backend-module-yeoman` | 0.4.25 | 0.4.30-next.1 | Patch |
| `@backstage/plugin-scaffolder-common` | 2.2.3 | 2.4.2-next.0 | Minor |
| `@backstage/plugin-scaffolder-node` | **0.13.6** | **3.0.0-next.1** | Major ⚠️ |
| `@backstage/plugin-scaffolder-node-test-utils` | 0.3.14 | 0.3.19-next.1 | Patch |
| `@backstage/plugin-scaffolder-react` | **2.0.3** | **3.1.1-next.1** | Major ⚠️ |
| `@backstage/plugin-search` | 1.7.7 | 1.8.2-next.1 | Minor |
| `@backstage/plugin-search-backend` | 2.1.6 | 2.1.11-next.1 | Patch |
| `@backstage/plugin-search-backend-module-catalog` | 0.3.18 | 0.3.23-next.1 | Patch |
| `@backstage/plugin-search-backend-module-elasticsearch` | **1.8.7** | **2.0.4-next.1** | Major ⚠️ |
| `@backstage/plugin-search-backend-module-explore` | 0.3.17 | 0.3.22-next.1 | Patch |
| `@backstage/plugin-search-backend-module-pg` | 0.5.58 | 0.5.63-next.1 | Patch |
| `@backstage/plugin-search-backend-module-stack-overflow-collator` | 0.3.23 | 0.3.28-next.1 | Patch |
| `@backstage/plugin-search-backend-module-techdocs` | 0.4.17 | 0.4.22-next.1 | Patch |
| `@backstage/plugin-search-backend-node` | 1.4.7 | 1.4.12-next.1 | Patch |
| `@backstage/plugin-search-common` | 1.2.24 | 1.2.29-next.0 | Patch |
| `@backstage/plugin-search-react` | 1.11.7 | 1.13.1-next.1 | Minor |
| `@backstage/plugin-signals` | 0.0.34 | 0.0.39-next.1 | Patch ⚠️ |
| `@backstage/plugin-signals-backend` | 0.3.18 | 0.3.23-next.1 | Patch |
| `@backstage/plugin-signals-node` | 0.2.4 | 0.2.9-next.1 | Patch |
| `@backstage/plugin-signals-react` | 0.0.25 | 0.0.30-next.0 | Patch ⚠️ |
| `@backstage/plugin-techdocs` | 1.18.0 | 1.20.2-next.1 | Minor |
| `@backstage/plugin-techdocs-addons-test-utils` | 2.0.8 | 2.1.2-next.1 | Minor |
| `@backstage/plugin-techdocs-backend` | 2.2.4 | 2.5.1-next.1 | Minor |
| `@backstage/plugin-techdocs-common` | 0.1.1 | 0.1.5-next.0 | Patch |
| `@backstage/plugin-techdocs-module-addons-contrib` | 1.1.39 | 1.2.2-next.1 | Minor |
| `@backstage/plugin-techdocs-node` | **1.15.4** | **2.4.1-next.1** | Major ⚠️ |
| `@backstage/plugin-techdocs-react` | 1.3.14 | 1.5.2-next.1 | Minor |
| `@backstage/plugin-user-settings` | 0.9.6 | 0.9.11-next.1 | Patch |
| `@backstage/plugin-user-settings-backend` | 0.4.6 | 0.4.11-next.1 | Patch |
| `@backstage/plugin-user-settings-common` | 0.1.0 | 0.1.2-next.0 | Patch |
| `@backstage/release-manifests` | 0.0.14 | 0.0.17 | Patch ⚠️ |
| `@backstage/repo-tools` | 0.19.0 | 0.21.0-next.1 | Minor ⚠️ |
| `@backstage/test-utils` | 1.7.21 | 1.8.2-next.1 | Minor |
| `@backstage/theme` | 0.7.3 | 0.7.5 | Patch |
| `@backstage/types` | 1.2.2 | 1.3.0-next.0 | Minor |
| `@backstage/ui` | 0.17.1 | 0.20.2-next.1 | Minor ⚠️ |
| `@backstage/version-bridge` | 1.0.12 | 1.1.0 | Minor |
| `@techdocs/cli` | 1.11.4 | 1.15.2-next.1 | Minor |
