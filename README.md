# SRE Lab：微服務網路阻斷深度排查

A hands-on Kubernetes networking deep-dive lab that traces the full path from Pod A to Pod B — through DNS, ClusterIP, iptables DNAT, and conntrack.

## 技術棧

- **Kubernetes** (kind) — 本地叢集
- **CoreDNS** — 服務發現與 DNS 解析
- **iptables / netfilter** — K8s Service 底層實現
- **conntrack** — 連線追蹤
- **tcpdump / dig / wget** — 排查工具

## 打通鏈

```
Pod-A (client)
    │
    ├── DNS Query → CoreDNS (10.96.0.10)
    │                    │
    │                    └── 解析 nginx → 10.96.83.222
    │
    ├── HTTP Request → ClusterIP (10.96.83.222:80)
    │                       │
    │                       ├── iptables DNAT
    │                       │       │
    │                       │       └── 10.244.0.5:80 (Pod-B nginx)
    │                       │
    │                       └── conntrack 追蹤連線狀態
    │
    └── Response 原路返回
```

## 故障場景

### 場景 1：DNS 解析中斷
- **故障注入**：將 CoreDNS replica 降為 0
- **排查工具**：`dig`、`nslookup`、檢查 `/etc/resolv.conf`
- **修復**：恢復 CoreDNS replica

### 場景 2：iptables DNAT 規則遺失
- **故障注入**：手動刪除 KUBE-SVC 子鏈的 DNAT 規則
- **排查工具**：`iptables -t nat -L`、`kubectl exec` 直接打 ClusterIP
- **自癒觀察**：kube-proxy Control Loop 自動重建規則

## 快速啟動

```bash
# 1. 建立叢集
kind create cluster

# 2. 部署服務
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --target-port=80
kubectl run client --image=busybox -- sleep infinity

# 3. 驗證
kubectl exec client -- wget -q -O - http://nginx
```

## 我學到的東西

1. ClusterIP 不是一個真實的 IP 地址，而是 iptables 的 DNAT 規則組合
2. 當 Service 名稱不通時，第一步不是懷疑網路，而是確認 DNS 是否活著
3. 用 IP 直接打 Service（繞過 DNS）是故障隔離最簡單的手段
4. kube-proxy 的 Control Loop 會自動修復錯誤的 iptables 規則
5. 在 kind 叢集中，進到 container 內部看到的 iptables 規則與真實叢集一模一樣

## 目錄結構

```
sre-lab-net-diag/
├── README.md
├── manifests/
│   ├── deployment.yaml
│   └── service.yaml
└── architecture.md
```

## 環境需求

- Docker Desktop (WSL2 integration)
- kind v0.24+
- kubectl
