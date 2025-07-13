# Components:


| Hostname  | IP | 
| ------------- | ------------- |
| lab-k-ctrlp-01  | 10.1.8.20/24  |
| lab-k-ctrlp-02  | 10.1.8.21/24  |
| lab-k-ctrlp-03  | 10.1.8.22/24  |

# Config:

## Prepare OS

```
# --- cgroups & bridge settings
cat >/etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay br_netfilter
cat >/etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
```