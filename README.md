# Moving off Docker: companion repo

This repo goes with the webinar **"You've decided to move off Docker. What are your options?"** The webinar takes one application, Gitea with PostgreSQL, from a Docker compose file to Kubernetes three ways, and compares the paths on the same criteria:

1. **Rebuild:** write the Kubernetes manifests by hand.
2. **Convert:** run the compose file through Kompose once, then fix and maintain what it produces.
3. **Translate:** keep the Docker CLI and compose file, and point them at D2K, which translates each Docker API call to Kubernetes at runtime.

It's written for teams running Docker Standalone, Docker Swarm or Podman who are weighing a move to Kubernetes. Everything shown live is here, so you can run each path yourself and see the same results.

- Recording: https://portainer.link/migration-webinar-recording
- Migration decision guide: https://portainer.link/migration-decision-guide

## Repo structure

```
.
├── 00-original-compose/
│   └── gitea-compose.yml                         # The starting point for all three paths
├── 01-rebuild/                                   # Path 1: eight hand-written manifests
│   ├── 00-namespace.yaml                         # Namespace gitea-p1, labeled Pod Security baseline
│   ├── 01-secret.yaml                            # Database password
│   ├── 02-db-pvc.yaml                            # postgres-data, local-path, ReadWriteOnce
│   ├── 03-gitea-pvc.yaml                         # gitea-data, local-path, ReadWriteOnce
│   ├── 04-db-deployment.yaml                     # PostgreSQL, with a readiness probe
│   ├── 05-db-service.yaml                        # ClusterIP Service "db" (the one Kompose misses)
│   ├── 06-server-deployment.yaml                 # Gitea, with an init container that waits for db
│   └── 07-server-service.yaml                    # LoadBalancer Service, ports 3000 and 222
└── 02-kompose-generated/                         # Path 2: raw Kompose 1.39.0 output, unmodified
    ├── db-deployment.yaml
    ├── gitea-data-persistentvolumeclaim.yaml
    ├── postgres-data-persistentvolumeclaim.yaml
    ├── server-claim1-persistentvolumeclaim.yaml  # ReadOnlyMany claim for /etc/timezone
    ├── server-cm2-configmap.yaml                 # /etc/localtime as a ConfigMap
    ├── server-deployment.yaml
    └── server-service.yaml
```

There's no Path 3 folder. D2K takes the compose file (`00-original-compose/gitea-compose.yml`) as its only input and produces no manifests: see [Path 3](#path-3-d2k-docker-to-kubernetes-translator).

## The source application

[`00-original-compose/gitea-compose.yml`](00-original-compose/gitea-compose.yml) runs Gitea and PostgreSQL 16 on a private network, with two named volumes (`gitea_data`, `postgres_data`). Gitea publishes ports 3000 (web) and 222 → 22 (Git over SSH). It's based on Gitea's own Docker documentation.

Two things in the file are there on purpose, because each path handles them differently.

**The `/etc/timezone` and `/etc/localtime` bind mounts.** These are host-path binds, which have no clean Kubernetes equivalent:

| Path | What happens to the bind mounts |
|---|---|
| 1 (hand-written) | Left out deliberately. A `hostPath` volume would be refused by Baseline Pod Security. Gitea runs in UTC without them. |
| 2 (Kompose) | `/etc/localtime` becomes ConfigMap `server-cm2`. `/etc/timezone` becomes PVC `server-claim1` with access mode ReadOnlyMany, which most provisioners, including `local-path`, can't bind. The Gitea pod never starts. |
| 3 (D2K) | Both dropped. D2K prints a warning and starts the containers without them. |

**The database password.** `gitea-secret` is a plain environment variable, in two places (`POSTGRES_PASSWORD` and `GITEA__database__PASSWD`):

| Path | Where the password ends up |
|---|---|
| 1 (hand-written) | One Kubernetes Secret, read by both Deployments with `secretKeyRef` |
| 2 (Kompose) | Plain text in both Deployments' `env` |
| 3 (D2K) | Carried as-is, as a plain environment variable in the pod spec |

The compose file also has `depends_on: db`, which has no Kubernetes equivalent. Path 1 replaces it with a readiness probe on the database and an init container on Gitea. Kompose drops it without a warning.

## Environment used in the demo

- **KubeSolo**, single-node Kubernetes 1.36.6
- **`local-path` StorageClass**, which KubeSolo ships. It supports ReadWriteOnce only and binds on first use (`WaitForFirstConsumer`).
- **Cilium** as the CNI, for NetworkPolicy
- **D2K 1.3.2** running in the cluster, for Path 3

ReadWriteOnce-only storage is why `server-claim1` stays Pending in Path 2. On a cluster whose default StorageClass supports ReadOnlyMany you'll see different behavior for that claim.

Path 1 works on any Kubernetes cluster with a StorageClass and `kubectl` access. The manifests name `storageClassName: local-path`: change that in `02-db-pvc.yaml` and `03-gitea-pvc.yaml` if your cluster uses something else.

## Prerequisites

| | Path 1 | Path 2 | Path 3 |
|---|---|---|---|
| `kubectl`, configured for your cluster | Yes | Yes | For inspecting results |
| A StorageClass | `local-path`, or edit the PVCs | A default StorageClass | Whatever D2K is configured to use |
| `kompose` | | Only to regenerate the output | |
| `docker` CLI with Compose, context pointed at D2K | | | Yes |

Clone the repo and run every command below from its root.

### Pod Security labels

The demo runs every path in a namespace labeled `pod-security.kubernetes.io/enforce=baseline`. Baseline refuses privileged pods, `hostPath` volumes and host namespaces. Without the label, the cluster's default level applies, and on many clusters that's `privileged`, which admits everything. Path 3's refusal demo depends on this label.

Path 1 sets the label in `01-rebuild/00-namespace.yaml`. For Path 2 and Path 3, label the namespace yourself:

```bash
kubectl label namespace <namespace> pod-security.kubernetes.io/enforce=baseline --overwrite
```

## Path 1: Hand-written manifests

**What it shows.** The reference implementation, and the most work. Eight manifests in [`01-rebuild/`](01-rebuild/), written from the compose file, where every field was chosen deliberately. Each file opens with a comment naming the compose concept it replaces and why it's written the way it is. Those comments are the real documentation for this path.

The main differences from a straight conversion:

- **A Secret for the password**, read by both Deployments with `secretKeyRef`. The Secret is committed here in `stringData` so the demo is self-contained. In a real repo it would come from Sealed Secrets, External Secrets or similar.
- **`depends_on` replaced** by a `pg_isready` readiness probe on PostgreSQL and a `wait-for-db` init container on Gitea that waits until the `db` Service answers.
- **A ClusterIP Service for `db`.** This is what makes `GITEA__database__HOST=db:5432` resolve. Kompose doesn't create it.
- **No timezone mounts.** See [The source application](#the-source-application).
- **`strategy: Recreate`** on both Deployments, so an update never has two pods mounting the same ReadWriteOnce volume.
- **`enableServiceLinks: false`**, so Kubernetes doesn't inject `DB_*` and `SERVER_*` variables that compose never set.
- **A LoadBalancer Service for Gitea** on 3000 and 222 → 22, replacing `ports:`.

**Run it.**

```bash
kubectl apply -f 01-rebuild/
kubectl -n gitea-p1 rollout status deploy/db --timeout=180s
kubectl -n gitea-p1 rollout status deploy/server --timeout=300s
kubectl -n gitea-p1 get svc server
```

The files are numbered so `kubectl apply -f` creates the namespace first. In the demo both rollouts finished in under a minute.

Open `http://<EXTERNAL-IP>:3000`. If your cluster has no load balancer and the external IP stays `<pending>`, use the Service's node port or port-forward:

```bash
kubectl -n gitea-p1 port-forward svc/server 3000:3000
```

**What to look for.**

- Gitea's Initial Configuration page loads with the database fields already filled in (PostgreSQL, `db:5432`, `gitea`), and finishing the setup writes to PostgreSQL.
- `kubectl -n gitea-p1 get svc` lists both `db` and `server`.
- `kubectl -n gitea-p1 logs deploy/server -c wait-for-db` shows the init container waiting until the database is Ready.
- The PVCs show Pending until their pods are scheduled. With `local-path` that's expected.

**Clean up.** Do this before Path 3: both Path 1's `server` Service and D2K's Gitea Service want port 3000 on the node's load balancer IP.

```bash
kubectl delete namespace gitea-p1
```

## Path 2: Kompose output

> **These files are the raw output of a converter, and they don't work.** They are left exactly as Kompose produced them to show what a one-off conversion gives you. Don't deploy them anywhere that matters.

**What it shows.** [`02-kompose-generated/`](02-kompose-generated/) is the unmodified output of:

```bash
kompose convert -f gitea-compose.yml
```

run with Kompose 1.39.0. Kompose converts once: you get YAML that is a head start, but it has gaps Kompose can't know how to fill, and once you've fixed it, you own it.

The problems, all left in place:

1. **No `db` Service.** Kompose only creates a Service for a compose service with `ports:`, and `db` has none. Without it, `db:5432` doesn't resolve and Gitea can't reach PostgreSQL. Kompose does warn about this.
2. **`server-claim1` is a ReadOnlyMany PVC** for `/etc/timezone`, even though Kompose also warns that it is ignoring that host path. On `local-path` (ReadWriteOnce only) it never binds, so the Gitea pod sits in ContainerCreating.
3. **The password is in plain text** in both `db-deployment.yaml` and `server-deployment.yaml`.
4. **`depends_on` is gone**, with no warning and no substitute.

Also worth knowing:

- `server-cm2-configmap.yaml` holds the binary contents of `/etc/localtime` from the machine that ran Kompose (UTC, in this case). Run Kompose yourself and you'll embed your own machine's timezone file.
- The PVCs are 100Mi with no `storageClassName`, so they use the cluster's default StorageClass. With no default StorageClass, every claim stays Pending.
- `server-service.yaml` has no `type`, so it's a ClusterIP Service, reachable only inside the cluster.
- The files have no `namespace`, so you pass one with `-n`.

**Run it.**

```bash
kubectl create namespace kompose-demo
kubectl label namespace kompose-demo pod-security.kubernetes.io/enforce=baseline --overwrite
kubectl apply -n kompose-demo -f 02-kompose-generated/
```

Then check what came up:

```bash
kubectl get pods,pvc -n kompose-demo
kubectl describe pod -l io.kompose.service=server -n kompose-demo | grep -A10 Events
kubectl get svc -n kompose-demo
kubectl get deployment db -n kompose-demo \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}'
```

**What to look for.**

- Nothing is refused by Pod Security. Kompose produced no `hostPath` volumes for this compose file.
- `gitea-data` and `postgres-data` bind, and the `db` pod reaches `1/1 Running`.
- `server-claim1` stays Pending, and the `server` pod stays in ContainerCreating with:

  ```
  Warning  FailedMount  kubelet  Unable to attach or mount volumes:
    unmounted volumes=[server-claim1],
    error processing PVC kompose-demo/server-claim1: PVC is not bound
  ```

- `kubectl get svc` lists `server` but no `db`.
- The last command prints `POSTGRES_PASSWORD=gitea-secret`.

Making it work means at least three hand fixes: change or remove the `server-claim1` volume, write a `db` Service, and move the password to a Secret. Compare the result with `01-rebuild/`.

**Regenerate it (optional).** To see Kompose's warnings for yourself, convert into a scratch directory so the committed output isn't overwritten:

```bash
mkdir -p /tmp/kompose-out
kompose convert -f 00-original-compose/gitea-compose.yml -o /tmp/kompose-out
```

With Kompose 1.39.0 this prints, among others:

```
WARN Service "db" won't be created because 'ports' is not specified
WARN Volume mount on the host "/etc/timezone" isn't supported - ignoring path on the host
```

Other Kompose versions may produce different files.

**Clean up.**

```bash
kubectl delete namespace kompose-demo
```

## Path 3: D2K (Docker-to-Kubernetes translator)

**What it shows.** The same compose file and the same `docker compose up`, with Kubernetes enforcing underneath. D2K runs in the cluster and presents a Docker-compatible API over mutual TLS. Your `docker` CLI, or any other Docker client, talks to it as if it were a Docker Engine. D2K translates each API call into Kubernetes objects in one namespace at runtime, and the API server admits or refuses them.

**Why there's no folder for it.** D2K doesn't generate manifests for you to keep. The compose file in `00-original-compose/` is the only input, and it's translated again on every run. Anything D2K can't honor is reported as a warning rather than written into YAML you have to fix.

**Limits to know about.**

- D2K supports a defined subset of the Docker API, not every flag of every client version. The demo client negotiated down to API 1.41.
- Networking inside D2K's namespace is flat. `docker network create` records a network but isolates nothing. NetworkPolicy, with a CNI that enforces it, is the only isolation.
- The Pod Security level is set by whoever runs the cluster, not by D2K. In a namespace at `privileged`, a privileged request is admitted.
- D2K drops what it can't translate. It usually warns, but check the resulting pod spec rather than relying on the warnings.

**Set up a Docker context for D2K.** On KubeSolo with D2K integrated, D2K creates its certificates on first start and stores the client certificate in a Secret named `d2k-client` in its namespace. The demo namespace was `gitea-demo`, labeled baseline as above. Extract the certificates and create a context:

```bash
D2K_NS=gitea-demo
CERT_DIR="${HOME}/.config/d2k"
mkdir -p "$CERT_DIR"
for f in cert key ca; do
  kubectl -n "$D2K_NS" get secret d2k-client -o jsonpath="{.data.${f}\.pem}" | base64 -d > "${CERT_DIR}/${f}.pem"
done

docker context create d2k \
  --docker "host=tcp://<d2k-address>:2376,ca=${CERT_DIR}/ca.pem,cert=${CERT_DIR}/cert.pem,key=${CERT_DIR}/key.pem"
docker context use d2k
docker version
```

`docker version` should show a server Engine version of `1.3.2`, with no Go version or build fields: that's D2K, not Docker Engine. D2K 1.3.2 or later is required.

**Run it.**

```bash
docker compose -p gitea-migration -f 00-original-compose/gitea-compose.yml up -d
docker compose -p gitea-migration -f 00-original-compose/gitea-compose.yml ps
```

`-p gitea-migration` keeps the object names the same as in the demo (`gitea-migration-server-1` and so on).

**What to look for.**

1. **The bind mounts are dropped, with a warning.** Compose prints:

   ```
   ! server  bind mount "/etc/timezone:/etc/timezone:ro" ignored: host paths are not supported by d2k
   ```

   The warning names only `/etc/timezone`, but both binds are dropped. The pod has one mount, the named volume:

   ```bash
   kubectl -n gitea-demo get deploy gitea-migration-server-1 \
     -o jsonpath='{range .spec.template.spec.containers[0].volumeMounts[*]}{.name}{"  ->  "}{.mountPath}{"\n"}{end}'
   ```

   ```
   volume-0  ->  /data
   ```

2. **Gitea comes up.** D2K creates two Services for a container with `ports:`: a ClusterIP for internal DNS, and a LoadBalancer with an `-lb` suffix (`gitea-migration-server-1-lb`) for the published ports. Gitea's setup page loads on port 3000 of that Service's external IP.

3. **A privileged container is refused by Pod Security**, and the refusal comes back as a Docker error:

   ```bash
   docker run --privileged alpine echo hello
   ```

   ```
   docker: Error response from daemon: the namespace's Pod Security level "baseline" refuses this container: remove --privileged (compose: privileged) (Kubernetes: violates PodSecurity "baseline:latest": privileged (container "..." must not set securityContext.privileged=true))
   ```

4. **An explicit host-path bind is dropped.** The container runs, but without the mount:

   ```bash
   docker run --rm -v /:/host alpine cat /host/etc/hostname
   ```

   ```
   WARNING: bind mount "/:/host" ignored: host paths are not supported by d2k
   cat: can't open '/host/etc/hostname': No such file or directory
   ```

**Clean up.** `-v` removes the volumes, and D2K deletes their PVCs. Without it, Gitea's configuration survives and the next `up` skips the setup page.

```bash
docker compose -p gitea-migration -f 00-original-compose/gitea-compose.yml down -v
docker context use default
```

Don't delete D2K's own namespace: D2K, its certificates and its RBAC live there.

## Troubleshooting

**Path 3's Gitea isn't reachable on port 3000.** Path 1's `server` Service is probably still holding the port. Delete the `gitea-p1` namespace.

**Path 1 PVCs stay Pending after the pods are scheduled.** Your cluster has no `local-path` StorageClass. Run `kubectl get storageclass` and set `storageClassName` in `02-db-pvc.yaml` and `03-gitea-pvc.yaml` to one that exists.

## Notes

- The images are `gitea/gitea:latest` and `postgres:16`, as in the compose file. `latest` isn't pinned, so a future Gitea release may behave differently.
- The password `gitea-secret` is a demo value committed in plain sight. Don't reuse it.
- KubeSolo is single-node: there's no high availability. Swarm users moving off a multi-node cluster should plan for a multi-node Kubernetes cluster. The same three paths apply.
