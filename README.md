# 🚀 Kubernetes Monitoring Using Prometheus & Grafana

This repository will help you quickly set up **Prometheus and Grafana on AWS EC2** using Docker, Kind, Kubernetes and Helm. Follow the step-by-step instructions to deploy your monitoring stack and visualize Kubernetes metrics with Grafana dashboards.

## 📌 Project Overview

This project demonstrates how to set up a Kubernetes monitoring environment on AWS EC2 using Docker, Kind, Helm, Prometheus and Grafana.

Prometheus collects Kubernetes metrics, while Grafana visualizes CPU usage, memory utilization, pod health and other cluster metrics.

## ⚙️ Implementation Steps

### 1. Launch EC2 Instance
- AMI: Ubuntu Server
- Instance Type: `t3.medium`
- Storage: `30 GiB`
- Allow SSH (Port 22).

**💡 Don't have an AWS account? You can also use an AWS EC2 instance through KodeKloud's free playground to practice this setup.** 🚀

### 2. Clone Repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL](https://github.com/nitikarawat82/QuickPrometheus-Grafana)
```

### 3. Install Dependencies

```bash
chmod +x install.sh
./install.sh
```

### 4. Configure Docker Permissions

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

### 5. Create Kind Cluster

```bash
kind create cluster --config cluster.yaml
kubectl get nodes
```

### 6. Create Monitoring Namespace

```bash
kubectl create namespace monitoring
```

### 7. Install Helm

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### 8. Add Prometheus Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 9. Install Prometheus and Grafana

```bash
helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring
```

Check pods:

```bash
kubectl get pods -n monitoring
```

### 10. Access Prometheus

```bash
kubectl port-forward --address 0.0.0.0 -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```

Access: `http://EC2-PUBLIC-IP:9090`

### 11. Access Grafana

Open another terminal:

```bash
kubectl port-forward --address 0.0.0.0 -n monitoring svc/prometheus-grafana 3000:80
```

Access: `http://EC2-PUBLIC-IP:3000`

**Grafana Credentials:**

Username:

```text
admin
```

Get password:

```bash
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode
```

### 12. Configure Grafana Dashboards

Navigate to:

**Dashboards → Kubernetes → Kubernetes / Compute Resources**

Monitor:
- CPU Usage
- CPU Throttling
- Memory Usage
- Pod Restarts
- Namespace Resource Utilization

## 📊 Useful PromQL Queries

**CPU Usage:**
```promql
container_cpu_usage_seconds_total
```

**Node CPU Usage:**
```promql
rate(node_cpu_seconds_total{mode!="idle"}[5m])
```

**Pod CPU Usage:**
```promql
rate(container_cpu_usage_seconds_total{image!=""}[5m])
```

**Node Memory Used:**
```promql
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
```

## 🔐 Security Notes

- Allow SSH (22), Prometheus (9090) and Grafana (3000) only from your IP if accessing them directly.
- Prefer SSH tunnelling instead of exposing monitoring dashboards publicly.
- Never share your EC2 private key or Grafana password.

## 🎯 Project Outcome

Successfully deployed a Kubernetes monitoring stack using Prometheus and Grafana on AWS EC2.

📖 **For detailed step-by-step instructions, check out my [Hashnode Blog](https://techwithnitika.hashnode.dev/quick-kubernetes-monitoring-setup-on-aws-ec2-using-kind-prometheus-grafana-and-helm).** 🚀

🚀 **Keep learning, keep building, and keep monitoring!** 📊🔥
