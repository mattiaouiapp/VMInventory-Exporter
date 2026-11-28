# VMInventory Exporter

An "RVTools for Nutanix": point it at a **Prism Element** or **Prism Central** with a set of credentials,
and it reads the whole inventory through the REST APIs (clusters, hosts, VMs, disks, NICs, storage containers,
subnets, images, snapshots, protection domains, alerts...). The result is a set of **CSV** files, one per tab
like the RVTools sheets and all bundled in a ZIP, plus the same content in an **Excel** workbook with one sheet per tab.

It runs on the technician's own Windows PC: the setup installs it without administrator rights, and the
program opens a portal in the browser that is reachable only from that PC (`127.0.0.1`).

**No history**: an inventory is kept only as long as you need to download it. It is deleted when you
start a new one or close the program, and at the latest on the next start.

## Usage

1. Launch **VMInventory Exporter** from the desktop or the Start menu, and the portal opens in your browser.
2. **New inventory**, three fields:
   - **Prism Element or Prism Central name or IP**: for example `pe01.customer.local`, `10.10.1.50` or `pc.customer.local:9440`.
     Port 9440 is the default and PE vs PC is detected automatically.
   - **Username**: a read-only user (*Viewer* role) is enough.
   - **Password**: never stored, only kept in memory for the collection.
3. **Start collection**: a progress bar shows the current step and the log scrolls live. When it is done you get:
   - a summary (clusters, hosts, VMs powered on/total, vCPUs, RAM, storage) and the health checks (critical / warning / info);
   - **All CSV files (ZIP)** and **Excel (XLSX)**, with one sheet per tab, frozen headers and filters;
   - the tabs, grouped, each with **Preview** (filterable table in the browser) and **CSV**;
   - under *Collection log*, the log and a **raw API sample** for troubleshooting (see below).
4. When you are done, click **Close program** in the portal, or close the program window.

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
- The setup is not code-signed, so Windows SmartScreen may show "Windows protected your PC":
  *More info > Run anyway*.

### Building the setup

On Linux, with `nsis`, Node.js, `curl` and `python3` installed:

```bash
./windows/build-setup.sh      # -> windows/release/vminventory-exporter-setup-<version>.exe
```

The script downloads Node.js for Windows from nodejs.org and checks it against the official SHA256.
It installs the production dependencies, runs the test suite on the app exactly as it will be packaged,
and compiles `windows/installer.nsi`.

### Running from source

On any OS with Node.js 22:

```bash
cd app && npm ci
node server.js --desktop      # same as the Windows program: 127.0.0.1, random port, opens the browser
```

## Tabs

| Tab | RVTools equivalent | Content |
|-----|--------------------|---------|
| `nInfo` | vInfo / vCPU / vMemory | VMs: power state, guest OS, IPs, host, vCPUs (sockets × cores), RAM, disks, provisioned/used space, NICs and networks, boot (Legacy/UEFI/Secure Boot), NGT, VMware Tools, protection domain, project/owner/categories (PC), CVM |
| `nDisk` | vDisk | disks and CD-ROMs of each VM: device, bus, size, storage container, path, volume group, mounted image |
| `nNetwork` | vNetwork | VM NICs: MAC, subnet, VLAN, IPs, model, connected |
| `nSnapshot` | vSnapshot | VM and protection domain snapshots, with date, age and expiry |
| `nNGT` | vTools | guest tools: Nutanix Guest Tools (installed, version, reachable, ISO mounted) and VMware Tools (status, installer mounted) |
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

Sizes are in GiB, memory in MiB.

## APIs used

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

## Troubleshooting: raw API sample

Field names change between AOS versions and hypervisors, so a column can come out empty on a cluster
even though the data is there. Every collection therefore also saves the **first two entries of each API
response** (`raw-sample.json`, link under *Collection log*). Fields that look like passwords, secrets, tokens
or credentials are replaced with `[REDACTED]`. It does hold the same kind of data as the inventory
(names, IPs), so review it before sharing it. Attach it to an issue with a note about which columns are
empty, and the mapping can be fixed.

## Configuration

Optional environment variables (user or system environment variables on Windows):

| Variable | Default | Notes |
|----------|---------|-------|
| `CSV_DELIMITER` | `;` | CSV separator (`;` opens directly in Excel with European regional settings) |
| `CSV_DECIMAL` | `,` with `;`, `.` with `,` | CSV decimal separator (the Excel file has real numbers) |
| `VERIFY_TLS` | `false` | `true` to verify Prism certificates (usually self-signed) |
| `PC_PROXY` | `true` | from Prism Central, also read PE data through the proxy |
| `HEALTH_SNAPSHOT_DAYS` | `7` | snapshot age reported in `nHealth` |
| `HEALTH_STORAGE_WARN_PCT` / `_CRIT_PCT` | `80` / `90` | storage usage thresholds in `nHealth` |

## Tests

The test suite starts a fake Prism Element (AHV and ESXi) and a fake Prism Central (`test/mock-prism.js`).
It checks every tab, pagination, the proxy fallback, login errors, CSV/ZIP/XLSX and the raw sample. On the
portal it checks the collection, the downloads, that no history is kept and that the password never reaches
the disk; in desktop mode it checks the token, closing and cleanup.

```bash
cd app && npm ci && node ../test/run-tests.js
# fake Prism to try the portal without a cluster: node test/mock-prism.js pe 9440   (or pc), user admin / secret
```

## Known limits

- Tested on a real Prism Element (AOS 7.5.1.1, ESXi 8.0.3) and on a simulated Prism (AHV, ESXi, Prism Central).
  On ESXi, Prism does not report BIOS/BMC versions or host NIC MTU/LLDP data (the fields are null), so those
  columns stay empty. The guest OS is the VMware guest ID (for example `almalinux_64Guest`).
- ESXi port groups have no IPAM, so subnet addressing columns stay empty; the Image Service and NGT
  checks only apply to AHV.
- No historical metrics: it is a snapshot of the current state, like RVTools.
- The Windows setup is built on Linux and is not code-signed.

Nutanix, Prism, AHV and RVTools are trademarks of their respective owners; this project is not affiliated
with or endorsed by them.

## Author

MMOUi (@M.Maragno) · Designed by Mattia Maragno · Created with Claude.ai
