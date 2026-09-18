
# 🧠 1. Что такое Kubernetes API Server?

Начнём с самой важной мысли.

> **API Server — центральная точка взаимодействия с Kubernetes API.**

Если совсем по-человечески:

### Представь Kubernetes как большую компанию

Есть:

- 👨‍💻 Developer
- 🤖 Scheduler
- 🔄 Controllers
- 🖥️ kubelet
- 🧰 kubectl
- 💾 etcd

Но им нужно **общаться между собой**.

И Kubernetes не позволяет каждому компоненту ходить напрямую к базе данных.

Вместо этого есть:

```
                 ☸️ Kubernetes
                      │
                      ▼
              ┌───────────────┐
              │ kube-apiserver │
              └───────┬───────┘
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
    kubectl       Controller      Scheduler
       │              │              │
       └──────────────┼──────────────┘
                      │
                      ▼
                    etcd
```

Поэтому хорошая аналогия:

> 🚪 **API Server — центральная дверь Kubernetes Cluster.**

Через эту дверь проходят запросы к Kubernetes API.

Но аналогия имеет ограничение.

API Server — **не просто HTTP-прокси**.

Он выполняет важнейшую работу:

```
Request
   │
   ▼
Authentication
   │
   ▼
Authorization
   │
   ▼
Admission
   │
   ▼
Validation
   │
   ▼
Persistence
   │
   ▼
etcd
```

То есть API Server фактически является **контрольной точкой**, через которую Kubernetes принимает, проверяет и сохраняет изменения состояния кластера.

---

# 🏗️ 2. Где API Server находится в Architecture?

Сначала общая картина:

```
                         ☸️ Kubernetes Cluster

                    🧠 CONTROL PLANE
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
   kube-apiserver         etcd          Scheduler
          │
          │
          ▼
 Controller Manager
          │
          ▼
     Worker Nodes
```
Но эта схема немного обманчива.

Правильнее думать вот так:

```
                         API Server
                       /     |      \
                      /      |       \
                     ▼       ▼        ▼
                Scheduler Controllers kubelet
                    │          │         │
                    └──────────┼─────────┘
                               │
                               ▼
                              etcd
```

### Почему API Server в центре?

Потому что практически все основные компоненты Kubernetes взаимодействуют через Kubernetes API.

Например:

```
kubectl
   │
   ▼
API Server
   │
   ▼
etcd
```
Но также:

```
Controller
   │
   ▼
API Server
   │
   ▼
etcd
```

И:

```
Scheduler
   │
   ▼
API Server
```

И:

```
kubelet
   │
   ▼
API Server
```

---

## 💡 Главная архитектурная идея

Запомни:

> **Kubernetes API — это основной интерфейс взаимодействия с Cluster State.**

А:

> **API Server — реализация этого интерфейса на стороне Control Plane.**

А:

> **etcd — persistent storage для состояния Kubernetes.**

То есть:

```
          Kubernetes API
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
         Cluster State
```

---

# 🔗 3. Кто взаимодействует с API Server?

Вот это особенно важно.

> ❗ **API Server — НЕ только для `kubectl`.**

```
                         kube-apiserver
                              │
        ┌─────────────┬───────┼────────┬──────────────┐
        │             │       │        │              │
        ▼             ▼       ▼        ▼              ▼
     kubectl      Scheduler Controllers kubelet   External
                                                     Clients
```

Разберём.

| Клиент           | Зачем обращается                             |
| ---------------- | -------------------------------------------- |
| `kubectl`        | Создание, чтение, изменение объектов         |
| Scheduler        | Получение Pods и назначение Node             |
| Controllers      | Наблюдение и изменение объектов              |
| kubelet          | Получение информации о Pod и отправка Status |
| External clients | Работа с Kubernetes API через SDK/API        |

---

## `kubectl`

Например:

```bash
kubectl get pods
```

Логически:

```
kubectl
   │
   │ HTTP/HTTPS
   ▼
API Server
   │
   ▼
Kubernetes API
   │
   ▼
Pods
```

---

## Controller

Controller постоянно смотрит на состояние Kubernetes.

Например:

```
Deployment
replicas: 3
```

Но фактически существует:

```
2 Pods
```

Controller видит:

```
Desired = 3
Actual  = 2
```

И делает:

```
create Pod
```

Но Controller **не идёт напрямую в etcd**.

Он обращается:

```
Controller
    │
    ▼
API Server
    │
    ▼
etcd
```

---

# 🌐 4. Что такое Kubernetes API?

Теперь важный переход.

Kubernetes API — это не какая-то абстрактная штука.

Это интерфейс, через который Kubernetes предоставляет доступ к своим объектам.

```
Kubernetes API
│
├── Pods
├── Deployments
├── Services
├── Nodes
├── ConfigMaps
├── Secrets
├── Namespaces
└── Custom Resources
```
Каждый такой объект имеет определённую структуру.

Например:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend

spec:
  replicas: 3
```
Разберём:

```
apiVersion
    │
    └── API Group + Version

kind
    │
    └── Тип объекта

metadata
    │
    └── Информация об объекте

spec
    │
    └── Желаемое состояние
```

А после создания Kubernetes также получает:

```
status:
  readyReplicas: 3
```

---

# 💻 6. Что происходит после `kubectl apply`?

Вот здесь начинается самое интересное.

Допустим, у нас:

```
kubectl apply -f deployment.yaml
```

Многие представляют:

```
kubectl
   ↓
API Server
   ↓
Pod
```
❌ Это неправильная модель.

Правильнее:

```
Developer
    │
    │ kubectl apply
    ▼
  kubectl
    │
    │ HTTPS
    ▼
┌──────────────────┐
│   API Server     │
└────────┬─────────┘
         │
         ├── Authentication
         │
         ├── Authorization
         │
         ├── Admission
         │
         ├── Validation
         │
         ▼
     API Object
         │
         ▼
        etcd
```

После этого начинается уже другой процесс:

```
etcd
 │
 │ state changed
 ▼
Controllers
 │
 ▼
ReplicaSet
 │
 ▼
Pod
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
Container
```

### 🔥 Самая важная мысль

> **API Server не запускает Pod.**

Он принимает желаемое состояние и делает его доступным через Kubernetes API.

Дальше другие компоненты реагируют на изменение.

---

# 🔍 7. Request Lifecycle

Теперь посмотрим **внутрь API Server**.

```
HTTP Request
     │
     ▼
┌───────────────┐
│  API Server   │
└───────┬───────┘
        │
        ▼
 Authentication
        │
        ▼
 Authorization
        │
        ▼
 Admission
        │
        ▼
 Validation
        │
        ▼
 Persistence
        │
        ▼
      etcd
```
Разберём каждый этап.

---

## 🔐 Authentication

Первый вопрос:

> **Кто ты?**

Например:

```
Request
   │
   ▼
Authentication
   │
   ├── Certificate
   ├── Token
   ├── ServiceAccount
   └── OIDC
   │
   ▼
Identity
```

Например:

```
Request
   │
   ▼
Authentication
   │
   ▼
User = developer
```

---

# 🛡️ Authorization

Теперь API Server спрашивает:

> **Что этому пользователю разрешено делать?**

```
User
 │
 ▼
Authentication
 │
 ▼
Identity
 │
 ▼
Authorization
 │
 ▼
RBAC
 │
 ▼
ALLOW / DENY
```

Например:

```
User: developer

Allowed:
    get pods
    create deployments

Denied:
    delete nodes
```

В RBAC это выглядит примерно так:

```
User
 │
 ▼
Role / ClusterRole
 │
 ▼
RoleBinding / ClusterRoleBinding
 │
 ▼
Permissions
```

Важнейшая разница

```
Authentication
      ↓
"Кто ты?"

Authorization
      ↓
"Что тебе можно?"
```

---

# 🚪 8. Admission Control

После того как Kubernetes понял:

```
Кто ты?
```
и:
```
Можно ли тебе это делать?
```

возникает следующий вопрос:

> **Можно ли этот объект принять в Cluster?**

```
Authentication
       ↓
Authorization
       ↓
Admission Control
       ↓
Validation
       ↓
etcd
```

Admission может:

### ✏️ Изменить объект

Например:

```
Developer
    │
    ▼
Pod
    │
    ▼
Admission
    │
    ▼
Добавить label
```

### 🚫 Или отклонить

Например:

```
Pod
 │
 ▼
Admission
 │
 ▼
privileged container
 │
 ▼
❌ DENY
```
Есть два основных типа:

```
Admission
│
├── Mutating
│      └── может изменить объект
│
└── Validating
       └── может принять / отклонить
```


---

# 💾 9. API Server ↔ etcd

Теперь можно собрать одну из самых важных связей:

```
Client
   │
   ▼
API Server
   │
   ▼
etcd
```

### API Server

Отвечает за:

```
API
Authentication
Authorization
Admission
Validation
Request handling
```

### etcd

Отвечает за:

```
Persistent Cluster State
```

Упрощённо:

```
Kubernetes API
      │
      ▼
 API Server
      │
      ▼
    etcd
      │
      ▼
Cluster State
```

### Запомни

> **API Server — интерфейс доступа к состоянию Cluster.**

> **etcd — хранилище этого состояния.**

Именно поэтому обычный Kubernetes-компонент не должен просто взять и написать:

```
Controller → etcd
```

Вместо этого:

```
Controller
    │
    ▼
API Server
    │
    ▼
etcd
```

API Server является общей точкой контроля доступа к Kubernetes API.

---

# 👀 10. Watch API

Теперь одна из самых красивых частей Kubernetes.

Как Controller узнаёт, что объект изменился?

Можно было бы постоянно спрашивать:

```
"Изменился?"

"Изменился?"

"Изменился?"

"Изменился?"
```

Это называется polling.

Kubernetes активно использует другой подход — **Watch**.

```
Controller
    │
    │ WATCH
    ▼
API Server
    │
    │
    ▼
Object changed
    │
    ▼
Event
    │
    ▼
Controller reacts
```

Например:

```
Deployment changed
       │
       ▼
API Server
       │
       ▼
Watch Event
       │
       ▼
Deployment Controller
       │
       ▼
ReplicaSet updated
       │
       ▼
Pods created / removed
```

### Почему Watch полезен?

Потому что компоненту не нужно постоянно спрашивать API Server:

```
"Что изменилось?"
```

API Server сообщает:

```
"Объект изменился."
```

Получается модель:

```
        ┌──────────────┐
        │ API Server   │
        └──────┬───────┘
               │
               │ Event
               ▼
        ┌──────────────┐
        │ Controller   │
        └──────┬───────┘
               │
               ▼
             React
```

Это одна из основ **event-driven reconciliation architecture** Kubernetes.

# 🔄 11. Controllers и Scheduler

Теперь соберём Control Plane:

```
                 API Server
                 /        \
                ▼          ▼
         Controller      Scheduler
              │              │
              ▼              ▼
        Desired State     Pod → Node
```

### Controller

Controller:

```
GET / WATCH
    │
    ▼
Objects
    │
    ▼
Compare:
Desired vs Actual
    │
    ▼
Action
    │
    ▼
API Server
```

### Scheduler

Scheduler:

```
Watch Pods
    │
    ▼
Pod без Node
    │
    ▼
Select Node
    │
    ▼
API Server
    │
    ▼
Pod.spec.nodeName
```

То есть Scheduler не запускает контейнер.

Он принимает решение:

> **На какой Node должен попасть Pod?**

---

# ⚙️ 12. API Server ↔ kubelet

Очень важное взаимодействие:

```
API Server
    │
    │ Pod information
    ▼
 kubelet
    │
    ▼
Container Runtime
    │
    ▼
Container
```

Но направление также обратное:

```
kubelet
    │
    │ Status
    ▼
API Server
    │
    ▼
Pod.status
```
Итого:

```
             API Server
              ↕
            kubelet
              │
              ▼
       Container Runtime
              │
              ▼
          Containers
```

# 💻 13. Практика

Теперь самое полезное — увидеть API Server своими глазами.

### Информация о Cluster

```bash
kubectl cluster-info
```

Какие API Resources существуют?

```
kubectl api-resources
```

Например, ты увидишь:

```
NAME        SHORTNAMES   APIVERSION
pods        po           v1
deployments deploy       apps/v1
services    svc          v1
```

### Какие API Versions доступны?

```
kubectl api-versions
```

---

### Версия API Server

```
kubectl get --raw /version
```

---

### Core API

```
kubectl get --raw /api
```

---

### API Groups

```
kubectl get --raw /apis
```

---

### Посмотреть взаимодействие `kubectl`

Очень полезно:

```
kubectl get pods -v=6
```

Попробуй также:

```
kubectl get pods -v=8
```

Ты увидишь, что за красивой командой:

```
kubectl get pods
```

на самом деле скрывается HTTP-взаимодействие с Kubernetes API.

---

# 🌐 14. REST API

Концептуально:

```
kubectl
   │
   ▼
HTTP / HTTPS
   │
   ▼
Kubernetes API
   │
   ▼
API Server
```

Например:

```
GET /api/v1/namespaces/default/pods
```

Получить Pods.

```
POST /api/v1/namespaces/default/pods
```

Создать Pod.

```
DELETE /api/v1/namespaces/default/pods/backend
```

Удалить Pod.

Поэтому:

> **`kubectl` — всего лишь один из клиентов Kubernetes API.**

Другим клиентом может быть:

```
Python client
Go client
Java client
Terraform
Custom Operator
CI/CD system
External application
```

---

# 🏭 15. API Server в Production

В Production обычно не хочется иметь:

```
             API Server
                 💥
                 │
              Cluster
                 ❌
```

Поэтому API Server можно запускать в нескольких экземплярах:

```
                    Load Balancer
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
        API Server 01         API Server 02
              │                     │
              └──────────┬──────────┘
                         ▼
                        etcd
```

Например:

```
kubectl
   │
   ▼
Load Balancer
   │
   ├──── API Server 01
   │
   └──── API Server 02
```

Если:

```
API Server 01 💥
```

Load Balancer может отправлять запросы:

```
API Server 02
```

### Важный момент

**HA API Server ≠ HA etcd**

Это разные проблемы.

Можно иметь:

```
2 API Servers
```

но если:

```
etcd 💥
```

Control Plane всё равно получает серьёзную проблему.

---

# 💥 16. Что будет, если API Server упадёт?

Очень хороший interview-вопрос.

Представим:

```
API Server 💥
```

Важно разделить:

```
Existing Workloads
        VS
Control Plane Operations
```

### ❌ Что пострадает?

В первую очередь операции, которым нужен Kubernetes API:

```
kubectl ❌
Controllers ❌
Scheduler ❌
создание новых объектов ❌
изменение объектов через API ❌
```

### 🟢 Что может продолжать работать?

Уже запущенные workload'ы не обязательно мгновенно остановятся.

Например:

```
Node
 │
 ▼
kubelet
 │
 ▼
Container Runtime
 │
 ▼
Running Container
```

Уже запущенный контейнер не зависит от того, что пользователь прямо сейчас выполняет:

```
kubectl get pods
```

### Поэтому:

```
API Server DOWN
       │
       ├── Existing workload
       │        ↓
       │     может продолжать работать
       │
       └── Control Plane
                ↓
          серьёзно нарушен
```

Но со временем отсутствие API Server начинает влиять и на управление workload'ами, поскольку Controllers и kubelet теряют возможность нормально синхронизироваться через API.

---

# ⚠️ 17. Типичные ошибки

### ❌ Ошибка №1

> `kubectl` напрямую работает с etcd.

Правильно:

```
kubectl
   ↓
API Server
   ↓
etcd
```

---

### ❌ Ошибка №2

> API Server запускает Pod.

Нет.

```
API Server
   ↓
Cluster State

Controller
   ↓
Pod objects

Scheduler
   ↓
Node selection

kubelet
   ↓
Container Runtime
```

---

### ❌ Ошибка №3

> API Server = Scheduler

Нет.

```
API Server
    │
    ├── принимает API requests
    ├── auth
    ├── admission
    ├── validation
    └── persistence

Scheduler
    │
    └── выбирает Node для Pod
```

---

### ❌ Ошибка №4

> Authentication и Authorization — одно и то же.

Нет:

```
Authentication
    ↓
WHO?

Authorization
    ↓
WHAT CAN YOU DO?
```

---

### ❌ Ошибка №5

> Только kubectl использует API Server.

Нет:

```
kubectl
Controllers
Scheduler
kubelet
Operators
Terraform
CI/CD
External clients
```

---

### ❌ Ошибка №6

> etcd — это API Server.

Нет.

```
API Server = API + control point

etcd = persistent storage
```

---

# 🔎 18. Troubleshooting API Server

Если:

```
kubectl
```

не работает, не надо сразу думать:

> "Kubernetes умер."

Идём по цепочке:

```
kubectl не работает
       │
       ▼
API Server доступен?
       │
    ┌──┴──┐
    ▼     ▼
   YES    NO
    │      │
    ▼      ▼
 Auth?   Network?
 RBAC?   LB?
 Cert?   API Server?
```

### Проверяем Cluster

```
kubectl cluster-info
```

### Проверяем health

```
kubectl get --raw /healthz
```

### Readiness

```
kubectl get --raw /readyz
```

### Liveness

```
kubectl get --raw /livez
```

---

### ⚠️ `componentstatuses`

Старая команда:

```
kubectl get componentstatuses
```

Для современных Kubernetes её не стоит использовать как основной способ диагностики.

Лучше ориентироваться на:

```
kubectl get --raw /healthz
kubectl get --raw /readyz
kubectl get --raw /livez
```

---

# 🔬 19. Under the Hood

Теперь соберём всё вместе.

```
                    HTTP Request
                         │
                         ▼
                  ┌─────────────┐
                  │ API Server  │
                  └──────┬──────┘
                         │
                         ▼
                  Authentication
                         │
                         ▼
                  Authorization
                         │
                         ▼
                 Admission Control
                         │
                         ▼
                     Validation
                         │
                         ▼
                    Persistence
                         │
                         ▼
                        etcd
                         │
                         ▼
                      Response
```

Например:

```
kubectl apply -f deployment.yaml
```

превращается концептуально в:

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
   ├── Кто ты?
   │      ↓
   │   Authentication
   │
   ├── Можно ли?
   │      ↓
   │   Authorization
   │
   ├── Можно ли изменить объект?
   │      ↓
   │   Admission
   │
   ├── Корректен ли объект?
   │      ↓
   │   Validation
   │
   └── Сохраняем
          ↓
         etcd
```

А потом начинается reconciliation:

```
             etcd
              │
              ▼
        API Server
              │
        ┌─────┴─────┐
        ▼           ▼
   Controller    Scheduler
        │           │
        ▼           ▼
    ReplicaSet    Node
        │
        ▼
       Pods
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

# 🎤 20. Interview

## Junior

### 1. Что такое API Server?

**Коротко:** центральный компонент Kubernetes Control Plane, предоставляющий Kubernetes API.

**Главная мысль:**

```
Clients
   ↓
API Server
   ↓
Cluster State
```

---

### 2. Где находится API Server?

В:

```
Control Plane
```

---

### 3. Зачем нужен API Server?

Для взаимодействия с Kubernetes API и управления состоянием объектов Cluster.

---

### 4. Кто использует API Server?

```
kubectl
Controllers
Scheduler
kubelet
External clients
```

---

### 5. Что такое Kubernetes API?

Интерфейс, через который клиенты взаимодействуют с Kubernetes Objects и состоянием Cluster.

---

# 🟡 Middle

### 6. Что происходит после `kubectl apply`?

```
kubectl
 ↓
API Server
 ↓
Authentication
 ↓
Authorization
 ↓
Admission
 ↓
Validation
 ↓
etcd
```

После этого Controllers / Scheduler / kubelet реагируют на изменения.

---

### 7. Как API Server взаимодействует с etcd?

```
API Server
     ↓
    etcd
```

API Server является основным интерфейсом доступа Kubernetes к persistent state.

---

### 8. Authentication vs Authorization?

```
Authentication → WHO?
Authorization  → WHAT CAN YOU DO?
```

---

### 9. Что такое Admission Controller?

Компонент/механизм, который участвует в обработке объекта после authorization и до его сохранения.

Может:

```
modify
или
reject
```

---

### 10. Что такое Watch?

Механизм Kubernetes API, позволяющий клиенту получать уведомления об изменениях объектов.

---

# 🔴 Middle+

### 11. Почему компоненты не работают напрямую с etcd?

Потому что API Server является централизованной точкой API-доступа, где применяются:

```
Authentication
Authorization
Admission
Validation
API semantics
```

---

### 12. Что произойдёт внутри API Server?

```
HTTP Request
 ↓
Authentication
 ↓
Authorization
 ↓
Admission
 ↓
Validation
 ↓
Persistence
 ↓
etcd
```

---

### 13. Что произойдёт, если API Server станет недоступен?

Главное разделение:

```
Control Plane Operations
        ↓
       ❌

Existing workloads
        ↓
может продолжать работать
```

Но Controllers, Scheduler и нормальная синхронизация через API будут нарушены.

---

### 14. Почему Watch лучше постоянного polling?

Потому что вместо постоянных запросов:

```
"Что изменилось?"
"Что изменилось?"
"Что изменилось?"
```

клиент получает события:

```
Object changed
      ↓
Event
      ↓
React
```

---

### 15. Как API Server участвует в reconciliation loop?

Он предоставляет общий API, через который Controllers:

```
WATCH objects
      ↓
read state
      ↓
compare desired/actual
      ↓
write changes
```

---

# 🗺️ Финальная архитектурная схема

Теперь можешь держать в голове **всю картину целиком**:

```
                          ☸️ Kubernetes Cluster

                               Clients
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                 kubectl                    Controllers
                    │                           │
                    └─────────────┬─────────────┘
                                  ▼
                         ┌─────────────────┐
                         │  kube-apiserver │
                         └────────┬────────┘
                                  │
                  ┌───────────────┼───────────────┐
                  │               │               │
                  ▼               ▼               ▼
          Authentication   Authorization    Admission
                  │               │               │
                  └───────────────┼───────────────┘
                                  ▼
                              Validation
                                  │
                                  ▼
                                etcd
                                  │
                                  ▼
                           Cluster State
                                  │
                  ┌───────────────┼───────────────┐
                  │               │               │
                  ▼               ▼               ▼
             Scheduler       Controllers       kubelet
                  │               │               │
                  │               │               ▼
                  │               │        Container Runtime
                  │               │               │
                  ▼               ▼               ▼
                Node             Pods         Containers
```

---

# 🏆 Если запомнить только 10 вещей

### 1️⃣

> **API Server — центральная точка взаимодействия с Kubernetes API.**

### 2️⃣

> **`kubectl` — всего лишь один из клиентов API Server.**

### 3️⃣

> **API Server не запускает Containers напрямую.**

### 4️⃣

> **API Server взаимодействует с etcd для хранения состояния Cluster.**

### 5️⃣

> **Authentication отвечает на «кто ты?».**

### 6️⃣

> **Authorization отвечает на «что тебе можно?».**

### 7️⃣

> **Controllers и Scheduler взаимодействуют с Cluster через API Server.**

### 8️⃣

> **kubelet также взаимодействует с API Server.**

### 9️⃣

> **Watch позволяет компонентам реагировать на изменения состояния.**

### 🔟

> **Kubernetes постоянно пытается привести Actual State к Desired State.**

---

# 🧠 Главная модель, которую нужно унести

Если на собеседовании тебя спросят:

> **«Объясни Kubernetes API Server»**

не начинай с:

> "Это компонент, который принимает команды kubectl."

Лучше сразу нарисуй:

```
                  Clients
                     │
                     ▼
              ┌─────────────┐
              │ API Server  │
              └──────┬──────┘
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
      Auth       Admission      Validation
                     │
                     ▼
                    etcd
                     │
                     ▼
               Cluster State
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
  Controllers    Scheduler       kubelet
       │             │             │
       └─────────────┴─────────────┘
                     │
                     ▼
                  Workload
```

И объясни:

> **API Server — центральная точка координации через Kubernetes API. Он принимает запросы, аутентифицирует и авторизует их, пропускает через admission и validation, сохраняет состояние через etcd и предоставляет API, через который Controllers, Scheduler, kubelet и другие клиенты взаимодействуют с Cluster.**