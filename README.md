<div align="center">

  <img src="https://avatars.githubusercontent.com/u/182015181" alt="logo" width="225" height="auto" />
  <h1>Hcloud Kubernetes</h1>

  <p>
    Terraform Module to deploy Kubernetes on Hetzner Cloud!
  </p>

<!-- Badges -->
<p>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/releases/latest">
    <img src="https://img.shields.io/github/release/hcloud-k8s/terraform-hcloud-kubernetes?logo=github" alt="last update" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/commit/main">
    <img src="https://img.shields.io/github/last-commit/hcloud-k8s/terraform-hcloud-kubernetes?logo=github" alt="last update" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/stargazers">
    <img src="https://img.shields.io/github/stars/hcloud-k8s/terraform-hcloud-kubernetes" alt="stars" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/network/members">
    <img src="https://img.shields.io/github/forks/hcloud-k8s/terraform-hcloud-kubernetes" alt="forks" />
  </a>
  <a href="https://search.opentofu.org/module/hcloud-k8s/kubernetes/hcloud">
    <img src="https://img.shields.io/badge/OpenTofu-Hcloud--K8s-FFDA18?logo=opentofu" alt="OpenTofu Module" />
  </a>
  <a href="https://registry.terraform.io/modules/hcloud-k8s/kubernetes/hcloud">
    <img src="https://img.shields.io/terraform/module/dt/hcloud-k8s/kubernetes/hcloud?logo=terraform&label=Terraform" alt="Terraform Registry downloads" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/issues/">
    <img src="https://img.shields.io/github/issues/hcloud-k8s/terraform-hcloud-kubernetes?logo=github" alt="open issues" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/pulls">
    <img src="https://img.shields.io/github/issues-pr/hcloud-k8s/terraform-hcloud-kubernetes?logo=github" alt="open pull requests" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/discussions">
    <img src="https://img.shields.io/github/discussions/hcloud-k8s/terraform-hcloud-kubernetes?logo=github&label=discussions" alt="discussions" />
  </a>
  <a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/hcloud-k8s/terraform-hcloud-kubernetes?logo=github" alt="license" />
  </a>
</p>

</div>

<br />

<!-- Table of Contents -->
# 📔 Overview
- [🌟 About the Project](#-about-the-project)
- [🚀 Getting Started](#-getting-started)
- [⚙️ Advanced Configuration](#%EF%B8%8F-advanced-configuration)
- [♻️ Lifecycle](#%EF%B8%8F-lifecycle)
- [❤️ Support this Project](#%EF%B8%8F-support-this-project)
- [👋 Community](#-community)
- [📎 Project Info](#-project-info)

<!-- About the Project -->
## 🌟 About the Project
Hcloud Kubernetes is a Terraform module for deploying a fully declarative, managed Kubernetes cluster on Hetzner Cloud. It utilizes Talos, a secure, immutable, and minimal operating system specifically designed for Kubernetes, featuring a streamlined architecture with only a handful of binaries and shared libraries. Just enough to run containerd and a small set of system services.

This project is committed to production-grade configuration and lifecycle management, ensuring all components are set up for high availability. It includes a curated selection of widely used and officially recognized Kubernetes components. If you encounter any issues, suboptimal settings, or missing elements, please file an [issue](https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/issues) to help us improve this project.

<!-- Features -->
### ✨ Features

Provision a highly available and secure Kubernetes cluster on Hetzner Cloud, defined by these key features:

* **Immutable Infrastructure:** Uses Talos Linux to deliver a fully declarative, immutable Kubernetes cluster.
* **Multi-Architecture:** Supports deployment on both **AMD64** and **ARM64** instances, with automated image builds.
* **Bare Metal Server:** Provides fully managed integration of **Hetzner Bare Metal Servers** into the cluster.
* **High Availability:** High availability across control plane and worker components for reliable operation.
* **Autoscaling:** Supports automatic scaling of both **Nodes** and **Pods** to seamlessly handle dynamic workloads.
* **Quick Start:** Optional **Gateway API**, **Cert Manager**, and **Longhorn** integrations for faster app deployment.
* **Dual-Stack:** Load balancers provide native **IPv4** and **IPv6** connectivity with **PROXY Protocol** support.
* **Isolated Network:** Keeps all internal cluster traffic confined to an isolated, private Hetzner Cloud Network.
* **Security:** Security-first architecture with perimeter firewalls and encryption for data in transit and at rest.

<!-- Components -->
### 📦 Components
This project bundles essential Kubernetes components, preconfigured for seamless operation on Hetzner Cloud:
- <summary>
    <img align="absmiddle" alt="Talos Cloud Controller Manager" src="https://www.google.com/s2/favicons?domain=https://docs.siderolabs.com&sz=32" width="18">
    <b><a href="https://github.com/siderolabs/talos-cloud-controller-manager">Talos Cloud Controller Manager (CCM)</a></b>
  </summary>
  Automatically approves kubelet server Certificate Signing Requests (CSRs) for Talos nodes.
- <summary>
    <img align="absmiddle" alt="Talos Backup" src="https://www.google.com/s2/favicons?domain=https://docs.siderolabs.com&sz=32" width="18">
    <b><a href="https://github.com/siderolabs/talos-backup">Talos Backup</a></b>
  </summary>
  Automates etcd snapshots and S3 storage for backup in Talos Linux-based Kubernetes clusters.
- <summary>
    <img align="absmiddle" alt="Hcloud Cloud Controller Manager" src="https://www.google.com/s2/favicons?domain=hetzner.com&sz=32" width="18">
    <b><a href="https://github.com/hetznercloud/hcloud-cloud-controller-manager">Hcloud Cloud Controller Manager (CCM)</a></b>
  </summary>
  Manages the integration of Kubernetes clusters with Hetzner Cloud services, ensuring the update of node data, private network traffic control, and load balancer setup.
- <summary>
    <img align="absmiddle" alt="Hcloud Container Storage Interface" src="https://www.google.com/s2/favicons?domain=hetzner.com&sz=32" width="18">
    <b><a href="https://github.com/hetznercloud/csi-driver">Hcloud Container Storage Interface (CSI)</a></b>
  </summary>
  Provides persistent storage for Kubernetes using Hetzner Cloud Volumes, supporting encryption and dynamic provisioning.
- <summary>
    <img align="absmiddle" alt="Longhorn" src="https://www.google.com/s2/favicons?domain=longhorn.io&sz=32" width="18">
    <b><a href="https://longhorn.io">Longhorn</a></b>
  </summary>
  Distributed block storage for Kubernetes, providing high availability, snapshots, and automatic replica rebuilding for easy persistent volume management.
- <summary>
    <img align="absmiddle" alt="Cilium Container Network Interface" src="https://www.google.com/s2/favicons?domain=cilium.io&sz=32" width="18">
    <b><a href="https://cilium.io">Cilium Container Network Interface (CNI)</a></b>
  </summary>
  A high performance CNI plugin that enhances and secures network connectivity and observability for container workloads through the use of eBPF technology in Linux kernels.
- <summary>
    <img align="absmiddle" alt="Cilium Gateway API" src="https://www.google.com/s2/favicons?domain=cilium.io&sz=32" width="18">
    <b><a href="https://cilium.io/use-cases/gateway-api/">Cilium Gateway API</a></b>
  </summary>
  Cilium Gateway API implements the Kubernetes Gateway API using eBPF for traffic steering and policy enforcement, with Envoy providing Layer 7 proxying for HTTP and TLS routing.
- <summary>
    <img align="absmiddle" alt="Cert Manager" src="https://www.google.com/s2/favicons?domain=cert-manager.io&sz=32" width="18">
    <b><a href="https://cert-manager.io">Cert Manager</a></b>
  </summary>
  Automates the management of certificates in Kubernetes, handling the issuance and renewal of certificates from various sources like Let's Encrypt, and ensures certificates are valid and updated.
- <summary>
    <img align="absmiddle" alt="Cert Manager Webhook Hetzner" src="https://www.google.com/s2/favicons?domain=hetzner.com&sz=32" width="18">
    <b><a href="https://github.com/hetzner/cert-manager-webhook-hetzner">Cert Manager Webhook Hetzner</a></b>
  </summary>
  Adds Hetzner DNS support for Cert Manager ACME DNS-01 challenges, including wildcard certificates and certificates that do not depend on public HTTP routing.
- <summary>
    <img align="absmiddle" alt="Cluster Autoscaler" src="https://www.google.com/s2/favicons?domain=kubernetes.io&sz=32" width="18">
    <b><a href="https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler">Cluster Autoscaler</a></b>
  </summary>
  Dynamically adjusts Kubernetes cluster size based on resource demands and node utilization, scaling nodes in or out to optimize cost and performance.
- <summary>
    <img align="absmiddle" alt="Metrics Server" src="https://www.google.com/s2/favicons?domain=kubernetes.io&sz=32" width="18">
    <b><a href="https://kubernetes-sigs.github.io/metrics-server/">Metrics Server</a></b>
  </summary>
  Collects and provides container resource metrics for Kubernetes, enabling features like autoscaling by interacting with Horizontal and Vertical Pod Autoscalers.

<!-- Security -->
### 🛡️ Security
Talos Linux is a secure, minimal, and immutable OS for Kubernetes, removing SSH and shell access to reduce attack surfaces. Managed through a secure API with mTLS, Talos prevents configuration drift, enhancing both security and predictability. It follows [NIST](https://www.nist.gov/publications/application-container-security-guide) and [CIS](https://www.cisecurity.org/benchmark/kubernetes) hardening standards, operates in memory, and is built to support modern, production-grade Kubernetes environments.

- **🧱 Perimeter Security**<br>
  External access to cluster nodes is restricted by [Hetzner Cloud Firewall](https://docs.hetzner.com/cloud/firewalls/) rules that limit exposed ports and allow incoming traffic only from selected sources.
- **🚦 Network Policy**<br>
  Internal traffic between workloads is governed by Kubernetes Network Policies enforced by [Cilium CNI](https://docs.cilium.io/en/stable/network/kubernetes/policy/), enabling fine-grained control over workload communication.
- **🔐 Encryption in Transit**<br>
  Pod-to-pod traffic is transparently encrypted by Cilium using [WireGuard](https://docs.cilium.io/en/latest/security/network/encryption-wireguard/) by default, while [IPsec](https://docs.cilium.io/en/latest/security/network/encryption-ipsec/) is available as an alternative.
- **🗄️ Encryption at Rest**<br>
  Talos encrypts the [STATE](https://docs.siderolabs.com/talos/latest/configure-your-talos-cluster/storage-and-disk-management/disk-encryption#state-partition) and [EPHEMERAL](https://docs.siderolabs.com/talos/latest/configure-your-talos-cluster/storage-and-disk-management/disk-encryption#ephemeral-partition) partitions with [LUKS2](https://docs.siderolabs.com/talos/latest/configure-your-talos-cluster/storage-and-disk-management/disk-encryption) by default. Each node uses an individual encryption key derived from its unique `nodeID`.

<!-- Getting Started -->
## 🚀 Getting Started

<!-- Prerequisites -->
### ✅ Prerequisites

- [terraform](https://developer.hashicorp.com/terraform/install) or [tofu](https://opentofu.org/docs/intro/install/) to deploy the Cluster
- [packer](https://developer.hashicorp.com/packer/install) to upload Talos Images
- [curl](https://curl.se) and [jq](https://jqlang.org/download/) for API Communication
- [talosctl](https://docs.siderolabs.com/talos/latest/getting-started/talosctl) to control the Talos Cluster
- [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) to control Kubernetes (optional)

> [!IMPORTANT]
> Keep the CLI tools up to date. Ensure that `talosctl` matches your Talos version for compatibility, especially before a Talos upgrade.

<!-- Installation -->
### 🎯 Installation

Create `kubernetes.tf` file with the module configuration:
```hcl
module "kubernetes" {
  source  = "hcloud-k8s/kubernetes/hcloud"
  version = "<version>"

  cluster_name = "k8s"
  hcloud_token = "<hcloud-token>"

  # Export configs for talosctl and kubectl (optional)
  cluster_kubeconfig_path  = "kubeconfig"
  cluster_talosconfig_path = "talosconfig"

  # Enable Cilium Gateway API and Cert Manager (optional)
  cert_manager_enabled       = true
  cilium_gateway_api_enabled = true

  control_plane_nodepools = [
    { name = "control", type = "cpx22", location = "nbg1", count = 3 }
  ]
  worker_nodepools = [
    { name = "worker", type = "cpx22", location = "nbg1", count = 3 }
  ]
}
```
> [!NOTE]
> Each Control Plane node requires at least 4GB of memory and each Worker node at least 2GB. For High-Availability (HA), at least 3 Control Plane nodes and 3 Worker nodes are required.

Initialize and deploy the cluster:

**Terraform:**
```sh
terraform init -upgrade
terraform apply
```
**OpenTofu:**
```sh
tofu init -upgrade
tofu apply
```

<!-- Cluster Access -->
### 🔑 Cluster Access

Set config file locations:
```sh
export TALOSCONFIG=talosconfig
export KUBECONFIG=kubeconfig
```

Display cluster nodes:
```sh
talosctl get member
kubectl get nodes -o wide
```

Display all pods:
```sh
kubectl get pods -A
```

For more detailed information and examples, please visit:
- [Talos CLI Documentation](https://docs.siderolabs.com/talos/latest/reference/cli)
- [Kubernetes CLI Documentation](https://kubernetes.io/docs/reference/kubectl/introduction/)

### 💥 Teardown
To destroy the cluster, first disable the delete protection by setting:
```hcl
cluster_delete_protection = false
```

Apply this change before proceeding. Once the delete protection is disabled, you can teardown the cluster.

**Terraform:**
```sh
terraform destroy
```
**OpenTofu:**
```sh
tofu destroy
```

<!-- Advanced Configuration -->
## ⚙️ Advanced Configuration

<!-- Bare Metal Server -->
<details>
<summary><b>Bare Metal Server</b></summary>

Bare metal worker nodes can be added through Hetzner Robot. The module enables rescue mode, installs Talos, attaches the servers to a vSwitch, and applies the Talos worker configuration.

Example `kubernetes.tf` snippet:
```hcl
hcloud_robot_user     = "<robot-user>"
hcloud_robot_password = "<robot-password>"

bare_metal_nodepools = [
  {
    name = "bare-metal"
    servers = [
      { number = 1111111, private_ipv4 = "10.0.88.2" },
      { number = 2222222, private_ipv4 = "10.0.88.3" }
    ]
  }
]
```

#### vSwitch Network

The module creates the vSwitch and connects it to the Hetzner Cloud Network. To use an existing vSwitch instead, set:

```hcl
hcloud_vswitch_id = 12345
```

Each server needs a unique `private_ipv4` from the vSwitch subnet. For the default `10.0.0.0/16` network, the bare metal subnet can also be calculated with:

```sh
echo "cidrsubnet(\"10.0.0.0/16\", 9, 176)" | tofu console
"10.0.88.0/25"
```

When bare metal servers are enabled for the first time, Cilium might need to be restarted to pick up the changed routing mode:

```sh
kubectl -n kube-system rollout restart ds/cilium ds/cilium-envoy
kubectl -n kube-system rollout restart deploy/cilium-operator
```

#### Robot Firewall

By default the module manages the [Robot firewall](https://docs.hetzner.com/robot/dedicated-server/firewall/) of every bare metal server. Some servers have none, for example those with a 10G uplink, where the Robot API answers `404 FIREWALL_NOT_AVAILABLE` and the apply fails. Opt out per server with `robot_firewall_enabled = false`:

```hcl
bare_metal_nodepools = [
  {
    name = "bare-metal"
    servers = [
      { number = 1111111, private_ipv4 = "10.0.88.2" },                                  # Robot firewall managed
      { number = 2222222, private_ipv4 = "10.0.88.3", robot_firewall_enabled = false }  # no Robot firewall (10G)
    ]
  }
]
```

For such a server the module neither opens the Robot firewall for the rescue install nor applies the firewall rules afterwards. Switching an existing server to `false` leaves its current Robot firewall configuration in place; disable it in Robot if it should go as well.

A server without a Robot firewall is reachable from the internet on every port its Talos node listens on, so protect it otherwise, for example with Talos' [ingress firewall](https://docs.siderolabs.com/talos/v1.14/networking/ingress-firewall). `bare_metal_config_patches` applies to all bare metal servers, so servers that keep the Robot firewall get these rules as well:

```hcl
bare_metal_config_patches = [
  { apiVersion = "v1alpha1", kind = "NetworkDefaultActionConfig", ingress = "block" },
  {
    apiVersion   = "v1alpha1"
    kind         = "NetworkRuleConfig"
    name         = "cluster-tcp"
    portSelector = { ports = ["1-65535"], protocol = "tcp" }
    ingress      = [{ subnet = "10.0.0.0/16" }, { subnet = "<pod-ipv4-cidr>" }]
  },
  {
    apiVersion   = "v1alpha1"
    kind         = "NetworkRuleConfig"
    name         = "cluster-udp"
    portSelector = { ports = ["1-65535"], protocol = "udp" }
    ingress      = [{ subnet = "10.0.0.0/16" }, { subnet = "<pod-ipv4-cidr>" }]
  },
  {
    apiVersion   = "v1alpha1"
    kind         = "NetworkRuleConfig"
    name         = "apid"
    portSelector = { ports = [50000], protocol = "tcp" }
    ingress      = [{ subnet = "<admin-ipv4>/32" }]
  }
]
```

Keep the Talos API reachable from wherever the module runs, and note that Cilium serves NodePorts in eBPF ahead of this firewall.

#### Install Disks and RAID

If `install_disks` and `install_raid_level` are omitted, the module automatically selects the first eligible non-removable disk. Explicit `install_disks` values must be disk IDs from `/dev/disk/by-id`:

```hcl
servers = [
  {
    number        = 1234567
    private_ipv4  = "10.0.88.2"
    install_disks = ["ata-Samsung_SSD_870_ABC123"]
  }
]
```

Setting `install_raid_level` to `raid1` creates a bootable Linux MD RAID1 array with metadata format `1.0`. RAID1 requires at least two disks, and specifying multiple installation disks without `install_raid_level` is rejected.

List the RAID members explicitly:

```hcl
servers = [
  {
    number             = 1234567
    private_ipv4       = "10.0.88.2"
    install_disks      = ["nvme-disk-1", "nvme-disk-2"]
    install_raid_level = "raid1"
  }
]
```

Alternatively, omit `install_disks` to include every eligible disk automatically:

```hcl
servers = [
  {
    number             = 1234567
    private_ipv4       = "10.0.88.2"
    install_raid_level = "raid1"
  }
]
```

`preserve_other_disks` defaults to `false`. Set it to `true` on an individual server to preserve eligible disks that are not used for the Talos installation or RAID.

> ⚠️ **Warning:** Installing Talos is destructive. By default, every eligible disk is wiped to prevent the server from booting a previous installation, and all data on those disks is lost. Preserved disks can still contain bootable installations, so the firmware might boot from them. RAID configuration is used only during initial provisioning; changing it does not reprovision existing servers.

#### External Nodes

Machines the module does not provision, for example virtual machines on a host attached to the vSwitch, join as worker nodes through `external_nodepools`, which requires `bare_metal_nodepools`. Each machine boots the amd64 Talos `nocloud` image of its pool's `schematic_id` into maintenance mode. It takes its network from the platform, for example cloud-init network-config: `private_ipv4` in the shared bare metal subnet, MTU 1400 and a route to the cluster network via the vSwitch gateway, with the Talos API reachable from where the module runs. The module configures no links, addresses or routes on these nodes; `talos_nameservers` and `talos_ntp_servers` still apply.

The module applies the worker configuration to `private_ipv4`, which installs Talos to the disk with serial `install_disk_serial`. It applies the configuration again when the server's `machine_id` changes, so set it to a value that changes when the machine is recreated, and upgrades the node when `talos_version` or `schematic_id` changes:

```hcl
external_nodepools = [
  {
    name         = "external"
    schematic_id = "<schematic-id>"
    servers = [
      {
        name                = "external-1"
        private_ipv4        = "10.0.88.10"
        provider_id         = "external://external-1"
        install_disk_serial = "<disk-serial>"
        machine_id          = "<machine-id>"
      }
    ]
    taints = ["nodepool=external:NoSchedule"]
  }
]
```

The server `name` becomes the hostname and the Kubernetes node name. The kubelet runs with the given `provider_id` and without `cloud-provider=external`. With a prefix other than `hcloud://` and `hrobot://`, the Hetzner Cloud Controller Manager cannot look the node up: it leaves the node in place, also while it is NotReady, sets no zone or region labels and skips it as a load balancer target. With `hcloud_csi_enabled`, the Hetzner CSI node plugin is scheduled on external nodes too, although it needs the Hetzner Cloud metadata service; `node.affinity` in `hcloud_csi_helm_values` can exclude them.

The pool's `schematic_id` replaces `talos_image_extensions` and `talos_extra_kernel_args`, so it must contain every extension and kernel argument the nodes need. `talos_extra_routes` and `bare_metal_config_patches` do not apply to external nodes; the pool's `config_patches` are applied last. External pools cannot be combined with `longhorn_enabled` or `talos_kubelet_extra_mounts`.

Add or recreate external servers in an apply that upgrades neither Talos nor Kubernetes: the upgrade health checks run before the new machine is configured and expect every listed node to be a cluster member. External nodes are not rebooted by `talos_staged_configuration_automatic_reboot_enabled`. Removing a server neither resets the machine nor deletes its Node: delete the Node before the next upgrade, since the upgrade health checks fail on nodes they do not expect. Each time the module attaches the bare metal servers to the vSwitch, first and whenever their list changes, it detaches every other Robot server from it, including a host that runs external machines.

</details>

<!-- Cluster Access -->
<details>
<summary><b>Cluster Access</b></summary>

#### Public Cluster Access
By default, the cluster is accessible over the public internet. The firewall is automatically configured to use the IPv4 address and /64 IPv6 CIDR of the machine running this module. To disable this automatic configuration, set the following variables to `false`:

```hcl
firewall_use_current_ipv4 = false
firewall_use_current_ipv6 = false
```

To manually specify source networks for the Talos API and Kube API, configure the `firewall_api_source` variable as follows:
```hcl
firewall_api_source = [
  "1.2.3.0/32",
  "1:2:3::/64"
]
```
This allows explicit control over which networks can access your APIs, overriding the default behavior when set.

#### Internal Cluster Access
If your internal network is routed and accessible, you can directly access the cluster using internal IPs by setting:
```hcl
cluster_access = "private"
```

For integrating Talos nodes with an internal network, configure a default route (`0.0.0.0/0`) in the Hetzner Network to point to your router or gateway. Additionally, add specific routes on the Talos nodes to encompass your entire network CIDR:
```hcl
talos_extra_routes = ["10.0.0.0/8"]

# Optionally, disable NAT for your globally routed CIDR
network_native_routing_ipv4_cidr = "10.0.0.0/8"

# Optionally, use an existing Network
hcloud_network_id = 123456789
```
This setup ensures that the Talos nodes can route traffic appropriately across your internal network.


#### Access to Kubernetes API

Optionally, a hostname can be configured to direct access to the Kubernetes API through a node IP, load balancer, or Virtual IP (VIP):
```hcl
kube_api_hostname = "kube-api.example.com"
```

##### Access from Public Internet
For accessing the Kubernetes API from the public internet, choose one of the following options based on your needs:
1. **Use single Control Plane IP (default):**<br>
    By default the IP address of a single Control Plane node is used to access the Kube API.
2. **Use a Load Balancer:**<br>
    Deploy a load balancer to manage API traffic, enhancing availability and load distribution.
    ```hcl
    kube_api_load_balancer_enabled = true
    ```
3. **Use a Virtual IP (Floating IP):**<br>
    A Floating IP is configured to automatically move between control plane nodes in case of an outage, ensuring continuous access to the Kubernetes API.
    ```hcl
    control_plane_public_vip_ipv4_enabled = true

    # Optionally, specify an existing Floating IP
    control_plane_public_vip_ipv4_id = 123456789
    ```

##### Access from Internal Network
When accessing the Kubernetes API via an internal network, an internal Virtual IP (Alias IP) is utilized by default to route API requests within the network. This feature can be disabled with the following configuration:
```hcl
control_plane_private_vip_ipv4_enabled = false
```

To enhance internal availability, a load balancer can be used:
```hcl
kube_api_load_balancer_enabled = true
```

This setup ensures secure and flexible access to the Kubernetes API, accommodating different networking environments.
</details>

<!-- Cluster Autoscaler -->
<details>
<summary><b>Cluster Autoscaler</b></summary>
The Cluster Autoscaler dynamically adjusts the number of nodes in a Kubernetes cluster based on the demand, ensuring that there are enough nodes to run all pods and no unneeded nodes when the workload decreases.

Example `kubernetes.tf` snippet:
```hcl
# Configuration for cluster autoscaler node pools
cluster_autoscaler_enabled = true

cluster_autoscaler_nodepools = [
  {
    name     = "autoscaler"
    type     = "cpx22"
    location = "nbg1"
    min      = 0
    max      = 6
    labels   = { "autoscaler-node" = "true" }
    taints   = [ "autoscaler-node=true:NoExecute" ]
  }
]
```

Optionally, pass additional [Helm values](https://github.com/kubernetes/autoscaler/blob/master/charts/cluster-autoscaler/values.yaml) to the cluster autoscaler configuration:
```hcl
cluster_autoscaler_helm_values = {
  extraArgs = {
    enforce-node-group-min-size   = true
    scale-down-delay-after-add    = "45m"
    scale-down-delay-after-delete = "4m"
    scale-down-unneeded-time      = "5m"
  }
}
```

##### Talos Upgrades and Configuration Changes
Cluster Autoscaler does not support upgrading nodes or changing their configuration, as its primary purpose is to manage short-lived nodes that handle load peaks. If you require long-lived autoscaled nodes, you can upgrade them manually using `talosctl` or use this Terraform module, which supports discovery of autoscaled nodes and manages their upgrades and configuration changes.

To enable this feature, add the following to your configuration:
```hcl
cluster_autoscaler_discovery_enabled = true
```

Please note that errors may occur if a node pool has been scaled down recently, as Talos caches absent nodes for up to [30 minutes](https://www.talos.dev/latest/introduction/troubleshooting/#removed-members-are-still-present). You can pause automatic scaling by stopping the Cluster Autoscaler pods:
```sh
kubectl -n kube-system scale deployment cluster-autoscaler-hetzner-cluster-autoscaler --replicas=0
```

</details>


<!-- Components -->
<details>
<summary><b>Components</b></summary>

The module installs a curated set of Kubernetes components through Talos manifests and reconciles them during the normal module lifecycle.

#### Core Components

| Component                                | Variable                 | Default |
| ---------------------------------------- | ------------------------ | ------- |
| Cilium Container Network Interface (CNI) | `cilium_enabled`         | `true`  |
| Hcloud Cloud Controller Manager (CCM)    | `hcloud_ccm_enabled`     | `true`  |
| Hcloud Container Storage Interface (CSI) | `hcloud_csi_enabled`     | `true`  |
| Metrics Server                           | `metrics_server_enabled` | `true`  |
| Talos Backup                             | `talos_backup_enabled`   | `true`  |
| Talos Cloud Controller Manager (CCM)     | `talos_ccm_enabled`      | `true`  |


#### Optional Components

| Component                    | Variable                               | Default |
| ---------------------------- | -------------------------------------- | ------- |
| Cert Manager                 | `cert_manager_enabled`                 | `false` |
| Cert Manager Hetzner Webhook | `cert_manager_webhook_hetzner_enabled` | `false` |
| Cilium Gateway API           | `cilium_gateway_api_enabled`           | `false` |
| Cluster Autoscaler           | `cluster_autoscaler_enabled`           | `false` |
| Longhorn                     | `longhorn_enabled`                     | `false` |


#### Custom Resource Definitions

| Component                | Variable                           | Default |
| ------------------------ | ---------------------------------- | ------- |
| Gateway API CRDs         | `gateway_api_crds_enabled`         | `true`  |
| Prometheus Operator CRDs | `prometheus_operator_crds_enabled` | `true`  |


#### Additional Manifests

Extra manifests can be added alongside the built-in components:

```hcl
talos_extra_remote_manifests = [
  "https://example.com/extra-remote-manifest.yaml"
]

talos_extra_inline_manifests = [
  {
    name = "test-manifest"
    contents = <<-EOF
      ---
      apiVersion: v1
      kind: Secret
      metadata:
        name: test-secret
      data:
        secret: dGVzdA==
    EOF
  }
]
```

</details>


<!-- Cilium Advanced Configuration -->
<details>
<summary><b>Cilium Advanced Configuration</b></summary>

#### Cilium CIDR Policy Match Mode

By default, when using K8s NetworkPolicies CIDR-based selectors in Cilium do not match in-cluster entities (pods or nodes). This is however required when using NetworkPolicies that control traffic to the kube-apiserver pods as these use the Talos node IPs in our setup.
Cilium's policy engine can be directed to select nodes by CIDR / ipBlock. This requires you to add the following to your configuration:

```hcl
cilium_policy_cidr_match_mode = "nodes"
```

It is safe to toggle this option on a running cluster, and toggling the option affects neither upgrades nor downgrades
More information can be found in [the Cilium docs.](https://docs.cilium.io/en/stable/security/policy/language/#selecting-nodes-with-cidr-ipblock)

#### Cilium Transparent Encryption

This module enables [Cilium Transparent Encryption](https://cilium.io/use-cases/transparent-encryption/) feature by default.

All pod network traffic is encrypted using WireGuard (Default) or  protocols, includes automatic key rotation and efficient in-kernel encryption, covering all traffic types.

💡 Although WireGuard is the default option, Hetzner Cloud VMs supports AES-NI instruction set, making IPSec encryption more CPU-efficient compared to WireGuard. Consider enabling IPSec for CPU savings through hardware acceleration.

IPSec mode supports RFC4106 AES-GCM encryption with 128, 192 and 256 bits key sizes.


**⚠️ IPSec encryption has the following limitations:**

- No transparent encryption when chaining Cilium with other CNI plugins
- Host Policies not supported with IPSec
- Incompatible with BPF Host Routing (automatically disabled on switch)
- IPv6-only clusters not supported
- Maximum 65,535 nodes per cluster/clustermesh
- Single CPU core limitation per IPSec tunnel may affect high-throughput scenarios

*Source: [Cilium Documentation](https://docs.cilium.io/en/stable/security/network/encryption-ipsec/#limitations)*

Example `kubernetes.tf` configuration:

```hcl
cilium_encryption_enabled = true                # Default true
cilium_encryption_type    = "wireguard"         # wireguard (Default) | ipsec
cilium_ipsec_algorithm    = "rfc4106(gcm(aes))" # IPSec AES key algorithm (Default rfc4106(gcm(aes)))
cilium_ipsec_key_size     = 256                 # IPSec AES key size (Default 256)
cilium_ipsec_key_id       = 1                   # IPSec key ID (Default 1)
```

##### IPSec Key Rotation

Keys automatically rotate when `cilium_ipsec_key_id` is incremented (1-15 range, resets to 1 after 15).

</details>

<!-- Egress Gateway -->
<details>
<summary><b>Egress Gateway</b></summary>

Cilium offers an Egress Gateway to ensure network compatibility with legacy systems and firewalls requiring fixed IPs. The use of Cilium Egress Gateway does not provide high availability and increases latency due to extra network hops and tunneling. Consider this configuration only as a last resort.

Example `kubernetes.tf` snippet:
```hcl
# Enable Cilium Egress Gateway
cilium_egress_gateway_enabled = true

# Define worker nodepools including an egress-specific node pool
worker_nodepools = [
  # ... (other node pool configurations)
  {
    name     = "egress"
    type     = "cpx22"
    location = "nbg1"
    labels   = { "egress-node" = "true" }
    taints   = [ "egress-node=true:NoSchedule" ]
  }
]
```

Example Egress Gateway Policy:
```yml
apiVersion: cilium.io/v2
kind: CiliumEgressGatewayPolicy
metadata:
  name: sample-egress-policy
spec:
  selectors:
    - podSelector:
        matchLabels:
          io.kubernetes.pod.namespace: sample-namespace
          app: sample-app

  destinationCIDRs:
    - "0.0.0.0/0"

  egressGateway:
    nodeSelector:
      matchLabels:
        egress-node: "true"
```

Please visit the Cilium [documentation](https://docs.cilium.io/en/stable/network/egress-gateway) for more details.
</details>

<!-- Firewall Configuration -->
<details>
<summary><b>Firewall Configuration</b></summary>
By default, a firewall is configured that can be extended with custom rules. If no egress rules are configured, outbound traffic remains unrestricted. However, inbound traffic is always restricted to mitigate the risk of exposing Talos nodes to the public internet, which could pose a serious security vulnerability.

Each rule is defined with the following properties:
- `description`: A brief description of the rule.
- `direction`: The direction of traffic (`in` for inbound, `out` for outbound).
- `source_ips`: A list of source IP addresses for inbound rules.
- `destination_ips`: A list of destination IP addresses for outbound rules.
- `protocol`: The protocol used (valid options: `tcp`, `udp`, `icmp`, `gre`, `esp`).
- `port`: The port number (required for `tcp` and `udp` protocols, must not be specified for `icmp`, `gre`, and `esp`).

Example `kubernetes.tf` snippet:
```hcl
firewall_extra_rules = [
  {
    description = "Custom UDP Rule"
    direction   = "in"
    source_ips  = ["0.0.0.0/0", "::/0"]
    protocol    = "udp"
    port        = "12345"
  },
  {
    description = "Custom TCP Rule"
    direction   = "in"
    source_ips  = ["1.2.3.4", "1:2:3:4::"]
    protocol    = "tcp"
    port        = "8080-9000"
  },
  {
    description = "Allow ICMP"
    direction   = "in"
    source_ips  = ["0.0.0.0/0", "::/0"]
    protocol    = "icmp"
  }
]
```

For access to Talos and the Kubernetes API, please refer to the [Cluster Access](#public-cluster-access) configuration section.

</details>

<!-- Gateway API -->
<details>
<summary><b>Gateway API</b></summary>

Kubernetes Gateway API is the modern replacement for Kubernetes Ingress. It fixes many Ingress limitations by offering a richer, more consistent model for traffic management, and it's designed to support multiple [Gateway API implementations](https://gateway-api.sigs.k8s.io/implementations/#conformant) in parallel.

This module installs the Gateway API CRDs by default and deploys Cert Manager with Gateway API support enabled.

### Example with Cilium Gateway API and Cert Manager TLS Certificate

To use Cilium's Gateway API implementation, configure:
```hcl
cilium_gateway_api_enabled = true
```

If Cert Manager and Cilium weren't initially deployed/configured with Gateway API support enabled, you may need to restart their controllers to pick up the new configuration:
```shell
kubectl -n cert-manager rollout restart deployment
kubectl -n kube-system rollout restart deployment/cilium-operator
```

#### Create a Cert Manager `Issuer` (Let's Encrypt HTTP-01 via Gateway API)

`Issuer` configures Cert Manager to request TLS certificates from Let's Encrypt using the ACME `HTTP-01` challenge. The important part is the `gatewayHTTPRoute` solver: when Cert Manager needs to prove domain ownership, it will temporarily create/attach an HTTPRoute under the referenced `Gateway` and serve the `/.well-known/acme-challenge/...` response there.

Replace the placeholder email address, and note that `privateKeySecretRef` is the secret where Cert Manager stores your ACME account key (not the issued certificate).

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: letsencrypt-http01
  namespace: default
spec:
  acme:
    email: <user@example.com>
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-http01-key
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: cilium-gateway
                namespace: default
                kind: Gateway
```

#### Optional: Create a Cert Manager `ClusterIssuer` (Let's Encrypt DNS-01 via Hetzner DNS)

To request wildcard certificates or certificates that do not depend on public HTTP routing, enable the Hetzner DNS webhook:

```hcl
cert_manager_enabled                 = true
cert_manager_webhook_hetzner_enabled = true
```

Your DNS zone must be managed by Hetzner DNS. Create a Secret containing a Hetzner API token with permission to create and remove DNS records. For `ClusterIssuer` resources, place the Secret in the cert-manager cluster resource namespace, which defaults to `cert-manager`.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: hetzner
  namespace: cert-manager
stringData:
  token: <hetzner-dns-token>
```

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-dns01
spec:
  acme:
    email: <user@example.com>
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-dns01-key
    solvers:
      - dns01:
          webhook:
            groupName: acme.hetzner.com
            solverName: hetzner
            config:
              tokenSecretKeyRef:
                name: hetzner
                key: token
```

When using this `ClusterIssuer` with the Gateway shim, replace `cert-manager.io/issuer: letsencrypt-http01` with `cert-manager.io/cluster-issuer: letsencrypt-dns01`.

#### Create the `Gateway` (Cilium GatewayClass + Hetzner LB + Cert Manager integration)

A `Gateway` defines the external entry point for traffic. With `gatewayClassName: cilium`, the resource is reconciled by the Cilium Gateway controller. The `infrastructure.annotations` are passed through as Hetzner-specific load balancer settings (interpreted by the Hetzner Cloud Controller Manager) to control how the Hetzner Cloud LB is created and configured. See: [Load Balancer Annotations](https://github.com/hetznercloud/hcloud-cloud-controller-manager/blob/main/docs/reference/load_balancer_annotations.md)

The `cert-manager.io/issuer: letsencrypt-http01` annotation is used by Cert Manager's Gateway shim so it knows which Issuer to use when populating the TLS secret referenced by the listener.

`tls.certificateRefs` points at the Kubernetes Secret that will contain the issued certificate and private key (`example-com-tls`). Cert Manager will keep that secret up to date, and the Gateway will use it to terminate TLS.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: cilium-gateway
  namespace: default
  annotations:
    cert-manager.io/issuer: letsencrypt-http01
spec:
  gatewayClassName: cilium
  infrastructure:
    annotations:
      load-balancer.hetzner.cloud/name: "cilium-gateway-nbg1"
      load-balancer.hetzner.cloud/location: "nbg1"
      load-balancer.hetzner.cloud/uses-proxyprotocol: "true"
  listeners:
    - name: https
      hostname: example.com
      port: 443
      protocol: HTTPS
      allowedRoutes:
        namespaces:
          from: All
      tls:
        mode: Terminate
        certificateRefs:
          - name: example-com-tls
            kind: Secret
            group: ""
    - name: http
      hostname: example.com
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: All
```

#### Create an `HTTPRoute` (bind hostname + route traffic to your service)

Finally, the `HTTPRoute` attaches to the Gateway and defines routing rules for `example.com`. In this example it forwards all matching requests to a Kubernetes Service called `example-service` on port `8080`.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: example-app
  namespace: default
spec:
  hostnames:
    - example.com
  parentRefs:
    - name: cilium-gateway
      namespace: default
  rules:
    - backendRefs:
        - name: example-service
          port: 8080
```

</details>

<!-- Hcloud CSI -->
<details>
<summary><b>Hcloud CSI</b></summary>

The Hetzner Cloud Container Storage Interface (CSI) driver can be flexibly configured through the `hcloud_csi_storage_classes` variable. You can define multiple storage classes for your cluster:

* **name:** The name of the StorageClass (string, required).
* **encrypted:** Enable LUKS encryption for volumes (bool, required).
* **defaultStorageClass:** Set this class as the default (optional, bool, defaults to `false`).
* **reclaimPolicy:** The Kubernetes reclaim policy (`Delete` or `Retain`, optional, defaults to `Delete`).
* **extraParameters:** Additional parameters for the StorageClass (optional map).

**Example:**

```hcl
hcloud_csi_storage_classes = [
  {
    name                = "hcloud-volumes"
    encrypted           = false
    defaultStorageClass = true
  },
  {
    name                = "hcloud-volumes-encrypted-xfs"
    encrypted           = true
    reclaimPolicy       = "Retain"
    extraParameters     = {
      "csi.storage.k8s.io/fstype" = "xfs"
      "fsFormatOption"            = "-i nrext64=1"
    }
  }
]
```

**Other settings:**

* **hcloud\_csi\_encryption\_passphrase:**
  Optionally provide a custom encryption passphrase for LUKS-encrypted storage classes.

  ```hcl
  hcloud_csi_encryption_passphrase = "<secret-passphrase>"
  ```

For encrypted volumes, this module disables both dm-crypt read and write workqueues by default using the `encryption-disable-read-workqueue` and `encryption-disable-write-workqueue` keys in `hcloud-csi-secret`. Encryption CPU time for writes is charged to the workload's cgroup and counts toward its CPU limit, if set.

**Storage Class Immutability:**
StorageClasses created by the Hcloud CSI driver are immutable. To change parameters after creation, you must either edit the StorageClass directly with `kubectl`, or delete it from both Terraform state and Kubernetes, then let this module recreate it.

For more details, see the [HCloud CSI Driver documentation](https://github.com/hetznercloud/csi-driver/tree/main/docs/kubernetes).

</details>


<!-- IPv6 Pod Networking -->
<details>
<summary><b>IPv6 Pod Networking</b></summary>

**⚠️ Experimental:** IPv6 Pod networking is opt-in. [Hetzner Private Networks](https://docs.hetzner.com/networking/networks/faq/) currently support only IPv4. When you enable IPv6 Pod networking with the CIDRs below and leave the routing settings unchanged, Cilium carries IPv6 Pod traffic between nodes through its IPv4 VXLAN overlay, and the module disables the Hetzner Cloud CCM Route Controller. For Internet egress, [Cilium's IPv6 eBPF masquerading](https://docs.cilium.io/en/stable/network/concepts/masquerading/#e-bpf-based) translates each Pod's IPv6 source address to its node's public IPv6 address. This NAT feature is beta, so dual-stack Pod networking is not supported for production use by this module.

To try it on a new cluster, provide separate IPv6 Pod and Service CIDRs:

```hcl
network_pod_ipv6_cidr     = "fd42:6:175::/56"
network_service_ipv6_cidr = "fd42:6:176::/112"
```

Choose unique IPv6 CIDRs for your cluster. Kubernetes allocates a `/64` Pod CIDR per node from the Pod range. Cilium carries both IPv4 and IPv6 Pod traffic over its IPv4 VXLAN tunnel. Hetzner Cloud CCM still manages nodes and load balancers. IPv6 Internet egress uses each node's public IPv6 address, so keep `talos_public_ipv6_enabled = true`.

**⚠️ Existing clusters:** Enabling IPv6 Pod networking on an existing IPv4-only cluster requires additional migration steps and may disrupt Pod networking. Only do this if you know exactly what you are doing.

</details>


<!-- Longhorn -->
<details>
<summary><b>Longhorn</b></summary>

Longhorn is a lightweight, reliable, and easy-to-use distributed block storage system for Kubernetes.
It is fully independent from the Hetzner Cloud CSI driver.

You can enable Longhorn and configure it as the default StorageClass for your cluster via module variables:

* **Enable Longhorn:**
  Set `longhorn_enabled` to `true` to deploy Longhorn in your cluster.

* **Default StorageClass:**
  Set `longhorn_default_storage_class` to `true` if you want Longhorn to be the default StorageClass.

**Example:**

```hcl
longhorn_enabled               = true
longhorn_default_storage_class = true
```

**Migrating existing Longhorn disks from `/var/lib/longhorn` to `/var/mnt/longhorn`:**

Starting with module version 6, this module follows the [Longhorn guidance for Talos Linux v1.10 and later](https://longhorn.io/docs/1.13.0/advanced-resources/os-distro-specific/talos-linux-support/#from-talos-linux-v110x-onwards), which recommends `UserVolumeConfig` and `/var/mnt/longhorn` instead of the legacy `/var/lib/longhorn` data path. Existing disks are not migrated automatically, so version 6 keeps the legacy path available for a rolling migration. Clusters created with an earlier module version must complete this migration before upgrading to module version 7 or higher.

1. Back up your volumes, verify that all volumes and replicas are healthy, and ensure that other storage nodes have enough capacity for one node's replicas.
2. Upgrade to module version 6. It creates `/var/mnt/longhorn` and uses it for new Longhorn disks while keeping existing `/var/lib/longhorn` disks available.
3. Migrate each storage node separately:
   1. In the Longhorn UI, open **Node**.
   2. Select the node and choose **Edit Node and Disks** from the action menu.
   3. Find the disk with the `/var/lib/longhorn` path. Note any custom storage reservation or tags that must be retained.
   4. Set **Scheduling** to **Disable**, set **Eviction Requested** to `true`, and save.
   5. Wait until the disk shows `0` replicas and no backing images. Do not remove the disk before eviction finishes.
   6. Open **Edit Node and Disks** again, remove the `/var/lib/longhorn` disk, and save.
   7. Add a filesystem disk with the `/var/mnt/longhorn` path, restore any custom storage reservation or tags, enable scheduling, and save.
   8. Wait until the new disk is ready and all volumes are healthy before migrating the next node.

Do not enable scheduling on both paths of the same node at once. They share the node's `EPHEMERAL` filesystem, so Longhorn would count the same capacity twice. Complete the migration before upgrading to module version 7 or higher, which will remove the legacy `/var/lib/longhorn` mount.

For more information about Longhorn, see the [Longhorn documentation](https://longhorn.io/docs/).

</details>


<!-- Network Segmentation -->
<details>
<summary><b>Network Segmentation</b></summary>

By default, this module calculates optimal subnets based on the provided network CIDR (`network_ipv4_cidr`). The network is segmented automatically as follows:

- **1st Quarter**: Reserved for other uses such as classic VMs.
- **2nd Quarter**:
  - **1st Half**: Allocated for Node Subnets (`network_node_ipv4_cidr`)
  - **2nd Half**: Allocated for Service IPs (`network_service_ipv4_cidr`)
- **3rd and 4th Quarters**:
  - **Full Span**: Allocated for Pod Subnets (`network_pod_ipv4_cidr`)

Each Kubernetes node requires a `/24` subnet within `network_pod_ipv4_cidr`. To support this configuration, the optimal node subnet size (`network_node_ipv4_subnet_mask_size`) is calculated using the formula:<br>
32 - (24 - subnet_mask_size(`network_pod_ipv4_cidr`)).

With the default `10.0.0.0/16` network CIDR (`network_ipv4_cidr`), the following values are calculated:
- **Node Subnet Size**: `/25` (Max. 128 Nodes per Subnet)
- **Node Subnets**: `10.0.64.0/19` (Max. 64 Subnets, each with `/25`)
- **Service IPs**: `10.0.96.0/19` (Max. 8192 Services)
- **Pod Subnet Size**: `/24` (Max. 256 Pods per Node)
- **Pod Subnets**: `10.0.128.0/17` (Max. 128 Nodes, each with `/24`)

The shared worker subnet and the shared Cluster Autoscaler subnet are created by default. Worker and Cluster Autoscaler node pools use their shared subnets unless they pin a legacy node subnet with `subnet = "10.0.65.0/25"`. Treat pinned subnet values as immutable after the node pool has been created.

Please consider the following Hetzner Cloud limits:
- Up to **100 servers** can be attached to a network.
- Up to **100 routes** can be created per network.
- Up to **50 subnets** can be created per network.
- A project can have up to **50 placement groups**.

A `/16` Network CIDR is sufficient to fully utilize Hetzner Cloud's scaling capabilities. It supports:
- Up to 100 nodes, each with its own `/24` Pod subnet route.
- Configuration of up to 50 nodepools, each with at least one placement group.


Here is a table with more example calculations:
| Network CIDR    | Node Subnet Size | Node Subnets      | Service IPs         | Pod Subnets         |
| --------------- | ---------------- | ----------------- | ------------------- | ------------------- |
| **10.0.0.0/16** | /25 (128 IPs)    | 10.0.64.0/19 (64) | 10.0.96.0/19 (8192) | 10.0.128.0/17 (128) |
| **10.0.0.0/17** | /26 (64 IPs)     | 10.0.32.0/20 (64) | 10.0.48.0/20 (4096) | 10.0.64.0/18 (64)   |
| **10.0.0.0/18** | /27 (32 IPs)     | 10.0.16.0/21 (64) | 10.0.24.0/21 (2048) | 10.0.32.0/19 (32)   |
| **10.0.0.0/19** | /28 (16 IPs)     | 10.0.8.0/22  (64) | 10.0.12.0/22 (1024) | 10.0.16.0/20 (16)   |
| **10.0.0.0/20** | /29 (8 IPs)      | 10.0.4.0/23  (64) | 10.0.6.0/23 (512)   | 10.0.8.0/21 (8)     |
| **10.0.0.0/21** | /30 (4 IPs)      | 10.0.2.0/24  (64) | 10.0.3.0/24 (256)   | 10.0.4.0/22 (4)     |

</details>


<!-- Talos Backup -->
<details>
<summary><b>Talos Backup</b></summary>

This module natively supports Hcloud Object Storage. Below is an example of how to configure backups with [MinIO Client](https://github.com/minio/mc?tab=readme-ov-file#homebrew) (`mc`) and Hcloud Object Storage. While it's possible to create the bucket through the [Hcloud Console](https://console.hetzner.cloud), this method does not allow for the configuration of automatic retention policies.

Create an alias for the endpoint using the following command:
```sh
mc alias set <alias> \
  https://<location>.your-objectstorage.com \
  <access-key> <secret-key> \
  --api "s3v4" \
  --path "off"
```

Create a bucket with automatic retention policies to protect your backups:
```sh
mc mb --with-lock --region <location> <alias>/<bucket>
mc retention set GOVERNANCE 14d --default <alias>/<bucket>
```

Configure your `kubernetes.tf` file:
```hcl
talos_backup_s3_hcloud_url = "https://<bucket>.<location>.your-objectstorage.com"
talos_backup_s3_access_key = "<access-key>"
talos_backup_s3_secret_key = "<secret-key>"

# Optional: AGE X25519 Public Key for encryption
talos_backup_age_x25519_public_key = "<age-public-key>"

# Optional: Change schedule (cron syntax)
talos_backup_schedule = "0 * * * *"
```

For users of other object storage providers, configure `kubernetes.tf` as follows:
```hcl
talos_backup_s3_region   = "<region>"
talos_backup_s3_endpoint = "<endpoint>"
talos_backup_s3_bucket   = "<bucket>"
talos_backup_s3_prefix   = "<prefix>"

# Use path-style URLs (set true if required by your provider)
talos_backup_s3_path_style = true

# Access credentials
talos_backup_s3_access_key = "<access-key>"
talos_backup_s3_secret_key = "<secret-key>"

# Optional: AGE X25519 Public Key for encryption
talos_backup_age_x25519_public_key = "<age-public-key>"

# Optional: Change schedule (cron syntax)
talos_backup_schedule = "0 * * * *"
```

To recover from a snapshot, please refer to the Talos Disaster Recovery section in the [Documentation](https://www.talos.dev/latest/advanced/disaster-recovery/#recovery).
</details>

<!-- Talos Cloud Images -->
<details>
<summary><b>Talos Cloud Images</b></summary>

By default, the module builds missing AMD64 and ARM64 Talos snapshots with Packer and selects images whose labels exactly match the cluster name, Talos version, and schematic ID. Image building and selection can be configured independently for each architecture:

```hcl
talos_cloud_amd64_image_build_enabled = true
talos_cloud_amd64_image_selector      = "exact"

talos_cloud_arm64_image_build_enabled = true
talos_cloud_arm64_image_selector      = "exact"
```

The supported selector values are:

- `exact`: Selects an image matching the cluster name, Talos version, and schematic ID.
- `latest`: Selects the newest image matching only the cluster name and architecture.

Disabling an image builder is useful when matching snapshots are created outside this module. For example:

```hcl
talos_cloud_arm64_image_build_enabled = false
talos_cloud_arm64_image_selector      = "exact"
```

If no exactly matching snapshot exists, the lookup fails instead of silently selecting an older image.

To disable the ARM64 builder and explicitly select the newest existing cluster snapshot:

```hcl
talos_cloud_arm64_image_build_enabled = false
talos_cloud_arm64_image_selector      = "latest"
```

> ⚠️ **Warning:** The `latest` selector is strongly discouraged and unsupported. It ignores the configured Talos version and schematic ID, so new nodes may boot with incompatible Talos versions, system extensions, or kernel arguments. This can cause bootstrap failures, unavailable nodes, or cluster disruption. It is not an officially supported recovery or emergency mechanism. Use it entirely at your own risk.

</details>


<!-- Talos Discovery Service -->
<details>
<summary><b>Talos Discovery Service</b></summary>

Talos uses the public discovery service operated by Sidero Labs to discover cluster members, including when Kubernetes is unavailable. Nodes require outbound access to TCP port 443 to use it.

The service is enabled by default and can be disabled with:

```hcl
talos_discovery_service_enabled = false
```

For more details, refer to the [official Talos discovery guide](https://www.talos.dev/latest/talos-guides/discovery/).
</details>

<!-- Talos Tailscale -->
<details>
<summary><b>Talos Tailscale</b></summary>

The module can install and configure the [Talos Tailscale system extension](https://github.com/siderolabs/extensions/tree/main/network/tailscale) on every control plane, worker, Cluster Autoscaler, and bare metal node:

```hcl
talos_tailscale_enabled  = true
talos_tailscale_auth_key = var.tailscale_auth_key
```

The module leaves containerboot defaults unchanged: Tailscale does not accept tailnet DNS settings and reruns `tailscale up` on each start. Additional settings can be supplied as `KEY=VALUE` entries:

```hcl
talos_tailscale_environment = [
  "TS_EXTRA_ARGS=--advertise-tags=tag:kubernetes",
]
```

`TS_AUTH_ONCE=true` avoids repeat login when state persists, but later changes to `TS_EXTRA_ARGS` are not reapplied. Use it only if that trade-off is acceptable.

The module leaves Cilium device selection unchanged. In testing, Cilium auto-detected `tailscale0`, used an MTU of 1280, and allowed pods to reach other nodes over Tailscale. Restricting Cilium to `eth+` or excluding `tailscale0` raised the MTU to 1450 but blocked that pod-to-tailnet traffic. If the lower MTU causes bandwidth problems, evaluate `cilium_helm_values.devices` for your network and test the traffic your workloads need.

If you also use [the Tailscale Kubernetes Operator](https://tailscale.com/docs/kubernetes-operator/reference/compatibility) to expose Services or a Service CIDR while Cilium replaces kube-proxy, ensure socket load balancing is bypassed in pod namespaces. Set `cilium_socket_lb_host_namespace_only_enabled = true` unless Cilium Gateway API already enables this setting. The Talos node extension alone does not require it.

If `talos_schematic_id` is set, its custom schematic must already contain `siderolabs/tailscale`, because the module cannot modify a supplied schematic. The auth key is sensitive, but it is necessarily stored in Terraform state and the rendered Talos machine configuration.

</details>

<!-- Kubernetes RBAC -->
<details>
<summary><b>Kubernetes RBAC</b></summary>

This module allows you to create custom Kubernetes RBAC (Role-Based Access Control) roles and cluster roles that define specific permissions for users and groups. RBAC controls what actions users can perform on which Kubernetes resources.
These custom roles can be used independently or combined with OIDC group mappings to automatically assign permissions based on user group membership from your identity provider.

#### Example Configuration

##### Cluster Roles (`rbac_cluster_roles`)

```hcl
rbac_cluster_roles = [
  {
    name  = my-cluster-role                    # ClusterRole name
    rules = [
      {
        api_groups = [""]                      # Core API group (empty string for core resources)
        resources  = ["nodes"]                 # Cluster-wide resources this role can access
        verbs      = ["get", "list", "watch"]  # Actions allowed on these resources
      }
    ]
  }
]
```

##### Namespaced Roles (`rbac_roles`)

```hcl
rbac_roles = [
  {
    name      = "my-role"                      # Role name
    namespace = "target-namespace"             # Namespace where the role will be created
    rules = [
      {
        api_groups = [""]                      # Core API group (empty string for core resources)
        resources  = ["pods", "services"]      # Resources this role can access
        verbs      = ["get", "list", "watch"]  # Actions allowed on these resources
      }
    ]
  }
]
```

</details>

<!-- OIDC Cluster Authentication -->
<details>
<summary><b>OIDC Cluster Authentication</b></summary>

The Kubernetes API server supports OIDC (OpenID Connect) authentication, allowing integration with one or more external identity providers like Keycloak, Auth0, Authentik, Zitadel, etc.
When enabled, users can authenticate using their existing organizational credentials instead of managing separate Kubernetes certificates or tokens.

OIDC authentication works by validating JWT tokens issued by your identity provider, extracting user information and group memberships, and mapping them to Kubernetes RBAC roles.
Each issuer must be unique. Configure multiple clients from the same issuer as audiences of a single provider. The module automatically configures `MatchAny` when a provider has multiple audiences.

#### Example Configuration

```hcl
kube_api_oidc_providers = [
  {
    issuer_url     = "https://keycloak.example.com/realms/example"
    audiences      = ["kubectl", "headlamp"]
    username_claim = "preferred_username"
    groups_claim   = "groups"
    groups_prefix  = "oidc:"

    group_mappings = [
      {
        group         = "cluster-admins-group"
        cluster_roles = ["cluster-admin"]
      },
      {
        group         = "developers-group"
        cluster_roles = ["view"]
        roles = [
          {
            name      = "developer-role"
            namespace = "development"
          }
        ]
      }
    ]
  }
]
```

#### Client Configuration with kubelogin

Once OIDC is configured in your cluster, you'll need to configure your local kubectl to authenticate using OIDC tokens. This requires the [kubelogin](https://github.com/int128/kubelogin) plugin.

##### Install kubelogin

```bash
# Homebrew (macOS and Linux)
brew install kubelogin

# Krew (macOS, Linux, Windows and ARM)
kubectl krew install oidc-login

# Chocolatey (Windows)
choco install kubelogin
```

#### Test OIDC Authentication

First, verify that your OIDC provider is returning proper JWT tokens. Replace the placeholder values with your actual OIDC configuration:

```bash
kubectl oidc-login setup \
  --oidc-issuer-url=https://your-oidc-provider.com \
  --oidc-client-id=your-client-id \
  --oidc-client-secret=your-client-secret \
  --oidc-extra-scope=openid,email,profile             # Add or change the scopes according to your IDP
```

This will open your browser for authentication. After successful login, you should see a JWT token in your terminal that looks like:

```json
{
  "aud": "your-client-id",
  "email": "user@example.com",
  "email_verified": true,
  "exp": 1749867571,
  "groups": [
    "developers",
    "kubernetes-users"
  ],
  "iat": 1749863971,
  "iss": "https://your-oidc-provider.com",
  "nonce": "random-nonce-string",
  "sub": "user-unique-identifier"
}
```

Verify that:

- The `groups` array contains your expected groups
- The `email` field matches your user email
- `email_verified` is `true` (required by K8s)

#### Configure kubectl

Add a new user to your `~/.kube/config` file:

```yaml
users:
- name: oidc-user
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1beta1
      command: kubectl
      args:
        - oidc-login
        - get-token
        - --oidc-issuer-url=https://your-oidc-provider.com
        - --oidc-client-id=your-client-id
        - --oidc-client-secret=your-client-secret
        - --oidc-extra-scope=groups
        - --oidc-extra-scope=email
        - --oidc-extra-scope=name                           # Add or change the scopes according to your IDP
```

Update your context to use the new OIDC user:

```yaml
contexts:
- context:
    cluster: your-cluster
    namespace: default
    user: oidc-user          # Changed from certificate-based user
  name: oidc@your-cluster    # Updated context name
```

Now you can switch to the OIDC context and authenticate using your identity provider:

```bash
kubectl config use-context your-cluster-oidc
kubectl get pods  # This will trigger OIDC authentication
```

</details>

<!-- Trusted CA Certificates -->
<details>
<summary><b>Trusted CA Certificates</b></summary>

Talos allows adding additional trusted root CA certificates to the system. This is useful for private image registries, OIDC providers with internal CAs, or other enterprise services.

The `talos_certificates` variable supports several input formats for maximum flexibility:

#### Single Certificate (Inline)

```hcl
talos_certificates = {
  "my-custom-ca" = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
}
```

#### Multiple Certificates (List)

```hcl
talos_certificates = {
  "enterprise-ca" = [
    file("root.crt"),
    file("intermediate.crt")
  ]
}
```

#### Multi-Cert PEM Block (String)

```hcl
talos_certificates = {
  "legacy-ca" = <<-EOT
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
  EOT
}
```

</details>

<!-- Lifecycle -->
## ♻️ Lifecycle
This module manages the versions of Talos, Kubernetes, and all bundled [components](#-components) together. Each Hcloud K8s major version targets a defined Talos and Kubernetes minor version, while component versions are selected for compatibility with that Kubernetes release.

### 📌 Hcloud Kubernetes Versions
The table below lists the Talos and Kubernetes versions used by each Hcloud K8s version.

| Hcloud K8s | Talos Linux | Kubernetes |
| :--------: | :---------: | :--------: |
|  **(7)**   |   (1.15)    |    1.36    |
|   **6**    |    1.14     |    1.35    |
|   **5**    |    1.13     |    1.34    |
<!--
|   **4**    |    1.12     |    1.33    |
|   **3**    |    1.11     |    1.33    |
|   **2**    |     1.9     |    1.32    |
|   **1**    |     1.8     |    1.31    |
|   **0**    |     1.7     |    1.30    |
-->

Parenthesized versions are planned targets.

### ☑️ Kubernetes Compatibility Matrix
The table below lists the **minimum required versions** of each component to support the specified Kubernetes release.

| Kubernetes | Hcloud CCM  | Hcloud CSI  |  Longhorn   |    Cilium     | Cert Manager | Hetzner Webhook |
| :--------: | :---------: | :---------: | :---------: | :-----------: | :----------: | :-------------: |
|  **1.36**  | ≥&nbsp;1.31 | ≥&nbsp;2.21 | ≥&nbsp;1.12 |  ≥&nbsp;1.20  | ≥&nbsp;1.21  |   ≥&nbsp;0.8    |
|  **1.35**  | ≥&nbsp;1.30 | ≥&nbsp;2.19 | ≥&nbsp;1.11 | ≥&nbsp;1.19.2 | ≥&nbsp;1.19  |  ≥&nbsp;0.6.4   |
|  **1.34**  | ≥&nbsp;1.27 | ≥&nbsp;2.18 | ≥&nbsp;1.11 |  ≥&nbsp;1.19  | ≥&nbsp;1.19  |  ≥&nbsp;0.6.1   |

### ⬆️ Upgrade Policy
Any minor or major upgrade to **Talos** or **Kubernetes** results in a major version change for this module. Downgrades are generally neither supported nor tested.

Changing software versions manually is not recommended. Component versions are selected and tested for compatibility with the Kubernetes release shown above.

> [!IMPORTANT]
> - Do not combine major or minor module upgrades with infrastructure changes.
> - Upgrade to the latest minor release before upgrading to the next major version.
> - Verify that the cluster is healthy before and after upgrades.

<!--
- Talos/K8s: https://github.com/siderolabs/talos/blob/release-1.6/pkg/machinery/constants/constants.go
- HCCM: https://github.com/hetznercloud/hcloud-cloud-controller-manager/blob/main/docs/reference/version-policy.md
- HCSI: https://github.com/hetznercloud/csi-driver/blob/main/docs/kubernetes/versioning-policy.md
- Longhorn: https://longhorn.io/docs/1.10.0/best-practices/#kubernetes-version
- Cilium: https://github.com/cilium/cilium/blob/v1.19.2/Documentation/network/kubernetes/compatibility.rst
- Cert Manager: https://cert-manager.io/docs/releases/
- Cert Manager Webhook Hetzner: https://github.com/hetzner/cert-manager-webhook-hetzner/releases
- Autoscaler: https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/README.md#releases
-->


<!-- Roadmap -->
### 🧭 Roadmap
* [x] **Ingress NGINX [Retirement in March 2026](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)**<br>
  * [x] Add general support for Gateway API
  * [x] Integrate Cilium Gateway API
  * [x] Deprecate Ingress NGINX in v4
  * [x] Remove Ingress NGINX in v6
* [x] **Support for Hetzner [Dedicated Bare Metal Servers](https://www.hetzner.com/de/dedicated-rootserver/)**

<!-- Support this Project -->
## ❤️ Support this Project
If you'd like to support this project, please consider leaving a ⭐ on GitHub!<br>
<a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes">
  <img
    src="https://img.shields.io/github/stars/hcloud-k8s/terraform-hcloud-kubernetes"
    alt="Stars"
    width="105"
  />
</a>


<!-- <picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=hcloud-k8s/terraform-hcloud-kubernetes&type=date&theme=dark&legend=top-left" />
 <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=hcloud-k8s/terraform-hcloud-kubernetes&type=date&legend=top-left" />
 <img width="700" alt="Star History Chart" src="https://api.star-history.com/svg?repos=hcloud-k8s/terraform-hcloud-kubernetes&type=date&legend=top-left" />
</picture> -->

### 💖 Special Thanks to All Sponsors! 💖
<p align="center">
<!-- sponsors-highlighted --><!-- sponsors-highlighted -->
</p>
<p align="center">
<!-- sponsors --><a href="https://liberapay.com/devXY"><img src="https://seccdn.libravatar.org/avatar/b6dddcd2f3a8097b0f1e148d14ebd1c4?s=160&amp;d=404&amp;=1" width="80px" alt="devXY" /></a>&nbsp;&nbsp;<a href="https://github.com/paperclipinc"><img src="https://github.com/paperclipinc.png" width="80px" alt="Paperclip.inc" /></a>&nbsp;&nbsp;<a href="https://github.com/lukasgabriel"><img src="https://github.com/lukasgabriel.png" width="80px" alt="Lukas Gabriel" /></a>&nbsp;&nbsp;<a href="https://github.com/Dual-0"><img src="https://github.com/Dual-0.png" width="80px" alt="Oli Oeli" /></a>&nbsp;&nbsp;<!-- sponsors -->
</p>

Your sponsorship supports the ongoing development, improvement, and maintenance of this project 🙏
<br>

**Become a Sponsor:**
- <summary>
    <a href="https://github.com/sponsors/hcloud-k8s">
      <img align="center" alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/hcloud-k8s?label=GitHub%20Sponsors&logo=GitHub&color=%23fe8e86" />
    </a>
  </summary>
- <summary>
    <a href="https://liberapay.com/hcloud-k8s">
      <img align="center" alt="Liberapay Patrons" src="https://img.shields.io/liberapay/patrons/hcloud-k8s.svg?label=Liberapay%20Patrons&logo=liberapay" />
    </a>
  </summary>

<!-- Community -->
## 👋 Community
We welcome everyone to join the [Discussions](https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/discussions), report [Issues](https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/issues/new/choose), and help improve this project.

<!-- Contributing -->
### 🤝 Contributing

<a href="https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=hcloud-k8s/terraform-hcloud-kubernetes" />
</a>


Contributions are always welcome!

<!-- Project Meta -->
## 📎 Project Info
Hcloud Kubernetes is an independent, [open source](https://opensource.org/osd) project built for the Hetzner Community. Its goal is to make Kubernetes deployments as predictable, repeatable, and flexible as possible.

<div align="center">
  <img src="https://raw.githubusercontent.com/hcloud-k8s/terraform-hcloud-kubernetes/main/assets/images/supported-by-hetzner-red.png" alt="Supported by Hetzner" width="400" />
  <p>
    This project is supported by Hetzner through testing infrastructure ❤️
  </p>
</div>

<!-- License -->
### ⚖️ License

Distributed under the MIT License. See [LICENSE](https://github.com/hcloud-k8s/terraform-hcloud-kubernetes/blob/main/LICENSE) for more information.

<!-- Acknowledgments -->
### 💎 Acknowledgements

- [Talos Linux](https://www.talos.dev) for its impressively secure, immutable, and minimalistic Kubernetes distribution.
- [Hetzner Cloud](https://www.hetzner.com/cloud) for offering excellent cloud infrastructure with robust Kubernetes integrations.
