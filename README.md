# K-Lake on Google Cloud Marketplace

K-Lake indexes the documents an organisation already holds, in place, and
serves them to people and AI assistants with each user's own access rights.
This is the user guide for the K-Lake Kubernetes app on Google Cloud
Marketplace.

## What you get

The app deploys into a namespace of your GKE cluster:

- the K-Lake console and API;
- the indexing workers and the document extraction fleet;
- from version 0.1.70, if you choose them: search by meaning, scan reading
  (OCR), transcription and entity enrichment;
- a PostgreSQL database and a Valkey queue, each on its own persistent disk.

Your documents stay in your systems and the index stays in your cluster.

## Billing

You are billed hourly through your Google Cloud account for the data K-Lake
has indexed:

| Indexed data | USD per GB per month |
| --- | --- |
| Minimum (included up to 2.5 TB) | $375 a month ($4,500 a year) |
| First 50 TB | 0.150 |
| 50 TB to 200 TB | 0.040 |
| 200 TB to 1,000 TB | 0.030 |
| Above 1,000 TB | 0.020 |

Each band applies only to the data inside it: 100 TB is billed as 50 TB at the
first band's price and 50 TB at the second's. Data is counted in whole GB,
rounded up, with 1 TB = 1,000 GB. The deployment size you choose sets the
compute it runs on, not the price.

Commitment-based private offers are available. Contact KDBL.

## Before you deploy

- **A GKE Standard cluster on x86 nodes.** Autopilot is not supported.
- **Capacity:** the small size alone requests about 6 vCPU and 9 GiB of memory.
  Scan reading, search by meaning and transcription add to that, depending on
  the workload you enter. As a guide, 500,000 documents with 10% scans in a week
  needs about 40 free vCPU with semantic search: 7 nodes of 8 vCPU. Pods that do
  not fit stay Pending until you add nodes.
- **GPUs are optional.** Google does not add GPU nodes for you: if you choose a
  GPU in the form, add a node pool with that card, its driver set to `latest`,
  and autoscaling on. Check your project's GPU quota first; it is often 0.
- **vCPU quota:** a new project's default is 24 vCPU across all regions.
- **Zone capacity:** if node creation waits on
  `ZONE_RESOURCE_POOL_EXHAUSTED`, add a node pool in another zone of the same
  region.

## Deploy

1. Open the K-Lake listing in Google Cloud Marketplace and click **Configure**.
2. Choose a cluster and a namespace. Use one namespace per K-Lake deployment.
3. Choose a **deployment size** (small, medium, large or enterprise) and a
   **storage class** (SSD is recommended).
4. From version 0.1.70, describe the work: how many documents, how many pages in
   each, how many are scans, the hours of recordings, and how soon the first
   index should finish. K-Lake sets the number of pods from your answers.
   Semantic search is on unless you turn it off.
5. Leave **Console access** on `internalLB` for a private address. `publicLB`
   gives a public one and needs the IP ranges you allow.
6. Click **Deploy**. All pods are ready about three minutes later. Some restart
   once or twice while the database comes up; that is expected.

## Open the console

By default the console is published on an **internal** load balancer: a private
IP reachable from your VPC, peered networks and VPN.

```bash
kubectl -n <namespace> get svc kdbl-ui     # EXTERNAL-IP is the private address
```

From a machine outside the VPC, use a port-forward instead:

```bash
kubectl -n <namespace> port-forward svc/kdbl-ui 8080:80
```

## Sign in

The console asks for a personal access token (`kdblpat_…`).

**Version 0.1.65 and later** create the first administrator of the `default`
tenant a minute or two after the deployment finishes. In the Google Cloud
console, open **Kubernetes Engine → Applications** and your app: under
**K-Lake info**, **Administrator token** → **preview secret data** shows the
token. Or read it with:

```bash
kubectl -n <namespace> get secret kdbl-initial-admin \
  -o jsonpath='{.data.token}' | base64 -d; echo
```

**Earlier versions** have no administrator yet. Create one; the token is
printed once, so keep it:

```bash
kubectl -n <namespace> exec deploy/kdbl-api -c api -- sh -c \
  'kdbl-control --api-url http://localhost:8080 --api-token "$KDBL_CLUSTER_ADMIN_TOKEN" \
     onboard default --admin-name admin --principal local:default-admin'
```

The cluster admin token in the `kdbl-api-secrets` Secret is not a sign-in
token: it administers the deployment through `kdbl-control` and the API, and
the console's sign-in page refuses it.

Once you are signed in, mint a token under your own name (**AI access (MCP) →
Tokens**, **Mint token**) or set up sign-in through your directory, then
revoke the first token on the same page.

## Add your first source

In the console, open **Sources → New source** and choose the system to index:
file shares (SMB, NFS), object storage (Google Cloud Storage, S3, Azure Blob),
SharePoint and OneDrive, and others. Adding a source does not start a crawl;
start one from the source's page.

**Google Cloud Storage:** give the source a service-account JSON key with
`roles/storage.objectViewer` on the bucket. (Keyless Workload Identity needs a
Kubernetes service account that the Marketplace deployment does not create;
see the product documentation for a Helm install if you need it.)

## Check what is billed

As a cluster admin, the API shows every hour reported to Google:

```bash
curl -H "Authorization: Bearer <cluster-admin-token>" \
  "https://<console>/api/usage/marketplace?from=2026-11-01&to=2026-11-30"
```

Each row is one billing dimension for one hour, with its status: `accepted`
(billed), `none` (nothing to bill in that band), `pending` (to be reported) or
`expired` / `rejected` (not billed).

## Upgrade

**Do not deploy a newer version over an existing deployment from the Marketplace
page.** It stops K-Lake, and stored credentials can be lost. If it has already
happened, do not restart or delete any pod, and contact KDBL support.

To upgrade, contact KDBL support for the procedure for your version, or deploy
the new version to a new namespace and add your sources there. See the
[upgrade notes](https://docs.kdbl.com/latest/UPGRADING/).

## Remove

Delete the application from **Kubernetes Engine → Applications**, then delete
the database and queue volumes, which are kept so that your index is not lost
by accident:

```bash
kubectl delete pvc --all -n <namespace>
```

Billing stops when the deployment is removed.

## Support

- Documentation: https://docs.kdbl.com
- Support: support@kdbl.com
- Security issues: security@kdbl.com

## Licence

K-Lake is commercial software from KDBL, used under the terms in
[LICENSE](LICENSE).
