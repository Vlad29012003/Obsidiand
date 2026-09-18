## 1. 🎯 Что такое Kubernetes Node?

Начнём с самой простой модели.

Представь, что **Kubernetes Cluster — это целая компания**, которая управляет вычислительными ресурсами.

А **Node — это конкретный сервер, на котором реально выполняется работа**.

```
☸️ Kubernetes Cluster
│
├── 🧠 Control Plane
│   └── Управляет кластером
│
├── ⚙️ Node 01
│   └── Запускает Pods
│
├── ⚙️ Node 02
│   └── Запускает Pods
│
└── ⚙️ Node 03
    └── Запускает Pods
```

> **Что такое Node, зачем она нужна и как она связана с Cluster?**

---

# 🧩 1.1 Простое определение

**Node — это вычислительный ресурс Kubernetes Cluster, на котором запускаются Pods.**

Проще:

> **Node = машина, на которой Kubernetes запускает твои приложения.**

Например, у тебя есть приложение:

```
FastAPI
   │
   ▼
Pod
   │
   ▼
Node
```

Pod физически должен где-то выполняться.

Этим местом и является **Node**.

# 🖥️ 1.2 Node — это физический сервер?

Не обязательно.

Node может быть:

```
┌──────────────────────┐
│ Physical Server      │
│                      │
│ CPU: 16 cores        │
│ RAM: 64 GB           │
└──────────┬───────────┘
           │
           ▼
        Kubernetes
           │
           ▼
          Node
```

Но гораздо чаще Node — это виртуальная машина:

```
Cloud / Data Center
│
├── VM 1 ──► Kubernetes Node
├── VM 2 ──► Kubernetes Node
└── VM 3 ──► Kubernetes Node
```
Например:

```
AWS EC2
VMware VM
Google Compute Engine
Azure VM
Bare Metal Server
```

Для Kubernetes не принципиально, является ли Node физическим сервером или VM.

Главное:

> Node предоставляет CPU, RAM, Network и Storage для запуска workload'ов.


# 🧠 1.3 Cluster vs Node

```python
                 ☸️ CLUSTER
                     │
        ┌────────────┴────────────┐
        │                         │
   🧠 Control Plane         ⚙️ Worker Nodes
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
                 Node 01       Node 02       Node 03
                    │             │             │
                   Pods          Pods          Pods
```

**Cluster** — это вся Kubernetes-система.
**Node** — один вычислительный участник этой системы.

Можно представить:

```
Cluster = город
Node    = здание
Pod     = квартира
Container = человек внутри квартиры
```

# 📦 1.4 Может ли Node содержать много Pods?

Да.

Например:

```
Node
│
├── Pod
│   └── Container
│
├── Pod
│   └── Container
│
├── Pod
│   └── Container
│
├── Pod
│   └── Container
│
└── Pod
    └── Container
```

Количество Pods зависит от:

- CPU;
- Memory;
- количества доступных ресурсов;
- настроек Kubernetes;
- требований самих Pods;
- ограничений Node.

Например:

```
Node
CPU: 8 cores
RAM: 16 GB

       ┌───────────────┐
       │     Node      │
       │               │
       │ Pod A         │
       │ Pod B         │
       │ Pod C         │
       │ Pod D         │
       │ Pod E         │
       └───────────────┘
```

# ☝️ 1.5 Может ли Cluster состоять из одной Node?

Да.

Для локальной разработки это абсолютно нормально.

Например, когда ты используешь `kind`:

```
☸️ Kubernetes Cluster
│
└── Node
    ├── Control Plane
    └── Pods
```

В Production обычно делают иначе:

```
☸️ Production Cluster
│
├── Control Plane
│
├── Worker Node 01
├── Worker Node 02
└── Worker Node 03
```
Потому что если у тебя:

```
Node 01 💥
```

и это единственная Node, то запускать workload'ы больше негде.

---

# 🆚 1.6 Node vs обычный Linux-сервер

На первый взгляд:

```
Linux Server
```
и
```
Kubernetes Node
```

могут выглядеть практически одинаково.

Например:

```
Ubuntu
CPU
RAM
Disk
Network
```

Но Kubernetes Node дополнительно становится **частью Kubernetes Cluster**.

На ней появляются Kubernetes-компоненты:

```
Linux Server
│
├── OS
│
├── kubelet
├── kube-proxy
├── Container Runtime
│
└── Pods
```

То есть:

> **Node — это не какой-то особый физический тип машины. Это сервер/VM, подключённый к Kubernetes и подготовленный для выполнения его workload'ов.**


# 🧠 2. Ментальная модель Node

Теперь усложним картину.

```
☸️ Kubernetes Cluster
│
├── 🧠 Control Plane
│
│   ├── API Server
│   ├── Scheduler
│   ├── Controller Manager
│   └── etcd
│
└── ⚙️ Worker Nodes
    │
    ├── Node 01
    │   ├── kubelet
    │   ├── kube-proxy
    │   ├── Container Runtime
    │   └── Pods
    │
    ├── Node 02
    │   ├── kubelet
    │   ├── kube-proxy
    │   ├── Container Runtime
    │   └── Pods
    │
    └── Node 03
        ├── kubelet
        ├── kube-proxy
        ├── Container Runtime
        └── Pods
```

Вот теперь появляется самое главное разделение:

### Control Plane

**Принимает решения и управляет кластером.**

### Worker Node

**Предоставляет ресурсы и выполняет workload.**

# 🔥 3. Что находится внутри Node?

основная модель такая:

```
⚙️ Node
│
├── 🐧 Operating System
│
├── kubelet
│
├── kube-proxy
│
├── Container Runtime
│
├── Network
│
├── Storage
│
└── Pods
```

Разберём каждый компонент.

---

## 🐧 Operating System

Обычно это Linux.

Например:

```
Ubuntu
RHEL
Rocky Linux
Flatcar
```

ОС предоставляет базовые возможности:

```
CPU
Memory
Filesystem
Network
Processes
```
Kubernetes не заменяет операционную систему.

Он **управляет workload'ами поверх неё**.


# 🤖 kubelet

Это один из самых важных компонентов Node.

Запомни:

> **kubelet — главный Kubernetes-агент на Node.**

```
              ☸️ Kubernetes
                    │
                    ▼
               API Server
                    │
                    │
                    ▼
                kubelet
                    │
                    ▼
             Container Runtime
                    │
                    ▼
               Containers
```

kubelet находится **на каждой Node**.

> [!warning] kubelet ≠ Scheduler
> Scheduler: "На какой Node поставить Pod?"
> kubelet: "Окей, Pod назначили на мою Node. Теперь я обеспечу его запуск."

Его задача — следить, чтобы Node выполняла то, что Kubernetes от неё ожидает.

Например Kubernetes говорит:

```
Pod nginx должен работать
```

kubelet на Node обеспечивает выполнение этого Pod через Container Runtime.

# 📦 Container Runtime

Kubernetes сам по себе не является программой, которая непосредственно запускает Linux-контейнер.

Для этого используется **Container Runtime**.

Например:

```
containerd
```

Типичная цепочка:

```
kubelet
   │
   ▼
  CRI
   │
   ▼
containerd
   │
   ▼
  runc
   │
   ▼
Container
```

И здесь важно различать роли.

### kubelet

Говорит:

> «Мне нужен этот Pod».

### CRI

Интерфейс взаимодействия Kubernetes с runtime.

### containerd

Управляет контейнерами.

### runc

Низкоуровневый runtime, который непосредственно создаёт и запускает контейнерный процесс.

Упрощённая модель:

```
Kubernetes
    │
    ▼
 kubelet
    │
    ▼
   CRI
    │
    ▼
containerd
    │
    ▼
  runc
    │
    ▼
Container
```


---

# 🌐 kube-proxy

`kube-proxy` связан с сетевой частью Kubernetes.

Упрощённо:

```
Client
  │
  ▼
Service
  │
  ▼
kube-proxy / networking rules
  │
  ├──────────┐
  ▼          ▼
Pod A      Pod B
```

Он помогает реализовывать сетевое поведение Kubernetes Services на Node.

Важно:

> **kube-proxy не запускает контейнеры.**

Его область — **networking/service traffic**, а не lifecycle контейнера.

# 📦 Pods

Ну и наконец:

```
Node
│
├── Pod A
├── Pod B
├── Pod C
└── Pod D
```

Именно здесь реально выполняется твой application workload.

Например:

```
Node
│
├── Pod
│   └── FastAPI container
│
├── Pod
│   └── Redis container
│
└── Pod
    └── Nginx container
```



# 🔄 4. Как всё это работает вместе?

Теперь соберём Node целиком:

```
                       ☸️ Kubernetes Cluster
                                │
                         🧠 Control Plane
                                │
                           API Server
                                │
                                ▼
                     ┌─────────────────────┐
                     │      Node 01        │
                     │                     │
                     │  🐧 Linux           │
                     │                     │
                     │  🤖 kubelet         │
                     │        │            │
                     │        ▼            │
                     │   CRI / containerd  │
                     │        │            │
                     │        ▼            │
                     │      runc           │
                     │        │            │
                     │        ▼            │
                     │     Containers      │
                     │        │            │
                     │        ▼            │
                     │       Pods          │
                     │                     │
                     │  🌐 kube-proxy      │
                     └─────────────────────┘
```

# 🧠 Главное понимание

Не думай:

> «Node — это просто сервер».

Лучше думай:

> **Node — это сервер/VM, который Kubernetes включил в Cluster и на котором работают Kubernetes Node-компоненты и Pods.**

И ещё важнее:

```
Control Plane
     │
     │ принимает решения
     ▼
   Node
     │
     │ выполняет
     ▼
    Pod
     │
     ▼
 Container
```

### В одной фразе:

> **Control Plane решает → Node выполняет → Pod содержит workload → Container запускает процесс.**

---

## 🎯 Что нужно запомнить прямо сейчас

```
1. Node = вычислительный ресурс Cluster.

2. Node может быть VM или физическим сервером.

3. Pods запускаются на Nodes.

4. На Node работает kubelet.

5. kubelet общается с API Server.

6. kubelet управляет lifecycle Pods через Container Runtime.

7. containerd — один из популярных Container Runtime.

8. kube-proxy отвечает за часть сетевого поведения Kubernetes.

9. Scheduler выбирает Node.

10. kubelet обеспечивает запуск Pod на выбранной Node.
```