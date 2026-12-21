# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Helm chart for the [Synology CSI Driver](https://github.com/SynologyOpenSource/synology-csi) — deploys the CSI driver into Kubernetes to provision iSCSI, NFS, SMB, and (with driver v1.3.0+ on PAS7700) NVMe/TCP volumes on a Synology Diskstation. Forked from the upstream resource manifests to add Helm templating and customization.

## Common Commands

```bash
make                # helm upgrade --install (default target)
make up             # same as above
make down           # helm uninstall
make template       # render templates locally (dry-run)
make diff           # diff against deployed release (requires helm-diff plugin)
make test           # run helm test (creates PVCs + fio pods for storage classes with test: true)
make dist           # package chart + build repo index for GitHub Pages release (VERSION=x.y.z overrides Chart.yaml)
```

All make targets use `NAMESPACE=synology-csi` and `RELEASE=$(NAMESPACE)` by default. Override with `NAMESPACE=foo make up`. The `diff`, `template` and `upgrade` targets merge local overrides via `--values .values.yaml`, so that file must exist (it is neither gitignored nor auto-created — `make` fails with `open .values.yaml: no such file or directory` otherwise). They also depend on the `custom.yaml` target, which just touches an empty `custom.yaml`; that file is listed in both `.gitignore` and `.helmignore` but is not passed to helm.

## Architecture

### Workloads (3 components, each with its own ServiceAccount + ClusterRole + ClusterRoleBinding)

Each component has its own directory under `templates/` holding its workload plus `serviceaccount.yaml`, `clusterrole.yaml` and `clusterrolebinding.yaml`:

- **controller** (`templates/controller/statefulset.yaml`): StatefulSet running csi-provisioner, csi-attacher, csi-resizer, and the Synology csi-plugin. Handles volume create/delete/attach/resize.
- **node** (`templates/node/daemonset.yaml`): DaemonSet running csi-node-driver-registrar and csi-plugin with host mounts. Handles volume mount/unmount on each node. Supports configurable `kubeletPath` and `plugin.extraArgs` (e.g., for Talos Linux `--iscsiadm-path`). The csi-plugin container sets `runAsUser: 0` because the v1.4.0+ image declares `USER 1000` — `privileged: true` alone does not change the runtime user, and the node plugin needs root for mount/format and the host chroot.
- **snapshotter** (`templates/snapshotter/statefulset.yaml`): StatefulSet running csi-snapshotter and csi-plugin. Only deployed when the `VolumeSnapshotClass` CRD exists in the cluster (`$.Capabilities.APIVersions.Has` guard).

### Resources

- **secret.yaml**: Creates `client-info` and `smb-user` secrets only on install when `create: true`. The client-info secret holds DSM connection credentials — the `clients` entries are passed through verbatim, so driver options such as `tlsCACert`, `tlsServerName` and `insecureSkipVerify` (v1.3.1+) or `dataHosts` (v1.4.1+) need no template changes.
- **storageclass.yaml**: Iterates over `storageClasses` map in values. Automatically wires SMB secret refs when `protocol: smb`.
- **volumesnapshotclass.yaml**: Iterates over `volumeSnapshotClasses` map. Also guarded by VolumeSnapshotClass CRD presence.
- **csidriver.yaml**: Registers the `csi.san.synology.com` CSIDriver. Controlled by `installCSIDriver` flag.
- **test/persistentvolumeclaim.yaml**, **test/pod.yaml**: Helm test hooks — for each storage class with `test: true`, creates a PVC + Pod running fio benchmarks.
- **_helpers.tpl**: Standard Helm helpers (name, fullname, chart, labels, selectorLabels) plus `clientInfoSecretVolume` helper.

### Image Configuration

All sidecar images (attacher, provisioner, resizer, snapshotter, nodeDriverRegistrar) and the main plugin image are independently configurable under `images.*` in values.yaml. The plugin image tag defaults to `Chart.AppVersion`.

## Release Process

Tagging a commit with a semver tag is the whole release: `git tag v0.11.5 && git push origin v0.11.5`. The tag triggers `.github/workflows/release.yaml`, which takes the chart version from the tag (minus the `v`), lints, runs `make dist VERSION=<version>` (`helm package --version` plus merging into the published `index.yaml`), verifies the packaged version matches and is not already published, then pushes `dist/` to the `gh-pages` branch. It can also be run manually from the Actions tab with a `version` input. No release or "update version for development" commits are needed.

## Key Conventions

- Chart version in `Chart.yaml` stays at `0.0.0-SNAPSHOT` — the released version comes from the git tag; only `appVersion` is edited (when bumping the driver)
- Templates use `{{- with $.Values }}` at the top level, then scope into sub-sections
- The common labels (not the selector labels) include `helm.sh/template`, derived from the template path, for identifying resources by source template — e.g. `helm.sh/template=controller_statefulset.yaml`
- All workloads run with `hostNetwork: true` and privileged security contexts (CSI driver requirement)
- The csi-provisioner, csi-resizer and csi-snapshotter sidecars pass an explicit `--timeout=120s` (upstream default since driver v1.4.0)
- Storage class `fsType` accepts `ext4` (default) and `xfs`; `btrfs` was dropped in driver v1.4.0 when the image moved to Red Hat UBI 9 (no `btrfs-progs`). DSM-side Btrfs volumes and LUNs are unaffected.
- The `fio/` directory contains the Dockerfile and config for the test benchmark image (`christianschlichtherle/fio`)