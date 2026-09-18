
> **Pod — минимальная единица deployment и scheduling в Kubernetes.**

---

## 🎯 1. Что такое Pod?

Начнём с главного:

> **Pod — это минимальная вычислительная единица Kubernetes, которую Kubernetes размещает на Node.**

Важно:

> **Pod ≠ Container.**

Container — это запущенное приложение.

Pod — это **оболочка Kubernetes вокруг одного или нескольких контейнеров**, которые должны жить и работать вместе.

Простейшая модель:

```
Kubernetes
    │
    ▼
   Pod
    │
    ▼
Container
```

На Node это выглядит так:

```
Worker Node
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

То есть Kubernetes не говорит:

```
"Запусти этот Container на Node"
```

Он работает с:

```
"Запусти этот Pod на Node"
```

А уже внутри Pod находятся Containers.

---

# 🧠 2. Главная ментальная модель

Представь гостиничный номер.

```
Container = человек
Pod       = гостиничный номер
Node      = гостиница
Cluster   = сеть гостиниц
```

Один человек может жить в номере:

```
Pod
└── Application
```

Но иногда в одном номере живут несколько тесно связанных людей:

```
Pod
├── Application
└── Sidecar
```

Они находятся в одной общей среде.

Технически:

```
                 🧩 POD
        ┌─────────────────────┐
        │                     │
        │   Container A       │
        │                     │
        │   Container B       │
        │                     │
        │   Shared Network    │
        │   Shared Volumes    │
        │                     │
        └─────────────────────┘
```

Главная идея:

> Containers внутри одного Pod не являются полностью независимыми.

Они могут разделять:

- Network Namespace
- Pod IP
- Volumes
- localhost
- определённую инфраструктурную среду Pod

---

# 🏗️ 3. Из чего состоит Pod

Ментальная модель:

```
Pod
│
├── Container(s)
│
├── Network Namespace
│
├── IP Address
│
├── Volumes
│
├── Metadata
│   ├── Name
│   ├── Labels
│   └── Annotations
│
└── Pod Spec
```

### Container(s)

Это непосредственно приложения.

Например:

```
Pod
└── nginx
```

или:

```
Pod
├── application
└── proxy
```

---

### Network Namespace

Один из самых важных моментов.

Containers внутри одного Pod используют **общий Network Namespace**.

Поэтому у Pod фактически одна общая сеть:

```
Pod IP = 10.244.1.15

┌─────────────────────────────┐
│            Pod              │
│                             │
│  Container A                │
│       │                     │
│       └── localhost:8000    │
│                             │
│  Container B                │
│       │                     │
│       └── localhost:9000    │
│                             │
└─────────────────────────────┘
```

Поэтому Container B может обратиться к Container A:

```
http://localhost:8000
```

Почему?

Потому что они находятся в одном Network Namespace.

---

### Volumes

Pod может предоставлять Volume нескольким контейнерам:

```
Container A
      │
      ▼
   Volume
      ▲
      │
Container B
```

Это позволяет контейнерам обмениваться файлами.

---

### Metadata

Pod имеет метаданные:

```
metadata:
  name: backend
  labels:
    app: backend
```

Labels особенно важны для взаимодействия с другими Kubernetes-объектами.

Например:

```
Pod
labels:
    app=backend
        │
        ▼
Service
selector:
    app=backend
```

---

# 📦 4. Один Pod — один Container?

**Нет.**

Возможны оба варианта.

### Обычно

```
Pod
└── Application
```

Это самый распространённый вариант.

Например:

```
Pod
└── Django API
```

---

### Несколько Containers

```
Pod
├── Application
└── Sidecar
```

Например:

```
Pod
├── Application
└── Logging Sidecar
```

или:

```
Pod
├── Application
└── Proxy
```

Такой дополнительный контейнер называется **Sidecar**.

Идея:

```
Application
     │
     ├── работает
     │
     └── получает помощь от Sidecar
```

Например Sidecar может заниматься:

- proxy;
- логированием;
- сбором данных;
- дополнительной обработкой трафика.

Но нельзя без причины помещать два независимых приложения в один Pod.

Плохая модель:

```
Pod
├── Django
└── PostgreSQL
```

если эти приложения не должны иметь общий lifecycle и тесную связь.

Лучше:

```
Pod
└── Django

Pod
└── PostgreSQL
```

---

# 🌐 5. Networking внутри Pod

Это одна из ключевых концепций Kubernetes.

Представим:

```
Node
│
└── Pod
    │
    ├── Container A
    │
    └── Container B
```

Pod получает IP:

```
Pod IP: 10.244.1.15
```

Оба контейнера используют сетевое пространство Pod.

```
                 Pod
        IP: 10.244.1.15
                 │
        ┌────────┴────────┐
        │                 │
 Container A        Container B
        │                 │
        └──── localhost ──┘
```

Если:

```
Container A
listens :8000
```

то:

```
Container B
→ localhost:8000
```

может обратиться к нему.

### Почему?

Потому что:

```
Container A
      │
      ├── same Network Namespace
      │
Container B
```

Это фундаментальная идея Pod.

---

# 🔌 6. Как Pod получает IP?

Pod получает собственный IP через Kubernetes networking / CNI.

Упрощённо:

```
Node
│
├── Pod A → 10.244.1.10
│
├── Pod B → 10.244.1.11
│
└── Pod C → 10.244.1.12
```

Но Pod IP **не является постоянным**.

Например:

```
Pod A
IP: 10.244.1.10
      │
      │ delete
      ▼
     💀
      │
      ▼
New Pod
IP: 10.244.1.25
```

Поэтому приложение не должно говорить:

```
"Я всегда подключаюсь к 10.244.1.10"
```

Вместо этого используется:

```
Pod
  ↓
Service
  ↓
Stable endpoint
```

---

# 🌐 7. Pod и Service

Service предоставляет стабильную точку доступа к изменяющимся Pod.

```
                  Service
                     │
             selector: app=api
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
        Pod A      Pod B      Pod C
```

Service смотрит на Labels:

```
labels:
  app: api
```

и выбирает Pods через:

```
selector:
  app: api
```

Поэтому:

> **Pod — временный экземпляр приложения.**

> **Service — стабильная точка доступа к группе Pods.**

---

# 🔄 8. Lifecycle Pod

Упрощённый lifecycle:

```
Pod created
     │
     ▼
  Pending
     │
     ▼
 Scheduled
     │
     ▼
Container starting
     │
     ▼
 Running
     │
     ├──────────────┐
     ▼              ▼
 Succeeded        Failed
```

Основные состояния:

| Status      | Что означает                            |
| ----------- | --------------------------------------- |
| `Pending`   | Pod создан, но ещё не полностью запущен |
| `Running`   | Pod находится в работе                  |
| `Succeeded` | Все контейнеры успешно завершились      |
| `Failed`    | Контейнеры завершились с ошибкой        |
| `Unknown`   | Kubernetes не может получить состояние  |

### Важный момент

`Running` **не означает автоматически**, что приложение готово принимать traffic.

Например:

```
Pod
│
├── Container started ✅
│
└── Application initialization...
```

Pod уже может быть:

```
Running
```

но приложение ещё не готово.

Для этого используется:

```
Readiness Probe
```

---

# ❤️ 9. Readiness vs Liveness

Очень важно не путать.

```
                 Pod
                  │
         ┌────────┴────────┐
         ▼                 ▼
    Liveness            Readiness
         │                 │
         ▼                 ▼
    App alive?       Can receive traffic?
         │                 │
         ▼                 ▼
      Restart?           Traffic?
```

## Liveness

Вопрос:

> **Приложение вообще живо?**

Если приложение зависло, Kubernetes может перезапустить контейнер.

---

## Readiness

Вопрос:

> **Приложение готово принимать traffic?**

Например:

```
Application starting
       │
       ▼
Readiness = false
       │
       ▼
Service не отправляет traffic
       │
       ▼
Application ready
       │
       ▼
Readiness = true
       │
       ▼
Traffic → Pod
```

Главная мысль:

```
Liveness  → "Ты жив?"
Readiness → "Ты готов?"
```

---

# 💥 10. Что происходит при падении Container?

Очень важная разница:

> **Container упал ≠ Pod обязательно исчез.**

Например:

```
Pod
│
└── Container 💥
        │
        ▼
     kubelet
        │
        ▼
 Container restart
```

kubelet на Node следит за состоянием контейнеров.

Если политика рестарта это позволяет, контейнер будет перезапущен.

### restartPolicy

Основные варианты:

```
Always
OnFailure
Never
```

Для обычных долгоживущих приложений наиболее характерен:

```
restartPolicy: Always
```

То есть:

```
Container
   │
   💥
   │
   ▼
Restart
   │
   ▼
Running
```

При этом сам Pod может продолжать существовать.

---

# 💀 11. Что происходит при удалении Pod?

Допустим:

```
kubectl delete pod backend-xxx
```

Происходит:

```
kubectl delete pod
        │
        ▼
      Pod 💀
        │
        ▼
Controller
        │
        ▼
Desired State != Actual State
        │
        ▼
New Pod created
```

Но здесь есть очень важный нюанс.

### Кто создаёт новый Pod?

Если Pod принадлежит:

```
Deployment
    ↓
ReplicaSet
    ↓
Pod
```

то ReplicaSet увидит:

```
Desired = 3
Actual  = 2
```

и создаст новый Pod.

```
Deployment
     │
     ▼
ReplicaSet
     │
     ├── Pod A
     ├── Pod B
     └── Pod C 💀
              │
              ▼
         New Pod C
```

Но если ты создал Pod напрямую:

```
apiVersion: v1
kind: Pod
```

то никакой Deployment/ReplicaSet не будет обязан его восстанавливать.

```
kubectl create pod
       │
       ▼
      Pod
       │
       💀
       │
       ▼
    Nothing
```

Поэтому Production Pods обычно не создают вручную.

---

# 🧩 12. Pod и Deployment

Основная связь:

```
Deployment
     │
     ▼
ReplicaSet
     │
     ▼
   Pods
```

Например:

```
Deployment
replicas: 3
      │
      ▼
ReplicaSet
      │
 ┌────┼────┐
 ▼    ▼    ▼
Pod  Pod  Pod
```

Deployment отвечает за управление желаемым состоянием.

Например:

```
replicas: 3
```

означает:

> Я хочу, чтобы работало 3 экземпляра Pod.

Если один исчез:

```
3 Pods
  │
  ├── Pod A
  ├── Pod B
  └── Pod C 💀
```

ReplicaSet создаёт новый:

```
3 Pods
  │
  ├── Pod A
  ├── Pod B
  └── Pod D
```

---

# 💾 13. Volumes

Filesystem контейнера обычно является временным.

Поэтому:

```
Container
    │
    ▼
Container Filesystem
    │
    💀
    │
    ▼
Data lost
```

Volume позволяет вынести данные за пределы обычного filesystem контейнера.

```
Pod
│
├── Container A
│       │
│       └──── mount
│
├── Container B
│       │
│       └──── mount
│
└── Volume
```

Несколько контейнеров могут использовать один Volume:

```
Container A
      │
      ▼
   Volume
      ▲
      │
Container B
```

На этом уровне достаточно запомнить:

> **Volume позволяет Pod предоставлять storage контейнерам.**

`PersistentVolume` и `PersistentVolumeClaim` лучше изучать отдельно.

---

# 🔐 14. Почему Pod является единицей scheduling?

Scheduler выбирает Node **для Pod**, а не отдельно для каждого Container.

```
Pod
├── Container A
└── Container B
```

Scheduler не может сделать:

```
Container A → Node 1
Container B → Node 2
```

для одного Pod.

Они должны находиться вместе:

```
Node
└── Pod
    ├── Container A
    └── Container B
```

Именно поэтому Containers одного Pod должны быть тесно связаны.

Можно запомнить:

> **Pod — минимальная единица scheduling.**

---

# ⚙️ 15. Resources

Pod/Container могут иметь resource requirements:

```
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"

  limits:
    cpu: "500m"
    memory: "512Mi"
```

Ментальная модель:

```
Pod
 │
 ├── requests
 │       │
 │       ▼
 │   Scheduler
 │
 └── limits
         │
         ▼
      Runtime
       / Kernel
```

### Request

Минимальное количество ресурса, которое Pod запрашивает для scheduling.

Например:

```
memory request = 128Mi
```

Scheduler учитывает это при выборе Node.

---

### Limit

Максимальное ограничение ресурса.

Например:

```
memory limit = 512Mi
```

Если контейнер потребляет слишком много памяти, он может быть завершён с:

```
OOMKilled
```

---

# 📍 16. Как Pod попадает на Node?

Теперь соберём всё вместе.

```
kubectl apply
      │
      ▼
 API Server
      │
      ▼
    etcd
      │
      ▼
   Scheduler
      │
      ▼
 Node selected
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
 Pod Running
```

Главное:

> **API Server принимает объект Pod.**

> **etcd хранит состояние кластера.**

> **Scheduler выбирает Node.**

> **kubelet на Node отвечает за запуск Pod.**

---

# 🔍 17. Under the Hood

Теперь посмотрим глубже:

```
Developer
    │
    │ kubectl apply
    ▼
API Server
    │
    ▼
  etcd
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

### API Server

Главная точка взаимодействия с Kubernetes API.

```
kubectl
   │
   ▼
API Server
```

---

### etcd

Хранилище состояния Kubernetes.

Упрощённо:

```
Kubernetes State
       │
       ▼
      etcd
```

---

### Scheduler

Решает:

> **На какой Node поместить этот Pod?**

---

### kubelet

Работает на каждой Worker Node.

Он следит за тем, чтобы Pod на Node находился в нужном состоянии.

```
Node
│
└── kubelet
      │
      ▼
 Container Runtime
```

---

### CRI

Container Runtime Interface.

Это интерфейс, через который kubelet взаимодействует с container runtime.

---

### containerd

Container runtime, который управляет жизненным циклом контейнеров.

---

### runc

Низкоуровневый runtime, который непосредственно создаёт и запускает контейнерный процесс с использованием Linux primitives.

Поэтому цепочка:

```
kubelet
   ↓
 CRI
   ↓
containerd
   ↓
 runc
   ↓
Container
```

---

# 🧪 18. Практика

Создадим простой Pod:

```
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:latest
```

Применяем:

```
kubectl apply -f pod.yaml
```

Проверяем:

```
kubectl get pods
```

Более подробно:

```
kubectl get pods -o wide
```

Здесь можно увидеть:

```
NAME        READY   STATUS    IP            NODE
nginx-pod   1/1     Running   10.244.1.15   worker-1
```

---

## 🔎 Посмотреть подробности

```
kubectl describe pod nginx-pod
```

Полезно для диагностики:

```
Events
Containers
Node
IP
Volumes
Conditions
```

---

## 📜 Посмотреть logs

```
kubectl logs nginx-pod
```

---

## 💻 Зайти внутрь контейнера

```
kubectl exec -it nginx-pod -- sh
```

Теперь ты находишься внутри контейнера.

Например:

```
hostname
```

или:

```
curl localhost
```

---

## 💀 Удалить Pod

```
kubectl delete pod nginx-pod
```

После этого:

```
kubectl get pods
```

Если Pod был создан напрямую:

```
nginx-pod
   │
   💀
   │
   ▼
не восстановится
```

Это отличный эксперимент для понимания разницы между:

```
Pod
```

и:

```
Deployment → ReplicaSet → Pod
```

---

# 🔎 19. Troubleshooting Pod

Базовый алгоритм:

```
Pod не работает
      │
      ▼
kubectl get pod
      │
      ▼
    Status
      │
 ┌────┼──────────────────┐
 ▼    ▼                  ▼
Pending CrashLoopBackOff ImagePullBackOff
 │      │                  │
 ▼      ▼                  ▼
describe logs          image/registry
```

---

## `Pending`

Pod существует, но не может нормально перейти к запуску.

Проверяем:

```
kubectl describe pod <pod>
```

Особенно:

```
Events
```

Возможные причины:

- нет подходящей Node;
- недостаточно ресурсов;
- проблемы с scheduling;
- volume не может быть подключён.

---

## `CrashLoopBackOff`

Контейнер запускается и снова падает.

```
Container
   │
   ▼
 Start
   │
   💥
   │
   ▼
Restart
   │
   ▼
 Start
   │
   💥
```

Проверяем:

```
kubectl logs <pod>
```

и:

```
kubectl describe pod <pod>
```

---

## `ImagePullBackOff`

Kubernetes не может получить image.

Например:

```
image:
  my-registry/backend:v42
```

Проблема может быть в:

- неправильном имени image;
- неправильном tag;
- registry;
- credentials;
- network.

---

## `ErrImagePull`

Самостоятельная ошибка получения image.

Проверяем:

```
kubectl describe pod <pod>
```

---

## `CreateContainerError`

Kubernetes получил image, но не смог корректно создать контейнер.

Смотрим:

```
kubectl describe pod <pod>
```

и Events.

---

## `OOMKilled`

Container превысил доступную память и был завершён.

Например:

```
memory limit = 512Mi

Application
    │
    ▼
600Mi
    │
    💥
    ▼
OOMKilled
```

Проверяем:

```
kubectl describe pod <pod>
```

---

# ⚠️ 20. Типичные ошибки

### ❌ Ошибка №1

> Pod = Container

Правильно:

```
Pod
└── Container
```

---

### ❌ Ошибка №2

> Pod = VM

Нет.

Pod не является виртуальной машиной.

```
VM
└── OS
    └── Application

Pod
└── Container(s)
```

---

### ❌ Ошибка №3

> Pod IP постоянный

Нет.

```
Pod A → 10.244.1.10
   ↓
delete
   ↓
Pod B → 10.244.1.25
```

Для стабильного доступа:

```
Service
```

---

### ❌ Ошибка №4

> Service = Pod

Нет:

```
Service
   │
   ├── Pod
   ├── Pod
   └── Pod
```

---

### ❌ Ошибка №5

> Можно положить любые приложения в один Pod

Нет.

Containers внутри Pod должны иметь причину находиться вместе.

---

### ❌ Ошибка №6

> Running = приложение готово

Не обязательно.

Для этого:

```
Readiness Probe
```

---

### ❌ Ошибка №7

> Container упал → Pod исчез

Нет.

```
Container 💥
     │
     ▼
kubelet
     │
     ▼
restart
```

---

### ❌ Ошибка №8

> Kubernetes всегда восстановит Pod

Нет.

Зависит от того, кто управляет Pod.

```
Deployment
    ↓
ReplicaSet
    ↓
Pod
```

Если удалить Pod, ReplicaSet создаст новый.

Но:

```
Standalone Pod
```

сам по себе не обязан восстанавливаться.

---

# 🎤 21. Interview Questions

## Junior

### 1. Что такое Pod?

**Коротко:**

Pod — минимальная единица deployment/scheduling Kubernetes, содержащая один или несколько контейнеров.

**Практически:**

```
Pod
└── Application Container
```

---

### 2. Чем Pod отличается от Container?

Container запускает приложение.

Pod предоставляет контейнеру Kubernetes execution environment.

```
Pod
└── Container
```

---

### 3. Что находится внутри Pod?

Основные элементы:

```
Containers
Network
Volumes
Metadata
Spec
```

---

### 4. Может ли Pod содержать несколько Containers?

Да.

```
Pod
├── Application
└── Sidecar
```

---

### 5. Что такое Pod IP?

IP-адрес сетевого пространства Pod.

Он не является стабильным endpoint.

---



# Middle

### 6. Почему Pod является минимальной единицей deployment?

Потому что Kubernetes планирует и размещает на Node именно Pod.

```
Scheduler
   ↓
 Pod
   ↓
 Node
```

---

### 7. Как Containers внутри Pod взаимодействуют?

Они используют общий Network Namespace.

Поэтому могут обращаться друг к другу через:

```
localhost
```

---

### 8. Что происходит при падении Container?

kubelet обнаруживает проблему, а дальше поведение зависит от `restartPolicy`.

При `Always` контейнер обычно будет перезапущен.

---

### 9. Что происходит при удалении Pod?

Если Pod принадлежит ReplicaSet/Deployment:

```
Pod deleted
    ↓
ReplicaSet detects difference
    ↓
New Pod
```

Если это standalone Pod — новый Pod автоматически не обязан создаваться.

---

### 10. Как Pod связан с Deployment?

```
Deployment
    ↓
ReplicaSet
    ↓
Pods
```

---

### 11. Как Pod связан с Service?

Service использует Labels/Selectors для выбора Pods:

```
Service
selector: app=api
       │
       ▼
Pods
label: app=api
```

---

### 12. Что такое Readiness Probe?

Проверка:

> Готово ли приложение принимать traffic?

---

### 13. Что такое Liveness Probe?

Проверка:

> Живо ли приложение?

Если нет, контейнер может быть перезапущен.

---

### 14. Что такое restartPolicy?

Политика поведения контейнеров при завершении:

```
Always
OnFailure
Never
```

---

# Middle+

### 15. Как Pod создаётся внутри Kubernetes?

```
kubectl
  ↓
API Server
  ↓
etcd
  ↓
Scheduler
  ↓
Node
  ↓
kubelet
  ↓
CRI
  ↓
containerd
  ↓
runc
  ↓
Container
```

---

### 16. Как Scheduler выбирает Node?

Он анализирует доступные Nodes и ограничения Pod, включая resource requests и другие scheduling constraints.

---

### 17. Почему Pod IP непостоянный?

Потому что Pod является относительно эфемерной сущностью.

При recreation может появиться новый Pod с новым IP.

---

### 18. Что происходит с Pod при падении Node?

Сам Pod на этой Node становится недоступным. Если Pod управляется контроллером, Kubernetes может создать replacement Pod на другой подходящей Node.

---

### 19. Почему несколько Containers используют один Network Namespace?

Потому что они являются частью одного Pod и должны иметь общую сетевую среду.

---

### 20. Почему Pod — единица scheduling?

Потому что Scheduler выбирает Node для всего Pod целиком.

---

### 21. Что происходит при превышении Memory Limit?

Container может быть завершён с:

```
OOMKilled
```

---

### 22. Pod restart vs Pod recreation

Это очень важный вопрос.

**Restart:**

```
Pod
└── Container 💥
        ↓
    restart
```

Pod остаётся тем же объектом.

**Recreation:**

```
Old Pod 💀
     ↓
New Pod
```

Это уже другой Pod.

У него может быть:

- другой UID;
- другой IP;
- другое имя, если оно генерируется контроллером.

---

# 🧠 22. Pod vs Container vs Node

|                                  |                                                    |                                           |                                     |
| -------------------------------- | -------------------------------------------------- | ----------------------------------------- | ----------------------------------- |
|                                  | Container                                          | Pod                                       | Node                                |
| Что это?                         | Запущенное приложение/процесс в контейнерной среде | Единица Kubernetes, содержащая контейнеры | Машина, на которой запускаются Pods |
| Где находится?                   | Внутри Pod                                         | На Node                                   | В Cluster                           |
| Имеет IP?                        | Использует сеть Pod                                | Да, Pod IP                                | Может иметь Node IP                 |
| Может содержать другие сущности? | Нет                                                | Да, Containers                            | Да, Pods                            |
| Единица scheduling?              | Нет                                                | **Да**                                    | Нет                                 |
| Кто управляет?                   | Container Runtime / kubelet                        | Kubernetes controllers/kubelet            | Kubernetes                          |
| Может быть пересоздан?           | Да                                                 | Да                                        | Тоже может быть заменён             |

### Простая аналогия

```
Cluster = город
Node    = здание
Pod     = квартира
Container = приложение/житель внутри квартиры
```

Главное:

```
Node
 │
 ├── Pod
 │    ├── Container
 │    └── Container
 │
 └── Pod
      └── Container
```

---

# 🗺️ 23. Финальная визуализация

```
                        ☸️ Kubernetes Cluster
                                │
                ┌───────────────┴───────────────┐
                │                               │
          Control Plane                    Worker Node
                                                │
                                         ┌──────┴──────┐
                                         │             │
                                        Pod           Pod
                                         │             │
                                  ┌──────┴──────┐      │
                                  │             │      │
                             Application     Sidecar  Container
                                  │             │
                                  └──────┬──────┘
                                         │
                              Shared Network Namespace
                                         │
                                   Shared Volumes
                                         │
                                         ▼
                                      Pod IP
```

Связь объектов:

```
                     Deployment
                          │
                          ▼
                      ReplicaSet
                          │
                 ┌────────┼────────┐
                 ▼        ▼        ▼
               Pod A    Pod B    Pod C
                 │        │        │
                 └────────┼────────┘
                          │
                       Service
                          │
                          ▼
                       Clients
```

---

# 🏆 24. Если запомнить только 10 вещей

### 1.

> **Pod ≠ Container.**

Pod — Kubernetes-обёртка и единица управления контейнерами.

### 2.

> **Pod — минимальная единица scheduling.**

Scheduler выбирает Node для Pod целиком.

### 3.

```
Pod
└── Container
```

Один Container в Pod — самый распространённый вариант.

### 4.

```
Pod
├── App
└── Sidecar
```

Несколько Containers нужны, когда они тесно связаны.

### 5.

> **Containers внутри Pod разделяют Network Namespace.**

Поэтому они могут обращаться друг к другу через `localhost`.

### 6.

> **Pod имеет собственный IP.**

Но этот IP не гарантированно постоянный.

### 7.

> **Для стабильного доступа используется Service.**

```
Client
  ↓
Service
  ↓
Pods
```

### 8.

> **Container может упасть, а Pod продолжить существовать.**

kubelet может перезапустить контейнер.

### 9.

> **Удаление Pod не всегда означает конец приложения.**

Если Pod принадлежит Deployment:

```
Deployment
   ↓
ReplicaSet
   ↓
New Pod
```

### 10.

Главная мысль:

> **Pod — это минимальная Kubernetes-единица, внутри которой один или несколько тесно связанных контейнеров получают общую инфраструктурную среду и совместно планируются на одной Node.**

---

# 🎯 Итоговая mental model

Если на собеседовании тебя попросят:

> **«Что такое Pod?»**

Не начинай с длинного определения.

Скажи:

> **Pod — минимальная единица scheduling в Kubernetes. Обычно внутри него находится один application container, но Pod может содержать несколько тесно связанных контейнеров. Контейнеры одного Pod разделяют Network Namespace и могут использовать общие Volumes. Pod получает собственный IP, но этот IP эфемерный, поэтому для стабильного доступа используется Service. Обычно Pods не создают вручную — ими управляют Deployment и ReplicaSet.**

И затем можешь нарисовать:

```
                    Deployment
                        │
                        ▼
                    ReplicaSet
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
           Pod A      Pod B      Pod C
             │          │          │
          ┌──┴──┐       │          │
          │     │       │          │
         App  Sidecar  App        App
          │
          └── Shared Network
                    │
                  Pod IP
                    │
                    ▼
                 Service
                    │
                    ▼
                  Client
```