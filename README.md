# Single Node k3s Cluster with kube-prometheus-stack

This repository provides a **Vagrantfile** to spin up a single **Ubuntu 26.04 VM**, provision a user with SSH key authentication, and guide you through installing a **k3s cluster** with monitoring via **kube-prometheus-stack** (Prometheus + Grafana + Alertmanager).

---

## Requirements
- [Vagrant](https://developer.hashicorp.com/vagrant/downloads)  
- KVM/Libvirt
- SSH public key to inject into the VM  

---

## Step 0: Customize the Vagrantfile

Open up the Vagrantfile in your favorite editor and replace any of these values if needed. 

!! Be sure that the Public Key path points to a valid path !!

```bash
USERNAME = "kube"
PUBLIC_KEY_PATH = File.expand_path("~/.ssh/id_ed25519.pub")
HOSTNAME = "k3s-single"
IPADDR = "192.168.122.42"
```

## Step 1: Start the VM
Clone this repository and run:

```bash
vagrant up
```

This will:
* Launch an Ubuntu 26.04 VM
* Create a user (kube)
* Add your SSH key
* Grant password-less sudo access

To SSH into the VM:

```shell
ssh -l kube 192.168.122.42
```

## Step 2: Install k3s
On the VM, install k3s (single-node):

```bash
curl -sfL https://get.k3s.io | sh -
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown kube: ~/.kube/config
export KUBECONFIG=~/.kube/config
```

Verify that the node is up

```bash
kubectl get nodes
```

It should give an output similar to this

```bash
kube@k3s-single:~$ kubectl get nodes
NAME         STATUS   ROLES                  AGE   VERSION
k3s-single   Ready    control-plane,master   35s   v1.36.3+k3s1
kube@k3s-single:~$ 
```

## Step 3: Install helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

It should give an output similar to this

```bash
kube@k3s-single:~$ curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 11913  100 11913    0     0  76590      0 --:--:-- --:--:-- --:--:-- 76858
Downloading https://get.helm.sh/helm-v4.2.3-linux-amd64.tar.gz
Verifying checksum... Done.
Preparing to install helm into /usr/local/bin
helm installed into /usr/local/bin/helm
kube@k3s-single:~$ helm version
version.BuildInfo{Version:"v4.2.3", GitCommit:"43e8b7f", GitTreeState:"clean", GoVersion:"go1.24.6"}
kube@k3s-single:~$ 
```

## Step 4: Install kube-prometheus-stack

### Add the helm repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### Create the monitoring namespace

```bash
kubectl create namespace monitoring
```

### Install the helm chart

```bash
helm install kps prometheus-community/kube-prometheus-stack -n monitoring
```

### Verify that the pods are running

```bash
kubectl get pods -n monitoring
```

It should give an output similar to this

```bash
kube@k3s-single:~$ kubectl get pods -n monitoring
NAME                                                    READY   STATUS    RESTARTS   AGE
alertmanager-kps-kube-prometheus-stack-alertmanager-0   2/2     Running   0          92s
kps-grafana-b456ddcf7-2nx8g                             3/3     Running   0          98s
kps-kube-prometheus-stack-operator-56d87dbbdf-s2q7c     1/1     Running   0          98s
kps-kube-state-metrics-6ff8469dcf-t5qq6                 1/1     Running   0          98s
kps-prometheus-node-exporter-chszk                      1/1     Running   0          98s
prometheus-kps-kube-prometheus-stack-prometheus-0       2/2     Running   0          92s
kube@k3s-single:~$ 
```

## Step 5: Access Grafana

Get the Grafana Admin password
Note: Since kube-prometheus-stack v79, the admin password is randomly generated at install time (no longer the default "prom-operator").

```bash
kubectl get secret --namespace monitoring kps-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

Port-forward the Grafana service
```bash
kubectl port-forward --address 0.0.0.0 -n monitoring svc/kps-grafana 3000:80
```

Then open http://192.168.122.42:3000
* Username: admin
* Password: From the secret above

```bash
```

## Uninstalling

You can just run `vagrant destroy -f` outside the virtual machine to destroy the entire virtual machine and k3s setup, but if you want to only remove kube-prometheus-stack you can use the following commands.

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

Now we are back to the state we were in before we installed the kube-prometheus-stack

```bash
kube@k3s-single:~$ kubectl get nodes -owide
NAME         STATUS   ROLES                  AGE   VERSION        INTERNAL-IP      EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
k3s-single   Ready    control-plane,master   12m   v1.36.3+k3s1   192.168.121.23   <none>        Ubuntu 26.04 LTS   6.8.0-71-generic   containerd://2.0.5-k3s2
kube@k3s-single:~$

kube@k3s-single:~$ kubectl get pods -owide --all-namespaces
NAMESPACE     NAME                                      READY   STATUS      RESTARTS   AGE   IP          NODE         NOMINATED NODE   READINESS GATES
kube-system   coredns-64fd4b4794-wv9hd                  1/1     Running     0          13m   10.42.0.5   k3s-single   <none>           <none>
kube-system   helm-install-traefik-crd-2lvfc            0/1     Completed   0          13m   10.42.0.2   k3s-single   <none>           <none>
kube-system   helm-install-traefik-kvhjj                0/1     Completed   2          13m   10.42.0.3   k3s-single   <none>           <none>
kube-system   local-path-provisioner-774c6665dc-cvgsr   1/1     Running     0          13m   10.42.0.4   k3s-single   <none>           <none>
kube-system   metrics-server-7bfffcd44-6zzp7            1/1     Running     0          13m   10.42.0.6   k3s-single   <none>           <none>
kube-system   svclb-traefik-2b77385f-mxtsx              2/2     Running     0          12m   10.42.0.7   k3s-single   <none>           <none>
kube-system   traefik-c98fdf6fb-fgphp                   1/1     Running     0          12m   10.42.0.8   k3s-single   <none>           <none>
kube@k3s-single:~$ 
```

If you want to uninstall k3s, run the following command

```bash
sudo /usr/local/bin/k3s-uninstall.sh
```

And to get rid of the entire virtual machine, log out of the ssh-session and run `vagrant destroy -f`

```bash
$ vagrant destroy -f
[fog][WARNING] Unrecognized arguments: libvirt_ip_command
==> k3s-single: Removing domain...
==> k3s-single: Deleting the machine folder
$
```