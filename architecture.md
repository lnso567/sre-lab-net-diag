# Lab 1：網路架構圖

## 整體拓樸

```
┌─────────────────────────────────────────────────────────┐
│                 kind cluster (kind-control-plane)        │
│                                                         │
│  ┌──────────┐    ┌─────────────────┐    ┌──────────┐   │
│  │  Pod-A   │    │    CoreDNS      │    │  Pod-B   │   │
│  │ client   │    │  10.96.0.10     │    │  nginx   │   │
│  │10.244.0.6│    │  (Service IP)   │    │10.244.0.5│   │
│  └────┬─────┘    └────────┬────────┘    └────┬─────┘   │
│       │                  │                   │         │
│       │    ① DNS Query  │                   │         │
│       ├─────────────────►│                   │         │
│       │                  │                   │         │
│       │     ② 回傳 IP    │                   │         │
│       │◄─────────────────┤                   │         │
│       │                  │                   │         │
│       │     ③ HTTP GET to 10.96.83.222       │         │
│       ├──────────────────────────────────────►│         │
│       │        (iptables DNAT 轉發)           │         │
│       │                  │                   │         │
│       │     ④ Response                        │         │
│       │◄──────────────────────────────────────┤         │
│       │                  │                   │         │
│  ┌────┴─────┐    ┌──────┴───────┐    ┌──────┴─────┐   │
│  │  iptables│◄──►│  conntrack   │◄──►│  iptables  │   │
│  │  NAT 表  │    │  連線追蹤     │    │  Filter 表 │   │
│  └──────────┘    └──────────────┘    └────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## iptables 規則流向

```
封包進入 Node
    │
    ▼
PREROUTING (nat)
    │
    ▼
KUBE-SERVICES (nat) ← 比對 ClusterIP
    │
    ├── 命中 10.96.83.222:80
    │       │
    │       ▼
    │   KUBE-SVC-2CMXP7... (nat)
    │       │
    │       ├── KUBE-MARK-MASQ (非 Pod 網段才 SNAT)
    │       │
    │       └── KUBE-SEP-4IEO... (DNAT → 10.244.0.5:80) ← 你手動刪掉的規則
    │
    ▼
FORWARD (filter)
    │
    ▼
POSTROUTING (nat) ← SNAT（如果需要）
    │
    ▼
Pod-B (10.244.0.5:80)
```

## 故障點標記

| # | 故障點 | 故障注入方式 | 觀察現象 | 排查指令 |
|:-:|:-------|:------------|:---------|:---------|
| ① | CoreDNS | `scale --replicas=0` | `wget: bad address 'nginx'` | `kubectl exec client -- nslookup nginx` |
| ② | iptables DNAT | `iptables -D KUBE-SVC-xxx 2` | `wget: timeout` | `iptables -t nat -L KUBE-SVC-xxx` |
| ③ | kube-proxy 自癒 | 等待 30-60 秒 | 自動恢復 | `kubectl logs -n kube-system kube-proxy-xxx` |
