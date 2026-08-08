<p align="center">
  <img src="./assets/readme/hero.svg" width="100%"
       alt="Single-Node k3s Cluster with kube-prometheus-stack: a Vagrantfile provisions an Ubuntu 26.04 VM, installs k3s, and deploys Prometheus, Grafana, and Alertmanager monitoring.">
</p>

# Single-Node k3s Cluster with kube-prometheus-stack

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-brightgreen.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Ubuntu-26.04-e95420.svg" alt="Ubuntu 26.04">
  <img src="https://img.shields.io/badge/k3s-single%20node-ff7b26.svg" alt="k3s single node">
</p>

Provision a single **Ubuntu 26.04 VM** with Vagrant + libvirt, install a single-node [k3s](https://k3s.io) cluster, and deploy full cluster monitoring — [Prometheus](https://prometheus.io), [Grafana](https://grafana.com), and [Alertmanager](https://github.com/prometheus/alertmanager) via the [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) Helm chart. One `vagrant up` away.

## Table of Contents

- [What you'll get](#what-youll-get)
- [Requirements](#requirements)
- [Setup](#setup)
- [Install k3s](#install-k3s)
- [Install Helm](#install-helm)
- [Deploy kube-prometheus-stack](#deploy-kube-prometheus-stack)
- [Access Grafana](#access-grafana)
- [Teardown](#teardown)
- [License](#license)

## What you'll get

After following the steps below you'll have a VM running a k3s cluster with the monitoring stack installed:

```bash
kube@k3s-single:~$ kubectl get pods -n monitoring
NAME                                                       READY   STATUS    RESTARTS   AGE
alertmanager-kps-kube-prometheus-stack-alertmanager-0      2/2     Running   0          92s
kps-grafana-<hash>-<hash>                                   3/3     Running   0          98s
kps-kube-prometheus-stack-operator-<hash>-<hash>            1/1     Running   0          98s
kps-kube-state-metrics-<hash>-<hash>                        1/1     Running   0          98s
kps-prometheus-node-exporter-<hash>                         1/1     Running   0          98s
prometheus-kps-kube-prometheus-stack-prometheus-0           2/2     Running   0          92s
```

*Sample outputs in this README are illustrative — pod suffixes and version numbers reflect the latest release at the time you run the steps.*

## Requirements

- [Vagrant](https://developer.hashicorp.com/vagrant/downloads) with the libvirt provider
- KVM/libvirt
- A public SSH key (default: `~/.ssh/id_ed25519.pub`)

## Setup

### 1. Customize the Vagrantfile

Open the Vagrantfile and change any of these values as needed. **The public key path must point to an existing key.**

```ruby
USERNAME = "kube"
PUBLIC_KEY_PATH = File.expand_path("~/.ssh/id_ed25519.pub")
HOSTNAME = "k3s-single"
IPADDR = "192.168.122.42"
```

### 2. Start the VM

```bash
vagrant up
```

This will:
- Launch an Ubuntu 26.04 VM
- Create a user (`kube`)
- Add your SSH key
- Grant passwordless sudo access

### 3. Connect to the VM

```bash
ssh -l kube 192.168.122.42
```

## Install k3s

On the VM, install k3s (single node):

```bash
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown kube: ~/.kube/config
export KUBECONFIG=~/.kube/config
```

Verify the node is ready:

```bash
kubectl get nodes
```

```bash
kube@k3s-single:~$ kubectl get no
NAME         STATUS   ROLES           AGE   VERSION
k3s-single   Ready    control-plane   74m   v1.36.3+k3s1
```

## Install Helm

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
helm version
```

The installer fetches the latest Helm 4 release.

## Deploy kube-prometheus-stack

### Add the chart repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### Create the monitoring namespace

```bash
kubectl create namespace monitoring
```

### Install the chart

```bash
helm install kps prometheus-community/kube-prometheus-stack -n monitoring
```

### Verify the pods are running

```bash
kubectl get pods -n monitoring
```

## Access Grafana

The Grafana admin password is randomly generated at install time. Retrieve it from the secret (as printed by the chart's install notes):

```bash
kubectl --namespace monitoring get secrets kps-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

Port-forward Grafana (from the VM):

```bash
export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=kps" -oname)
kubectl --namespace monitoring port-forward $POD_NAME 3000
```

To reach Grafana from your host machine instead, bind to all interfaces:

```bash
kubectl port-forward --address 0.0.0.0 -n monitoring svc/kps-grafana 3000:80
```

Then open http://192.168.122.42:3000

- Username: `admin`
- Password: the value from the secret above

> Wait for the Grafana pod to be fully Ready (e.g. `3/3`) before port-forwarding — connecting while it is still starting up fails with `error: unable to forward port because pod is not running` / `connection refused`.

## Teardown

### Remove the monitoring stack

```bash
helm uninstall kps -n monitoring
kubectl delete namespace monitoring
kubectl delete crd alertmanagerconfigs.monitoring.coreos.com
kubectl delete crd alertmanagers.monitoring.coreos.com
kubectl delete crd podmonitors.monitoring.coreos.com
kubectl delete crd probes.monitoring.coreos.com
kubectl delete crd prometheusagents.monitoring.coreos.com
kubectl delete crd prometheuses.monitoring.coreos.com
kubectl delete crd prometheusrules.monitoring.coreos.com
kubectl delete crd scrapeconfigs.monitoring.coreos.com
kubectl delete crd servicemonitors.monitoring.coreos.com
kubectl delete crd thanosrulers.monitoring.coreos.com
```

### Uninstall k3s

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

### Destroy the VM

Log out of the SSH session, then:

```bash
vagrant destroy -f
```

## License

[MIT](LICENSE)
