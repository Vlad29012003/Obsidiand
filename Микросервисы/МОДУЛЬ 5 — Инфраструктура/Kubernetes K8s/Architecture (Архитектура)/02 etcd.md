
# 🧠 1. Что такое etcd?

Начнём с самой простой модели.

> **etcd — это надёжное распределённое key-value хранилище, в котором Kubernetes сохраняет состояние своего кластера.**

Но эта фраза пока мало что даёт.

Разберём:

```
                    etcd
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
 Distributed      Key-Value    Persistent
        │            │            │
        ▼            ▼            ▼
 несколько       key → value   данные
   nodes                        сохраняются
                     │
                     ▼
               Consistent
                     │
                     ▼
              единое состояние
                     │
                     ▼
             Highly Available
```

## Distributed

**Просто:**

Данные могут находиться не на одном сервере.

Например:

```
etcd-1
  │
  ├── data
  │
etcd-2
  │
  ├── replica
  │
etcd-3
  │
  └── replica
```

Если один сервер сломался, остальные могут продолжить работу.

Технически etcd обычно разворачивается как **кластер нескольких экземпляров**, которые согласуют состояние через Raft.

---

## Key-Value

**Просто:**

Представь огромный словарь:

```
KEY                       VALUE
────────────────────────────────────
"user/name"          →    "vlad"
"app/replicas"       →    3
"app/status"         →    "Running"
```

Вместо SQL:

```
SELECT ...
FROM ...
WHERE ...
```

мы концептуально имеем:

```
GET key
PUT key value
DELETE key
```

---

## Persistent

**Просто:**

Если перезапустить сервер, данные не должны исчезнуть.

```
etcd
 │
 ▼
💾 Disk
 │
 ├── state
 ├── metadata
 └── raft data
```

Это принципиально важно для Kubernetes.

Если API Server перезапустился — мы не хотим потерять информацию о том, какие объекты существуют в Cluster.

---

## Consistent

**Просто:**

Несколько etcd nodes должны согласованно понимать, какое состояние является актуальным.

Например:

```
etcd-1 → replicas = 3
etcd-2 → replicas = 3
etcd-3 → replicas = 3
```

А не:

```
etcd-1 → replicas = 3
etcd-2 → replicas = 7
etcd-3 → replicas = 2
```

Именно здесь появляется **consensus** и **Raft**.

---

# 🧠 2. Самая важная ментальная модель

Запомни эту фразу:

> **etcd — это память Kubernetes Cluster.**

```
                    ☸️ Kubernetes
                         │
                         ▼
                    API Server
                         │
                         ▼
                       💾 etcd
                         │
                         ▼
                  Cluster State
```

Представь Kubernetes как организм.

```
🧠 Kubernetes Cluster
│
├── API Server      → интерфейс
├── Scheduler       → принимает решения
├── Controllers     → следят за состоянием
├── kubelet         → управляет Node
│
└── etcd            → 🧠 память о состоянии
```

Например, ты сказал Kubernetes:

> «Я хочу Deployment с 3 replicas».

Kubernetes должен **где-то сохранить информацию о том, что ты этого хочешь**.

Этим местом является etcd.

---

## ⚠️ Но аналогия имеет границу

Нельзя понимать:

> `etcd = вся память Kubernetes`

etcd **не знает, как запустить контейнер**.

Он не делает:

```
docker run ...
```

Он не управляет процессами.

Он не хранит файловую систему контейнера.

Его задача:

```
        STATE
          │
          ▼
        etcd
          │
          ▼
"Что Kubernetes должен знать
 о состоянии Cluster?"
```

---

# 🏗️ 3. Где находится etcd?

Теперь посмотрим на Control Plane.
В более правильной архитектурной модели:

```
                    CONTROL PLANE
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
  API Server          Scheduler      Controller
        │                              Manager
        │
        ▼
       etcd
```

Но здесь есть **очень важный момент**.

## ❗ Не думай так:

```
Controller ───────► etcd
Scheduler ─────────► etcd
kubelet ───────────► etcd
kubectl ───────────► etcd
```

В нормальной архитектуре основной интерфейс Kubernetes-компонентов — **API Server**.

То есть ментальная модель такая:

```
kubectl
   │
   ▼
API Server
   │
   ▼
etcd
```

А затем:

```
etcd
  │
  ▼
API Server
  │
  ├──► Controllers
  ├──► Scheduler
  └──► kubelet
```

Это одна из самых важных вещей во всей теме.

---

# 🔗 4. API Server ↔ etcd

Теперь самое главное.

```
                    Client
                      │
                      │ HTTPS
                      ▼
                ┌─────────────┐
                │ API Server  │
                └──────┬──────┘
                       │
                  read / write
                       │
                       ▼
                 ┌─────────┐
                 │  etcd   │
                 └─────────┘
```

API Server здесь выступает как **центральная точка входа в Kubernetes API**.

---

# 📖 READ

Допустим:

```
kubectl get pods
```

Что происходит концептуально?

```
kubectl
   │
   │ GET /api/...
   ▼
API Server
   │
   │ read
   ▼
etcd
   │
   │ Pod data
   ▼
API Server
   │
   ▼
kubectl
```

То есть:

```
kubectl
   ↓
API Server
   ↓
etcd
   ↓
API Server
   ↓
kubectl
```

### Очень важный вывод

`kubectl get pods` **не идёт на Node и не спрашивает контейнерный runtime**:

```
❌ kubectl
      ↓
   Docker/containerd
```

Вместо этого:

```
✅ kubectl
      ↓
 API Server
      ↓
    etcd
```

---

# ✍️ WRITE

Теперь:

```
kubectl apply -f deployment.yaml
```

Концептуально:

```
Developer
    │
    ▼
 kubectl
    │
    │ HTTPS
    ▼
API Server
    │
    ├── Authentication
    ├── Authorization
    ├── Admission
    └── Validation
    │
    ▼
  etcd
    │
    ▼
Deployment state
```

И здесь происходит важная вещь:

> **etcd сохраняет состояние объекта.**

Но:

> **etcd не запускает Deployment.**

После сохранения начинают работать другие компоненты:

```
             etcd
               │
               ▼
       Desired State
               │
               ▼
          Controller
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
             Node
               │
               ▼
            kubelet
```

Вот эту цепочку тебе нужно будет уметь нарисовать на собеседовании.

---

# 💾 5. Что хранится в etcd?

Вот здесь начинается настоящая связь с Kubernetes.

etcd хранит **состояние Kubernetes Objects**.

Концептуально:

```
                    etcd
                     │
                     ▼
                 Kubernetes
                   State
                     │
     ┌───────────────┼────────────────┐
     │               │                │
     ▼               ▼                ▼
    Pods        Deployments       ReplicaSets
     │
     ├── Services
     ├── ConfigMaps
     ├── Secrets
     ├── Nodes
     ├── Namespaces
     ├── ServiceAccounts
     ├── Roles
     ├── RoleBindings
     └── Custom Resources
```

Но есть **критическое различие**.

## ❌ etcd НЕ хранит

```
❌ Container filesystem
❌ Docker images
❌ application logs
❌ running processes
❌ actual application data
```

## ✅ etcd хранит

```
✅ Kubernetes metadata
✅ desired state
✅ object state
✅ cluster configuration/state
```

То есть:

```
                    etcd
                     │
                     ▼
            "Что Kubernetes
             знает о Cluster?"
```

А не:

```
"Что физически сейчас
 находится внутри контейнера?"
```

---

# 🧩 Самая важная связь: Desired State

Допустим, ты пишешь:

```
spec:
  replicas: 3
```

Ты говоришь:

> Kubernetes, я хочу 3 Pod.

Получается:

```
Developer
    │
    │ "Хочу 3 replicas"
    ▼
API Server
    │
    ▼
etcd
    │
    ▼
Desired State
```

А дальше:

```
Desired State
      │
      ▼
 Controller
      │
      ▼
Actual State
```

Controller сравнивает:

```
Desired State     Actual State
     │                 │
     │                 │
     ▼                 ▼
 replicas = 3      Pods = 2
          \          /
           \        /
            ▼      ▼
            DIFFERENT
                 │
                 ▼
             Reconcile
                 │
                 ▼
              Pod #3
```

И вот здесь появляется фундаментальный принцип Kubernetes:

> **Kubernetes постоянно пытается привести Actual State к Desired State.**

А etcd помогает сохранять то состояние, с которым Kubernetes работает.

---

# 🔑 6. Key-Value модель

Теперь немного глубже.

У etcd фундаментальная модель:

```
KEY
 │
 ▼
VALUE
```

Например:

```
"app/name"
     │
     ▼
"backend"
```

В Kubernetes концептуально можно представить:

```
/registry/pods/default/backend
              │
              ▼
          Pod Object
```

Здесь:

```
/registry/pods/default/backend
│        │     │       │
│        │     │       └── имя
│        │     └────────── namespace
│        └──────────────── resource type
└───────────────────────── Kubernetes registry
```

Не нужно зубрить конкретные внутренние ключи.

Гораздо важнее понять:

> Kubernetes использует структурированное пространство ключей для хранения API Objects в etcd.

Концептуально:

```
etcd
│
└── /registry
     │
     ├── pods
     │    └── default
     │         └── backend
     │
     ├── deployments
     │    └── default
     │         └── backend
     │
     ├── services
     │    └── default
     │         └── backend
     │
     └── secrets
          └── default
               └── database
```

---

# 🧠 Закрепим первые 6 вещей

Если я сейчас спрошу:

### 1. Что такое etcd?

Ответ:

> Распределённое согласованное key-value хранилище, которое Kubernetes использует для persistent хранения состояния Cluster.

### 2. Что там хранится?

```
Kubernetes Objects / State
```

### 3. Что там НЕ хранится?

```
Container filesystem
Images
Processes
Logs
Application data
```

### 4. Кто в основном взаимодействует с etcd?

```
API Server
```

### 5. Запускает ли etcd Pods?

```
❌ Нет
```

### 6. Зачем Kubernetes вообще нужен etcd?

Потому что Kubernetes должен иметь **надёжное persistent и согласованное место, где хранится состояние кластера**.

# ⚡ 7. Почему etcd использует Raft?

До этого мы говорили:

```
API Server
    │
    ▼
  etcd
```

Но в Production etcd обычно выглядит так:

```
                    💾 etcd Cluster

              ┌──────────────────┐
              │     etcd-1       │
              │      LEADER      │
              └────────┬─────────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
       ┌─────────────┐   ┌─────────────┐
       │   etcd-2    │   │   etcd-3    │
       │   FOLLOWER  │   │   FOLLOWER  │
       └─────────────┘   └─────────────┘
```

И возникает вопрос:

> **Если данные находятся на трёх машинах, как они договариваются о том, какое состояние является правильным?**

Для этого и нужен **consensus**.

---

# 🧠 Что такое Consensus?

### Простыми словами

Представь трёх инженеров:

```
👨 Engineer 1
👨 Engineer 2
👨 Engineer 3
```

Ты спрашиваешь:

> Сколько replicas должно быть?

Они должны прийти к единому решению:

```
1 → 3
2 → 3
3 → 3
```

А не:

```
1 → 3
2 → 5
3 → 7
```

В распределённых системах такая задача называется:

> **Consensus — достижение согласованного решения между несколькими узлами.**

---

# 🧠 Почему нельзя просто записать значение на все nodes?

Представим:

```
etcd-1 → replicas = 10
etcd-2 → replicas = 10
etcd-3 → replicas = 10
```

Теперь приходит:

```
API Server
    │
    │ PUT replicas = 11
    ▼
```

Что делать?

Можно сказать:

```
etcd-1 → 11
etcd-2 → 11
etcd-3 → 11
```

Но представь, что во время записи:

```
etcd-1 → 11 ✅
etcd-2 → 11 ✅
etcd-3 → ❌ network failure
```

Теперь:

```
etcd-1 → 11
etcd-2 → 11
etcd-3 → 10
```

Кто прав?

Вот эту проблему и решает consensus algorithm.

---

# 🧩 Raft

**Raft** — алгоритм consensus, который используется etcd для согласования состояния между nodes.

```
                 Raft Cluster
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       etcd-1      etcd-2      etcd-3
       Leader     Follower     Follower
```

В каждый момент времени у кластера есть:

```
👑 Leader
```

и:

```
👥 Followers
```

---

# 👑 8. Leader

Leader — это node, который координирует изменения состояния.

Например:

```
API Server
    │
    │ WRITE
    ▼
┌─────────────┐
│ etcd Leader │
└─────────────┘
```

Leader получает изменение и реплицирует его остальным members.

```
                 WRITE
                   │
                   ▼
              ┌─────────┐
              │ Leader  │
              │ etcd-1  │
              └────┬────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
     etcd-2             etcd-3
    follower            follower
```

---

# 🔄 9. Log Replication

Здесь появляется одна из главных идей Raft.

Представим:

```
replicas = 3
```

Теперь приходит:

```
replicas = 4
```

Leader получает запись:

```
API Server
    │
    ▼
Leader
    │
    ▼
"replicas = 4"
```

Но Leader не просто говорит:

> «Я записал, значит всё готово».

Он должен реплицировать изменение.

```
                    Leader
                  etcd-1
                     │
            ┌────────┴────────┐
            ▼                 ▼
         etcd-2            etcd-3
```

Концептуально:

```
Leader
  │
  ├── replicate → Follower A
  │
  └── replicate → Follower B
```

После этого появляется вопрос:

> **Когда запись считается committed?**

---

# 🔐 10. Commit

Вот здесь мы подходим к **Quorum**.

Допустим:

```
etcd Cluster = 3 nodes
```

```
etcd-1 → Leader
etcd-2 → Follower
etcd-3 → Follower
```

Приходит:

```
WRITE X = 100
```

Процесс:

```
                    WRITE
                      │
                      ▼
                 ┌─────────┐
                 │ Leader  │
                 │ etcd-1  │
                 └────┬────┘
                      │
             ┌────────┴────────┐
             ▼                 ▼
         etcd-2            etcd-3
             │                 │
             ▼                 ▼
             ✅                ✅
```

Теперь:

```
3 nodes
Quorum = 2
```

У нас есть большинство.

```
Leader     ✅
Follower   ✅
Follower   ❌ / not required
```

Поэтому изменение может быть **committed**.

---

# 🔢 11. Что такое Quorum?

### Простыми словами

> **Quorum — это минимальное количество nodes, необходимое для достижения большинства.**

Формула:

```
Quorum = floor(N / 2) + 1
```

Например:

```
1 node → quorum = 1
3 nodes → quorum = 2
5 nodes → quorum = 3
7 nodes → quorum = 4
```

# 💥 12. Что произойдёт при падении etcd Node?

Теперь production-сценарии.

## Сценарий №1 — один node упал

```
etcd-1 💥
etcd-2 ✅
etcd-3 ✅
```

Quorum:

```
2
```

Осталось:

```
2 / 3
```

Большинство есть.

```
                 etcd Cluster
                      │
              ┌───────┴───────┐
              ▼               ▼
           etcd-2          etcd-3
              ✅               ✅

             QUORUM = 2
                  │
                  ▼
               WORKS ✅
```

Cluster может продолжать работу.

---

# 💀 Сценарий №2 — два node упали

```
etcd-1 💥
etcd-2 💥
etcd-3 ✅
```

Теперь:

```
1 / 3
```

А quorum:

```
2
```

Получается:

```
1 < 2
```

Quorum потерян.

```
             etcd Cluster

        etcd-1 💥
        etcd-2 💥
        etcd-3 ✅

        Available = 1
        Quorum    = 2

        ❌ QUORUM LOST
```

Это уже очень серьёзная проблема.

---

# 🚨 13. Что означает потеря quorum для Kubernetes?

Очень важно не говорить:

> «Kubernetes полностью умер».

Это слишком грубая модель.

Нужно разделить:

```
                 Kubernetes
                      │
             ┌────────┴────────┐
             ▼                 ▼
       Control Plane      Existing Workloads
```

## Control Plane

Если etcd недоступен:

```
API Server
    │
    ▼
  etcd ❌
```

API Server не может нормально читать/записывать состояние.

Следовательно, начинают ломаться операции, которым нужен доступ к состоянию кластера.

Например:

```
kubectl get ...
kubectl apply ...
kubectl delete ...
```

могут начать получать ошибки или зависать на обращении к API Server/etcd.

---

# 🟢 А что с уже работающими Pods?

Вот здесь важнейший нюанс.

Представь:

```
        etcd ❌

          │
          │
          ▼

       Node-1
          │
          ├── Pod A 🟢
          ├── Pod B 🟢
          └── Pod C 🟢
```

Уже запущенные workloads **не исчезают мгновенно только потому, что etcd стал недоступен**.

На Node продолжает работать:

```
kubelet
   │
   ▼
container runtime
   │
   ▼
containers
```

То есть:

```
etcd ❌

Pod A 🟢
Pod B 🟢
Pod C 🟢
```

могут продолжать работать.

---

# ⚠️ Но появляются проблемы

Если нужно изменить состояние:

```
Pod crashed
     │
     ▼
kubelet
     │
     ▼
API Server
     │
     ▼
etcd ❌
```

или:

```
Deployment
replicas = 3
```

и один Pod исчез:

```
Desired = 3
Actual  = 2
```

Controller должен сделать reconciliation.

Но Control Plane испытывает проблемы с сохранением/получением состояния.

Поэтому:

```
Existing workloads
        │
        ▼
могут продолжать работать

НО

Control Plane
        │
        ▼
❌ серьёзно деградирует
```

Вот почему etcd называют **критическим компонентом Control Plane**.

---

# 💀 14. Что если весь etcd недоступен?

Модель:

```
                    API Server
                         │
                         ▼
                    ┌─────────┐
                    │  etcd   │
                    │    ❌   │
                    └─────────┘
```

Разберём отдельно.

### `kubectl`

```
kubectl
   │
   ▼
API Server
   │
   ▼
etcd ❌
```

Операции, требующие чтения/изменения cluster state, будут нарушены.

---

### Scheduler

Scheduler должен работать с Kubernetes API и состоянием объектов.

Если Control Plane не может нормально получить/сохранить state:

```
Scheduler
    │
    ▼
API Server
    │
    ▼
etcd ❌
```

Нормальная работа Scheduler нарушается.

---

### Controllers

То же самое:

```
Controller
    │
    ▼
API Server
    │
    ▼
etcd ❌
```

Reconciliation начинает деградировать.

---

### Existing Pods

Самое интересное:

```
Node
 │
 ├── kubelet
 │
 ├── Pod A 🟢
 ├── Pod B 🟢
 └── Pod C 🟢
```

Они не зависят от постоянного обращения к etcd для каждого процесса внутри контейнера.

Поэтому уже запущенные workloads могут некоторое время продолжать работать.

---

### New Pods

А вот создание новых workload'ов требует работы Control Plane:

```
New Deployment
      │
      ▼
API Server
      │
      ▼
etcd ❌
```

Поэтому нормальное создание новых объектов и управление ими становится проблемным.

---

# 🧠 Главное различие

```
              etcd DOWN
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
 Control Plane         Existing Pods
       │                     │
       ▼                     ▼
     ❌ / degraded          🟢
```

Это **не означает**, что все контейнеры немедленно остановятся.

Но Kubernetes постепенно теряет возможность нормально **управлять и изменять состояние Cluster**.

# 👀 16. Watch

Теперь ещё одна важная возможность.

etcd поддерживает механизм **watch** — возможность получать уведомления об изменениях.

Простая модель:

```
Object changed
      │
      ▼
    Watch
      │
      ▼
 notification
```

Но Kubernetes-архитектуру нужно понимать правильно.

Не так:

```
etcd
 │
 ├──────► Controller
 ├──────► Scheduler
 └──────► kubelet
```

А концептуально:

```
                     etcd
                       │
                       ▼
                  API Server
                       │
                       │ Watch
                       ▼
                  Controllers
```

То есть Kubernetes-компоненты работают через **Kubernetes API**, а не строят произвольную прямую связь с etcd.

Это особенно важно для архитектурного мышления.

Происходит:

```
                    Developer
                        │
                        ▼
                     kubectl
                        │
                      HTTPS
                        │
                        ▼
                 ┌─────────────┐
                 │ API Server  │
                 └──────┬──────┘
                        │
          Authentication / Authorization
                        │
                    Admission
                        │
                    Validation
                        │
                        ▼
                    💾 etcd
                        │
                        ▼
                  Cluster State
                        │
                        ▼
                Desired State
                        │
                        ▼
                   Controller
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
                       Node
                        │
                        ▼
                     kubelet
                        │
                        ▼
                Container Runtime
                        │
                        ▼
                       Pod
```

А если etcd production HA:

```
                         API Server
                              │
                              ▼
                     ┌────────────────┐
                     │   etcd Leader  │
                     └───────┬────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
               etcd Follower     etcd Follower
                    │                 │
                    └────────┬────────┘
                             ▼
                          Quorum
                             │
                             ▼
                           Commit
```


## 🎯 Что именно изучаем

### 1. 💾 etcd Backup

Понять:

- что такое **etcd snapshot**;
- что именно сохраняется;
- зачем делать backup;
- как часто его делать;
- где хранить backup;
- почему нельзя хранить единственную копию рядом с etcd;
- что происходит с Kubernetes после потери etcd;
- что snapshot позволяет восстановить.


---
# 🎯 На дальнейшее изучение
### 2. 🔄 Snapshot & Restore

Нужно понимать полный lifecycle:

```
                NORMAL
                  │
                  ▼
                etcd
                  │
                  ▼
              Snapshot
                  │
                  ▼
            Backup Storage
                  │
                  │ 💥 Disaster
                  ▼
             etcd lost
                  │
                  ▼
              Restore
                  │
                  ▼
             etcd state
                  │
                  ▼
          Kubernetes state
```

Здесь особенно важно разобраться:

> **Что именно мы восстанавливаем из snapshot?**

И что **snapshot etcd не является backup всего Kubernetes workload/application data**.

---

### 3. 💥 Disaster Recovery

Разобрать сценарий:

```
                    Kubernetes
                        │
                        ▼
                       etcd
                        💥
                   DATA LOST
                        │
                        ▼
                Do we have backup?
                   /          \
                 YES           NO
                  │             │
                  ▼             ▼
               Restore       😱 Critical
                  │
                  ▼
             etcd recovered
                  │
                  ▼
          Cluster state restored
```

Особенно понять разницу:

```
etcd backup
     ≠
application backup
     ≠
persistent volume backup
```

---

# 🔐 4. etcd Security

Здесь изучаем:

```
API Server
     │
     │ TLS
     ▼
   etcd
```

И разобраться:

- TLS;
- client certificates;
- authentication;
- authorization;
- certificates;
- почему etcd нельзя просто выставить наружу.

---

# 🔑 5. Kubernetes Secrets

Очень важный Production-момент.

Мы знаем:

```
Secret
   │
   ▼
API Server
   │
   ▼
etcd
```

То есть:

> **Secrets Kubernetes хранятся в etcd.**

Поэтому защита etcd — это одновременно защита чувствительных данных Kubernetes.

И здесь важно понимать:

```
Secret
   │
   ▼
API Server
   │
   ▼
etcd
   │
   ▼
💾 Disk
```

Если данные на диске не защищены соответствующим образом, компрометация etcd storage становится серьёзной проблемой.

---

# 🔒 6. Encryption at Rest

Разберём:

```
             Secret
                │
                ▼
           API Server
                │
                ▼
       Encryption at Rest
                │
                ▼
             etcd
                │
                ▼
              💾 Disk
```

Главная идея:

> **Encryption at Rest защищает данные Kubernetes, когда они находятся в persistent storage.**

Важно понимать:

```
Encryption in Transit
        ↓
защищает передачу

Encryption at Rest
        ↓
защищает хранение
```

---

# 🏭 7. Production HA

И наконец соберём Production architecture:

```
                     ☸️ Control Plane

              ┌──────────────────────┐
              │                      │
              ▼                      ▼
         API Server 01         API Server 02
              │                      │
              └──────────┬───────────┘
                         │
                         ▼
                  ┌──────────────┐
                  │ etcd Cluster │
                  └──────┬───────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           etcd-1     etcd-2     etcd-3
            Leader     Follower   Follower
               \         |         /
                \        |        /
                 └─── Quorum ────┘
```

И здесь уже разбираем production-факторы:

- 3 vs 5 nodes;
- quorum;
- failure tolerance;
- latency между etcd nodes;
- disk I/O;
- network;
- resource isolation;
- backup;
- restore;
- monitoring;
- security.

---

# ⚠️ И самое главное — Failure Matrix