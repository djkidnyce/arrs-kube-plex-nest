# Changelog

## v1.5.3
- Prowlarr 3.1.0.5799-ls171 (major version, up from 2.7.0.5723-ls168). Upstream moves to .NET 10; no breaking changes listed in the release notes. Tested in place upgrade from 2.7.0 on the same config: health probe, API key, application sync and the deploy.sh auto wire calls all work; memory stays near 120 MiB. Database migration is forward only, back up first
- Held: Whisparr stays on v3-3.0.0.400 (v3 is upstream beta)

## v1.5.2
- Security: ClamAV 1.5.5, a security release that fixes 10 vulnerabilities affecting 1.5.4 and earlier (ClamAV blog, Nov 18 2026)
- Bump Plex 1.43.6.11212-fa660d0cd-ls336, Dispatcharr 0.34.1, AudiobookShelf 2.38.0, LazyLibrarian version-632de0cd
- Image rebuilds only: Sonarr 4.0.20.3014-ls8, Radarr 7.0.3.10918-ls330, Lidarr 3.1.6.5079-ls51, Tautulli v2.19.1-ls254, SABnzbd 5.1.3-ls284
- Held: Prowlarr stays on 2.7.0.5723-ls168 (3.1.0 is a major version, upgrade separately after a backup); Whisparr stays on v3-3.0.0.400 (v3 is upstream beta)
- Current: gluetun v3.41.3, Seerr v3.5.2, curl 8.23.0, busybox 1.38.0, python 3.13.18-alpine
- Every pin remains tag@sha256 using the multi arch index digest

## v1.5.1
- Security: pin ClamAV to 1.5.4 (was the floating 1.5 tag), which fixes CVE-2026-20337, CVE-2026-20338, CVE-2026-20339, CVE-2026-20345, CVE-2026-20346 and CVE-2026-20347
- Security relevant base images: curl 8.23.0, busybox 1.38.0, python 3.13.18-alpine (now pinned to the patch release)
- Supply chain: every image is now pinned as tag@sha256 using the multi arch index digest, so a repointed tag can no longer change what runs
- Radarr 7.0.3.10918-ls328 (major version, up from 6.4.4; database migration is forward only, back up first)
- Bump Plex 1.43.5.11079-b3b13e506-ls332, Prowlarr 2.7.0.5723-ls168, Lidarr 3.1.6.5079-ls48, Tautulli v2.19.1-ls252, Seerr v3.5.2, Dispatcharr 0.33.0, AudiobookShelf 2.37.2, LazyLibrarian version-c7d6bc6b
- Image rebuilds only: Sonarr 4.0.20.3014-ls5, SABnzbd 5.1.3-ls281
- Held: Whisparr stays on v3-3.0.0.400, gluetun v3.41.3 is current

## v1.5.0
- Bump SABnzbd 5.1.3-ls278, Tautulli v2.18.2-ls249, Seerr v3.5.1, Dispatcharr 0.32.0
- Drive VPN rotation interval through vpn.rotationIntervalSeconds; remove kubectl edit guidance that caused ConfigMap field-manager conflicts

All notable changes to this Helm chart are documented here.

## [1.2.0] - 2026-07-27

### Added
- **AudiobookShelf** (`audiobookshelf.enabled`, default off): official
  `ghcr.io/advplyr/audiobookshelf` image for audiobooks and podcasts. Config +
  metadata PVCs, media share at `/mnt/media`, expose toggle, probes, nightly
  backup coverage.
- **Dispatcharr** (`dispatcharr.enabled`, default off): all-in-one IPTV stream
  manager (`ghcr.io/dispatcharr/dispatcharr`), PostgreSQL/Redis/Celery/web in
  one pod persisting to a `/data` PVC, expose toggle, and a NetworkPolicy
  letting Plex use it as a live TV/DVR source. Its data is PostgreSQL, so it is
  intentionally excluded from the SQLite config-backup; back up `/data`
  separately if needed.

### Fixed
- Folds in the never-pushed v1.1.10 auto-wire idempotency fix (skip-check now
  matches `"implementation":"Sabnzbd"` instead of a top-level host key Servarr
  does not emit), so re-runs no longer print false "could not add" warnings.

### Testing
- Guards for AudiobookShelf (mounts, both PVCs, pinned image) and Dispatcharr
  (/data mount, PVC, pinned image, and confirmed exclusion from the SQLite
  backup). Full sweep across configurations, backup and seed suites pass.
- New live-validation items (confirm on cluster): the advplyr image running
  non-root with fsGroup, and the Dispatcharr all-in-one first-boot.

## [1.2.0] - 2026-07-27

### Added
- **AudiobookShelf** (`audiobookshelf.enabled`, default off): the official
  `ghcr.io/advplyr/audiobookshelf` image for audiobooks and podcasts. Config
  and metadata on their own PVCs, media share mounted at `/mnt/media`, expose
  toggle, health probes, and nightly backup coverage.
- **Multiple Tautulli instances** (`tautulli.extraInstances`): since Tautulli
  cannot merge multiple Plex servers into one view, a two-server setup can now
  add one Tautulli per extra server, each a full instance with its own config
  PVC, service, and backup coverage. The base `tautulli` is unchanged, so
  existing installs are unaffected.

### Fixed
- Folds in the v1.1.10 auto-wire idempotency fix (skip-check now detects an
  existing SABnzbd client by `"implementation":"Sabnzbd"` rather than a
  top-level host key that Servarr never emits), which was never pushed
  separately.

### Testing
- Guards for AudiobookShelf (mounts, both PVCs, pinned image) and extra
  Tautulli instances (PVC + service each). Backup app list correctly appends
  enabled apps and every extra Tautulli, verified across configurations.

## [1.1.9] - 2026-07-22

Bugfixes for two issues found deploying v1.1.8.

### Fixed
- **Seerr image tag.** v1.1.8 pinned `ghcr.io/seerr-team/seerr:3.3.0`, but
  Seerr's published tags carry a `v` prefix, so that tag does not exist and the
  pod went ImagePullBackOff. Corrected to `v3.3.0`. (The migration itself works:
  once pulled, Seerr logs "Overseerr to Seerr migration completed successfully".)
- **Auto-wire Lidarr API version.** The auto-wire used `/api/v3` for all three
  *arrs, but Lidarr's API is `/api/v1` (Sonarr and Radarr are v3), so Lidarr's
  download-client POST 404'd. Each app now uses its correct API version.

## [1.1.8] - 2026-07-22

Connectivity and performance release. Note: the deploy.sh auto-wiring and
Prowlarr indexer steps are live REST calls and are validated on a running
cluster, not by the offline test harness.

### Changed
- **Overseerr migrated to Seerr.** Overseerr and Jellyseerr merged into Seerr
  (docs.seerr.dev) and are deprecated. Now runs the native rootless
  `ghcr.io/seerr-team/seerr:3.3.0` image (user 1000:1000, no PUID/PGID), with
  the config volume at `/app/config`. The existing Overseerr database on the
  `seerr-config` PVC surfaces at the new path and Seerr auto-migrates it on
  first start; the nightly backup covers `seerr-config`, so it is recoverable.

### Added
- **Optional local SABnzbd downloads PVC** (`sabnzbd.downloads`, default
  **off**). By default everything stays on the SMB share, so no local disk is
  needed on the node. When enabled on a node with free disk, the
  incomplete/unpack directory moves to a local PVC (a big throughput win from
  keeping random I/O off the network) while completed files still land on
  `/mnt/media` for same-filesystem arr imports. Either way the seed script
  standardizes `download_dir`/`complete_dir` to `/mnt/media/usenet/*` by
  default, fixing installs whose dirs were elsewhere on the share.
- **Restore-safe auto-wiring.** deploy.sh registers SABnzbd as a download
  client in Sonarr, Radarr, and Lidarr over their REST APIs after deploy. It
  GETs existing download clients first and skips any app already configured,
  so restored or hand-set apps are never touched or duplicated. Disable with
  `--no-autowire` or `autowire.enabled: false`.
- **Prowlarr** (`prowlarr.enabled`, default true) for centralized indexer
  management, with its own deployment, service, config PVC, backup coverage,
  and a NetworkPolicy allowing it to reach the arrs for indexer sync.
- **Internal connection reference in NOTES**: the exact host/port/SSL values
  for wiring the arrs to SABnzbd and Overseerr/Tautulli to Plex, using stable
  cluster DNS names rather than the pod IPs the plex.tv picker stores.
- README sections for connecting apps, auto-wiring, Prowlarr, the Seerr
  migration, and SABnzbd download performance.

### Fixed
- **ClamAV now excludes the config backups, scan reports, and the incomplete
  download directory** from scans. With backups, reports, and (by default) the
  incomplete download dir all living under `/mnt/media`, the unfiltered scan
  was wasting time recursing into backup archives and scanning partial,
  in-progress download files. Completed downloads under `/mnt/media/usenet/
  complete` are still scanned. Exclusions are derived from the other values so
  they cannot drift.

### Testing
- tests/validate.py: 284 checks, up from 256. New guards cover the Seerr image
  and rootless securityContext, the /app/config path, the local downloads
  volume and its seeded dirs, and Prowlarr's deployment/service/PVC/policy.
  A disabled service is correctly dropped from the backup app list.
- tests/render.py gained merge, splitList, and map-range support.

## [1.1.7] - 2026-07-22

### Fixed
- **Config backup skipped WAL-mode databases, silently.** The backup opened
  each database in place from the read-only config mount, but SQLite cannot
  open a WAL-mode database from a read-only filesystem: it needs to create the
  -shm shared-memory file, which fails with "unable to open database file". In
  production this skipped Tautulli's entire database (the archive contained its
  config files but no data, useless for restore) and Sonarr's logs.db. Found on
  the first real backup run.

  copy_database now stages each database and its -wal/-shm sidecars into
  writable /tmp first (a read, always permitted on a read-only mount), then
  checkpoints and verifies there. A torn read from a checkpoint racing the copy
  is caught by integrity_check and retried up to three times. The read-only
  mount, and its safety guarantee, is preserved.

### Testing
- tests/test_backup.py: added a WAL-mode-database-from-a-read-only-source case,
  the exact production failure, verifying the database ends up in the archive
  (not skipped) and restores with integrity_check ok and all rows, including
  writes made during the backup.

## [1.1.6] - 2026-07-21

### Added
- **Config backup CronJob.** Every app in this stack keeps its state in a
  SQLite database on a config PVC backed by the cluster default StorageClass,
  which on a single-node install is one disk with no redundancy. A nightly job
  now copies each config volume to the media share (`backup.destination`,
  default `/mnt/media/.backups`), keeping `backup.keep` archives per app.

  Databases are copied with SQLite's online backup API rather than as files, so
  nothing has to be stopped and a database written to mid-copy cannot yield an
  archive that looks valid and fails at restore time. Volatile directories
  (logs, caches, Plex metadata) and `-wal`/`-shm`/`-journal` sidecars are
  excluded. The job runs non-root with a read-only root filesystem and mounts
  every config PVC read-only; only the media share is writable.

  Plex is excluded by default because its config volumes are StatefulSet
  volumeClaimTemplates and can reach tens of gigabytes of regenerable
  metadata.

  Failures reuse the ClamAV webhook if one is configured.
- README: backup configuration and a step-by-step restore procedure.

### Testing
- tests/test_backup.py: 16 checks, including the case that matters most, a
  database written to continuously during the backup. Verifies the restored
  copy passes `integrity_check`, that the running app is never locked out,
  that WAL-mode databases restore intact, retention, and the failure modes
  (unwritable destination, no apps, missing mount).
- tests/validate.py gained guards asserting config PVCs are mounted read-only,
  the media share is writable, the job runs non-root with a read-only root
  filesystem, and every app in `backup.apps` actually has its PVC mounted.

### Fixed
- Backup image corrected before release: the first implementation used a shell
  script on `alpine`, which ships with neither `sqlite3` nor `curl` and cannot
  install them under a read-only root filesystem. Rewritten against the Python
  standard library on a stock `python:3.13-alpine` image.

## [1.1.5] - 2026-07-21

Captures everything discovered during the first production deployment. Three
chart bugs, plus configuration that previously required manual intervention.

### Fixed
- **Overseerr was never persisting its database.** The config PVC was mounted
  at `/app/config`, the path used by the upstream image, but this chart runs
  the LinuxServer build, which uses `/config`. Overseerr wrote to ephemeral
  container storage and warned about it on every start; all settings were lost
  on each restart. Now mounted at `/config`.
- **SABnzbd could not be configured reliably.** It rewrites `sabnzbd.ini` from
  memory on shutdown, so edits to a running instance are discarded. Settings
  are now applied by an init container before SABnzbd starts:
  `enable_https = 0` (the *arrs use plain HTTP internally), `inet_exposure`
  (default 4, since NodePort and LoadBalancer translate the source address and
  SABnzbd otherwise refuses every client as "external"), and `host_whitelist`
  seeded with cluster DNS names plus anything in
  `sabnzbd.config.hostWhitelist`.
- **Exposed services were unreachable even when published.** Publishing a port
  without a matching NetworkPolicy meant default-deny dropped the traffic
  silently. Each exposed service now renders its own ingress policy.

### Added
- **`expose` values block.** `expose.mode` of `nodePort` (new default),
  `loadBalancer`, or `clusterIP`, with per-service toggles and pinned
  nodePorts. NodePort is the default because MetalLB's L2 announcements do not
  reach clients on every network, while NodePort works anywhere.
- **ClamAV scan reports** written to `clamav.reportDir` on the media share
  (default `/mnt/media/.clamav-reports`, last `clamav.keepReports` kept), so
  scan history is readable from any SMB client with no UI required.
- **`clamav-definitions` CronJob** updating signatures on its own schedule
  (default every 6 hours), so scans start current and definitions can be
  refreshed without running a scan.
- **`plex.libraries`** declared in values and created automatically over the
  Plex API after each server is claimed. Libraries live in Plex's database, so
  the API is the only supported path.
- deploy.sh asks how many Plex servers to run, then collects one claim token
  per server at the very end, applying each immediately and creating that
  server's libraries. Tokens are single-use with a ~4 minute expiry, so they
  are requested only when they can be consumed at once.
- `my-values.example.yaml`: a documented template for machine-specific
  settings. `my-values.yaml` is already gitignored, so node IPs and hostnames
  stay local rather than being committed.
- README: exposing UIs, MetalLB interface pinning with Calico VXLAN, SABnzbd
  configuration behavior, changing `nas.host` after install (the StorageClass
  and PV are immutable), and ClamAV reporting.

### Testing
- tests/test_sab_seed.sh: 12 checks covering the seed script against real
  sabnzbd.ini shapes. Found and fixed two bugs before release: a trailing
  comma in SABnzbd's own whitelist produced an empty entry
  (`download,,sabnzbd`), and a fresh install left settings unapplied until a
  second restart because the config file did not exist yet. The script now
  writes a minimal config on first boot, verified readable by configobj,
  SABnzbd's own parser.
- tests/render.py `--set` now understands list index syntax (`key[0]=value`),
  without which array values were silently ignored by the test harness.
- tests/validate.py: 231 checks, up from 191. New guards cover the Overseerr
  config path, the SABnzbd seed init container, exposed services having both a
  published port and a matching ingress policy, nodePorts being pinned and in
  range, and the plex-libraries ConfigMap.
- tests/render.py gained `and`, `or`, `printf`, `concat`, `join`, `append`,
  `index`, map-ranging, `$` root access, and Go string-escape handling.
- All four exposure modes and both VPN modes render and validate.

## [1.1.4] - 2026-07-20

First release validated against a real cluster (kubeadm 1.36, Calico, MetalLB,
local-path, TrueNAS SMB). Six defects surfaced that static validation could not
catch, four of them inherited from v1.0. Also folds in the v1.1.3 doc notes,
which were never released.

### Fixed
- **VPN never worked.** `OPENVPN_CUSTOM_CONFIG` was pointed at a directory;
  gluetun requires a single file and exited with "filepath is a directory" on
  every start since v1.0. Reworked into `vpn.mode`:
  - `native` (new default): gluetun's built-in provider support
    (`vpn.provider`, default privado) with `serverCountries`/`serverCities`/
    `serverHostnames` filters. No .ovpn files, working server rotation.
  - `custom`: the .ovpn workflow, with `vpn.customConfigFile` naming the single
    file gluetun actually accepts (required-guarded).
- **gluetun capability set was too small to run.** `drop: ALL` + `NET_ADMIN`
  left it unable to write its config (`chown` then `open ... permission
  denied`, because dropping ALL strips root's implicit file powers) and unable
  to drop privileges (`setuid('nonrootuser') failed`). Now adds CHOWN,
  DAC_OVERRIDE, SETUID, SETGID. NET_RAW intentionally still omitted.
- **SABnzbd was permanently unready.** Probes hit `/api`, which returns 403
  without an API key, so kubelet killed the container in a loop. Switched to
  `tcpSocket`.
- **`openvpn.cred` mount hung the pod** whenever that key was absent from the
  Secret. Now mounted only in custom mode.
- **deploy.sh `--rollback-on-failure` guaranteed failure.** The ClamAV
  definitions PVC is WaitForFirstConsumer and stays Pending until the CronJob
  first fires, so helm's readiness gate could never pass and rolled back
  healthy installs. Flag removed.
- **.ovpn Secret creation hit the 256KiB annotation limit** because it routed
  through client-side apply. Now creates directly.
- deploy.sh: literal `\033[2m` escape codes printed in prompts (`read` does not
  interpret them; switched to ANSI-C quoting).
- deploy.sh: share sizes like `30tb` are normalized to `30Ti` at the prompt
  instead of failing schema validation minutes later inside helm.

### Changed
- **Plex claim token is now the LAST prompt**, asked after helm completes, and
  it immediately restarts plex-0 to consume it. Tokens are single-use with a
  ~4 minute expiry, so asking before a multi-minute install guaranteed expiry.
- deploy.sh writes `OPENVPN_USER`/`OPENVPN_PASSWORD` alongside `openvpn.cred`,
  so switching `vpn.mode` never requires re-entering credentials.
- **startupProbes on every long-running container** (Plex 10 min, apps 5 min).
  On a loaded node, slow first boots were liveness-killed into restart loops
  before they could finish initializing.

### Documentation
- README: VPN modes, the gluetun capability rationale, why SABnzbd uses TCP
  probes, DNS behavior inside the VPN pod (and why not to set
  `DNS_KEEP_NAMESERVER`), and gluetun API key rotation.

### Testing
- tests/validate.py: 191 checks, up from 171. New guards assert the gluetun
  capability set, that `OPENVPN_CUSTOM_CONFIG` is never a directory, native
  mode wiring (credentials present, no init container, no cred mount), non-HTTP
  SABnzbd probes, and startupProbe presence on every app container.
- tests/render.py: added `eq`, `ne`, `not`, `empty`, `default`, and `with`.
- Both vpn.mode paths render and are asserted, plus a negative test that custom
  mode without `customConfigFile` fails to render.

## [1.1.2] - 2026-07-17

### Fixed
- **Plex transcode scratch volume.** Transcode sessions previously wrote to
  Plex's default temp path on the 10Gi config PVC; concurrent 4K sessions
  could fill it and break the server's SQLite database writes. Added a
  disk-backed emptyDir at `/transcode` (`plex.transcodeScratchSize`, default
  20Gi) with a NOTES step to point each server's transcoder temp directory
  at it. Deliberately NOT memory-backed: a tmpfs emptyDir counts against the
  container's 4Gi memory limit and would invite OOMKills. Regression guards
  added (emptyDir present, sized, not tmpfs). Prompted by external QA ticket
  AKPN-009 (premise corrected: transcodes never touched the SMB share).

### Rejected external QA tickets (for the record)
- AKPN-007 (add headless service): already present since v1.0; proposed
  selector would have broken per-pod DNS.
- AKPN-008 (preStop hooks for SMB locks): configs are on block storage, not
  SMB; hook was a no-op that slows drains.
- Gluetun startupProbe on :8000/v1/health: no probes exist on gluetun to fix;
  the proposed probe targets the auth-gated control server and would
  crash-loop the pod (health endpoint is 127.0.0.1:9999).

## [1.1.1] - 2026-07-15

### Fixed
- **SABnzbd unreachable through gluetun's firewall.** gluetun drops NEW inbound
  connections on the pod interface by default, so the *arrs and kubelet probes
  could never reach SABnzbd:8080 even with a NetworkPolicy allow. Added
  `FIREWALL_INPUT_PORTS={{ sabnzbd.port }}` to the gluetun container (gluetun
  wiki, firewall.md: required for Kubernetes sidecars). Credit: external QA
  review.
- Removed stale `templates/plex-hpa.yaml`, `templates/secrets.yaml`, and
  `templates/namespace.yaml` that survived the v1.1.0 push. The orphaned HPA
  template referenced deleted values and made the chart fail to render
  entirely; the other two caused Helm ownership conflicts at install.
- ClamAV memory raised (requests 1536Mi, limits 4Gi) — the signature database
  alone needs ~1.5Gi at load; 3Gi left too little headroom for large scans.

### Added
- README: block-storage requirement for config PVCs (SQLite must not sit on
  SMB/NFS) and SABnzbd download-path guidance for atomic imports.
- NOTES: multi-replica claim-token expiry warning.
- tests/validate.py: regression guard asserting gluetun exposes
  FIREWALL_INPUT_PORTS matching the SABnzbd port.

## [1.1.0] - 2026-07-14

### Fixed
- **Deploy-blocking:** removed `templates/secrets.yaml` and `templates/namespace.yaml`.
  Both collided with the resources deploy.sh creates imperatively, failing first
  installs with "invalid ownership metadata" and risking credential overwrite on
  upgrades. Secrets are now imperative-only.
- **Plex autoscaling removed.** Plex cannot scale horizontally (SQLite config,
  no clustering, no session sharing). The HPA created empty unclaimed servers.
  Replaced with `plex.replicas` (default 2) running independent Plex servers,
  each with its own config PVC and LoadBalancer port.
- **gluetun control-server auth.** gluetun >= v3.40 requires authentication on
  all control-server routes. deploy scripts now generate a random API key in the
  `gluetun-control-auth` Secret; rotate.sh authenticates with `X-API-Key`.
- Removed `OPENVPN_USER`/`OPENVPN_PASSWORD` env vars that mapped the entire
  two-line credential file into both variables.
- scan.sh: freshclam failures are no longer silently swallowed; infected-count
  no longer double-prints "0".
- deploy.sh: replaced `eval` prompt assignment (quote-injection) with `printf -v`;
  fixed `--rollback-on-failure` to be Helm-version aware (`--atomic` on v3).
- README: resolved committed merge-conflict markers.

### Security
- All images version-pinned (no `:latest`); `values.schema.json` rejects `:latest`.
- Removed the filebrowser container (default admin/admin credentials) and its
  PVCs/Service. `.ovpn` files now load via `deploy.sh --ovpn-dir` into the
  `vpn-ovpn-configs` Secret — never stored in the repo.
- Per-app NetworkPolicies replace the blanket intra-namespace allow: SABnzbd is
  reachable only from the *arrs, the *arrs only from Overseerr; gluetun's
  control API (8000) is unreachable from other pods.
- Pod hardening on every workload: `seccompProfile: RuntimeDefault`, dropped
  capabilities (LSIO containers keep only what s6 needs), 
  `allowPrivilegeEscalation: false`, `automountServiceAccountToken: false`.
- ClamAV CronJobs run non-root (1000:1000) with capabilities dropped.
- SMB mount tightened from `0777`+`noperm` to `0770`.
- ClamAV webhook URL (a bearer credential on ntfy) is no longer cached on disk.
- Plex probes moved to the canonical unauthenticated `/identity` endpoint.
- Resource requests/limits added to gluetun, rotator, init, and ClamAV containers.

### Added
- `nas.host` is now required at render time (clear failure instead of `//` mount).
- `values.schema.json`, `.helmignore`.
- `tests/validate.py` offline render/cross-reference harness.
- `.github/workflows/ci.yaml`: helm lint + template + kubeconform + shellcheck.

## [1.0.1] - 2026-06-19

### Changed
- Bumped the chart version from `1.0.0` to `1.0.1`.
- Added a release history reference in the README so the latest changes are easier to find.
- Documented the current release notes for the chart.

## [1.0.0] - 2026-06-19

### Added
- Initial release of the `arrs-kube-plex-nest` chart.
- Included deployment templates and configuration for Plex, SABnzbd, VPN, *arr services, ClamAV scanning, networking, secrets, and storage support.
