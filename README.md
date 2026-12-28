# OpenObserve platform operations

Private platform bootstrap manifests for OpenObserve and Vault. Production
changes use the `prod` branch and are reviewed in pull requests.

## Platform buildout

The Argo CD app of apps registers `openobserve-ops` after the base platform
applications. The platform build initializes Vault, creates the in-cluster
bootstrap credential, and starts Secret Manager synchronization before it
registers the app of apps. The OMSA installation on Proxmox consumes the
credentials after this application is healthy.

Argo CD deploys the Kubernetes resources in `manifests/` in four stages.

1. The Vault bootstrap Job waits for unsealed Vault and both synced GHCR
   records. It reconciles the reader and writer policies, the Kubernetes
   writer role, and the GitHub JWT auth mount and reader role.
2. Cert-manager issues the CA and ingress certificates for the internal
   OpenObserve telemetry route.
3. The credential Job waits for both certificate files and a successful
   response from the authenticated OpenObserve router. It checks or creates
   the ingest service account and writes the credential and public CA to
   Vault. A job timeout or error keeps the application from becoming healthy.
4. The dashboard Job waits for the authenticated OpenObserve dashboard API and
   imports the Proxmox catalog. It runs during a full `openobserve-ops` sync,
   including the initial platform build and later syncs on a running instance.

The completed Jobs stay available for Argo CD health checks and diagnosis.
Argo CD replaces them on a full sync, and each Job reconciles the desired
configuration. A valid ingest credential is reused for the configured
`CREDENTIAL_GENERATION`. Change that value to rotate on a subsequent deploy.
Retire the prior OpenObserve account after the Proxmox installer has refreshed
its files and verified ingestion.

After the application is synced and healthy, use `validate` with
`plugin=omsa_exporter` and `dry_run=false` in Corekit Execution from `prod`.
This is the host-side check that GitHub can log in to Vault through the
Proxmox tunnel and read the three installation records.

## Proxmox dashboards

The `Proxmox` folder in OpenObserve contains the dashboards migrated from
`k8s-cluster-grafana/terraform/dashboards` at Grafana revision
`0e9315856576500eef82bbb7708ed6c8fe8fb7b3`. The catalog contains 98 panels
with live PromQL results across all nine dashboard titles. The migration
omits cached memory, packet rates, and legacy IPMI sensor panels that did not
return series in OpenObserve. Storage and hardware charts use the current
Proxmox, SMART, and IPMI metric and label names.

The deployment reads the native dashboard definitions from the ConfigMap in
this repository. The Grafana repository is the migration source of record and
provides no runtime files, services, or credentials for this import.

To rerun the import on an existing cluster, perform a full Argo CD sync of
`openobserve-ops` from `prod`. Read the import result in the logs for
`job/openobserve-proxmox-dashboard-import` in the `openobserve` namespace.
The Job updates version-controlled dashboards by title in the `Proxmox` folder
and uses the existing `oo-auth` Secret. The GPU and Kubernetes dashboard
bootstrap in the platform installer continues to manage the default folder.

## License

Original work in this repository is licensed under the
[GNU Affero General Public License, version 3 only](LICENSE) (`AGPL-3.0-only`).
Third-party materials and files with separate license notices retain their own terms.
