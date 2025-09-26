# IDP CI/CD Shell (Backstage + Argo Workflows)

A vendor‑neutral starter repo you can publish openly on GitHub so teams can **install, fork, and extend** a generic Internal Developer Platform (IDP) CI/CD workflow using **Backstage** + **Argo Workflows** (via Helm).

**Maintainer:** Jamaurice Holt (Senior DBA/Cloud Architect)  
**License:** MIT

## Highlights
- Clean, cloud‑agnostic Helm chart that installs reusable **WorkflowTemplates**, RBAC, and config
- Optional **Backstage** catalog + Software Template for golden paths
- **GitHub Actions** workflow to publish the Helm chart to **GitHub Pages**
- Friendly examples to get from zero → first workflow fast

## Architecture (High‑Level)
```
Developer → Git push → Backstage (optional scaffolding) →
Helm (this chart) installs/updates Argo WorkflowTemplates →
Argo Workflows runs CI/CD jobs on your Kubernetes cluster →
Artifacts & releases (container registry, chart repo, etc.)
```

- **Kubernetes**: any CNCF‑conformant cluster (on‑prem or cloud)  
- **Argo Workflows**: workflow engine orchestrating CI/CD jobs  
- **Backstage (optional)**: golden paths & self‑service templates  
- **Helm chart (this repo)**: installs reusable WorkflowTemplates, RBAC, and config

> No cloud‑specific resources are required. Add provider steps (auth, storage) as needed in your fork.

## Prerequisites
- Kubernetes v1.24+
- kubectl and Helm v3.12+
- Argo Workflows installed (`argo` CLI optional)
- (Optional) Backstage instance to import `examples/backstage/*`
- GitHub repo with **GitHub Pages** enabled (for publishing the Helm chart)

## Quick Start
```bash
# 1) Enable GitHub Pages on this repo: Settings → Pages → Source: GitHub Actions

# 2) Install Argo Workflows (if needed)
kubectl create namespace argo || true
kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/latest/download/install.yaml

# 3) Install this chart
helm upgrade --install idp-argo-workflows ./charts/idp-argo-workflows \
  --namespace argo \
  -f charts/idp-argo-workflows/values.yaml

# 4) Run the example
kubectl apply -n argo -f examples/hello-world/workflow-run.yaml
```

View progress:
```bash
# If the argo CLI is installed:
argo -n argo submit --from workflowtemplate/ci-template --watch

# Or use the UI:
kubectl -n argo port-forward svc/argo-server 2746:2746
# http://localhost:2746
```

## Chart Publishing to GitHub Pages
This repo ships a GitHub Actions workflow that packages the chart and pushes it to the `gh-pages` branch.

Trigger a release:
```bash
git tag chart-0.1.0
git push origin chart-0.1.0
```

Then add the repo and install:
```bash
helm repo add idp https://<your-org>.github.io/<your-repo>/
helm repo update
helm upgrade --install idp-argo-workflows idp/idp-argo-workflows -n argo
```

## Backstage Integration (Optional)
1. Add `examples/backstage/catalog-info.yaml` to your Backstage catalog.  
2. Import `examples/backstage/software-template.yaml` into Backstage.  
3. Scaffold a new service using the template to get a repo pre‑wired to Argo Workflows.

## Configuration & Customization
- **RBAC/SA**: adjust `.Values.rbac.*` to match your security posture.  
- **Images/Registries**: set `params.containerRegistry` and `params.defaultImage`.  
- **Extra templates**: add more `WorkflowTemplate` files under `templates/`.  
- **Secrets**: mount registry/cloud creds as K8s Secrets and reference in steps.  
- **Ingress/UI**: expose Argo UI with your preferred ingress controller.

## Troubleshooting
- **Workflows Pending**: check SA/RBAC and `workflow-controller` permissions.  
- **Templates not found**: check namespace and `workflowTemplateRef` names.  
- **Argo UI unreachable**: verify port-forward/ingress and `argo-server` service type.  
- **Chart not found**: ensure GitHub Pages is enabled and `index.yaml` URL is correct.

## FAQ
**Can I use Tekton/Jenkins instead of Argo?** Yes—swap the engine; the pattern is the same.  
**Is Backstage required?** No, but it enables golden paths and self‑service.  
**Is this cloud‑agnostic?** Yes—bring your own cloud and credentials.

---

© 2025 Jamaurice Holt. MIT License.
