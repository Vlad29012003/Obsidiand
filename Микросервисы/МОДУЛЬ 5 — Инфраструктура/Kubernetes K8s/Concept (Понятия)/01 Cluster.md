> [!abstract] 🎯 Цель темы  
> Понять **Kubernetes Cluster** не как «несколько серверов с Kubernetes», а как распределённую систему, состоящую из **Control Plane и Worker Nodes**, которая постоянно поддерживает **Desired State** приложения.
> 
> К концу темы я должен понимать:
> 
> - что такое Kubernetes Cluster;
> - чем Cluster отличается от Server, Node, Pod и Container;
> - из чего состоит Control Plane;
> - из чего состоит Worker Node;
> - как компоненты взаимодействуют между собой;
> - что происходит после `kubectl apply`;
> - как Pod появляется на конкретной Node;
> - что такое Desired State и Reconciliation;
> - что происходит при падении Pod / Node / Control Plane;
> - как выглядит Production Cluster;
> - как объяснить Cluster на собеседовании.

**Tags:** `#kubernetes` `#cluster` `#architecture` `#devops` `#infrastructure` `#internals` `#middle` `#interview`

---

# 🧭 01 — Что такое Kubernetes Cluster?

**Kubernetes Cluster** — это совокупность вычислительных машин, которыми Kubernetes управляет как единой системой.

Если очень просто:

> **Cluster = Control Plane + Nodes**

```
                         ☸️ Kubernetes Cluster
                                │
                 ┌──────────────┴──────────────┐
                 │                             │
                 ▼                             ▼
          🧠 Control Plane               ⚙️ Worker Nodes
                                                │
                                      ┌─────────┼─────────┐
                                      ▼         ▼         ▼
                                    Node 1    Node 2    Node 3
                                      │         │         │
                                     Pods      Pods      Pods
```

> [!tip] 🧠 Ментальная модель  
> Не думай о Kubernetes как об одном сервере.
> 
> Думай о нём как о **системе управления группой машин**, где Control Plane принимает решения, а Nodes выполняют их.

---

# 🔥 02 — Какую проблему решает Cluster?

Представим обычный сервер:

```
                     Server
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
             API     Worker    Redis
```

Если сервер умер:

```
                         💀 Server
                            │
                 ┌──────────┼──────────┐
                 ▼          ▼          ▼
                API       Worker      Redis
                 ❌         ❌          ❌
```

Можно поставить несколько серверов:

```
Server 1
Server 2
Server 3
```

Но появляются вопросы:

- где запускать приложение?
- что делать, если сервер упал?
- кто обнаружит отказ?
- кто создаст новый Pod?
- как распределить нагрузку?
- как масштабировать приложение?
- как выполнить rolling update?

Kubernetes Cluster решает эту задачу.

```
                    Kubernetes
                         │
          ┌──────────────┼──────────────┐
          │              │              │
       Scheduling      Scaling       Recovery
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  Desired State
```

---

# 🆚 03 — Cluster vs Docker

Docker отвечает примерно на вопрос:

> **«Как запустить контейнер?»**

Kubernetes отвечает:

> **«Как управлять приложениями, состоящими из множества контейнеров, распределённых по множеству машин?»**

```
🐳 Docker
│
└── Run Container
```

```
☸️ Kubernetes
│
├── Schedule Pods (Расписание Подов)
├── Run workloads  (Запускать рабочие нагрузки)
├── Maintain replicas (Поддерживать реплики)
├── Detect failures (Обнаруживать сбои)
├── Replace failed Pods (Заменить вышедшие из строя модули)
├── Scale applications (Масштабируемые приложения)
├── Perform rolling updates (Выполнять скользящие обновления)
├── Provide Service discovery (Обеспечить обнаружение сервисов)
└── Maintain Desired State  (Поддерживать желаемое состояние)
```

> [!important] ⚠️ Важно  
> Kubernetes **не равен Docker на нескольких серверах**.
> 
> Docker / container runtime отвечает за запуск контейнеров.
> 
> Kubernetes отвечает за **управление состоянием workloads и Cluster**.

---

# 🧩 04 — Главная архитектура

На верхнем уровне Cluster выглядит так:

```
                         ☸️ Kubernetes Cluster
                                │
               ┌────────────────┴────────────────┐
               │                                 │
               ▼                                 ▼
        🧠 Control Plane                   ⚙️ Worker Nodes
               │                                 │
      ┌────────┼────────┐              ┌─────────┼─────────┐
      │        │        │              │         │         │
      ▼        ▼        ▼              ▼         ▼         ▼
     API     etcd   Scheduler        Node 1    Node 2    Node 3
   Server              │               │         │         │
      │                │              Pods      Pods      Pods
      ▼                ▼
 Controllers       Scheduling
```

Главная идея:

```
Control Plane
      │
      │ decisions
      ▼
Worker Nodes
      │
      │ execution
      ▼
     Pods
```

> [!success] 🎯 Формула  
> **Control Plane → принимает решения**
> 
> **Worker Node → выполняет работу**

---

# 🧠 05 — Control Plane

Control Plane — управляющая часть Kubernetes Cluster.

```
                    🧠 Control Plane
                           │
            ┌──────────────┼──────────────┐
            │              │              │
            ▼              ▼              ▼
       API Server      Scheduler     Controller Manager
            │
            ▼
          etcd
```

Основные компоненты:

| Компонент                 | Основная задача                        |
| ------------------------- | -------------------------------------- |
| `kube-apiserver`          | API и центральная точка взаимодействия |
| `etcd`                    | Хранение Cluster State                 |
| `kube-scheduler`          | Выбор Node для Pod                     |
| `kube-controller-manager` | Reconciliation (Согласие)              |

---

# 🌐 06 — kube-apiserver

## Простыми словами

`kube-apiserver` — **главная точка входа в Kubernetes**.

```
                    kubectl
                       │
                       │ HTTPS
                       ▼
                ┌───────────────┐
                │ kube-apiserver│
                └───────────────┘
```

Практически все компоненты взаимодействуют через Kubernetes API.

```
kubectl ───────────────► API Server
Scheduler ─────────────► API Server
Controllers ───────────► API Server
kubelet ───────────────► API Server
```

> [!tip] 💡 Запомнить  
> `kubectl` **не управляет контейнерами напрямую**.
> 
> Он отправляет запросы в **API Server**.

### Если API Server недоступен

Уже запущенные workloads могут продолжить работать.

Но нарушается управление Cluster:

```
❌ kubectl operations
❌ Scheduling
❌ Controllers
❌ Reconciliation
❌ нормальное управление состоянием
```

---

# 🗄️ 07 — etcd

## Простыми словами

`etcd` — это **хранилище состояния Kubernetes Cluster**.

```
                       etcd
                        │
          ┌─────────────┼─────────────┐
          │             │             │
       Pods         Deployments    Services
          │             │             │
       Nodes         ConfigMaps     Secrets
```

Технически:

> `etcd` — распределённое key-value хранилище, используемое Kubernetes для хранения cluster state. (состояние кластера)

Например:

```
Deployment
    │
    └── replicas = 3
```

Kubernetes должен знать:

> «Пользователь хочет 3 replicas».

Это состояние сохраняется через API Server в etcd.

```
kubectl
   │
   ▼
API Server
   │
   ▼
etcd
```

> [!important] ⚠️ Критически важно  
> `etcd` — **источник истины для состояния Kubernetes**.
> 
> Потеря etcd — одна из самых серьёзных проблем для Control Plane.

---

# 🎯 08 — kube-scheduler

Главный вопрос Scheduler:

> **На какой Node должен попасть этот Pod?**

```
                  Pod
                   │
                   ▼
              Scheduler
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
      Node 1     Node 2     Node 3
        ❌          ✅          ❌
                   │
                   ▼
                 Pod
```

Scheduler учитывает различные ограничения:

- доступные ресурсы;
- requests / limits;  (запросы / лимиты)
- taints / tolerations;  (примеси / допуски)
- affinity; (близость)
- anti-affinity; (анти-сродство)
- topology constraints; (ограничения топологии)
- другие scheduling rules.

> [!important] ⚠️ Типичная ошибка  
> **Scheduler НЕ запускает контейнер.**
> 
> Его задача — принять решение:
> 
> `Pod → Node`

---

# 🔄 09 — kube-controller-manager

Controller Manager отвечает за **reconciliation**. (согласие)

Он постоянно сравнивает:

```
Desired State
      │
      ▼
Actual State
```

Если они отличаются:

```
Desired = 3 Pods
Actual  = 2 Pods

        ↓

Controller

        ↓

Create Pod
```

Контроллеры не являются одним огромным контроллером. Внутри Kubernetes работает множество controllers, каждый из которых отвечает за определённые ресурсы.

Например:

```
Deployment Controller
ReplicaSet Controller
Node Controller
Job Controller
```

---

# ⚙️ 10 — Worker Node

Worker Node — машина, на которой непосредственно выполняются workloads.

```
                    ⚙️ Worker Node
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
       kubelet       kube-proxy     Runtime
          │                             │
          │                             ▼
          │                            Pods
          │
          └─────────────────────────────┘
```

Основные компоненты:

|                   |                                         |
| ----------------- | --------------------------------------- |
| Компонент         | Назначение                              |
| `kubelet`         | Node agent                              |
| `kube-proxy`      | Service networking / traffic forwarding |
| Container Runtime | Запуск контейнеров                      |
| Pods              | Application workloads                   |

---

# 🤖 11 — kubelet

`kubelet` — агент Kubernetes, работающий на Node.

```
                  API Server
                      │
                      ▼
                   kubelet
                      │
                      ▼
               Container Runtime
                      │
                      ▼
                  Container
```

Он:

- следит за Pod;
- получает необходимую информацию через API;
- взаимодействует с runtime;
- запускает и контролирует контейнеры;
- сообщает состояние Node / Pods.

> [!tip] 🧠 Ментальная модель  
> Если Scheduler говорит:
> 
> **«Этот Pod должен работать на Node 2»**
> 
> kubelet на Node 2 отвечает за то, чтобы этот Pod **реально работал**.

---

# 🌐 12 — kube-proxy

`kube-proxy` связан с реализацией Kubernetes Service networking.

```
                    Client
                      │
                      ▼
                   Service
                      │
             ┌────────┼────────┐
             ▼        ▼        ▼
           Pod A    Pod B    Pod C
```

Он традиционно использует механизмы Linux networking, например:

```
iptables
IPVS
```

Но современная Kubernetes networking architecture может использовать dataplane/CNI, который выполняет соответствующую работу без отдельного kube-proxy.

> [!tip] 📌 Для этой темы  
> Пока достаточно понимать:
> 
> **Service → стабильная точка доступа → Pods**
> 
> а `kube-proxy` / dataplane помогает реализовать этот трафик.

---

# 🐳 13 — Container Runtime

Container Runtime непосредственно запускает контейнеры.

Например:

```
kubelet
   │
   │ CRI
   ▼
containerd
   │
   ▼
Container
```

Распространённые runtime:

```
containerd
CRI-O
```

Важно:

```
Kubernetes
    │
    ▼
kubelet
    │
    ▼
Container Runtime
    │
    ▼
Container
```

Kubernetes не обязан использовать Docker Engine.

---

# 📦 14 — Pod

Pod — минимальная deployable unit Kubernetes.

Обычно:

```
Pod
└── Container
```

Но возможна схема:

```
Pod
├── App Container
└── Sidecar Container
```

Контейнеры одного Pod:

- используют общий network namespace;
- могут обращаться друг к другу через `localhost`;
- могут использовать shared volumes.

> [!important] ⚠️ Не путать  
> **Pod ≠ Container**
> 
> Pod — Kubernetes abstraction.
> 
> Container — runtime abstraction.

---

# 🆚 15 — Control Plane vs Worker Node

|                      |                         |             |
| -------------------- | ----------------------- | ----------- |
| Характеристика       | Control Plane           | Worker Node |
| Управляет Cluster    | ✅                       | ❌           |
| Принимает решения    | ✅                       | ❌           |
| Хранит Cluster State | ✅                       | ❌           |
| Scheduling           | ✅                       | ❌           |
| Controllers          | ✅                       | ❌           |
| Запускает workloads  | Обычно ❌                | ✅           |
| kubelet              | Может присутствовать    | ✅           |
| Container Runtime    | Может присутствовать    | ✅           |
| Pods                 | Обычно не workload-роль | ✅           |

Упрощённо:

```
🧠 Control Plane
        │
        │ «Что должно быть?»
        ▼
⚙️ Worker Node
        │
        │ «Я это выполняю»
        ▼
      📦 Pod
```

> [!note] 📌 Нюанс  
> Control Plane Node технически тоже может запускать Pods. Это зависит от taints и конфигурации Cluster.
> 
> Поэтому лучше говорить:
> 
> **Worker Node — Node, предназначенная для запуска application workloads.**

---

# 🚀 16 — Что происходит после `kubectl apply`?

Допустим:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend

spec:
  replicas: 3
```

Запускаем:

```
kubectl apply -f deployment.yaml
```

---

## Шаг 1 — kubectl

```
kubectl
   │
   │ HTTPS
   ▼
API Server
```

`kubectl` отправляет декларативное описание объекта в Kubernetes API.

---

## Шаг 2 — API Server

API Server:

```
Authentication
      ↓
Authorization
      ↓
Validation
      ↓
Admission
      ↓
Persist State
```

После этого состояние сохраняется в etcd.

```
API Server
     │
     ▼
   etcd
```

---

## Шаг 3 — Controllers

Controller видит:

```
Desired:
3 replicas

Actual:
0
```

Разница:

```
3 != 0
```

Controller создаёт необходимые workload objects.

Для Deployment это обычно:

```
Deployment
    │
    ▼
ReplicaSet
    │
    ▼
Pods
```

---

## Шаг 4 — Scheduler

Появляются Pods, которым нужно назначить Node.

```
Pod A ──► Node 1
Pod B ──► Node 2
Pod C ──► Node 3
```

Scheduler принимает эти решения.

---

## Шаг 5 — kubelet

На выбранной Node:

```
API Server
     │
     ▼
  kubelet
```

kubelet видит, какие Pods должны работать на этой Node.

---

## Шаг 6 — Container Runtime

```
kubelet
   │
   │ CRI
   ▼
containerd
   │
   ▼
Container
```

Runtime:

- получает image;
- создаёт container;
- запускает его.

---

## Шаг 7 — Pod Running

Получаем:

```
                   Cluster
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
        Node 1      Node 2      Node 3
          │           │           │
       Pod A        Pod B        Pod C
          │           │           │
       Backend     Backend     Backend
```

---

# 🔄 17 — Полный lifecycle `kubectl apply`

```
				    kubectl apply
                          │
                          ▼
                   ┌─────────────┐
                   │ API Server  │
                   └──────┬──────┘
                          │
                          ▼
                       etcd
                          │
                          ▼
                    Controllers
                          │
                          ▼
                     ReplicaSet
                          │
                          ▼
                         Pods
                          │
                          ▼
                     Scheduler
                          │
                          ▼
                    Selected Node
                          │
                          ▼
                       kubelet
                          │
                          ▼
                  Container Runtime
                          │
                          ▼
                      Container
                          │
                          ▼
                       🟢 Pod
```

> [!important] ⚠️ Нюанс  
> Это не одноразовый pipeline.
> 
> Kubernetes постоянно наблюдает состояние Cluster и повторяет reconciliation.

---

# 🧠 18 — Desired State

Это **фундаментальная концепция Kubernetes**.

Допустим:

```
replicas: 3
```

Это означает:

```
Desired State
     │
     ▼
«Я хочу 3 Pods»
```

А Cluster имеет:

```
Actual State
     │
     ▼
«Сейчас работает 3 Pods»
```

Получаем:

```
Desired = 3
Actual  = 3
```

Система находится в нужном состоянии.

---

# 🔄 19 — Reconciliation

Теперь представим:

```
Desired State

Pod A ✅
Pod B ✅
Pod C ✅
```

Но Pod C упал:

```
Desired:
3 Pods

Actual:
2 Pods
```

Получаем:

```
                 Desired State
                       │
                       ▼
                    3 Pods
                       │
                       │ compare
                       ▼
                  Actual State
                       │
                       ▼
                    2 Pods ❌
                       │
                       ▼
                 Reconciliation
                       │
                       ▼
                Create new Pod
                       │
                       ▼
                    3 Pods ✅
```

> [!success] 🎯 Формула Kubernetes  
> **Desired State → Controllers → Reconciliation → Actual State**
> 
> Kubernetes постоянно пытается сделать:
> 
> **Desired State = Actual State**

---

# 💀 20 — Что происходит при сбое Pod?

Допустим:

```
Desired = 3

Node 1
├── Pod A
├── Pod B
└── Pod C 💀
```

Controller обнаруживает:

```
Desired = 3
Actual  = 2
```

После этого:

```
Controller
    │
    ▼
Create Pod D
    │
    ▼
Scheduler
    │
    ▼
Node 2
    │
    ▼
kubelet
    │
    ▼
Container Runtime
    │
    ▼
Pod D 🟢
```

И снова:

```
Desired = 3
Actual  = 3
```

---

# 💀 21 — Что происходит при падении Worker Node?

Допустим:

```
Node 1 💀
├── Pod A
└── Pod B

Node 2 🟢
└── Pod C
```

Kubernetes обнаруживает недоступность Node.

После соответствующих таймаутов и reconciliation workload controllers могут создать новые Pods на доступных Nodes.

```
Node 1 💀

Node 2 🟢
├── Pod C
├── Pod A'
└── Pod B'
```

> [!important] ⚠️ Очень важно  
> Kubernetes **не переносит старые Pods** на другую Node.
> 
> Старые Pods считаются потерянными.
> 
> Создаются **новые Pods**.

---

# 🚨 22 — Что происходит при падении Control Plane?

```
             Control Plane 💀
                    X
                    │
       ┌────────────┴────────────┐
       ▼                         ▼
   Worker 1                   Worker 2
      │                          │
    Pods                       Pods
```

Уже запущенные контейнеры могут продолжить работать.

Но:

```
❌ Scheduler
❌ Controllers
❌ API operations
❌ нормальная reconciliation
❌ новые scheduling decisions
```

будут недоступны или нарушены.

> [!tip] 🧠 Ментальная модель  
> Control Plane отвечает прежде всего за **управление и принятие решений**.
> 
> Worker Nodes выполняют уже назначенную работу.

---

# 💀 23 — Что происходит при потере etcd?

```
                API Server
                    │
                    X
                   etcd 💀
```

Control Plane теряет нормальный доступ к своему источнику состояния.

Последствия:

```
❌ чтение состояния
❌ запись состояния
❌ нормальная reconciliation
❌ нормальное управление Cluster
```

Уже работающие workloads могут продолжать выполняться на Nodes.

Но сам Cluster теряет способность нормально управляться.

> [!important] ⚠️ Production  
> `etcd` — критический компонент Control Plane.
> 
> Поэтому production Cluster требует отказоустойчивой конфигурации etcd и резервного копирования его данных.

---

# 🌐 24 — Networking

Базовая модель:

```
                      Kubernetes Cluster
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
           Node 1          Node 2          Node 3
             │               │               │
          Pod A            Pod B            Pod C
             │               │               │
        10.244.1.10      10.244.2.10      10.244.3.10
```

Обычно Pod получает собственный IP.

Но:

> **Pod IP нестабилен.**

Pod может умереть:

```
Pod A
10.244.1.10
   │
   ▼
  💀
```

Новый Pod:

```
Pod A'
10.244.1.15
```

Поэтому приложение не должно полагаться на постоянный Pod IP.

---

# 🔗 25 — Service

Service предоставляет стабильную точку доступа к группе Pods.

```
                         Client
                            │
                            ▼
                     ┌────────────┐
                     │  Service   │
                     └─────┬──────┘
                           │
                 ┌─────────┼─────────┐
                 ▼         ▼         ▼
               Pod A     Pod B     Pod C
```

Service обычно выбирает Pods через Labels / Selectors.

```
Pod
labels:
  app: backend
      │
      │ selector
      ▼
Service
selector:
  app: backend
```

---

# 🌐 26 — CNI

CNI = **Container Network Interface**.

На базовом уровне CNI отвечает за организацию сети Pods.

```
Pod
 │
 ▼
CNI
 │
 ├── Network Interface
 ├── Pod IP
 ├── Routing
 └── Connectivity
```

Примеры:

```
Cilium
Calico
Flannel
```

> [!note] 📌 Для этой темы  
> Не углубляемся в CNI internals.
> 
> Главное:
> 
> **CNI обеспечивает networking для Pod'ов.**

---

# 🏗️ 27 — Production Cluster

В Production архитектура может выглядеть так:

```
                         🌍 Internet
                              │
                              ▼
                         ┌─────────┐
                         │ Ingress │
                         └────┬────┘
                              │
                              ▼
                         ┌─────────┐
                         │ Service │
                         └────┬────┘
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
             Node 1        Node 2        Node 3
                │             │             │
             ┌──┴──┐       ┌──┴──┐       ┌──┴──┐
             ▼     ▼       ▼     ▼       ▼     ▼
            Pod   Pod     Pod   Pod     Pod   Pod


                     🧠 Control Plane
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
          API Server  Scheduler  Controllers
             │
             ▼
            etcd
```

---

# 🛡️ 28 — High Availability

Один Worker Node:

```
Node 1 💀
   │
   ▼
Applications 💀
```

Несколько:

```
Node 1 🟢
Node 2 🟢
Node 3 🟢
```

Если одна Node падает:

```
Node 1 💀

Node 2 🟢
Node 3 🟢
```

Applications могут продолжить работу.

---

## Control Plane HA

Вместо:

```
Control Plane 1
      │
      ▼
    etcd
```

используют несколько control-plane instances:

```
Control Plane 1
Control Plane 2
Control Plane 3
       │
       ▼
   HA etcd
```

Если один Control Plane выходит из строя:

```
CP1 💀
CP2 🟢
CP3 🟢
```

Cluster может продолжать управляться.

> [!important] ⚠️  
> **HA — это не просто «3 сервера».**
> 
> Нужно учитывать quorum, etcd, API endpoint, networking и распределение workloads.

---

# 🆚 29 — Cluster vs Node vs Pod vs Container

Это необходимо знать идеально.

```
☸️ Kubernetes Cluster
│
├── 🖥️ Node
│   │
│   └── 📦 Pod
│       │
│       └── 🐳 Container
│
├── 🖥️ Node
│   │
│   └── 📦 Pod
│       │
│       └── 🐳 Container
│
└── 🖥️ Node
    │
    └── 📦 Pod
        │
        └── 🐳 Container
```

|               |                               |
| ------------- | ----------------------------- |
| Сущность      | Что это                       |
| **Cluster**   | Весь Kubernetes               |
| **Node**      | Машина внутри Cluster         |
| **Pod**       | Минимальная deployable unit   |
| **Container** | Процесс приложения внутри Pod |

---

# 🔍 30 — Under the Hood

Полная схема взаимодействия:

```
                            👨‍💻 User
                               │
                               │ kubectl
                               ▼
                     ┌──────────────────┐
                     │   API Server     │
                     └────────┬─────────┘
                              │
                              ▼
                           ┌─────┐
                           │etcd │
                           └─────┘
                              ▲
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              │               │               │
              ▼               ▼               ▼
        Controllers       Scheduler         kubelet
              │               │               │
              │               │               │
              └───────► API Server ◄──────────┘
                                              │
                                              │ CRI
                                              ▼
                                      Container Runtime
                                              │
                                              ▼
                                          Container
```

> [!question] ❓ Кто с кем реально общается?
> 
> **kubectl → API Server**
> 
> **Scheduler → API Server**
> 
> **Controllers → API Server**
> 
> **kubelet → API Server**
> 
> **API Server → etcd**
> 
> **kubelet → Container Runtime**

---

# ⚠️ 31 — Типичные ошибки

### ❌ Cluster = один сервер

Правильно:

```
Cluster
├── Control Plane
└── Nodes
```

---

### ❌ Node = Cluster

Правильно:

```
Cluster
├── Node 1
├── Node 2
└── Node 3
```

---

### ❌ Pod = Container

Правильно:

```
Pod
└── Container
```

или:

```
Pod
├── App Container
└── Sidecar
```

---

### ❌ Scheduler запускает контейнеры

Правильно:

```
Scheduler
   ↓
Pod → Node

kubelet
   ↓
Runtime
   ↓
Container
```

---

### ❌ kubelet — часть Control Plane

Правильно:

> kubelet — **Node-level agent**.

---

### ❌ Kubernetes = Docker на нескольких серверах

Правильно:

> Kubernetes — система управления **Desired State** распределённых workloads.

---

### ❌ Kubernetes переносит Pod

Правильно:

```
Old Pod 💀
    ↓
Controller
    ↓
New Pod
    ↓
Scheduler
    ↓
Another Node
```

---

# 🧪 32 — Практика

Для обучения удобно использовать **Kind**.

> [!tip] 🧪 Почему Kind?  
> Kind позволяет быстро создать настоящий Kubernetes Cluster локально, используя контейнеры.
> 
> Для изучения архитектуры это удобнее, чем сразу разворачивать полноценный Cluster через `kubeadm`.

---

## Создать Cluster

```
kind create cluster --name learning
```

Проверить Cluster:

```
kubectl cluster-info
```

Проверить Nodes:

```
kubectl get nodes
```

---

## Создать Pod

```
kubectl run nginx --image=nginx
```

Проверить:

```
kubectl get pods
```

Подробнее:

```
kubectl describe pod nginx
```

---

## Удалить Pod

```
kubectl delete pod nginx
```

Теперь:

```
kubectl get pods
```

Pod не появится снова.

Почему?

Потому что мы создали **обычный Pod**, а не Deployment.

---

# 🔄 33 — Практика Reconciliation

Создадим Deployment:

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=3
```

Проверим:

```
kubectl get pods
```

Получим:

```
NAME                    READY
nginx-xxx               1/1
nginx-yyy               1/1
nginx-zzz               1/1
```

Теперь удаляем один:

```
kubectl delete pod nginx-xxx
```

Сразу смотрим:

```
kubectl get pods
```

Kubernetes создаст новый Pod.

```
Pod A 💀
   │
   ▼
Controller
   │
   ▼
New Pod
```

> [!success] 🎯 Что мы только что увидели?  
> Это реальный **Reconciliation Loop**.
> 
> Мы изменили Actual State.
> 
> Kubernetes обнаружил расхождение и автоматически вернул систему к Desired State.

---

# 🔬 34 — Полезные команды

```
kubectl cluster-info
```

```
kubectl get nodes
```

```
kubectl get pods
```

```
kubectl get pods -o wide
```

```
kubectl get deployment
```

```
kubectl get replicaset
```

```
kubectl describe pod <name>
```

```
kubectl logs <pod>
```

```
kubectl apply -f deployment.yaml
```

```
kubectl delete pod <name>
```

> [!tip] 📌 Главное  
> `kubectl` — это CLI для взаимодействия с **Kubernetes API**, а не инструмент прямого управления контейнерами.

---

# 🎤 35 — Interview Ready

> [!question] Junior

### 1. Что такое Kubernetes Cluster?

**Коротко:**

> Совокупность Control Plane и Nodes, управляемых Kubernetes как единой системой.

**Глубже:**

Cluster предоставляет инфраструктуру, в которой Control Plane управляет состоянием, scheduling и reconciliation, а Nodes выполняют workloads.

---

### 2. Что такое Node?

> Машина внутри Kubernetes Cluster, на которой могут запускаться Pods.

---

### 3. Что такое Pod?

> Минимальная deployable unit Kubernetes, содержащая один или несколько контейнеров.

---

### 4. Что находится в Control Plane?

```
API Server
etcd
Scheduler
Controller Manager
```

---

# 🎤 36 — Middle Interview

> [!question] ❓ Что происходит после `kubectl apply`?

**Короткий ответ:**

```
kubectl
   ↓
API Server
   ↓
etcd
   ↓
Controllers
   ↓
Scheduler
   ↓
kubelet
   ↓
Container Runtime
   ↓
Pod
```

**Глубже:**

`kubectl` отправляет декларативное состояние через API Server. API Server сохраняет состояние в etcd. Controllers создают необходимые объекты, Scheduler назначает Pods на Nodes, а kubelet через Container Runtime запускает контейнеры.

---

> [!question] ❓ Кто решает, на какой Node попадёт Pod?

**Ответ:**

> `kube-scheduler`.

Он анализирует доступные Nodes и scheduling constraints.

---

> [!question] ❓ Кто запускает контейнер?

**Ответ:**

> kubelet через Container Runtime.

```
kubelet
   ↓
CRI
   ↓
containerd / CRI-O
   ↓
Container
```

---

> [!question] ❓ Что такое etcd?

**Ответ:**

> Распределённое key-value хранилище, используемое Kubernetes для хранения cluster state.

---

# 🎤 37 — Middle+ Interview

> [!question] ❓ Что произойдёт при падении Worker Node?

**Коротко:**

> Kubernetes обнаружит недоступность Node, а controllers смогут восстановить необходимые replicas на других доступных Nodes.

**Главный нюанс:**

> Pods не мигрируют. Старые Pods считаются потерянными, а создаются новые.

---

> [!question] ❓ Что произойдёт при падении Control Plane?

**Коротко:**

> Уже запущенные workloads могут продолжить работать, но scheduling, controllers и управление Cluster будут нарушены.

---

> [!question] ❓ Что такое Desired State?

> Состояние, которое пользователь декларативно хочет получить.

Например:

```
replicas: 3
```

означает:

```
Desired State = 3 Pods
```

---

> [!question] ❓ Что такое Reconciliation?

> Постоянное сравнение Desired State и Actual State с последующим исправлением расхождений.

```
Desired
   │
   ▼
Compare
   │
   ▼
Actual
   │
   ▼
Difference?
   │
  YES
   │
   ▼
Reconcile
```

---

> [!question] ❓ Почему Kubernetes использует несколько Nodes?

Потому что это позволяет:

- распределять workloads;
- масштабировать;
- переживать отказ Node;
- выполнять rolling updates;
- эффективнее использовать ресурсы.

---

> [!question] ❓ Как сделать Cluster High Available?

Нужно устранить single points of failure:

```
Multiple Control Plane Nodes
          │
          ▼
      HA etcd

Multiple Worker Nodes
          │
          ▼
Distributed workloads
```

Также необходимы отказоустойчивые networking / API endpoint и корректная конфигурация quorum.

---

# 🧠 38 — Как объяснить Cluster на доске

Если на собеседовании тебе дали маркер:

Начни с:

```
                  Kubernetes Cluster
                         │
              ┌──────────┴──────────┐
              │                     │
       Control Plane           Worker Nodes
              │                     │
       ┌──────┼──────┐        ┌─────┼─────┐
       │      │      │        │     │     │
      API    etcd Scheduler  kubelet Pods Runtime
       │
 Controllers
```

Затем добавь:

```
User
 │
 ▼
API Server
 │
 ▼
Desired State
 │
 ▼
Controllers
 │
 ▼
Pods
 │
 ▼
Scheduler
 │
 ▼
Node
 │
 ▼
kubelet
 │
 ▼
Runtime
 │
 ▼
Container
```

И обязательно:

```
Desired State
      │
      ▼
Actual State
      │
      ▼
Reconciliation
      │
      ▼
Desired = Actual
```

---

# 🏆 39 — Ответ за 30 секунд

> [!success] 🎤 Interview Answer

**Kubernetes Cluster** — это совокупность Control Plane и одной или нескольких Nodes, которыми Kubernetes управляет как единой системой.

> Control Plane отвечает за управление состоянием Cluster: API Server принимает запросы, etcd хранит состояние, Scheduler выбирает Node для Pod, а Controllers постоянно поддерживают Desired State.
> 
> Worker Nodes непосредственно запускают Pods. На них работает kubelet, который взаимодействует с Container Runtime.
> 
> Например, если я задаю Deployment с тремя replicas, Kubernetes пытается постоянно поддерживать три работающих Pod'а. Если один Pod или Node выходит из строя, controllers обнаруживают расхождение и Kubernetes создаёт новые Pods на доступных Nodes.

---

# 🗺️ 40 — Финальная карта

```
                         ☸️ KUBERNETES CLUSTER
                                  │
                  ┌───────────────┴───────────────┐
                  │                               │
                  ▼                               ▼
           🧠 CONTROL PLANE                 ⚙️ WORKER NODES
                  │                               │
        ┌─────────┼─────────┐             ┌───────┼───────┐
        │         │         │             │       │       │
        ▼         ▼         ▼             ▼       ▼       ▼
      API      Scheduler Controllers   kubelet  Runtime kube-proxy
      Server                              │
        │                                 ▼
        ▼                                Pods
       etcd                                │
                                          ▼
                                      Containers


                         🔄 CORE LOOP

                    Desired State
                          │
                          ▼
                       API Server
                          │
                          ▼
                         etcd
                          │
                          ▼
                     Controllers
                          │
                          ▼
                     Actual State
                          │
                          ▼
                    Reconciliation
                          │
                          └───────────────┐
                                          │
                                          ▼
                              Desired = Actual


                         🚀 APPLICATION

                         Internet
                            │
                            ▼
                         Ingress
                            │
                            ▼
                         Service
                            │
                 ┌──────────┼──────────┐
                 ▼          ▼          ▼
               Pod        Pod        Pod
                 │          │          │
              Backend    Backend    Backend
```

---

# 🧠 41 — Если запомнить только 5 вещей

> [!quote] 🧠 Главное

### 1. Kubernetes Cluster — это не сервер

```
Cluster
├── Control Plane
└── Nodes
```

Это система управления множеством машин.

---

### 2. Control Plane принимает решения, Nodes выполняют

```
Control Plane
      ↓
«Что должно происходить?»

Worker Node
      ↓
«Я это выполняю»
```

---

### 3. Scheduler не запускает контейнер

```
Scheduler
   ↓
Pod → Node

kubelet
   ↓
Runtime
   ↓
Container
```

---

### 4. Kubernetes работает через Desired State

```
Desired State
      ↓
Controllers
      ↓
Reconciliation
      ↓
Actual State
```

Kubernetes постоянно пытается сделать:

```
Desired State = Actual State
```

---

### 5. Главная ментальная модель Cluster

```
                    ☸️ Kubernetes
                         │
          ┌──────────────┴──────────────┐
          │                             │
    🧠 Control Plane               ⚙️ Nodes
          │                             │
       Decisions                    Execution
          │                             │
          └──────────────┬──────────────┘
                         │
                    Reconciliation
                         │
                         ▼
                 Desired = Actual
```

> [!success] 🎯 Финальная мысль  
> **Kubernetes — это не система, которая просто запускает контейнеры.**
> 
> Это система, которая получает **желаемое состояние**, хранит его, принимает решения, выполняет их на Nodes и **постоянно исправляет расхождения между Desired State и Actual State**.

---

# 🔗 42 — Следующие темы

После `Cluster` логично переходить к:

- [[Kubernetes — Control Plane]]
- [[Kubernetes — Worker Node]]
- [[Kubernetes — API Server]]
- [[Kubernetes — etcd]]
- [[Kubernetes — Scheduler]]
- [[Kubernetes — Controller Manager]]
- [[Kubernetes — Pod]]
- [[Kubernetes — Deployment]]
- [[Kubernetes — ReplicaSet]]
- [[Kubernetes — Service]]
- [[Kubernetes — Networking]]

---

> [!abstract] 📌 Concept  
> **Topic:** `Cluster`
> 
> **Level:** `Middle → Middle+`
> 
> **Focus:** `Architecture / Internals / Lifecycle / Production / Interview`
> 
> **Core concepts:** `Control Plane / Worker Node / Desired State / Reconciliation / Scheduling`