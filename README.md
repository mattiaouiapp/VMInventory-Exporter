![GitSkins Animated Hero](https://www.gitskins.com/api/section/hero?username=%40mattiaouiapp&theme=neon&style=aura)

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-hero-dark.svg"><img src="./docs/gitskins/repo-hero-light.svg" alt="VMInventory Exporter" width="100%"></picture>
</p>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-install-dark.svg"><img src="./docs/gitskins/repo-install-light.svg" alt="docker run -d -p 8080:80 quay.io/mmoui/vmintenvory-explorer:latest" width="100%"></picture>
</p>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-feat-01-dark.svg"><img src="./docs/gitskins/repo-feat-01-light.svg" alt="Nutanix: Prism Element and Prism Central" width="49%"></picture>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-feat-02-dark.svg"><img src="./docs/gitskins/repo-feat-02-light.svg" alt="Proxmox VE clusters" width="49%"></picture>
</p>
<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-feat-03-dark.svg"><img src="./docs/gitskins/repo-feat-03-light.svg" alt="CSV, ZIP and Excel" width="49%"></picture>&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-feat-04-dark.svg"><img src="./docs/gitskins/repo-feat-04-light.svg" alt="Health checks" width="49%"></picture>
</p>

# VMInventory Exporter

An "RVTools for **Nutanix** and **Proxmox VE**": choose the platform, point it at a **Prism Element**,
a **Prism Central** or a **Proxmox VE** node with a set of read-only credentials, and it reads the whole
inventory through the REST APIs (clusters, hosts/nodes, VMs and containers, disks, NICs, storage, networks,
snapshots, backups, protection/HA, alerts...). The result is a set of **CSV** files, one per tab like the
RVTools sheets and all bundled in a ZIP, plus the same content in an **Excel** workbook with one sheet per tab,
and a list of **health checks**. Optionally it also adds the **performance of the last 24 hours** of every VM
(average, 95th percentile and peak of CPU, memory, disk and network).

| Platform | Connects to | Tabs |
|----------|-------------|------|
| Nutanix | Prism Element or Prism Central (port 9440), AHV and ESXi clusters | 19 tabs, `n` prefix (`nInfo`, `nDisk`, ...), + `nPerf` with the 24h performance |
| Proxmox VE | any node of a cluster, or a standalone node (port 8006) | 16 tabs, `p` prefix (`pInfo`, `pDisk`, ...), + `pPerf` with the 24h performance |

**Connection**: Prism and Proxmox VE are always reached over **HTTPS**, automatically: type just the name or IP
(no `https://` needed). `http://` addresses are refused, because the password would travel in clear text.
Prism and Proxmox VE usually have self-signed certificates, so the certificate is not verified, but its
SHA-256 fingerprint is shown in the results (*Server certificate*) and in the log, to compare it with the one in
Prism / Proxmox VE.

Two ways to run it, same portal:

- **Windows**: on the technician's own PC. The setup installs it without administrator rights, and the
  program opens a portal in the browser that is reachable only from that PC (`127.0.0.1`). See [Windows setup](#windows-setup).
- **Docker**: the same portal on a server, from the image on Quay. See [Docker](#docker).

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./docs/gitskins/repo-arch-dark.svg"><img src="./docs/gitskins/repo-arch-light.svg" alt="How it works: choose the platform, read-only REST APIs, 35 tabs, download CSV / ZIP / XLSX" width="100%"></picture>
</p>

**No history**: an inventory is kept only as long as you need to download it. It is deleted when you
start a new one or close the program, and at the latest on the next start.

## Screenshots

The start page asks for the platform:

![Start page: choose Nutanix or Proxmox VE](docs/screenshots/start.png)

The Proxmox VE form (the Nutanix one has the same layout):

![Proxmox VE form](docs/screenshots/proxmox-form.png)

Result of a Nutanix Prism Element collection (light theme) and of a Proxmox VE cluster (dark theme, it follows the system):

![Nutanix result](docs/screenshots/nutanix-result.png)

![Proxmox VE result](docs/screenshots/proxmox-result.png)

Preview of the health checks in the browser, with a filter:

![Health checks preview](docs/screenshots/health-checks.png)

*The screenshots are taken against simulated test systems: names and numbers are examples.*

## Usage

1. Windows: launch **VMInventory Exporter** from the desktop or the Start menu, and the portal opens in your browser.
   Docker: open `http://<host>:8080/`.
2. **New inventory**: choose **Nutanix** or **Proxmox VE**, then fill in three fields.

   **Nutanix**
   - **Prism Element or Prism Central name or IP**: for example `pe01.customer.local`, `10.10.1.50` or `pc.customer.local:9440`.
     HTTPS is used automatically, port 9440 is the default and PE vs PC is detected automatically.
   - **Username**: a read-only user (*Viewer* role) is enough.
   - **Password**: never stored, only kept in memory for the collection.
   - Or choose **API key** (Prism Central only) and paste the key of a **service account** with a read-only role
     (*Viewer*) instead of username and password. It is sent in the `X-ntnx-api-key` header and never stored. If Prism
     Central accepts it only for its own v3 APIs, the inventory continues without the Prism Element data (storage
     containers, disks, host NICs, snapshots, alerts, CVMs) and says so in the warnings. On a Prism Element use
     username and password.

   **Proxmox VE**
   - **Proxmox VE node name or IP**: any node of the cluster gives the whole cluster, for example `pve01.customer.local`
     or `10.10.1.60`. HTTPS is used automatically and port 8006 is the default; a standalone node works too.
   - **Username or API token**: `user@pam` or `user@pve` (without a realm `@pam` is used), or an API token
     `user@realm!tokenid`. Users with two-factor authentication need an API token.
   - **Password or token secret**: never stored.
   - Rights: the **PVEAuditor** role on `/` is enough. IPs and guest OS from the QEMU guest agent also need
     `VM.Monitor` (PVE 8) or `VM.GuestAgent.Audit` (PVE 9); without them those columns stay empty and a warning says why.

   **Include performance of the last 24 hours** (unchecked by default): also reads the 24-hour statistics of every VM
   and writes the `nPerf` / `pPerf` tab (average, 95th percentile and peak) plus performance health checks
   (high CPU or memory, high storage latency on Nutanix, idle VMs). It takes longer on big clusters, so leave it
   off for a plain inventory.
3. **Start collection**: a progress bar shows the current step and the log scrolls live. When it is done you get:
   - a summary (clusters/nodes, VMs and containers running/total, vCPUs, RAM, storage) and the health checks (critical / warning / info);
   - **All CSV files (ZIP)** and **Excel (XLSX)**, with one sheet per tab, frozen headers and filters;
   - the tabs, grouped, each with **Preview** (filterable table in the browser) and **CSV**;
   - under *Collection log*, the log and a **raw API sample** for troubleshooting (see [Known limits](#known-limits)).
4. Windows: when you are done, click **Close program** in the portal, or close the program window.

## Windows setup

Download the setup from the [GitHub Releases page](https://github.com/mattiaouiapp/VMInventory-Exporter/releases), together with its `.sha256` file to verify it.

- It **installs for the current user, without administrator rights**, into
  `%LOCALAPPDATA%\Programs\VMInventory Exporter`. Node.js 22 is included, so nothing else is needed.
- It creates a Start menu shortcut and, unless you untick it, a desktop shortcut. Uninstall it from
  *Settings > Apps* or from the Start menu.
- A console window opens when the program starts: that is where it runs. The browser opens by itself on
  `http://127.0.0.1:<port>/auth/<token>`, which is also printed in that window. The port is a random free
  one, and the token keeps other users of the same PC out.
- Inventory files live in `%TEMP%\vminventory-exporter\` and are deleted when the program closes,
  or at the latest on the next start.
- To update, just run the new setup: if the program is open it is closed automatically (download any inventory you
  still need first, because inventories are deleted when the program closes).
- The setup is not code-signed, so Windows SmartScreen may show "Windows protected your PC":
  *More info > Run anyway*.

## Docker

The container image is on Quay: [quay.io/mmoui/vmintenvory-explorer](https://quay.io/repository/mmoui/vmintenvory-explorer)
(tag `latest`, or a version such as `1.2.0`). Same portal as the Windows program, Nutanix and Proxmox VE included.

```bash
docker pull quay.io/mmoui/vmintenvory-explorer:latest
docker run -d --name vminventory-exporter --restart unless-stopped -p 8080:80 \
  quay.io/mmoui/vmintenvory-explorer:latest
```

Then open `http://<host>:8080/` in the browser.

- There is **no login page**: anyone who can reach the port can use the portal, so publish it only on a
  trusted network (or behind a reverse proxy with authentication).
- Each browser has its own session and only sees its own inventory. A finished inventory is deleted after
  120 minutes (`EXPORT_TTL_MINUTES`) and when the container restarts, so no volume is needed.
- The container must be able to reach Prism on port 9440 and Proxmox VE on port 8006.
- Optional settings with `-e`, for example `-e VERIFY_TLS=true` (see [Configuration](#configuration)).

## Tabs

### Nutanix

| Tab | RVTools equivalent | Content |
|-----|--------------------|---------|
| `nInfo` | vInfo / vCPU / vMemory | VMs: power state, guest OS, IPs, host, vCPUs (sockets × cores), RAM, disks, provisioned/used space, NICs and networks, boot (Legacy/UEFI/Secure Boot), NGT, VMware Tools, protection domain, project/owner/categories (PC), CVM |
| `nDisk` | vDisk | disks and CD-ROMs of each VM: device, bus, size, storage container, path, volume group, mounted image |
| `nNetwork` | vNetwork | VM NICs: MAC, subnet, VLAN, IPs, model, connected |
| `nSnapshot` | vSnapshot | VM and protection domain snapshots, with date, age and expiry |
| `nNGT` | vTools | guest tools: Nutanix Guest Tools (installed, version, reachable, ISO mounted) and VMware Tools (status, installer mounted) |
| `nPerf` | | only with **Include performance of the last 24 hours**: per VM average, 95th percentile and peak (highest 5-minute sample) of CPU %, memory %, IOPS, storage latency and throughput (Prism Element v1 stats API, also through Prism Central) |
| `nHost` | vHost | nodes: serial, block, position, hypervisor/CVM/IPMI IPs, versions, CPU, RAM, VMs, state, maintenance, CPU/RAM usage, BIOS/BMC |
| `nHostNIC` | vNIC | host physical NICs: speed, link, MTU, switch and port (LLDP) |
| `nCluster` | vCluster | clusters: IPs, AOS and NCC versions, LTS, nodes, current/desired RF, storage capacity and usage, DNS, NTP |
| `nContainer` | vDatastore | storage containers: RF, capacity/usage, compression, dedup, erasure coding, data reduction ratio |
| `nStoragePool` | | storage pools |
| `nPhysicalDisk` | | physical disks: host, tier, model, serial, firmware, status, online |
| `nSubnet` | dvPort / vSwitch | networks/subnets: VLAN, virtual switch, network, gateway, IPAM pools, DNS, VPC, attached NICs |
| `nImage` | | Image Service: type, size, container/clusters, source (AHV only) |
| `nVolumeGroup` | | volume groups: disks, size, attached VMs, iSCSI |
| `nProtectionDomain` | | protection domains: VMs, remote sites, schedules, replications |
| `nAlert` | | unresolved alerts, with the full text |
| `nProject` | | projects (Prism Central only) |
| `nHealth` | vHealth | checks: storage ≥ 80/90%, degraded RF, hosts in maintenance or not NORMAL, host RAM ≥ 90%, offline disks, snapshots older than 7 days, NGT missing or unreachable (AHV VMs), VMware Tools not running or installer mounted (ESXi VMs), CD-ROMs with an ISO, powered-on VMs without IPs, open critical alerts |
| `nSource` | vSource | source: target, type, version, user, date, duration, API calls, rows per tab, warnings |

### Proxmox VE

| Tab | RVTools equivalent | Content |
|-----|--------------------|---------|
| `pInfo` | vInfo / vCPU / vMemory | QEMU VMs, LXC containers and templates: node, status, guest OS and IPs (guest agent / LXC interfaces), sockets × cores, CPU type, RAM and balloon, disks, provisioned space (used space for containers), NICs, bridges, VLANs, BIOS, machine, guest agent, start at boot, protection, HA state, pool, tags, lock, snapshots, last backup |
| `pDisk` | vDisk | disks, EFI/TPM disks, CD-ROMs and unused volumes: storage, volume, size, format, mount point (LXC), cache, discard, SSD, IO thread, backup, replicate |
| `pNetwork` | vNetwork | NICs: model, MAC, bridge, VLAN tag, firewall, link down, rate, MTU, IP config (cloud-init / LXC), guest IPs |
| `pSnapshot` | vSnapshot | snapshots with parent, date, age, RAM state, description |
| `pBackup` | | backups found on every readable backup storage (vzdump and Proxmox Backup Server): date, age, size, format, protected, verify state, notes |
| `pPerf` | | only with **Include performance of the last 24 hours**: per VM and container average, 95th percentile (RRD averages) and peak (RRD maximums) of CPU %, memory %, disk read/write and network in/out |
| `pNode` | vHost | nodes: status, IP, PVE and kernel versions, CPU model/sockets/cores/threads, CPU and RAM usage, load, swap, root FS, boot mode, Secure Boot, subscription, VMs and containers |
| `pNodeNIC` | vNIC | node interfaces: physical NICs, bonds (mode, slaves), bridges (ports, VLAN aware), VLANs, address, gateway, MTU |
| `pCluster` | vCluster | cluster: quorum, nodes online, PVE versions, VMs/containers running/total, templates, CPU threads and RAM of the nodes vs assigned, HA resources, backup and replication jobs, Ceph health |
| `pStorage` | vDatastore | storage: type, content, shared (listed once) or per node, enabled/active, capacity/usage, path or target |
| `pPhysicalDisk` | | node disks: type, model, serial, size, SMART health, SSD wearout, used by |
| `pHA` | | HA resources: requested and current state, node, group, restart/relocate limits |
| `pBackupJob` | | scheduled backup jobs: schedule, next run, storage, selection, exclusions, mode, compression, retention |
| `pReplication` | | storage replication jobs: source, target, schedule, last sync, duration, failures, error |
| `pPool` | | resource pools and their members |
| `pHealth` | vHealth | checks: quorum, offline nodes, mixed PVE versions, node RAM ≥ 90%, root FS ≥ 85%, storage ≥ 80/90% or not active, SMART not OK, SSD wearout ≤ 10%, snapshots older than 7 days, VMs/containers without backup or with the last backup older than 7 days, locked guests, guest agent disabled or not running, CD-ROMs with an ISO, HA resources in error, replication errors, disabled backup jobs, Ceph health, nodes without an active subscription |
| `pSource` | vSource | source: target, type, version, nodes, user, date, duration, API calls, rows per tab, warnings |

Sizes are in GiB, memory in MiB.

## APIs used

### Nutanix

**Prism Element**, connecting directly to the cluster:

- v2.0: `cluster`, `hosts` (+ `hosts/{uuid}/host_nics`), `vms?include_vm_disk_config&include_vm_nic_config`,
  `storage_containers`, `disks`, `networks`, `images` (AHV only), `volume_groups`, `protection_domains`
  (+ `dr_snapshots`), `snapshots`, `alerts?resolved=false`, `virtual_disks` (only when v2 `vms` is not available)
- v1: `vms`, for guest OS, IPs, NGT, used space, protection domain and CVMs; `storage_pools`

**Prism Central**:

- v3 (paginated `POST .../list`): `clusters`, `hosts`, `vms`, `subnets`, `images`, `projects`
- for each registered Prism Element, the same v1/v2 APIs as above through Prism Central
  (`?proxyClusterUuid=<uuid>`) for storage, physical disks, snapshots, alerts and host NICs.
  If a cluster does not answer through Prism Central, the collection carries on with the v3 data,
  reports a warning, and it is worth running it directly against that Prism Element too.
  Set `PC_PROXY=false` to skip this part.

All calls are read-only (`GET`, plus the v3 `POST .../list` queries). Automatic pagination (`count/page`
for v1/v2, `offset/length` for v3) and 3 retries on network errors and 5xx. An error in a single section
does not stop the collection: it ends up in the warnings, the log and `nSource`.

### Proxmox VE

Login with `POST /access/ticket` (or the API token header), then only `GET` calls on `/api2/json`:

- cluster: `version`, `cluster/status`, `cluster/resources`, `storage`, `cluster/ha/resources`, `cluster/ha/status/current`,
  `cluster/backup`, `cluster/replication`, `pools`, `cluster/ceph/status` (only with RBD/CephFS storages)
- each online node: `status`, `network`, `disks/list`, `storage`, `subscription`, `replication`,
  `storage/{storage}/content?content=backup` (backup storages, shared ones read once)
- each VM/container: `config`, `snapshot`; for running QEMU VMs with the guest agent enabled
  `agent/network-get-interfaces` and `agent/get-osinfo`; for running containers `interfaces`

Per-guest calls run 6 at a time. Offline nodes are skipped with a warning (their guests are still listed from
`cluster/resources`). An error in a single section ends up in the warnings, the log and `pSource`.


## Configuration

Optional environment variables (user or system environment variables on Windows, `-e NAME=value` with Docker):

| Variable | Default | Notes |
|----------|---------|-------|
| `CSV_DELIMITER` | `;` | CSV separator (`;` opens directly in Excel with European regional settings) |
| `CSV_DECIMAL` | `,` with `;`, `.` with `,` | CSV decimal separator (the Excel file has real numbers) |
| `VERIFY_TLS` | `false` | `true` to verify Prism / Proxmox certificates (usually self-signed) |
| `ALLOW_HTTP` | `false` | `true` to accept `http://` addresses (only for tests: the password would travel in clear text) |
| `CONNECT_TIMEOUT_SECONDS` | `10` | time to open the connection to Prism / Proxmox before giving up (no retries) |
| `MAX_SESSIONS` | `2000` | container only: maximum number of browser sessions at the same time |
| `PC_PROXY` | `true` | from Prism Central, also read PE data through the proxy |
| `HEALTH_SNAPSHOT_DAYS` | `7` | snapshot age reported in `nHealth` / `pHealth` |
| `HEALTH_STORAGE_WARN_PCT` / `_CRIT_PCT` | `80` / `90` | storage usage thresholds in `nHealth` / `pHealth` |
| `HEALTH_PERF_CPU_PCT` / `_MEM_PCT` | `90` / `90` | 24h performance: CPU / memory 95th percentile reported in the health checks |
| `HEALTH_PERF_LATENCY_MS` | `20` | 24h performance (Nutanix): storage latency 95th percentile reported in `nHealth` |
| `HEALTH_PERF_IDLE_CPU_PCT` | `1` | 24h performance: running VMs whose CPU never went above this are reported as idle |
| `HEALTH_BACKUP_DAYS` | `7` | Proxmox: last backup older than this is reported in `pHealth` |
| `PVE_CONCURRENCY` | `6` | Proxmox: per-VM API calls in parallel |
| `EXPORT_TTL_MINUTES` | `120` (Docker) | minutes a finished inventory is kept by the container |
| `TZ` | `Europe/Rome` (Docker) | time zone of the dates in the files; on Windows the PC time zone is used |


## Known limits

- Tested on a real Prism Element (AOS 7.5.1.1, ESXi 8.0.3) and on a simulated Prism (AHV, ESXi, Prism Central).
  On ESXi, Prism does not report BIOS/BMC versions or host NIC MTU/LLDP data (the fields are null), so those
  columns stay empty. The guest OS is the VMware guest ID (for example `almalinux_64Guest`).
- ESXi port groups have no IPAM, so subnet addressing columns stay empty; the Image Service and NGT
  checks only apply to AHV.
- Proxmox VE support is tested on a Proxmox VE 9 cluster and a simulated Proxmox VE 8 cluster: if a column
  comes out empty on your system, open an issue with the raw API sample (link under *Collection log*;
  passwords and tokens are removed).
- Proxmox does not know the space used inside QEMU disks, so `Used GiB` is filled only for containers.
- It is a snapshot of the current state, like RVTools: the only history is the optional 24h performance,
  taken from the statistics Prism and Proxmox VE already keep (5-minute samples on Nutanix, RRD on Proxmox VE).
- The Windows setup is built on Linux and is not code-signed.

Nutanix, Prism, AHV, Proxmox and RVTools are trademarks of their respective owners; this project is not affiliated
with or endorsed by them.

## Release notes

- **1.2.0** (2026-12-29): API key sign-in for Nutanix, simpler Windows updates.
  - Nutanix: besides username and password you can sign in with the **API key of a service account** (Prism Central).
    The key is only used for the collection: it is never written to files, logs or the raw API sample.
  - If Prism Central does not accept the key for the Prism Element data, the inventory continues with the data available
    and says what is missing; a refused key gives a specific error message.
  - Windows setup and uninstaller: if the program is running they close it and go on, instead of asking to close it by hand.
- **1.1.1** (2026-12-29): security and maintenance updates, no functional changes.
  - Node.js 22.24.0 (security release) in the Windows setup and in the Docker image.
  - Docker image rebuilt on the current `node:22-bookworm-slim` base with the latest Debian packages.
  - `unzipper` 0.10.14 → 0.12.5 and `uuid` 8.3.2 → 11.1.1, used by the Excel library: both had known vulnerabilities
    in functions this program does not use. `npm audit` now reports 0 vulnerabilities.
  - Minor updates of other libraries (`qs`, `negotiator`, `accepts`, `iconv-lite`, `get-intrinsic`).
- **1.1.0**: optional *Include performance of the last 24 hours* (tabs `nPerf` / `pPerf`, performance health checks).
- **1.0.0**: Nutanix (Prism Element / Prism Central) and Proxmox VE inventory, HTTPS only with certificate fingerprint, Windows setup and Docker image.

## Author

MMOUi (@M.Maragno) · Designed by Mattia Maragno · Created with Claude.ai
