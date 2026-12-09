# Confidential Computing Helm Charts

Helm charts for deploying confidential computing operators and workloads on Kubernetes/OpenShift.

> [!WARNING]
> **Important Notes**
>
> - Charts are **separated by design**: operator CRDs must be installed before operand CRs can be created
> - **OLM Lifecycle Conflicts:** These charts create OLM Subscriptions; using `helm install` can cause ownership conflicts during upgrades and rollbacks. Prefer `helm template` with manual coordination or ArgoCD.

> [!NOTE]
> This repository is in early development. In the future, these charts may be moved to their respective operator repositories.

## Charts

### Trustee
- **trustee-operator**: Deploys the Trustee operator via OLM
- **trustee-operands**: Deploys Trustee services (KBS, AS, RVPS)

### OpenShift Sandboxed Containers (OSC)
- **osc-operator**: Deploys the OSC operator via OLM
- **osc-operands**: Deploys OSC runtime configuration

## Why charts

These charts are the standard way this team installs the operators, not just a developer convenience: CI clones them directly (see `install-osc-operator`), so the same templates are used by developers, CI, and documentation. Helm is kept because upstream has moved to charts (the CoCo operator, Trustee, and CoCo Validated Patterns all ship them), and it does not conflict with OLM, since the chart only creates the Subscription/ClusterExtension and the CRs.

## Mirror sets

Installing from a versioned Konflux test catalog (e.g. `osc-test-fbc-v1-14`) requires image mirror sets, because those catalogs pin images that exist only in the matching `-v1-14` quay repositories rather than `registry.redhat.io`; without them the OLM bundle-unpack pod fails with `manifest unknown`, and applying the sets rolls all nodes. The chart's dev mirror set targets the versioned repositories when `dev.image` points at one. The `.tekton` configuration in each operator repository remains the source of truth for these mirror sets, and is what Konflux and Conforma consume.

## Installation

> [!NOTE]
> This is the general workflow for installing the charts. Always check each chart's `values.yaml` for available customizations and chart-specific instructions.

### Namespace

Each operator chart always creates the target namespace as part of the deployment. By default this is the Helm release namespace (`.Release.Namespace`). To deploy into a specific namespace, set `namespaceOverride`:

```bash
--set namespaceOverride=openshift-sandboxed-containers-operator   # for OSC
--set namespaceOverride=trustee-operator-system                   # for Trustee
```

The operand charts reference `namespaceOverride` the same way but do not create the namespace — they expect the operator chart to have created it already.

### Two-Stage Installation

```bash
# Use OPERATOR=trustee or OPERATOR=osc
OPERATOR=trustee
NS=trustee-operator-system  # optional: set a target namespace

# Stage 1: Deploy operator (creates the namespace)
helm template ${OPERATOR}-operator charts/${OPERATOR}-operator \
  --set namespaceOverride=${NS} | kubectl apply -f -

# Stage 2: Wait for operator ready (check operator deployment is available)

# Stage 3: Deploy operands (into the same namespace)
helm template ${OPERATOR}-operands charts/${OPERATOR}-operands \
  --set namespaceOverride=${NS} | kubectl apply -f -
```

### Using ArgoCD

Alternatively, if you would like to use a proper GitOps workflow, ArgoCD can coordinate the installation order automatically. See examples in the [coco-scenarios](https://github.com/beraldoleal/coco-scenarios) repository.

## Contributing

This project is evolving constantly. Issues and pull requests are welcome!
