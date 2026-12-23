#!/usr/bin/env bash
# plainops installer: one fresh Ubuntu/Debian node -> k3s + plainops platform.
#
#   curl -fsSL https://get.plainops.dev | bash
#   curl -fsSL https://get.plainops.dev | PLAINOPS_DOMAIN=apps.example.com PLAINOPS_ACME_EMAIL=me@example.com bash
#   bash install.sh --uninstall [--purge]
#   bash install.sh --reset-password <email>   # one-time link to set a new password (works for one hour)
#   bash install.sh --restore s3:https://<endpoint>/<bucket>[/<prefix>]   # rebuild a lost machine from its backup
#
# Non-interactive; every knob is an environment variable (ADR foundation/install-script-shape).
# Decisions this script implements: install-preflight, supported-os, host-prereqs-hardening, kubelet-node-tuning,
# datastore-sqlite-vs-etcd (etcd), flannel-backend (wireguard-native), cluster-cidrs-and-dualstack,
# reinstall-uninstall, host-data-layout, platform-upgrade-mechanism (HelmChart CR), first-user-bootstrap,
# restore-dr-flow.

# Piped into sh, this runs under dash on Debian and Ubuntu, and the first bash-only line fails with a message that
# names neither bash nor the fix. Read line by line from the pipe, this check runs before any such line.
if [ -z "${BASH_VERSION:-}" ]; then
  echo "plainops: this installer needs bash. Run it as: curl -fsSL https://get.plainops.dev | bash" >&2
  exit 1
fi
set -euo pipefail

# The PLAINOPS_* variables the caller set, before the manifest and the defaults below fill in the rest. A rebuild
# replays the parameters of the machine it replaces, and what the caller set still wins (restore_parameters).
PLAINOPS_FROM_ENV=" $(env | sed -n 's/^\(PLAINOPS_[A-Z0-9_]*\)=.*/\1/p' | tr '\n' ' ')"

# ---- versions: the channel manifest (ADR foundation/version-manifest-and-channels) wins over the embedded pins ----
PLAINOPS_CHANNEL="${PLAINOPS_CHANNEL:-stable}"
PLAINOPS_VERSIONS_URL="${PLAINOPS_VERSIONS_URL:-https://get.plainops.dev}"
# Node-level watchdog that puts a failed upgrade back on the last healthy version (0 disables it).
PLAINOPS_WATCHDOG="${PLAINOPS_WATCHDOG:-1}"
PLAINOPS_WATCHDOG_DEADLINE="${PLAINOPS_WATCHDOG_DEADLINE:-900}"
SYSTEMD_DIR="${PLAINOPS_SYSTEMD_DIR:-/etc/systemd/system}"
K3S_VERSION_DEFAULT="v1.36.4+k3s1"
if [ -z "${PLAINOPS_VERSION:-}" ]; then
  # only the two known keys are taken from the manifest; anything else is ignored
  manifest=$(curl -fsSL --max-time 10 "$PLAINOPS_VERSIONS_URL/channels/$PLAINOPS_CHANNEL.env" 2>/dev/null || true)
  PLAINOPS_VERSION=$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_VERSION=\([0-9][0-9a-zA-Z.+-]*\)$/\1/p' | head -1)
  K3S_VERSION_DEFAULT=$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_K3S_VERSION=\(v[0-9][0-9a-zA-Z.+-]*\)$/\1/p' | head -1)
  : "${K3S_VERSION_DEFAULT:=v1.36.4+k3s1}"
fi
# the release this script belongs to; a rebuild installs only a bundle of that version (check_bundle_version)
INSTALLER_VERSION=0.0.36 # x-release-please-version
PLAINOPS_VERSION="${PLAINOPS_VERSION:-$INSTALLER_VERSION}"

# Cloudflare's published proxy ranges (https://www.cloudflare.com/ips/), refreshed with each plainops release.
CLOUDFLARE_RANGES="173.245.48.0/20 103.21.244.0/22 103.22.200.0/22 103.31.4.0/22 141.101.64.0/18 108.162.192.0/18 \
190.93.240.0/20 188.114.96.0/20 197.234.240.0/22 198.41.128.0/17 162.158.0.0/15 104.16.0.0/13 104.24.0.0/14 \
172.64.0.0/13 131.0.72.0/22 2400:cb00::/32 2606:4700::/32 2803:f800::/32 2405:b500::/32 2405:8100::/32 \
2a06:98c0::/29 2c0f:f248::/32"

# trusted_ips prints the CIDRs Traefik should believe X-Forwarded-For from, empty when nothing is in front.
trusted_ips() {
  case "$PLAINOPS_PROXY_MODE" in
    cloudflare) printf '%s\n' "$CLOUDFLARE_RANGES" ;;
    custom) printf '%s\n' "$(printf '%s' "$PLAINOPS_TRUSTED_IPS" | tr ',' ' ')" ;;
    *) printf '' ;;
  esac
}

# ---- configuration ----
# re-runs replay the recorded parameters (domain, ACME, CIDRs, data dir, staging); the environment still wins
if [ -f /etc/plainops/install.env ]; then
  for key in DOMAIN ACME_EMAIL ACME_STAGING DATA_DIR CLUSTER_CIDR SERVICE_CIDR DUALSTACK PROXY_MODE TRUSTED_IPS; do
    recorded=$(sed -n "s/^PLAINOPS_$key=//p" /etc/plainops/install.env | head -1)
    [ -n "$recorded" ] && eval ": \"\${PLAINOPS_$key:=\$recorded}\""
  done
fi
PLAINOPS_DOMAIN="${PLAINOPS_DOMAIN:-}"
PLAINOPS_ACME_EMAIL="${PLAINOPS_ACME_EMAIL:-}"
PLAINOPS_ACME_STAGING="${PLAINOPS_ACME_STAGING:-0}"
PLAINOPS_DATA_DIR="${PLAINOPS_DATA_DIR:-/var/lib/rancher/k3s}"
PLAINOPS_CLUSTER_CIDR="${PLAINOPS_CLUSTER_CIDR:-10.42.0.0/16}"
PLAINOPS_SERVICE_CIDR="${PLAINOPS_SERVICE_CIDR:-10.43.0.0/16}"
PLAINOPS_DUALSTACK="${PLAINOPS_DUALSTACK:-0}"
# what sits in front of this host (ADR networking/proxy-behind): none, cloudflare, or custom with PLAINOPS_TRUSTED_IPS
PLAINOPS_PROXY_MODE="${PLAINOPS_PROXY_MODE:-none}"
PLAINOPS_TRUSTED_IPS="${PLAINOPS_TRUSTED_IPS:-}"
PLAINOPS_K3S_VERSION="${PLAINOPS_K3S_VERSION:-$K3S_VERSION_DEFAULT}"
PLAINOPS_K3S_EXTRA_CONFIG="${PLAINOPS_K3S_EXTRA_CONFIG:-}"
PLAINOPS_CHART="${PLAINOPS_CHART:-oci://ghcr.io/plainops/charts/plainops}"
PLAINOPS_FORCE="${PLAINOPS_FORCE:-0}"
PLAINOPS_ADOPT="${PLAINOPS_ADOPT:-0}"
PLAINOPS_MANAGE_FIREWALL="${PLAINOPS_MANAGE_FIREWALL:-auto}"
PLAINOPS_ADMIN_EMAIL="${PLAINOPS_ADMIN_EMAIL:-}"
PLAINOPS_ADMIN_PASSWORD="${PLAINOPS_ADMIN_PASSWORD:-}"
PLAINOPS_DISABLE_UPDATE_CHECK="${PLAINOPS_DISABLE_UPDATE_CHECK:-0}"

REGISTRY_HOST=registry.plainops.internal
REGISTRIES_YAML=/etc/rancher/k3s/registries.yaml
ETC_DIR=/etc/plainops
INSTALL_ENV="$ETC_DIR/install.env"
WATCHDOG_STATE="$ETC_DIR/watchdog.state"
INSTALL_LOG="$ETC_DIR/install.log"
K3S_CONFIG=/etc/rancher/k3s/config.yaml
SYSCTL_FILE=/etc/sysctl.d/90-plainops.conf
# kernel modules Longhorn wants present at boot (ADR stateful/storageclass-default)
MODULES_FILE=/etc/modules-load.d/90-plainops.conf
MANIFESTS_DIR="$PLAINOPS_DATA_DIR/server/manifests"
SYSTEM_NS=plainops-system
# the backup a rebuild reads and the bundle unpacked from it (restore_from); empty on every other path
RESTORE_REPO=""
RESTORE_DIR=""
RESTIC_VERSION=0.18.1

# ---- output ----
log()  { printf '\033[1;34m==>\033[0m %s\n' "$*"; [ -d "$ETC_DIR" ] && printf '%s %s\n' "$(date -u +%FT%TZ)" "$*" >> "$INSTALL_LOG" || true; }
warn() { printf '\033[1;33mWARN\033[0m %s\n' "$*" >&2; [ -d "$ETC_DIR" ] && printf '%s WARN %s\n' "$(date -u +%FT%TZ)" "$*" >> "$INSTALL_LOG" || true; }
die()  { printf '\033[1;31mERROR\033[0m %s\n' "$*" >&2; exit 1; }
# refuse: hard preflight failure unless PLAINOPS_FORCE=1 turns it into a warning
refuse() { if [ "$PLAINOPS_FORCE" = 1 ]; then warn "$* (continuing because PLAINOPS_FORCE=1)"; else die "$* (set PLAINOPS_FORCE=1 to override)"; fi; }

# ---- pure helpers (unit-tested with bats) ----

# os_tier ID VERSION_ID -> prints 1, 2 or 0 (unsupported). ADR foundation/supported-os.
os_tier() {
  case "$1:$2" in
    ubuntu:22.04|ubuntu:24.04|debian:12|debian:13) echo 1 ;;
    rocky:9*|almalinux:9*|fedora:*|opensuse-leap:*|opensuse-tumbleweed:*) echo 2 ;;
    *) echo 0 ;;
  esac
}

# clamp VALUE MIN MAX
clamp() { local v=$1 lo=$2 hi=$3; [ "$v" -lt "$lo" ] && v=$lo; [ "$v" -gt "$hi" ] && v=$hi; echo "$v"; }

# compute_tuning RAM_MIB CPU_MILLI -> prints KEY=VALUE lines. ADR foundation/kubelet-node-tuning.
compute_tuning() {
  local ram=$1 cpu=$2
  echo "KUBE_RESERVED_MEM=$(clamp $((ram / 10)) 300 2048)"
  echo "KUBE_RESERVED_CPU=$(clamp $((cpu / 20)) 100 100000)"
  echo "SYSTEM_RESERVED_MEM=$(clamp $((ram / 20)) 200 1024)"
  echo "SYSTEM_RESERVED_CPU=50"
  local hard; hard=$(clamp $((ram / 20)) 150 500)
  echo "EVICTION_HARD_MEM=$hard"
  echo "EVICTION_SOFT_MEM=$((hard * 2))"
}

# render_k3s_config NODE_IP -> config.yaml on stdout; reads the PLAINOPS_* vars and tuning vars.
render_k3s_config() {
  local ip=$1 cluster_cidr=$PLAINOPS_CLUSTER_CIDR service_cidr=$PLAINOPS_SERVICE_CIDR
  if [ "$PLAINOPS_DUALSTACK" = 1 ]; then cluster_cidr="$cluster_cidr,fd00:42::/56"; service_cidr="$service_cidr,fd00:43::/112"; fi
  cat <<EOF
# Written by plainops install.sh $PLAINOPS_VERSION. Overrides: PLAINOPS_K3S_EXTRA_CONFIG (merged below).
data-dir: $PLAINOPS_DATA_DIR
disable:
  - traefik
cluster-init: true
secrets-encryption: true
flannel-backend: ${FLANNEL_BACKEND:-wireguard-native}
cluster-cidr: $cluster_cidr
service-cidr: $service_cidr
tls-san:
  - $ip
write-kubeconfig-mode: "0600"
etcd-snapshot-schedule-cron: "0 */6 * * *"
etcd-snapshot-retention: 5
# Layer (a) of the backup scope: k3s uploads its own snapshots, so there is no job of ours in that path. The
# secret is written by the operator for whichever BackupTarget is the default, and does not exist until somebody
# configures a bucket - until then these two lines do nothing. Only these two may be set: any other etcd-s3 flag
# makes k3s ignore the secret entirely.
etcd-s3: true
etcd-s3-config-secret: k3s-etcd-snapshot-s3-config
kubelet-arg:
  - kube-reserved=cpu=${KUBE_RESERVED_CPU}m,memory=${KUBE_RESERVED_MEM}Mi
  - system-reserved=cpu=${SYSTEM_RESERVED_CPU}m,memory=${SYSTEM_RESERVED_MEM}Mi
  - eviction-hard=memory.available<${EVICTION_HARD_MEM}Mi,nodefs.available<5%,imagefs.available<10%
  - eviction-soft=memory.available<${EVICTION_SOFT_MEM}Mi,nodefs.available<10%
  - eviction-soft-grace-period=memory.available=2m,nodefs.available=2m
  - image-gc-high-threshold=80
  - image-gc-low-threshold=60
  - container-log-max-size=10Mi
  - container-log-max-files=3
  - max-pods=110
EOF
  if [ -n "$PLAINOPS_K3S_EXTRA_CONFIG" ] && [ -f "$PLAINOPS_K3S_EXTRA_CONFIG" ]; then
    echo "# --- PLAINOPS_K3S_EXTRA_CONFIG ($PLAINOPS_K3S_EXTRA_CONFIG) ---"
    cat "$PLAINOPS_K3S_EXTRA_CONFIG"
  fi
}

# ---- facts about this host ----
detect_host() {
  ARCH=$(uname -m)
  case "$ARCH" in x86_64) ARCH=amd64 ;; aarch64) ARCH=arm64 ;; *) refuse "unsupported architecture $ARCH (amd64/arm64)" ;; esac
  # shellcheck disable=SC1091
  . /etc/os-release
  OS_ID=$ID OS_VERSION=${VERSION_ID:-}
  OS_TIER=$(os_tier "$OS_ID" "$OS_VERSION")
  RAM_MIB=$(awk '/MemTotal/ {print int($2/1024)}' /proc/meminfo)
  CPU_MILLI=$(( $(nproc) * 1000 ))
  local d=$PLAINOPS_DATA_DIR; while [ ! -d "$d" ]; do d=$(dirname "$d"); done
  DISK_FREE_GB=$(df -BG --output=avail "$d" | tail -1 | tr -dc '0-9')
  DISK_TOTAL_GB=$(df -BG --output=size / | tail -1 | tr -dc '0-9')
  NODE_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -1)
  PUBLIC_IP=$(curl -4 -fsS --max-time 5 https://api.ipify.org 2>/dev/null || echo "$NODE_IP")
  if [ "$PLAINOPS_DOMAIN" = "" ]; then BASE_DOMAIN="${PUBLIC_IP//./-}.sslip.io"; else BASE_DOMAIN=$PLAINOPS_DOMAIN; fi
  REGISTRY_IP=$(registry_ip "$PLAINOPS_SERVICE_CIDR")
}

# registry_ip SERVICE_CIDR -> fixed ClusterIP of the internal registry: x.y.0.200 of the service range
# (ADR build-deploy/registry-access); containerd on the node reaches it without cluster DNS.
registry_ip() {
  local base=${1%%/*}
  echo "${base%.*.*}.0.200"
}

# registry_password: generated once, reused on re-runs (the chart adopts the existing secret). A cluster that
# already has the secret (upgrade from a version before install.env recorded it) keeps its password, and so does a
# rebuild: the bundle brings the registry's Secrets back, and containerd has to log in with what is in them.
registry_password() {
  local existing
  if [ -f "$INSTALL_ENV" ] && grep -q '^PLAINOPS_REGISTRY_PASSWORD=' "$INSTALL_ENV"; then
    sed -n 's/^PLAINOPS_REGISTRY_PASSWORD=//p' "$INSTALL_ENV"
  elif [ -n "$RESTORE_DIR" ] && existing=$(bundle_secret plainops-registry-auth password) && [ -n "$existing" ]; then
    printf '%s' "$existing"
  elif command -v k3s >/dev/null 2>&1 && existing=$(k3s kubectl -n "$SYSTEM_NS" get secret plainops-registry-auth -o jsonpath='{.data.password}' 2>/dev/null) && [ -n "$existing" ]; then
    printf '%s' "$existing" | base64 -d
  else
    head -c 32 /dev/urandom | base64 | tr -dc 'a-zA-Z0-9' | head -c 32
  fi
}

# write_registries_yaml [with-mirror]: containerd pulls `registry.plainops.internal/...` through the in-cluster
# registry (ADR build-deploy/registry-access). The docker.io pull-through mirror (ADR dockerhub-rate-limits) is added
# only once zot runs: before the Service exists its fixed ClusterIP is a black hole and every docker.io pull
# (including k3s' own helm job) waits for TCP timeouts. k3s reads the file at start.
write_registries_yaml() {
  local mirror=""
  [ "${1:-}" = with-mirror ] && mirror="
  \"docker.io\":
    endpoint:
      - \"http://$REGISTRY_IP:5000/v2/docker.io\""
  cat > "$REGISTRIES_YAML" <<EOF
# Written by plainops install.sh: the internal registry and the docker.io pull-through mirror.
mirrors:
  "$REGISTRY_HOST":
    endpoint:
      - "http://$REGISTRY_IP:5000"$mirror
configs:
  "$REGISTRY_IP:5000":
    auth:
      username: plainops
      password: $REGISTRY_PASSWORD
EOF
  chmod 600 "$REGISTRIES_YAML"
}

has_dockerio_mirror() { grep -qs '"docker.io"' "$REGISTRIES_YAML"; }

# enable_dockerio_mirror: once per host, after the registry is up; k3s must restart to re-read registries.yaml
# (running pods are not affected).
enable_dockerio_mirror() {
  has_dockerio_mirror && return 0
  if ! k3s kubectl -n "$SYSTEM_NS" rollout status deploy/plainops-registry --timeout=300s >/dev/null 2>&1; then
    warn "registry not ready; the docker.io mirror stays off until the next install.sh run"; return 0
  fi
  log "enabling the docker.io pull-through mirror (restarting k3s)"
  write_registries_yaml with-mirror
  systemctl restart k3s
  until k3s kubectl get nodes 2>/dev/null | grep ' Ready' >/dev/null; do sleep 3; done
}

# ---- preflight (ADR foundation/install-preflight) ----
check_proxy_mode() {
  case "$PLAINOPS_PROXY_MODE" in
    none|cloudflare) ;;
    custom) [ -n "$PLAINOPS_TRUSTED_IPS" ] || die "PLAINOPS_PROXY_MODE=custom needs PLAINOPS_TRUSTED_IPS (comma-separated CIDRs)" ;;
    *) die "PLAINOPS_PROXY_MODE must be none, cloudflare or custom" ;;
  esac
}

# Whether a platform has ever come up here: fresh, resume or existing. install.env is written first, so that a
# run which dies partway can be resumed with the same parameters (the registry password above all) - and that
# alone used to make the next run an upgrade: the upgrade disk floor, an existing installation's storage choice,
# a rollback target that never ran, and in the chart the pre-upgrade backup of a database that never existed
# (2026-10-04). PLAINOPS_PLATFORM_UP turns 1 only once the platform came up. An install.env from before that line
# existed counts as up: those installers could not tell, and the installations they left behind are running.
install_state() {
  [ -f "$INSTALL_ENV" ] || { echo fresh; return; }
  case "$(sed -n 's/^PLAINOPS_PLATFORM_UP=//p' "$INSTALL_ENV" | head -1)" in
    0) echo resume ;;
    *) echo existing ;;
  esac
}

preflight() {
  [ "$(id -u)" -eq 0 ] || die "run as root (sudo -E bash install.sh)"
  check_proxy_mode
  case "$OS_TIER" in
    1) log "OS $OS_ID $OS_VERSION (tier 1)" ;;
    2) refuse "$OS_ID $OS_VERSION is tier 2 (best effort, SELinux/firewalld not handled)" ;;
    *) refuse "$OS_ID $OS_VERSION is not supported (Ubuntu 22.04/24.04, Debian 12/13)" ;;
  esac
  # The released images are amd64 only until multi-arch is taken up (ADR build-deploy/multi-arch). On arm64 the install
  # ran to its end and left the API pulling an image that does not exist, with "API not ready yet" as the only hint.
  [ "$ARCH" = amd64 ] || refuse "the plainops images are built for amd64 only, and this machine is $ARCH"
  local state; state=$(install_state)
  if [ "$state" = resume ]; then
    # k3s from the first attempt may hold the ports already, so the fresh-host checks below are skipped; the
    # rest - disk floor, storage driver, no version to roll back to - is that of the fresh install this still is
    EXISTING=resume
    PLATFORM_UP=0
    log "resuming an install that did not finish ($INSTALL_ENV); no platform has come up here yet"
  elif [ "$state" = existing ]; then
    EXISTING=1
    PLATFORM_UP=1
    # what is running now becomes the way back for --rollback, unless this run changes nothing
    local was
    was=$(sed -n 's/^PLAINOPS_INSTALLED_VERSION=//p' "$INSTALL_ENV" | head -1)
    [ -n "$was" ] && [ "$was" != "$PLAINOPS_VERSION" ] && PLAINOPS_PREVIOUS_VERSION=$was
    [ -z "${PLAINOPS_PREVIOUS_VERSION:-}" ] && PLAINOPS_PREVIOUS_VERSION=$(sed -n 's/^PLAINOPS_PREVIOUS_VERSION=//p' "$INSTALL_ENV" | head -1)
    log "existing plainops install found ($INSTALL_ENV); repairing/upgrading to $PLAINOPS_VERSION, data untouched"
  elif command -v k3s >/dev/null 2>&1; then
    [ "$PLAINOPS_ADOPT" = 1 ] || die "k3s is already installed but not by plainops; set PLAINOPS_ADOPT=1 to adopt it"
    EXISTING=adopt
  else
    EXISTING=0
  fi
  [ "$EXISTING" = 1 ] || PLATFORM_UP=0
  if [ "$EXISTING" = 0 ]; then
    for p in 80 443 6443; do
      if ss -ltn "( sport = :$p )" 2>/dev/null | tail -n +2 | grep . >/dev/null; then refuse "port $p is already in use"; fi
    done
    if command -v docker >/dev/null 2>&1 && docker info >/dev/null 2>&1; then refuse "Docker is running on this host; plainops expects a fresh node"; fi
  fi
  # Minimum 4 vCPU / 8 GB, recommended 4 vCPU / 16 GB (ADR foundation/footprint-targets, raised 2026-09-28).
  #
  # The old floor was 2 vCPU / 4 GB and it was already untenable before Longhorn: on a 3820 MiB node the kubelet
  # reserves 771 MiB, allocatable is 3049 MiB, and the platform alone requests 1292 MiB of it - 42%, with nothing
  # deployed. That left about 1.7 GB for the user's own applications, and 1.2 GB once a storage driver is installed.
  # Coolify's 2 GB is not a counter-example: that is Docker with no control plane, and k3s with etcd is nearly at it
  # on its own.
  [ "$RAM_MIB" -ge 7600 ] || refuse "need at least 8 GB RAM (found ${RAM_MIB} MiB)"
  [ "$RAM_MIB" -ge 15200 ] || warn "16 GB RAM recommended (found ${RAM_MIB} MiB)"
  [ "$(nproc)" -ge 4 ] || refuse "need at least 4 CPU cores (found $(nproc))"
  # A fresh install needs room for k3s, the platform images and the first builds. An upgrade needs the new
  # images and little else - and a node that has been serving for months legitimately holds builds, registry
  # blobs and a database, so demanding 20 GB free there means it can eventually never be upgraded again.
  disk_min=$([ "${EXISTING:-0}" = 1 ] && echo 5 || echo 20)
  [ "${DISK_FREE_GB:-0}" -ge "$disk_min" ] || refuse "need at least $disk_min GB free for $PLAINOPS_DATA_DIR (found ${DISK_FREE_GB:-0} GB)"
  [ "${DISK_TOTAL_GB:-0}" -ge 76 ] || warn "80 GB disk recommended (found ${DISK_TOTAL_GB:-?} GB)"
  [ -f /sys/fs/cgroup/cgroup.controllers ] || refuse "cgroup v2 is required"
  curl -fsS --max-time 10 -o /dev/null https://get.k3s.io || refuse "no outbound HTTPS to get.k3s.io"
  case "$(curl -s -o /dev/null -w '%{http_code}' --max-time 10 https://ghcr.io/v2/)" in 200|401) ;; *) refuse "no outbound HTTPS to ghcr.io" ;; esac
  if modprobe wireguard 2>/dev/null || [ -d /sys/module/wireguard ]; then FLANNEL_BACKEND=wireguard-native; else
    refuse "wireguard kernel module missing (kernel >= 5.6 needed)"; FLANNEL_BACKEND=vxlan; warn "falling back to flannel vxlan (node-to-node traffic unencrypted)"
  fi
  swapon --noheadings 2>/dev/null | grep . >/dev/null && warn "swap is active; Kubernetes performs better without it"
  if [ -n "$PLAINOPS_DOMAIN" ]; then
    local resolved; resolved=$(getent ahostsv4 "$PLAINOPS_DOMAIN" | awk '{print $1}' | head -1 || true)
    [ "$resolved" = "$PUBLIC_IP" ] || warn "$PLAINOPS_DOMAIN resolves to '${resolved:-nothing}', not to this host ($PUBLIC_IP); certificates will fail until DNS points here (A records for @ and *)"
  fi
  case "$NODE_IP" in 10.42.*|10.43.*) warn "host IP $NODE_IP overlaps the default cluster CIDRs; set PLAINOPS_CLUSTER_CIDR/PLAINOPS_SERVICE_CIDR" ;; esac
}

# storage_values prints the `longhorn` block of the chart values, from the state of this machine:
# $1 is EXISTING (1 for an installation that is already here), $2 is 1 when the storage driver runs.
#
# A fresh install gets Longhorn, because prepare_storage_host has just made the node fit for it. An existing one
# keeps what it has, and both directions matter: switching it *on* through an upgrade puts a storage driver on a
# host nothing prepared (multipathd still claiming its devices, dm_crypt unloaded), and switching it *off* under
# an installation that used it leaves its validating webhooks behind, after which the API server refuses every
# PersistentVolumeClaim in the cluster (ADR stateful/storageclass-default; measured 2026-10-06).
storage_values() {
  if [ "$1" = 1 ] && [ "$2" != 1 ]; then
    printf '    longhorn:\n      enabled: false'
  else
    printf '    longhorn:\n      enabled: true'
  fi
}

# ---- host prerequisites (ADR foundation/host-prereqs-hardening) ----
prepare_host() {
  mkdir -p "$ETC_DIR" /etc/rancher/k3s
  log "installing packages: curl open-iscsi nfs-common wireguard-tools"
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -qq && apt-get install -y -qq curl open-iscsi nfs-common wireguard-tools >/dev/null
  # nfs-common is back, rpcbind is not: an RWX volume is mounted by mount.nfs4, which ships in that package,
  # and RWX is the default for application volumes (ADR stateful/storageclass-default). What had to go was the
  # portmapper listening on 0.0.0.0:111 - NFSv4 does not use it, so it is installed and then shut off.
  close_portmapper
  prepare_storage_host
  log "writing $SYSCTL_FILE"
  cat > "$SYSCTL_FILE" <<'EOF'
# plainops: inotify limits for dev tooling, map count for search engines (OpenSearch/Elastic)
fs.inotify.max_user_instances = 512
fs.inotify.max_user_watches = 524288
vm.max_map_count = 262144
EOF
  sysctl -q --system >/dev/null
  manage_firewall
}

# prepare_storage_host makes the node fit for Longhorn, which provides both StorageClasses
# (ADR stateful/storageclass-default). Longhorn checks these itself and reports them as node conditions, so getting
# them wrong is visible - but it is visible as a driver that says it is not ready, which is a poor way to learn that
# a kernel module was missing.
#
# Both are worth doing whether or not Longhorn is installed: multipathd on a single-disk VPS manages nothing, and
# dm_crypt costs one module.
prepare_storage_host() {
  # multipathd claims block devices it finds, including the ones Longhorn creates, and Longhorn flags it as a known
  # issue (node condition Multipathd=False, reason MultipathdIsRunning). Nothing here uses multipath.
  if systemctl list-unit-files multipathd.service >/dev/null 2>&1; then
    systemctl is-enabled multipathd.service >/dev/null 2>&1 \
      && log "disabling multipathd: it claims the devices Longhorn creates"
    systemctl disable --now multipathd.service multipathd.socket >/dev/null 2>&1 || true
  fi
  # dm_crypt is what an encrypted volume needs, and Longhorn reports KernelModulesLoaded=False without it even when
  # nothing is encrypted. Loading it now and at boot is cheaper than explaining that condition later.
  if modprobe dm_crypt 2>/dev/null; then
    printf 'dm_crypt\n' > "$MODULES_FILE"
  else
    warn "dm_crypt could not be loaded; encrypted volumes will not work and Longhorn will report it"
  fi
}

# nfs-common drags in rpcbind, which binds 0.0.0.0:111 and is a ready-made DDoS reflector on a host without a
# firewall. Nothing plainops installs needs it: NFSv4 talks to port 2049 alone. We no longer install nfs-common,
# and where an earlier release or the user did, the listener goes away (ADR foundation/host-prereqs-hardening).
close_portmapper() {
  systemctl list-unit-files rpcbind.socket >/dev/null 2>&1 || return 0
  # unconditionally, not only when it is listening right now: nfs-common has just been installed and its
  # socket unit may not have come up yet. Waiting to see the listener would leave it enabled for the next boot.
  systemctl is-enabled rpcbind.socket >/dev/null 2>&1 && log "disabling rpcbind: NFSv4 does not use the portmapper"
  systemctl disable --now rpcbind.socket rpcbind.service >/dev/null 2>&1 || true
  systemctl mask rpcbind.socket rpcbind.service >/dev/null 2>&1 || true
}

manage_firewall() {
  [ "$PLAINOPS_MANAGE_FIREWALL" = 0 ] && return 0
  if command -v ufw >/dev/null 2>&1 && ufw status 2>/dev/null | grep '^Status: active' >/dev/null; then
    log "ufw is active: allowing 22,80,443,6443/tcp and 51820/udp (PLAINOPS_MANAGE_FIREWALL=0 to skip)"
    for r in 22/tcp 80/tcp 443/tcp 6443/tcp 51820/udp; do ufw allow "$r" >/dev/null; done
  elif command -v firewall-cmd >/dev/null 2>&1 && firewall-cmd --state >/dev/null 2>&1; then
    log "firewalld is active: opening 80,443,6443/tcp, 51820/udp and trusting the cluster CIDRs"
    for p in 80/tcp 443/tcp 6443/tcp 51820/udp; do firewall-cmd -q --permanent --add-port="$p"; done
    firewall-cmd -q --permanent --zone=trusted --add-source="$PLAINOPS_CLUSTER_CIDR"
    firewall-cmd -q --permanent --zone=trusted --add-source="$PLAINOPS_SERVICE_CIDR"
    firewall-cmd -q --reload
  fi
}

# ---- k3s ----
install_k3s() {
  eval "$(compute_tuning "$RAM_MIB" "$CPU_MILLI")"
  log "node tuning: kube-reserved ${KUBE_RESERVED_MEM}Mi/${KUBE_RESERVED_CPU}m, system-reserved ${SYSTEM_RESERVED_MEM}Mi, eviction hard ${EVICTION_HARD_MEM}Mi"
  render_k3s_config "$PUBLIC_IP" > "$K3S_CONFIG"
  write_registries_yaml "$(has_dockerio_mirror && echo with-mirror)"
  log "installing k3s $PLAINOPS_K3S_VERSION (server, etcd, traefik disabled, flannel $FLANNEL_BACKEND)"
  curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="$PLAINOPS_K3S_VERSION" INSTALL_K3S_SKIP_DOWNLOAD="${INSTALL_K3S_SKIP_DOWNLOAD:-false}" sh -s - server >>"$INSTALL_LOG" 2>&1
  export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
  log "waiting for the node to become Ready"
  until k3s kubectl get nodes 2>/dev/null | grep ' Ready' >/dev/null; do sleep 3; done
}

# What this node is, written where the cluster can read it. Called by a full install and by --node-only, which
# is the whole point of having it as a function: an upgrade through the dashboard reaches neither of these.
#
# The server token belongs in the backup bundle, and the bundle is written from inside the cluster, so the token
# has to be readable from there. An etcd snapshot without it cannot be restored at all - the datastore is
# encrypted with it - which makes this the one file whose loss turns every snapshot into nothing.
#
# The version says which install.sh last ran here. Without it the dashboard cannot tell a node that is behind
# from one that is current, and it said "up to date" either way.
#
# install.env goes along for the same bundle: a rebuild installs with the parameters this machine was installed
# with (ADR foundation/restore-dr-flow). Not the registry password, which a ConfigMap is no place for and which the
# bundle carries in the registry's own Secret.
write_node_identity() {
  k3s kubectl -n "$SYSTEM_NS" create configmap plainops-node \
    --from-literal="version=$PLAINOPS_VERSION" --from-literal="dataDir=$PLAINOPS_DATA_DIR" \
    --from-literal="install.env=$(grep -v '^PLAINOPS_REGISTRY_PASSWORD=' "$INSTALL_ENV" 2>/dev/null || true)" \
    --dry-run=client -o yaml | k3s kubectl apply -f - >/dev/null
  if [ -r "$PLAINOPS_DATA_DIR/server/token" ]; then
    k3s kubectl -n "$SYSTEM_NS" create secret generic plainops-node-token \
      --from-file="token=$PLAINOPS_DATA_DIR/server/token" --dry-run=client -o yaml | k3s kubectl apply -f - >/dev/null
  else
    warn "cannot read $PLAINOPS_DATA_DIR/server/token; backups will not contain it and an etcd snapshot alone cannot be restored"
  fi
}

# ---- platform (ADR foundation/platform-upgrade-mechanism, control-plane/settings-model, first-user-bootstrap) ----
# The watchdog lives on the node, under systemd, because an upgrade replaces everything inside the cluster -
# including anything that might be watching it (ADR foundation/platform-upgrade-mechanism).
install_watchdog() {
  [ "$PLAINOPS_WATCHDOG" = 0 ] && { log "upgrade watchdog disabled (PLAINOPS_WATCHDOG=0)"; return 0; }
  local bin=/usr/local/bin/plainops-watchdog unit="$SYSTEMD_DIR/plainops-watchdog.service"
  # beside it and then moved over it: bash reads a script while it runs it, and the watchdog may be running this
  install -m 0755 /dev/stdin "$bin.new" <<'WATCHDOG'
#!/usr/bin/env bash
# plainops upgrade watchdog (ADR foundation/platform-upgrade-mechanism).
#
# Runs on the node under systemd, deliberately outside the cluster: an upgrade replaces every plainops
# component, so anything watching from inside would be replaced while watching. A Kubernetes CronJob could not
# do it either - one minute is its finest resolution, and it would be upgraded along with the rest.
#
# It does one thing. When the platform has been unhealthy for longer than the deadline, it puts the chart back
# on the last version it saw healthy, once, and says so. It never touches data: a snapshot is taken before
# every upgrade, and restoring it is a separate, deliberate act.
set -uo pipefail

ETC_DIR=/etc/plainops
STATE=$ETC_DIR/watchdog.state
LOG=$ETC_DIR/watchdog.log
KUBECTL="k3s kubectl"
SYSTEM_NS=${PLAINOPS_SYSTEM_NAMESPACE:-plainops-system}
INTERVAL=${PLAINOPS_WATCHDOG_INTERVAL:-10}
CHANNEL=${PLAINOPS_CHANNEL:-stable}
VERSIONS_URL=${PLAINOPS_VERSIONS_URL:-https://get.plainops.dev}
# 0 leaves the node where it is and lets the dashboard say so instead
FOLLOW_NODE=${PLAINOPS_WATCHDOG_FOLLOW_NODE:-1}
# generous: a chart pulls images, waits for a database and rolls several deployments
DEADLINE=${PLAINOPS_WATCHDOG_DEADLINE:-900}

log() { printf '%s %s\n' "$(date -u +%FT%TZ)" "$*" | tee -a "$LOG" >&2; }

chart_version() { $KUBECTL -n kube-system get helmchart plainops -o jsonpath='{.spec.version}' 2>/dev/null; }

# Healthy means: the chart the cluster asks for is the chart that actually installed, and every plainops
# deployment has finished rolling out to it.
#
# The helm job is the load-bearing check, not the Failed condition. A version that cannot be fetched leaves
# the job retrying for a long time before k3s ever sets Failed, while the previous release keeps serving - so
# both of the other signals say "fine" and the watchdog would record a version that was never installed as
# the one to fall back to. It would then revert to something that does not exist.
#
# Finished, not merely ready: helm does not wait for its pods, so the job succeeds for a release whose operator
# image cannot start, and a rolling update keeps the old pod ready beside the new one that never comes up. Ready
# replicas alone then say "fine" for ever, and that version became the one to fall back to (found with the upgrade
# acceptance test, 2026-12-08). The replicas have to be the updated ones, and the old ones gone.
healthy() {
  local failed rollouts job d want have updated ready generation observed
  failed=$($KUBECTL -n kube-system get helmchart plainops -o jsonpath='{.status.conditions[?(@.type=="Failed")].status}' 2>/dev/null)
  [ "$failed" = "True" ] && return 1
  job=$($KUBECTL -n kube-system get job helm-install-plainops -o jsonpath='{.status.succeeded}' 2>/dev/null)
  # during a normal upgrade this is briefly empty; that is what the deadline is for
  [ "$job" = 1 ] || return 1
  rollouts=$($KUBECTL -n "$SYSTEM_NS" get deploy -l app.kubernetes.io/part-of=plainops \
    -o jsonpath='{range .items[*]}{.spec.replicas}/{.status.replicas}/{.status.updatedReplicas}/{.status.readyReplicas}/{.metadata.generation}/{.status.observedGeneration} {end}' 2>/dev/null) || return 1
  [ -n "$rollouts" ] || return 1
  for d in $rollouts; do
    IFS=/ read -r want have updated ready generation observed <<< "$d"
    [ "${have:-0}" = "$want" ] && [ "${updated:-0}" = "$want" ] && [ "${ready:-0}" = "$want" ] && [ "$observed" = "$generation" ] || return 1
  done
  return 0
}

# shellcheck disable=SC1090 # the state file is ours, written by write_state below
read_state() { [ -f "$STATE" ] && . "$STATE"; LAST_HEALTHY=${LAST_HEALTHY:-}; UNHEALTHY_SINCE=${UNHEALTHY_SINCE:-}; REVERTED_FROM=${REVERTED_FROM:-}; NODE_TRIED=${NODE_TRIED:-}; }
write_state() {
  mkdir -p "$ETC_DIR"
  printf 'LAST_HEALTHY=%s\nUNHEALTHY_SINCE=%s\nREVERTED_FROM=%s\nNODE_TRIED=%s\n' \
    "$LAST_HEALTHY" "$UNHEALTHY_SINCE" "$REVERTED_FROM" "$NODE_TRIED" > "$STATE"
}

node_version() { sed -n 's/^PLAINOPS_INSTALLED_VERSION=//p' "$ETC_DIR/install.env" 2>/dev/null | head -1; }

# Bring the node's own configuration up to the version the chart is on (ADR foundation/platform-upgrade-mechanism).
#
# The chart is not the whole release: the k3s configuration and the node token are install.sh's, and an upgrade
# from the dashboard cannot reach them. The installer on disk is the *old* version, so it cannot render the new
# configuration either - the one for the target version is fetched, and only run if its checksum matches the one
# the published manifest names. Code from the network that nothing vouched for is not something to run as root.
#
# It runs once per version. If it fails, the dashboard still says the node is behind, and a human can look.
follow_node() {
  local target=$1 manifest channel_version sha tmp
  manifest=$(curl -fsSL --max-time 10 "$VERSIONS_URL/channels/$CHANNEL.env" 2>/dev/null || true)
  channel_version=$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_VERSION=\([0-9][0-9a-zA-Z.+-]*\)$/\1/p' | head -1)
  sha=$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_INSTALL_SHA256=\([0-9a-f]\{64\}\)$/\1/p' | head -1)
  if [ "$channel_version" != "$target" ] || [ -z "$sha" ]; then
    log "node is on $(node_version), chart on $target, but the $CHANNEL manifest does not vouch for that installer; leaving the node alone"
    return 1
  fi
  tmp=$(mktemp) || return 1
  if ! curl -fsSL --max-time 60 "https://github.com/plainops/plainops/releases/download/v$target/install.sh" -o "$tmp"; then
    log "could not fetch the installer for $target; leaving the node alone"
    rm -f "$tmp"; return 1
  fi
  if [ "$(sha256sum "$tmp" | cut -d' ' -f1)" != "$sha" ]; then
    log "the installer for $target does not match the checksum in the manifest; refusing to run it"
    rm -f "$tmp"; return 1
  fi
  log "bringing the node up to $target (k3s restarts only if its configuration actually changed)"
  chmod +x "$tmp"
  if "$tmp" --node-only >>"$LOG" 2>&1; then
    install -m 0755 "$tmp" /usr/local/bin/plainops-install.sh
    log "node is on $target"
    rm -f "$tmp"; return 0
  fi
  log "bringing the node to $target failed; the dashboard will keep saying the node is behind"
  rm -f "$tmp"; return 1
}

# A failed helm release is one helm-controller will not touch again under the chart's failurePolicy (abort): putting
# the version back alone changes nothing, the next job refuses as well (lab, 2026-12-05). So the release is rolled
# back to the revision that last deployed first, with the helm that helm-controller itself runs, as install.sh does.
rollback_failed_release() {
  local revisions latest target image sa
  revisions=$($KUBECTL -n "$SYSTEM_NS" get secret -l owner=helm,name=plainops \
    -o jsonpath='{range .items[*]}{.metadata.labels.version} {.metadata.labels.status}{"\n"}{end}' 2>/dev/null | sort -n)
  latest=$(printf '%s\n' "$revisions" | tail -1)
  [ "${latest#* }" = failed ] || return 0
  target=$(printf '%s\n' "$revisions" | awk '$2 == "deployed" { d = $1 } $2 == "superseded" { s = $1 } END { print d ? d : s }')
  image=$($KUBECTL -n kube-system get job helm-install-plainops -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null)
  sa=$($KUBECTL -n kube-system get job helm-install-plainops -o jsonpath='{.spec.template.spec.serviceAccountName}' 2>/dev/null)
  if [ -z "$target" ] || [ -z "$image" ] || [ -z "$sa" ]; then
    log "the platform release failed (revision ${latest%% *}) and there is nothing to roll it back with"
    return 1
  fi
  log "rolling the failed platform release (revision ${latest%% *}) back to revision $target"
  $KUBECTL -n kube-system delete pod plainops-helm-rollback --ignore-not-found >/dev/null 2>&1
  # shellcheck disable=SC2086 # KUBECTL is "k3s kubectl": two words, on purpose
  timeout 600 $KUBECTL -n kube-system run plainops-helm-rollback --rm -i --restart=Never --quiet \
    --image="$image" --image-pull-policy=IfNotPresent --overrides="{\"spec\":{\"serviceAccountName\":\"$sa\"}}" \
    --command -- helm rollback plainops "$target" -n "$SYSTEM_NS" >/dev/null 2>&1
}

# The mark on the HelmChart is how anyone hears of it: this runs outside the cluster and cannot reach the
# notification channels, the API can read the HelmChart (and reports a mark younger than an hour). It goes in the
# same patch as the version, so there is no revert without it.
revert() {
  local from=$1 to=$2
  log "platform has been unhealthy for ${DEADLINE}s on $from; putting the chart back on $to"
  rollback_failed_release || log "the release stays failed; helm-controller will refuse $to as well"
  if $KUBECTL -n kube-system patch helmchart plainops --type=merge \
    -p "{\"metadata\":{\"annotations\":{\"plainops.dev/reverted-from\":\"$from\",\"plainops.dev/reverted-at\":\"$(date -u +%FT%TZ)\"}},\"spec\":{\"version\":\"$to\"}}" >/dev/null 2>&1; then
    REVERTED_FROM=$from
    UNHEALTHY_SINCE=
    log "reverted to $to; it will not try again until $to is healthy"
  else
    log "could not patch the HelmChart; leaving it alone"
  fi
}

read_state
log "watching every ${INTERVAL}s, deadline ${DEADLINE}s"
while :; do
  version=$(chart_version)
  if [ -z "$version" ]; then
    sleep "$INTERVAL"; continue                       # no chart yet, or the API server is down: not our call
  fi
  if healthy; then
    [ "$LAST_HEALTHY" = "$version" ] || log "healthy on $version"
    LAST_HEALTHY=$version
    UNHEALTHY_SINCE=
    # a version that came up healthy clears the block, so a later upgrade may be reverted again
    [ -n "$REVERTED_FROM" ] && [ "$REVERTED_FROM" != "$version" ] && REVERTED_FROM=
    # Only once the platform is healthy: piling a node restart onto an upgrade that is already in trouble would
    # take away the one thing still working.
    if [ "$FOLLOW_NODE" = 1 ] && [ "$NODE_TRIED" != "$version" ] && [ -n "$(node_version)" ] && [ "$(node_version)" != "$version" ]; then
      NODE_TRIED=$version
      write_state
      follow_node "$version" || true
    fi
  else
    now=$(date +%s)
    [ -z "$UNHEALTHY_SINCE" ] && { UNHEALTHY_SINCE=$now; log "unhealthy on $version"; }
    # only revert away from a version we have never seen healthy, and only once per version
    if [ $(( now - UNHEALTHY_SINCE )) -ge "$DEADLINE" ] && [ -n "$LAST_HEALTHY" ] &&
       [ "$LAST_HEALTHY" != "$version" ] && [ "$REVERTED_FROM" != "$version" ]; then
      revert "$version" "$LAST_HEALTHY"
    fi
  fi
  write_state
  sleep "$INTERVAL"
done
WATCHDOG
  mv -f "$bin.new" "$bin"
  printf '%s\n' \
    '[Unit]' 'Description=plainops upgrade watchdog' 'After=k3s.service' 'Wants=k3s.service' '' \
    '[Service]' "ExecStart=$bin" 'Restart=always' 'RestartSec=10' \
    "Environment=PLAINOPS_SYSTEM_NAMESPACE=$SYSTEM_NS" \
    "Environment=PLAINOPS_WATCHDOG_DEADLINE=$PLAINOPS_WATCHDOG_DEADLINE" '' \
    '[Install]' 'WantedBy=multi-user.target' > "$unit"
  systemctl daemon-reload
  systemctl enable plainops-watchdog.service >/dev/null 2>&1
  # Restarted, not only started: a re-run or --node-only brings a newer watchdog, and the one already running would
  # keep its old code until the next boot. When the watchdog itself runs this (follow_node runs --node-only), a
  # restart now would kill the very run that is doing it, so a timer outside its cgroup restarts it a minute later.
  if grep -qs plainops-watchdog.service /proc/self/cgroup; then
    systemd-run --quiet --on-active=60 systemctl restart plainops-watchdog.service >/dev/null 2>&1 \
      || warn "could not schedule a restart of the upgrade watchdog; the new one runs from the next boot"
  else
    systemctl restart plainops-watchdog.service >/dev/null 2>&1
  fi
  log "upgrade watchdog running (reverts to the last healthy version after ${PLAINOPS_WATCHDOG_DEADLINE}s)"
}

# Keeps a copy of this script on the node. --rollback is the way back when the dashboard cannot be trusted,
# and a way back that first has to be downloaded is not one. A piped run (curl | bash) has no file to copy, so it
# fetches the installer of the version it installs instead.
install_self() {
  local src=${BASH_SOURCE[0]:-} dest=/usr/local/bin/plainops-install.sh
  if [ -f "$src" ] && [ "$src" -ef "$dest" ]; then
    : # the kept copy is what is running (a repair re-run); install(1) refuses to copy a file onto itself
  elif [ -f "$src" ]; then
    install -m 0755 "$src" "$dest"
  elif keep_installer "$dest"; then
    log "kept the installer of $PLAINOPS_VERSION as $dest (checksum from the $PLAINOPS_CHANNEL manifest)"
  else
    warn "installed from a pipe, so $dest was not written; keep install.sh on the node for --rollback"
  fi
}

# keep_installer DEST: the installer of $PLAINOPS_VERSION, written to DEST only when the channel manifest names that
# version and the file matches the checksum the manifest gives for it. Without this every piped upgrade left the copy
# of the release before behind, and an old installer run against a newer platform can move the chart back (lab,
# 2026-12-11). Code from the network that nothing vouched for is not something to keep for root to run.
keep_installer() {
  local dest=$1 manifest sha url tmp
  manifest=$(curl -fsSL --max-time 10 "$PLAINOPS_VERSIONS_URL/channels/$PLAINOPS_CHANNEL.env" 2>/dev/null) || return 1
  [ "$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_VERSION=\([0-9][0-9a-zA-Z.+-]*\)$/\1/p' | head -1)" = "$PLAINOPS_VERSION" ] || return 1
  sha=$(printf '%s\n' "$manifest" | sed -n 's/^PLAINOPS_INSTALL_SHA256=\([0-9a-f]\{64\}\)$/\1/p' | head -1)
  [ -n "$sha" ] || return 1
  tmp=$(mktemp) || return 1
  # get.plainops.dev serves the newest release's installer; the release asset is the same file, should a newer
  # release land between reading the manifest and fetching it
  for url in "$PLAINOPS_VERSIONS_URL/install.sh" "https://github.com/plainops/plainops/releases/download/v$PLAINOPS_VERSION/install.sh"; do
    if curl -fsSL --max-time 60 "$url" -o "$tmp" 2>/dev/null && [ "$(sha256sum "$tmp" | cut -d' ' -f1)" = "$sha" ] \
      && install -m 0755 "$tmp" "$dest"; then
      rm -f "$tmp"; return 0
    fi
  done
  rm -f "$tmp"; return 1
}

# Waits for the helm job that the given epoch second's chart write started, then for the operator to be up.
# k3s recreates the job whenever the HelmChart's spec changes, so a job older than the write is the previous one.
wait_for_chart() {
  local written=$1 i=0 created
  until created=$(k3s kubectl -n kube-system get job helm-install-plainops -o jsonpath='{.metadata.creationTimestamp}' 2>/dev/null) \
    && [ "$(date -u -d "$created" +%s 2>/dev/null || echo 0)" -ge $((written - 5)) ] \
    && [ "$(k3s kubectl -n kube-system get job helm-install-plainops -o jsonpath='{.status.succeeded}' 2>/dev/null)" = 1 ] \
    && k3s kubectl -n "$SYSTEM_NS" rollout status deploy/plainops-operator --timeout=5s >/dev/null 2>&1; do
    i=$((i+1)); [ $i -lt 120 ] || die "platform did not come up within 10 minutes; see: k3s kubectl -n kube-system logs job/helm-install-plainops"
    sleep 5
  done
}

chart_generation() { k3s kubectl -n kube-system get helmchart plainops -o jsonpath='{.metadata.generation}' 2>/dev/null || true; }

# chart_job_since GENERATION WRITTEN_AT -> what wait_for_chart waits for after the manifest was written: a job newer
# than WRITTEN_AT, or 0 for the job that is there. GENERATION is the HelmChart's from before the write.
#
# A changed file is not a changed HelmChart. k3s applies the file once its sha256 differs from the one on the Addon,
# and helm-controller starts a job only when the hash it takes over the chart's spec changes (k3s pkg/deploy,
# helm-controller getJobAndRelatedResources). After an upgrade from the dashboard the file still names the old
# version and the HelmChart the new one, so writing the new one changes the file and nothing else; waiting for a job
# then ran the full ten minutes and called a healthy platform broken (lab, 2026-12-05 and 2026-12-11). Only the spec
# moves the generation, so an unchanged one, read once k3s has applied the file, means no job is coming.
chart_job_since() {
  if [ -n "$1" ] && wait_manifest_applied && [ "$(chart_generation)" = "$1" ]; then echo 0; else echo "$2"; fi
}

# A failed Helm release blocks every later upgrade and rollback: the HelmChart carries failurePolicy abort, so
# helm-controller's job will not touch a release whose last revision failed - it waits for a human, and moving
# spec.version (an upgrade, --rollback, the watchdog) does not change that (lab, 2026-12-05). There is no helm on
# the node, so the way back runs helm in a one-off pod with the image and the ServiceAccount helm-controller
# itself uses, and rolls the release back to the last revision that deployed. It reads the revisions off the
# labels of Helm's release Secrets; it never opens one.
recover_failed_release() {
  local revisions latest status target image sa
  revisions=$(k3s kubectl -n "$SYSTEM_NS" get secret -l owner=helm,name=plainops \
    -o jsonpath='{range .items[*]}{.metadata.labels.version} {.metadata.labels.status}{"\n"}{end}' 2>/dev/null | sort -n)
  latest=$(printf '%s\n' "$revisions" | tail -1)
  status=${latest#* }
  [ "$status" = failed ] || return 0
  target=$(printf '%s\n' "$revisions" | awk '$2 == "deployed" { d = $1 } $2 == "superseded" { s = $1 } END { print d ? d : s }')
  image=$(k3s kubectl -n kube-system get job helm-install-plainops -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null)
  sa=$(k3s kubectl -n kube-system get job helm-install-plainops -o jsonpath='{.spec.template.spec.serviceAccountName}' 2>/dev/null)
  if [ -z "$target" ]; then
    # Nothing ever deployed. On a resumed first install the failed release is what keeps the helm job waiting,
    # and removing it lets the install start over - unless something was created in the meantime: the CRDs are
    # part of the release, and taking them away would take every Project and Application with them.
    if [ "${EXISTING:-}" != resume ]; then
      warn "the platform release failed before it ever deployed; nothing to roll back to"
      return 0
    fi
    if k3s kubectl get projects.plainops.dev,applications.plainops.dev -A --no-headers 2>/dev/null | grep . >/dev/null; then
      die "the first install's platform release failed, and projects or applications exist already; not removing the release under them"
    fi
    [ -n "$image" ] && [ -n "$sa" ] || die "the first install's platform release failed and there is no helm-controller job to borrow helm from"
    log "the first install's platform release failed before it ever deployed; removing it so the install starts over"
    k3s kubectl -n kube-system delete pod plainops-helm-rollback --ignore-not-found >/dev/null 2>&1
    k3s kubectl -n kube-system run plainops-helm-rollback --rm -i --restart=Never --quiet \
      --image="$image" --image-pull-policy=IfNotPresent --overrides="{\"spec\":{\"serviceAccountName\":\"$sa\"}}" \
      --command -- helm uninstall plainops -n "$SYSTEM_NS" \
      || die "removing the failed first release did not work (output above)"
    return 0
  fi
  [ -n "$image" ] && [ -n "$sa" ] || die "the platform release failed (revision ${latest%% *}) and there is no helm-controller job to borrow helm from; roll it back by hand: helm rollback plainops $target -n $SYSTEM_NS"
  log "the last platform upgrade failed (revision ${latest%% *}); rolling the release back to revision $target first"
  k3s kubectl -n kube-system delete pod plainops-helm-rollback --ignore-not-found >/dev/null 2>&1
  k3s kubectl -n kube-system run plainops-helm-rollback --rm -i --restart=Never --quiet \
    --image="$image" --image-pull-policy=IfNotPresent --overrides="{\"spec\":{\"serviceAccountName\":\"$sa\"}}" \
    --command -- helm rollback plainops "$target" -n "$SYSTEM_NS" \
    || die "rolling the platform release back to revision $target failed (output above); the release stays failed and every upgrade waits for it"
}

install_platform() {
  mkdir -p "$MANIFESTS_DIR"
  k3s kubectl create namespace "$SYSTEM_NS" --dry-run=client -o yaml | k3s kubectl apply -f - >/dev/null
  # A rebuild's platform Secrets before the chart, which adopts its own (and keeps the API's signing secret through
  # its lookup, so the sessions in the restored database stay valid), and before the operator, which would otherwise
  # make new repository passwords for the backup targets. The k3s server token stays behind: it belonged to the
  # machine that is gone, and this one writes its own (ADR foundation/restore-dr-flow).
  [ -z "$RESTORE_DIR" ] || restore_apply "$RESTORE_DIR/secrets.json" platform
  # registry credentials before the chart, so registries.yaml and zot share the password; Helm adopts the secret
  # only with its ownership metadata in place
  k3s kubectl -n "$SYSTEM_NS" get secret plainops-registry-auth >/dev/null 2>&1 || k3s kubectl -n "$SYSTEM_NS" create secret generic plainops-registry-auth \
    --from-literal=username=plainops --from-literal=password="$REGISTRY_PASSWORD" >/dev/null
  k3s kubectl -n "$SYSTEM_NS" label --overwrite secret plainops-registry-auth app.kubernetes.io/managed-by=Helm >/dev/null
  k3s kubectl -n "$SYSTEM_NS" annotate --overwrite secret plainops-registry-auth \
    meta.helm.sh/release-name=plainops meta.helm.sh/release-namespace="$SYSTEM_NS" >/dev/null
  local proxy_values=""
  local trusted
  trusted=$(trusted_ips)
  if [ -n "$trusted" ]; then
    # Traefik only reads X-Forwarded-For from addresses it trusts; without this an allowlist sees the proxy
    proxy_values=$'    traefik:\n      ports:'
    for port in web websecure; do
      proxy_values="$proxy_values"$'\n        '"$port"$':\n          forwardedHeaders:\n            trustedIPs:'
      for cidr in $trusted; do proxy_values="$proxy_values"$'\n              - '"$cidr"; done
    done
  fi
  # The chart and the images on ghcr.io are public (task f-chart-public). An install from the private pre-alpha
  # left a pull secret behind, and it is worse than useless: once its token expires, ghcr.io answers every pull
  # that presents it with 403 - public package or not - and the upgrade stalls on a chart it could have fetched
  # anonymously. That is how the lab sat on 0.0.16 (2026-12-05).
  local stale
  for stale in kube-system "$SYSTEM_NS"; do
    if k3s kubectl -n "$stale" get secret plainops-ghcr >/dev/null 2>&1; then
      k3s kubectl -n "$stale" delete secret plainops-ghcr >/dev/null
      log "removed the ghcr.io pull secret an earlier install left in $stale; the chart and images are public"
    fi
  done
  local chart_ref="  chart: $PLAINOPS_CHART
  version: \"$PLAINOPS_VERSION\""
  # A chart repository, for a chart that is neither in an OCI registry nor small enough to travel inside the CR.
  # k3s's helm-controller passes spec.chart to helm as a chart *name* unless spec.repo is set, so an http URL in
  # spec.chart comes back as `Error: no repositories configured` - which is helm being literal, not a broken URL.
  if [ -n "${PLAINOPS_CHART_REPO:-}" ]; then
    chart_ref="  chart: $PLAINOPS_CHART
  repo: $PLAINOPS_CHART_REPO
  version: \"$PLAINOPS_VERSION\""
  fi
  case "$PLAINOPS_CHART" in
    /*|./*)
      # A local chart travels inside the HelmChart CR, and k3s copies it into a ConfigMap the helm job mounts. A
      # ConfigMap holds 1 MiB across all its values, and the value here is the base64, not the tarball - so the
      # number to check is the encoded length.
      #
      # The umbrella chart passed that limit on 2026-09-28 (1,050,272 bytes encoded, 1,696 over) and three CI runs
      # failed as a pod waiting in ContainerCreating for a volume that was never created, with nothing in its own log
      # that said why. So this path is effectively closed for the full chart: pass a URL or an OCI reference instead,
      # which is what a real install uses anyway.
      local encoded
      encoded=$(base64 -w0 < "$PLAINOPS_CHART")
      if [ "${#encoded}" -gt 1040000 ]; then
        die "$PLAINOPS_CHART is ${#encoded} bytes once base64-encoded, and k3s puts that in a ConfigMap, which holds 1048576 across all its values. Serve the chart over http or push it to a registry, and set PLAINOPS_CHART to that URL instead."
      fi
      chart_ref="  chartContent: $encoded"
      ;;
  esac

  # The Postgres backup plugin renders a cert-manager Certificate, and cert-manager's CRDs come from this same
  # release. Helm builds the entire manifest before installing any of it, so the first pass has to leave the plugin
  # out or the whole install fails with `no matches for kind "Certificate"`. Once cert-manager is up, a second pass
  # adds it - and every upgrade after that keeps it, because by then the CRD is there.
  local backup_values=""
  if k3s kubectl get crd certificates.cert-manager.io >/dev/null 2>&1; then
    backup_values=$'    plugin-barman-cloud:\n      enabled: true'
  fi

  # Longhorn is written down rather than left to the chart's default, because an upgrade is one field
  # (`spec.version` of this CR, set from the dashboard) and a default is then a decision nobody took on this
  # machine. The node side of Longhorn - multipathd stopped, dm_crypt loaded - is prepare_storage_host's, and
  # that runs here and nowhere else; a chart that turns the subchart on during an upgrade would put a storage
  # driver on a host nothing prepared for it, where it reports its own node conditions as unmet.
  #
  # A fresh install gets it (prepare_host just ran). An existing one keeps what it has, in both directions:
  # turning Longhorn *off* under an installation that used it leaves its validating webhooks behind and the API
  # server then refuses every PersistentVolumeClaim in the cluster (measured in the upgrade job, 2026-10-06).
  local has_storage=0
  k3s kubectl -n "$SYSTEM_NS" get daemonset longhorn-manager >/dev/null 2>&1 && has_storage=1
  local longhorn_values; longhorn_values=$(storage_values "${EXISTING:-0}" "$has_storage")
  [ "$has_storage" = 0 ] && [ "${EXISTING:-0}" = 1 ] && log "this installation runs without Longhorn; it stays that way"

  case "${EXISTING:-0}" in 1|resume) recover_failed_release ;; esac
  log "writing HelmChart CR (plainops $PLAINOPS_VERSION) to $MANIFESTS_DIR"
  local written_at generation; generation=$(chart_generation); written_at=$(date -u +%s)
  cat > "$MANIFESTS_DIR/plainops.yaml" <<EOF
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: plainops
  namespace: kube-system
spec:
$chart_ref
  targetNamespace: $SYSTEM_NS
  createNamespace: true
  # never escalate a failed upgrade into uninstall+install: the uninstall deletes the CRDs and with them every
  # Application, Build and Project in the cluster (incident 2026-09-23)
  failurePolicy: abort
  # the chart owns the objects it ships. Without this, anything that ever took a field from Helm - a kubectl
  # patch during an incident, a repair by hand - blocks every later upgrade with a field-ownership conflict
  # instead of being corrected. That is what held up 0.0.14, on .spec.versions of a CRD.
  forceConflicts: true
  valuesContent: |-
    acme:
      email: "$PLAINOPS_ACME_EMAIL"
    registry:
      clusterIP: $REGISTRY_IP
      host: $REGISTRY_HOST
    api:
      kubeApiUrl: https://$PUBLIC_IP:6443
${proxy_values}
${backup_values}
${longhorn_values}
EOF
  # an unchanged file (a repair run) is covered as well: k3s has applied it already, and the generation stays
  log "waiting for the platform chart to install (Traefik, cert-manager, operator)"
  wait_for_chart "$(chart_job_since "$generation" "$written_at")"

  # The second pass, on a cluster that had no cert-manager a moment ago. The CRD existing is not enough: the objects
  # the plugin renders are Certificates, and admitting one goes through cert-manager's validating webhook. Until that
  # webhook is serving, the apply fails, the release goes to `failed`, and failurePolicy: abort then refuses to retry
  # it - correctly, but it leaves an installation that stops for a reason with no obvious connection to backups.
  # The ClusterIssuers in the chart carry a post-install hook for exactly the same reason.
  if [ -z "$backup_values" ] && k3s kubectl get crd certificates.cert-manager.io >/dev/null 2>&1; then
    log "waiting for cert-manager's webhook before adding the backup plugin"
    k3s kubectl -n "$SYSTEM_NS" rollout status deploy/plainops-cert-manager-webhook --timeout=300s >/dev/null \
      || warn "cert-manager's webhook is not ready; the backup plugin may not install"
    log "adding the Postgres backup plugin now that cert-manager is installed"
    printf '    plugin-barman-cloud:\n      enabled: true\n' >> "$MANIFESTS_DIR/plainops.yaml"
    wait_for_chart "$(date -u +%s)"
  fi
  k3s kubectl -n "$SYSTEM_NS" rollout status deploy/plainops-traefik --timeout=300s >/dev/null
  enable_dockerio_mirror
  log "waiting for the platform database and API"
  k3s kubectl -n "$SYSTEM_NS" wait --for=condition=Ready cluster.postgresql.cnpg.io/plainops-db --timeout=600s >/dev/null 2>&1 || warn "platform database not ready yet; the API will retry"

  # only `custom` carries its CIDRs in the Settings; `cloudflare` means the ranges this version ships with
  local proxy_settings="    mode: $PLAINOPS_PROXY_MODE"
  if [ "$PLAINOPS_PROXY_MODE" = custom ]; then
    proxy_settings="$proxy_settings"$'\n    trustedIPs:'
    for cidr in $(trusted_ips); do proxy_settings="$proxy_settings"$'\n      - '"$cidr"; done
  fi
  log "writing cluster Settings (base domain $BASE_DOMAIN)"
  k3s kubectl apply -f - >/dev/null <<EOF
apiVersion: plainops.dev/v1alpha1
kind: Settings
metadata:
  name: default
spec:
  baseDomain: $BASE_DOMAIN
  acme:
    email: "$PLAINOPS_ACME_EMAIL"
    staging: $([ "$PLAINOPS_ACME_STAGING" = 1 ] && echo true || echo false)
  updates:
    channel: $PLAINOPS_CHANNEL
    check: $([ "$PLAINOPS_DISABLE_UPDATE_CHECK" = 1 ] && echo false || echo true)
  proxy:
$proxy_settings
EOF
  start_api
  write_node_identity
}

# The setup token first, then the API restarted: the API derives its public origin from Settings and creates the admin
# of PLAINOPS_ADMIN_EMAIL from this Secret, both only when it starts. Written after the restart, that admin was never
# created, and the installation waited for a setup link nobody had asked for.
start_api() {
  if ! k3s kubectl -n "$SYSTEM_NS" get secret plainops-setup-token >/dev/null 2>&1; then
    SETUP_TOKEN=$(head -c 32 /dev/urandom | base64 | tr -dc 'a-zA-Z0-9' | head -c 40)
    local -a admin=()
    [ -n "$PLAINOPS_ADMIN_EMAIL" ] && admin=(--from-literal="adminEmail=$PLAINOPS_ADMIN_EMAIL" --from-literal="adminPassword=$PLAINOPS_ADMIN_PASSWORD")
    k3s kubectl -n "$SYSTEM_NS" create secret generic plainops-setup-token --from-literal="token=$SETUP_TOKEN" "${admin[@]}" >/dev/null
  else
    SETUP_TOKEN=$(k3s kubectl -n "$SYSTEM_NS" get secret plainops-setup-token -o jsonpath='{.data.token}' | base64 -d)
  fi
  k3s kubectl -n "$SYSTEM_NS" rollout restart deploy/plainops-api >/dev/null 2>&1 || true
  k3s kubectl -n "$SYSTEM_NS" rollout status deploy/plainops-api --timeout=300s >/dev/null 2>&1 || warn "API not ready yet; check: k3s kubectl -n $SYSTEM_NS get pods"
  # rollout status is content while the old pod still answers through its preStop pause, with the origin it started
  # with; a sign-in that lands there in those seconds is refused as INVALID_ORIGIN (DR drill, 2026-12-09)
  local waited=0
  while [ -n "$(k3s kubectl -n "$SYSTEM_NS" get pods -l app.kubernetes.io/name=plainops-api -o jsonpath='{.items[*].metadata.deletionTimestamp}' 2>/dev/null)" ]; do
    waited=$((waited + 1)); [ "$waited" -ge 60 ] && break
    sleep 1
  done
}

write_install_env() {
  # set by preflight and by main once the platform is up; a path that sets neither (--node-only) keeps what is there
  local up=${PLATFORM_UP:-}
  [ -n "$up" ] || up=$(sed -n 's/^PLAINOPS_PLATFORM_UP=//p' "$INSTALL_ENV" 2>/dev/null | head -1)
  [ -n "$up" ] || up=1
  cat > "$INSTALL_ENV" <<EOF
# plainops install parameters; replayed by re-runs, restore and uninstall. Do not delete.
PLAINOPS_INSTALLED_VERSION=$PLAINOPS_VERSION
PLAINOPS_PREVIOUS_VERSION=${PLAINOPS_PREVIOUS_VERSION:-}
PLAINOPS_INSTALLED_AT=$(date -u +%FT%TZ)
PLAINOPS_K3S_VERSION=$PLAINOPS_K3S_VERSION
PLAINOPS_DOMAIN=$PLAINOPS_DOMAIN
PLAINOPS_BASE_DOMAIN=$BASE_DOMAIN
PLAINOPS_ACME_EMAIL=$PLAINOPS_ACME_EMAIL
PLAINOPS_ACME_STAGING=$PLAINOPS_ACME_STAGING
PLAINOPS_DATA_DIR=$PLAINOPS_DATA_DIR
PLAINOPS_CLUSTER_CIDR=$PLAINOPS_CLUSTER_CIDR
PLAINOPS_SERVICE_CIDR=$PLAINOPS_SERVICE_CIDR
PLAINOPS_DUALSTACK=$PLAINOPS_DUALSTACK
PLAINOPS_PROXY_MODE=$PLAINOPS_PROXY_MODE
PLAINOPS_TRUSTED_IPS=$PLAINOPS_TRUSTED_IPS
PLAINOPS_FLANNEL_BACKEND=$FLANNEL_BACKEND
PLAINOPS_CHART=$PLAINOPS_CHART
PLAINOPS_CHART_REPO=${PLAINOPS_CHART_REPO:-}
PLAINOPS_PUBLIC_IP=$PUBLIC_IP
PLAINOPS_REGISTRY_IP=$REGISTRY_IP
PLAINOPS_REGISTRY_PASSWORD=$REGISTRY_PASSWORD
PLAINOPS_PLATFORM_UP=$up
EOF
  chmod 600 "$INSTALL_ENV"
}

print_summary() {
  local scheme=https; case "$BASE_DOMAIN" in *.sslip.io) scheme=http ;; esac
  cat <<EOF

plainops $PLAINOPS_VERSION is $([ -n "$RESTORE_DIR" ] && echo "restored from $RESTORE_REPO" || echo installed).

  Dashboard:  $scheme://plainops.$BASE_DOMAIN$([ -n "$SETUP_TOKEN" ] && echo "/setup?token=$SETUP_TOKEN" || echo " (already set up)")
  kubectl:    export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
  Backup:     $PLAINOPS_DATA_DIR/server/token (keep it: etcd snapshots are useless without it)
EOF
  [ "$scheme" = http ] && echo "  No PLAINOPS_DOMAIN set: running HTTP-only on sslip.io. Set a base domain in the dashboard for HTTPS."
  echo
}

# ---- uninstall (ADR foundation/reinstall-uninstall) ----
# Tells the watchdog that a version change is wanted. The watchdog falls back to the last version it saw
# healthy, which during a rollback is the one being left - so a target that takes longer than the deadline
# to come up would be dragged forward again, undoing a deliberate rollback. Naming the target as the last
# healthy version makes the watchdog's own guard (never revert to the version that is running) block that.
claim_watchdog_target() {
  [ -f "$WATCHDOG_STATE" ] || return 0
  printf 'LAST_HEALTHY=%s\nUNHEALTHY_SINCE=\nREVERTED_FROM=\n' "$1" > "$WATCHDOG_STATE"
}

# Puts the platform chart back on an earlier version, without touching data. This is the way back that does
# not go through the dashboard: in a half-broken state the dashboard is exactly what one cannot rely on.
# It is the same move the node watchdog makes on its own, done deliberately and with a chosen version.
rollback() {
  local target=${1:-} current
  [ -f "$INSTALL_ENV" ] || die "plainops is not installed here ($INSTALL_ENV is missing)"
  # shellcheck disable=SC1090
  . "$INSTALL_ENV"
  [ -n "$target" ] || target=${PLAINOPS_PREVIOUS_VERSION:-}
  [ -n "$target" ] || die "no previous version recorded; name one: install.sh --rollback <version>"
  command -v k3s >/dev/null 2>&1 || die "k3s is not installed here"
  k3s kubectl -n kube-system get helmchart plainops >/dev/null 2>&1 || die "no plainops HelmChart in kube-system"
  current=$(k3s kubectl -n kube-system get helmchart plainops -o jsonpath='{.spec.version}' 2>/dev/null)
  # an install from a local chart file carries the chart inline and has no version to go back to
  [ -n "$current" ] || die "this install runs an embedded chart (spec.chartContent); re-run install.sh with PLAINOPS_CHART set to the older chart instead"
  [ "$target" != "$current" ] || die "the chart is already on $target"

  recover_failed_release
  log "rolling the platform chart back from $current to $target"
  warn "this changes the platform version only. A migration that has already run forward stays"
  warn "where it is - restoring a snapshot is a separate, deliberate step."
  claim_watchdog_target "$target"
  local written_at; written_at=$(date -u +%s)
  k3s kubectl -n kube-system patch helmchart plainops --type=merge -p "{\"spec\":{\"version\":\"$target\"}}" >/dev/null \
    || die "could not patch the HelmChart"
  # keep the manifest in step, or the next k3s restart reapplies the version we just left
  if [ -f "$MANIFESTS_DIR/plainops.yaml" ]; then
    sed -i "s/^  version: .*/  version: \"$target\"/" "$MANIFESTS_DIR/plainops.yaml"
  fi
  log "waiting for the platform to come back up on $target"
  wait_for_chart "$written_at"

  # only the two version lines, not a full write_install_env: that one reads a dozen variables an install run
  # has set and this path has not, and failing here is failing in the one moment that has to work.
  sed -i -e "s/^PLAINOPS_INSTALLED_VERSION=.*/PLAINOPS_INSTALLED_VERSION=$target/" \
         -e "s/^PLAINOPS_PREVIOUS_VERSION=.*/PLAINOPS_PREVIOUS_VERSION=$current/" "$INSTALL_ENV"
  log "running $target again; --rollback without an argument now goes back to $current"
  log "snapshots taken before upgrades: k3s kubectl -n $SYSTEM_NS exec deploy/plainops-api -- ls /var/lib/plainops/backup"
}

uninstall() {
  local purge=$1
  if [ ! -f "$INSTALL_ENV" ] && ! command -v k3s-uninstall.sh >/dev/null 2>&1; then
    [ "$purge" = 1 ] && [ -d /var/lib/plainops-retained ] || die "plainops is not installed here"
  fi
  # shellcheck disable=SC1090
  [ -f "$INSTALL_ENV" ] && . "$INSTALL_ENV"
  local data_dir=${PLAINOPS_DATA_DIR:-/var/lib/rancher/k3s}
  local retained; retained="/var/lib/plainops-retained/$(date -u +%Y%m%dT%H%M%SZ)"
  if [ "$purge" != 1 ]; then
    # k3s-uninstall.sh wipes the whole data dir, so PV data and etcd snapshots are moved aside first
    mkdir -p "$retained"
    for d in storage server/db/snapshots; do [ -d "$data_dir/$d" ] && mv "$data_dir/$d" "$retained/$(basename "$d")"; done
    cp "$data_dir/server/token" "$retained/token" 2>/dev/null || true
  fi
  log "stopping the upgrade watchdog"
  systemctl disable --now plainops-watchdog.service >/dev/null 2>&1 || true
  rm -f "$SYSTEMD_DIR/plainops-watchdog.service" /usr/local/bin/plainops-watchdog /usr/local/bin/plainops-install.sh
  systemctl daemon-reload >/dev/null 2>&1 || true
  log "removing k3s (k3s-uninstall.sh)"
  command -v k3s-uninstall.sh >/dev/null 2>&1 && k3s-uninstall.sh >/dev/null 2>&1 || true
  rm -f "$SYSCTL_FILE" "$MODULES_FILE" "$K3S_CONFIG" "$REGISTRIES_YAML"
  if command -v ufw >/dev/null 2>&1; then for r in 80/tcp 443/tcp 6443/tcp 51820/udp; do ufw delete allow "$r" >/dev/null 2>&1 || true; done; fi
  if [ "$purge" = 1 ]; then
    log "purging $data_dir, $ETC_DIR and /var/lib/plainops-retained"
    rm -rf "$data_dir" "$ETC_DIR" /var/lib/plainops-retained
  else
    rm -f "$INSTALL_ENV"
    log "kept PV data, etcd snapshots and the server token under $retained (and $INSTALL_LOG); --purge deletes them"
  fi
  log "uninstall complete"
}

# k3s applies a changed manifest when it next looks at the directory, seconds later, and the HelmChart then takes
# the version the file names. An upgrade from the dashboard in between was put back to the old version by that apply
# (seen in the upgrade acceptance test, 2026-12-08). k3s records the file's sha256 on its Addon once applied; until
# that matches, this does not return. Bounded, and non-zero then; a k3s that never applies it is no reason to fail
# the node.
wait_manifest_applied() {
  local want waited=0
  want=$(sha256sum "$MANIFESTS_DIR/plainops.yaml" | cut -d' ' -f1)
  until [ "$(k3s kubectl -n kube-system get addon plainops -o jsonpath='{.spec.checksum}' 2>/dev/null)" = "$want" ]; do
    waited=$((waited + 2))
    [ "$waited" -ge 90 ] && { warn "k3s has not applied $MANIFESTS_DIR/plainops.yaml within 90s"; return 1; }
    sleep 2
  done
}

# ---- node-only (ADR foundation/platform-upgrade-mechanism) ----
# What an upgrade through the dashboard cannot reach. The chart is not the whole release: the k3s configuration
# and the node token are written here and nowhere else, and before this existed the dashboard said "up to date"
# while they were still on the previous version.
#
# It renders and compares. A restart of k3s is a node-level act - brief downtime for everything, and a node that
# does not come back is beyond the watchdog that exists to rescue upgrades - so it happens only when the rendered
# configuration genuinely differs, which for most releases it does not. The old file is kept beside the new one,
# because a way back that has to be reconstructed is not a way back.
node_only() {
  [ -f "$INSTALL_ENV" ] || die "no $INSTALL_ENV; this node was not set up by install.sh"
  detect_host
  export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
  eval "$(compute_tuning "$RAM_MIB" "$CPU_MILLI")"
  # what the install found, not what this run would guess: a vxlan node rendered as wireguard would restart into it
  FLANNEL_BACKEND=$(sed -n 's/^PLAINOPS_FLANNEL_BACKEND=//p' "$INSTALL_ENV" | head -1)

  # k3s re-applies this manifest whenever it starts, version line included, and an upgrade from the dashboard moved
  # only the HelmChart: the next boot would have put the platform back on the version install.sh last wrote. So the
  # manifest follows the chart, and first, before anything here restarts k3s.
  local chart
  chart=$(k3s kubectl -n kube-system get helmchart plainops -o jsonpath='{.spec.version}' 2>/dev/null || true)
  if [ -n "$chart" ] && [ -f "$MANIFESTS_DIR/plainops.yaml" ]; then
    sed -i "s/^  version: .*/  version: \"$chart\"/" "$MANIFESTS_DIR/plainops.yaml"
    wait_manifest_applied || true
  fi

  local rendered="$ETC_DIR/config.yaml.rendered"
  render_k3s_config "$PUBLIC_IP" > "$rendered"
  # without the comments: the header names the installer's version, which is different on every release and no
  # reason to restart k3s
  if [ -f "$K3S_CONFIG" ] && cmp -s <(grep -v '^#' "$rendered") <(grep -v '^#' "$K3S_CONFIG"); then
    rm -f "$rendered"
    log "the k3s configuration is already what $PLAINOPS_VERSION renders; not restarting anything"
  else
    log "the k3s configuration changed; keeping the old one as $K3S_CONFIG.bak and restarting k3s"
    [ -f "$K3S_CONFIG" ] && cp "$K3S_CONFIG" "$K3S_CONFIG.bak"
    mv "$rendered" "$K3S_CONFIG"
    systemctl restart k3s
    log "waiting for the node to come back"
    local waited=0
    until k3s kubectl get nodes 2>/dev/null | grep ' Ready' >/dev/null; do
      waited=$((waited + 3))
      [ "$waited" -ge 300 ] && die "k3s did not come back within 300s; $K3S_CONFIG.bak holds the previous configuration"
      sleep 3
    done
    log "k3s is back"
  fi

  # Only the version lines, as --rollback does. write_install_env reads a dozen variables an install run sets and
  # this one does not; under set -u the first missing one aborted it - after the redirection had already emptied
  # install.env, the file every later run, rollback and rebuild reads.
  local was
  was=$(sed -n 's/^PLAINOPS_INSTALLED_VERSION=//p' "$INSTALL_ENV" | head -1)
  if [ "$was" != "$PLAINOPS_VERSION" ]; then
    sed -i -e "s/^PLAINOPS_INSTALLED_VERSION=.*/PLAINOPS_INSTALLED_VERSION=$PLAINOPS_VERSION/" \
           -e "s/^PLAINOPS_PREVIOUS_VERSION=.*/PLAINOPS_PREVIOUS_VERSION=$was/" "$INSTALL_ENV"
  fi
  write_node_identity
  # The watchdog belongs to the installer as well, and one from an older release misjudges the upgrades it is there
  # for. Last, because the watchdog may be what is running this (install_watchdog); only where there is one; and
  # with the deadline this node was given, unless the caller names another.
  local unit="$SYSTEMD_DIR/plainops-watchdog.service"
  if [ -f "$unit" ]; then
    case "$PLAINOPS_FROM_ENV" in
      *" PLAINOPS_WATCHDOG_DEADLINE "*) ;;
      *) PLAINOPS_WATCHDOG_DEADLINE=$(sed -n 's/^Environment=PLAINOPS_WATCHDOG_DEADLINE=//p' "$unit" | head -1)
         : "${PLAINOPS_WATCHDOG_DEADLINE:=900}" ;;
    esac
    install_watchdog
  fi
  log "node is now set up by $PLAINOPS_VERSION"
}

# ---- password reset (ADR control-plane/password-recovery) ----
# The way back into the dashboard for whoever is root on the node, also without a mail server: a link that sets a new
# password for one account, once, within the hour. The Secret keeps only the token's sha256; the API checks it, sets
# the password, ends the account's sessions and deletes the Secret. A second run replaces a link not used yet.
# Nothing else is touched; the address comes from the cluster's Settings, as the API's own does.
reset_password() {
  local email=${1:-} base token scheme
  [ -n "$email" ] || die "name the account: install.sh --reset-password <email>"
  [ "$(id -u)" -eq 0 ] || die "run as root (sudo bash install.sh --reset-password $email)"
  command -v k3s >/dev/null 2>&1 || die "k3s is not installed here"
  base=$(k3s kubectl get settings.plainops.dev default -o jsonpath='{.spec.baseDomain}' 2>/dev/null || true)
  [ -n "$base" ] || die "no base domain in the cluster Settings; is plainops installed here?"
  token=$(head -c 32 /dev/urandom | base64 | tr -dc 'a-zA-Z0-9' | head -c 40)
  k3s kubectl -n "$SYSTEM_NS" delete secret plainops-password-reset --ignore-not-found >/dev/null
  k3s kubectl -n "$SYSTEM_NS" create secret generic plainops-password-reset --from-literal="email=$email" \
    --from-literal="tokenHash=$(printf '%s' "$token" | sha256sum | cut -d' ' -f1)" \
    --from-literal="expires=$(( $(date -u +%s) + 3600 ))" >/dev/null
  scheme=https; case "$base" in *.sslip.io) scheme=http ;; esac
  # the link is printed, never logged: install.log is a file, and the link is the password
  log "password reset link for $email created; it works once, for one hour"
  printf '\n  %s://plainops.%s/reset-password?token=%s\n\n' "$scheme" "$base" "$token"
}

# ---- rebuild from a backup (ADR foundation/restore-dr-flow) ----
# A machine that is gone comes back as a fresh one: k3s and the platform in the version the newest offsite bundle
# names, with the parameters the old machine had, and then, in this order, the platform database, the custom
# resources with their Secrets, the volumes (K8up) and the Postgres databases (each from its own archive). Two of
# those must not go the way a plain apply would take them, and the operator handles both: an application would start
# on empty claims before K8up has written them back, and a database would start empty under initdb next to the
# archive it should come from. The import marks the first (plainops.dev/restore-volumes; the operator holds them
# until their restores finished), the bundle already marks the second (plainops.dev/recover-from-backup).
# Certificates are issued anew, and the k3s server token in the bundle belonged to the old machine.
#
# What the rebuild needs from outside comes from the environment, like every other knob of this script, under
# restic's own names so that the same environment works for restic by hand: AWS_ACCESS_KEY_ID and
# AWS_SECRET_ACCESS_KEY for the bucket (AWS_DEFAULT_REGION where the provider wants one), and the recovery key from
# the dashboard as RESTIC_PASSWORD (or RESTIC_PASSWORD_FILE).

# restore_repository URL -> the backup target's repository, s3:<endpoint>/<bucket>[/<prefix>]. Takes the line of the
# recovery key file as it stands, the s3:// spelling, and the bundle's own repository (.../bundle) as well.
restore_repository() {
  local r=${1%/}
  r=${r%/bundle}
  case "$r" in
    s3:http://*|s3:https://*) ;;
    s3://*) r="s3:https://${r#s3://}" ;;
    *) return 1 ;;
  esac
  case "${r#s3:http*://}" in ?*/?*) printf '%s\n' "$r" ;; *) return 1 ;; esac
}

# newest_snapshots: restic's snapshot lists of K8up repositories (--json, one array each, on stdin) -> the newest
# snapshot of every claim as `<namespace>.<claim>=<id>`. K8up names a snapshot's host after the namespace and backs
# a claim up as /data/<claim>.
newest_snapshots() {
  jq -rs 'add // [] | map(select(.paths[0] // "" | startswith("/data/"))
      | {key: "\(.hostname).\(.paths[0] | ltrimstr("/data/"))", time, id})
    | group_by(.key) | map(max_by(.time)) | .[] | "\(.key)=\(.id)"'
}

# restore_resources BASE_DOMAIN: the bundle's custom resources (stdin) the way a rebuild applies them.
#   - Builds stay behind: their images were in the old machine's registry, and a Build without a status is one the
#     operator would run again. A git application gets one new Build of its branch instead, and loses a pin to a
#     build that is gone.
#   - Applications and Stacks come back held until their volumes are restored.
#   - A sslip.io base domain named the old machine's address and becomes this one's. A real domain stays; its DNS
#     records have to point here.
restore_resources() {
  jq --arg base "$1" '.items |= ([.[] | select(.kind != "Build")
      | if .kind == "Settings" and (.spec.baseDomain // "" | endswith(".sslip.io")) then .spec.baseDomain = $base else . end
      | if .kind == "Application" or .kind == "Stack" then .metadata.annotations["plainops.dev/restore-volumes"] = "true" else . end
      | if .kind == "Application" and .spec.source.git and .spec.deploy.buildRef then del(.spec.deploy.buildRef) else . end]
    | . + [.[] | select(.kind == "Application" and .spec.source.git)
      | {apiVersion: "plainops.dev/v1alpha1", kind: "Build",
         metadata: {name: "\(.metadata.name)-1", namespace: .metadata.namespace}, spec: {applicationRef: .metadata.name}}])'
}

# bundle_secret NAME KEY: a value from one of the platform's Secrets in the bundle
bundle_secret() {
  jq -r --arg ns "$SYSTEM_NS" --arg name "$1" --arg key "$2" \
    '.items[] | select(.metadata.namespace == $ns and .metadata.name == $name) | .data[$key] // empty | @base64d' \
    "$RESTORE_DIR/secrets.json"
}

# check_bundle_version: a rebuild installs the version that wrote the bundle, and only the installer of that release
# knows how - the chart values and the host preparation are its own. PLAINOPS_VERSION naming that same version is
# the caller vouching for this installer instead, which is what CI and development builds do.
check_bundle_version() {
  local want
  want=$(cat "$RESTORE_DIR/version" 2>/dev/null || true)
  [ -n "$want" ] || die "the backup does not name the plainops version that wrote it (bundles from before install.sh --restore existed do not); rebuild by hand as the Recovery page of the documentation describes"
  case "$PLAINOPS_FROM_ENV" in
    *" PLAINOPS_VERSION "*)
      [ "$PLAINOPS_VERSION" = "$want" ] || die "the backup was written by plainops $want; PLAINOPS_VERSION=$PLAINOPS_VERSION would rebuild it on a different version" ;;
    *)
      [ "$want" = "$INSTALLER_VERSION" ] || die "the backup was written by plainops $want, and this is the installer of $INSTALLER_VERSION. Run the installer of $want, with the same environment:
  curl -fsSL https://github.com/plainops/plainops/releases/download/v$want/install.sh | bash -s -- --restore $RESTORE_REPO" ;;
  esac
  PLAINOPS_VERSION=$want
}

# restore_parameters: what the lost machine was installed with - the parameters a re-run replays from install.env,
# plus its k3s and where its chart came from. What the caller set wins, as it does on a re-run.
restore_parameters() {
  local key recorded
  [ -f "$RESTORE_DIR/install.env" ] || return 0
  for key in DOMAIN ACME_EMAIL ACME_STAGING DATA_DIR CLUSTER_CIDR SERVICE_CIDR DUALSTACK PROXY_MODE TRUSTED_IPS \
             K3S_VERSION CHART CHART_REPO; do
    case "$PLAINOPS_FROM_ENV" in *" PLAINOPS_$key "*) continue ;; esac
    recorded=$(sed -n "s/^PLAINOPS_$key=//p" "$RESTORE_DIR/install.env" | head -1)
    [ -n "$recorded" ] && eval "PLAINOPS_$key=\$recorded"
  done
  MANIFESTS_DIR="$PLAINOPS_DATA_DIR/server/manifests"
}

# restore_snapshots: the newest K8up snapshot of every claim, from every backup target in the bundle, into
# $RESTORE_DIR/snapshots - read with each target's own credentials and repository password, which the bundle has
# as well. A repository that does not exist never had a volume in it; one that cannot be read is refused, because
# the applications behind it would start on empty volumes.
restore_snapshots() {
  local target name endpoint bucket prefix region creds rc
  jq -r '.items[] | select(.kind == "BackupTarget")
      | @sh "name=\(.metadata.name) endpoint=\(.spec.endpoint) bucket=\(.spec.bucket) region=\(.spec.region // "") creds=\(.spec.credentialsSecretRef.name) prefix=\(.spec.prefix // "" | sub("^/+"; "") | sub("/+$"; ""))"' \
      "$RESTORE_DIR/resources.json" | while read -r target; do
    eval "$target"
    rc=0
    AWS_ACCESS_KEY_ID=$(bundle_secret "$creds" accessKeyId) AWS_SECRET_ACCESS_KEY=$(bundle_secret "$creds" secretAccessKey) \
      AWS_DEFAULT_REGION=${region:-${AWS_DEFAULT_REGION:-}} RESTIC_PASSWORD=$(bundle_secret "$name-restic" password) RESTIC_PASSWORD_FILE="" \
      restic -r "s3:$endpoint/$bucket${prefix:+/$prefix}" --no-cache --no-lock snapshots --json || rc=$?
    case $rc in
      0|10) ;;
      *) refuse "the volume backups in target $name cannot be read (restic exit $rc); the applications behind it would start empty" ;;
    esac
  done | newest_snapshots > "$RESTORE_DIR/snapshots"
}

install_restic() {
  [ "$(restic version 2>/dev/null | awk '{print $2}')" = "$RESTIC_VERSION" ] && return 0
  local arch sum tmp
  case "$(uname -m)" in
    x86_64) arch=amd64 sum=680838f19d67151adba227e1570cdd8af12c19cf1735783ed1ba928bc41f363d ;;
    aarch64) arch=arm64 sum=87f53fddde38764095e9c058a3b31834052c37e5826d2acf34e18923c006bd45 ;;
    *) die "unsupported architecture $(uname -m) (amd64/arm64)" ;;
  esac
  tmp=$(mktemp)
  curl -fsSL -o "$tmp" "https://github.com/restic/restic/releases/download/v$RESTIC_VERSION/restic_${RESTIC_VERSION}_linux_$arch.bz2"
  echo "$sum  $tmp" | sha256sum -c - >/dev/null 2>&1 || { rm -f "$tmp"; die "the restic download does not match its checksum"; }
  bunzip2 -c "$tmp" > /usr/local/bin/restic
  chmod 755 /usr/local/bin/restic
  rm -f "$tmp"
}

# restore_from REPOSITORY: what a rebuild does before anything is installed. It reads the newest bundle out of the
# bucket, and from it the version to install, the parameters the lost machine had and the volume snapshots to write
# back; each of those decides how k3s and the platform are installed. A run that fails can be started again: it
# leaves install.env behind, like any install that did not finish, and that counts as a resume.
restore_from() {
  local missing="" v rc=0 dir="$ETC_DIR/restore"
  RESTORE_REPO=$(restore_repository "${1:-}") \
    || die "name the backup target's repository, as the recovery key file has it: install.sh --restore s3:https://<endpoint>/<bucket>[/<prefix>]"
  [ "$(id -u)" -eq 0 ] || die "run as root (sudo -E bash install.sh --restore $RESTORE_REPO)"
  [ "$(install_state)" != existing ] || die "plainops is installed here already; a restore rebuilds onto a fresh machine (install.sh --purge removes this installation first)"
  for v in AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY; do [ -n "${!v:-}" ] || missing="$missing $v"; done
  [ -n "${RESTIC_PASSWORD:-}${RESTIC_PASSWORD_FILE:-}" ] || missing="$missing RESTIC_PASSWORD"
  [ -z "$missing" ] || die "a restore reads the bucket with its credentials and opens the backup with the recovery key; set$missing"
  mkdir -p "$ETC_DIR"
  log "installing restic $RESTIC_VERSION and jq to read the backup"
  export DEBIAN_FRONTEND=noninteractive
  # a machine that has just booted often has unattended-upgrades holding the lock
  apt-get -o DPkg::Lock::Timeout=300 update -qq && apt-get -o DPkg::Lock::Timeout=300 install -y -qq jq bzip2 >/dev/null
  install_restic
  # the bundle holds the installation's Secrets in the clear: root's alone, and gone when this run ends
  rm -rf "$dir"
  mkdir -m 700 "$dir"
  trap 'rm -rf "$ETC_DIR/restore"' EXIT
  # without a lock: reading takes none it needs, and the machine that is gone may have died holding one
  log "reading the newest backup bundle from $RESTORE_REPO/bundle"
  restic -r "$RESTORE_REPO/bundle" --no-cache --no-lock restore latest --host plainops --tag bundle --target "$dir" >/dev/null || rc=$?
  case $rc in
    0) ;;
    10) die "there is no backup at $RESTORE_REPO/bundle" ;;
    12) die "the recovery key does not open $RESTORE_REPO/bundle; RESTIC_PASSWORD has to be this backup target's key" ;;
    *) die "reading $RESTORE_REPO/bundle failed (restic exit $rc, output above)" ;;
  esac
  RESTORE_DIR="$dir/bundle/plainops"
  for v in resources.json secrets.json platform.dump; do
    [ -s "$RESTORE_DIR/$v" ] || die "the newest bundle has no $v and cannot be restored from"
  done
  check_bundle_version
  restore_parameters
  restore_snapshots
  log "rebuilding plainops $PLAINOPS_VERSION with $(jq '[.items[] | select(.kind == "Application")] | length' "$RESTORE_DIR/resources.json") applications and $(grep -c . "$RESTORE_DIR/snapshots" || true) volume snapshots"
}

# restore_apply FILE platform|projects: one part of the objects in FILE - the platform's (cluster-wide or in its
# namespace) or the projects' (in namespaces that exist by now) - applied server-side under one field manager and
# forced: on a machine that has just been rebuilt, the bundle is the truth. Never the k3s server token, which belonged
# to the old machine. What the API server refuses is reported, and the rest still goes in.
restore_apply() {
  local have list
  have=" $(k3s kubectl get namespaces -o jsonpath='{.items[*].metadata.name}') "
  # .kind //=: the Secrets of a bundle written before 0.0.31 came as the list API returns them, without kind and
  # apiVersion, and kubectl refused the whole list - a database's object-store credentials among them (DR drill)
  list=$(jq -c --arg ns "$SYSTEM_NS" --arg have "$have" --arg part "$2" '.items |= map(if .kind then . else . + {apiVersion: "v1", kind: "Secret"} end)
    | .items |= map(select(.metadata.name != "plainops-node-token"
      and ((.metadata.namespace // $ns) as $in | if $in == $ns then $part == "platform"
          else $part == "projects" and ($have | contains(" \($in) ")) end)))
    | select(.items != [])' "$1")
  [ -z "$list" ] || printf '%s\n' "$list" | k3s kubectl apply --server-side --force-conflicts --field-manager=plainops-restore -f - >/dev/null \
    || warn "some of the restored objects were refused (above); the others are back"
}

# restore_platform: the rebuild proper, onto the platform that has just come up empty. Each step needs the one
# before it.
restore_platform() {
  local replicas ns i=0 base
  # The platform database. The API is stopped first: it holds connections and has just migrated an empty schema. The
  # dump goes in as one transaction, as the database's owner, so that a failure changes nothing.
  log "restoring the platform database (users, sessions, audit log)"
  replicas=$(k3s kubectl -n "$SYSTEM_NS" get deploy plainops-api -o jsonpath='{.spec.replicas}')
  [ "${replicas:-0}" -gt 0 ] || replicas=1 # a run that died while the API was stopped
  k3s kubectl -n "$SYSTEM_NS" scale deploy/plainops-api --replicas=0 >/dev/null
  k3s kubectl -n "$SYSTEM_NS" wait --for=delete pod -l app.kubernetes.io/name=plainops-api --timeout=120s >/dev/null 2>&1 || true
  k3s kubectl -n "$SYSTEM_NS" exec -i plainops-db-1 -c postgres -- pg_restore --clean --if-exists --no-owner --no-privileges \
    --role=plainops --single-transaction -U postgres -d plainops < "$RESTORE_DIR/platform.dump" \
    || die "restoring the platform database failed (output above) and changed nothing; run the restore again"
  # Which snapshot each claim comes back from, before anything with a claim exists (see restoreVolumes).
  k3s kubectl -n "$SYSTEM_NS" create configmap plainops-restore --from-env-file="$RESTORE_DIR/snapshots" \
    --dry-run=client -o yaml | k3s kubectl apply -f - >/dev/null
  # What lives outside the projects' namespaces - Projects, Settings, backup targets, git sources - and the API
  # again, which reads its address from the Settings as it starts.
  log "restoring projects, settings and backup targets"
  restore_resources "$BASE_DOMAIN" < "$RESTORE_DIR/resources.json" > "$RESTORE_DIR/restore.json"
  restore_apply "$RESTORE_DIR/restore.json" platform
  k3s kubectl -n "$SYSTEM_NS" scale deploy/plainops-api --replicas="$replicas" >/dev/null
  # The Projects make their namespaces; then the Secrets in them, then everything else.
  for ns in $(jq -r --arg ns "$SYSTEM_NS" '.items[].metadata.namespace // empty | select(. != $ns)' \
      "$RESTORE_DIR/restore.json" "$RESTORE_DIR/secrets.json" | sort -u); do
    until k3s kubectl get namespace "$ns" >/dev/null 2>&1; do
      i=$((i+1))
      [ $i -lt 60 ] || { warn "namespace $ns did not come back with a project; what was in it stays out"; break; }
      sleep 2
    done
  done
  log "restoring applications, databases and stacks"
  restore_apply "$RESTORE_DIR/secrets.json" projects
  restore_apply "$RESTORE_DIR/restore.json" projects
  base=$(jq -r '.items[] | select(.kind == "Settings") | .spec.baseDomain // empty' "$RESTORE_DIR/restore.json")
  BASE_DOMAIN=${base:-$BASE_DOMAIN}
  case "$BASE_DOMAIN" in
    *.sslip.io) ;;
    *) log "point the DNS records of $BASE_DOMAIN and of every custom domain at $PUBLIC_IP; certificates follow once they resolve here" ;;
  esac
  restore_wait
}

# restore_wait: until everything that came back is ready, or twenty minutes. Volumes come back through K8up,
# Postgres replays its archive and git applications build first, so this is where a rebuild spends its time. A
# paused source counts as back; anything else still waiting at the end is named, and the rebuild is done anyway.
restore_wait() {
  local pending i=0
  log "waiting for applications, databases and stacks to come back"
  while :; do
    pending=$(k3s kubectl get applications.plainops.dev,databases.plainops.dev,stacks.plainops.dev -A -o \
      jsonpath='{range .items[*]}{.kind}/{.metadata.namespace}/{.metadata.name} {.status.conditions[?(@.type=="Ready")].status} {.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}' \
      2>/dev/null | awk '$2 != "True" && $3 != "Paused" { print $1 ($3 ? " (" $3 ")" : "") }')
    [ -n "$pending" ] || { log "everything is back"; return 0; }
    i=$((i+1))
    if [ $i -ge 120 ]; then
      warn "not back after 20 minutes: $(printf '%s' "$pending" | paste -sd, - | sed 's/,/, /g'); see k3s kubectl get applications,databases,stacks -A"
      return 0
    fi
    [ $((i % 6)) -ne 0 ] || log "still waiting for $(printf '%s\n' "$pending" | wc -l | tr -d ' '): $(printf '%s' "$pending" | head -3 | paste -sd, - | sed 's/,/, /g')"
    sleep 10
  done
}

main() {
  case "${1:-}" in
    --uninstall) uninstall "$( [ "${2:-}" = --purge ] && echo 1 || echo 0 )"; exit 0 ;;
    --purge) uninstall 1; exit 0 ;;
    --rollback) rollback "${2:-}"; exit 0 ;;
    --node-only) node_only; exit 0 ;;
    --reset-password) reset_password "${2:-}"; exit 0 ;;
    --restore) restore_from "${2:-}" ;;
    "") ;;
    *) die "unknown argument $1 (supported: --uninstall [--purge], --rollback [version], --node-only, --reset-password <email>, --restore <repository>)" ;;
  esac
  detect_host
  preflight
  REGISTRY_PASSWORD=$(registry_password)
  prepare_host
  write_install_env   # marker first: a failed run must be resumable by re-running
  install_k3s
  # before the chart, not after: the risky step is the chart, and a watchdog installed afterwards would
  # miss exactly the upgrade it exists for (it never started on the two 0.0.14 attempts, both of which
  # timed out at the chart step). On a fresh install it has no healthy version yet and only records.
  install_watchdog
  install_self
  install_platform
  # a rebuild puts the lost machine's state onto the platform that has just come up empty; it was set up long ago
  [ -z "$RESTORE_DIR" ] || { restore_platform; SETUP_TOKEN=""; }
  PLATFORM_UP=1
  write_install_env
  print_summary
}

# The fallback is what makes `curl ... | bash` work, which is the documented way to install and the way every user
# will take. Piped, there is no BASH_SOURCE[0] at all, and `set -u` turns reading it into an abort before main is
# ever reached - the whole installer answering with one line about an unbound variable. With the fallback: piped,
# both sides are "bash" and main runs; as a file, both are the path and main runs; sourced by the tests, they differ
# and it does not.
if [ "${BASH_SOURCE[0]:-$0}" = "$0" ]; then main "$@"; fi
