# kubeadm-ha-lb-ansible

Ansible playbooks to deploy an external HAProxy load balancer for a
kubeadm-based Kubernetes HA control plane.

Provides a single stable API endpoint (LB IP:port) that forwards traffic
to multiple control-plane nodes (`kube-apiserver :6443`). If one node
fails, traffic is automatically routed to the remaining healthy nodes.

![Architecture](proxy.png) 

## Features

-   External HAProxy load balancer for Kubernetes API
-   High Availability control-plane access (without keepalived/VIP)
-   Optional HAProxy statistics dashboard
-   Designed for kubeadm HA setups

## Usage

Deploy HAProxy on the LB node:

ansible-playbook -i inventory.ini playbooks/lb-haproxy.yml

Initialize the cluster using the LB endpoint:

kubeadm init --control-plane-endpoint "`<LB_IP>`{=html}:7443"

Stats dashboard (optional):

http://`<LB_IP>`{=html}:9000/haproxy_stats

Minimal. Deterministic. Production-style.
![HAProxy stats](image1.jpg)

