## 🗺️ Карта темы

```
                         📅 Scheduler
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
        1. Что это?      2. Как работает?   3. Node Selection
             │                │                │
             └────────────────┼────────────────┘
                              │
                              ▼
                     4. Scheduling Flow
                              │
                              ▼
                    5. Filter / Score
                              │
               ┌──────────────┼──────────────┐
               ▼              ▼              ▼
           Resources       Affinity       Taints
               │              │              │
               └──────────────┼──────────────┘
                              ▼
                       6. Binding
                              │
                              ▼
                     7. Pending Pods
                              │
                              ▼
                    8. Troubleshooting
                              │
                              ▼
                       9. Production
                              │
                              ▼
                       10. Interview
```

## 🎯 1. Что такое Kubernetes Scheduler?

**Простыми словами:** Scheduler — это диспетчер. Он не "запускает" Pod, он только решает **на какую Node этот Pod должен попасть**. Дальше работу делают другие компоненты.

```
                 Pod
                  │
                  │ "Мне нужна Node"
                  ▼
             🧠 Scheduler
                  │
          выбирает Node
                  │
                  ▼
             Worker Node
```

Границы ответственности — это первое, что должно "щёлкнуть" в голове:

```
Scheduler
   │
   └── выбирает Node          (решение "где")

kubelet
   │
   └── запускает Pod на Node  (исполнение "здесь")

Container Runtime
   │
   └── запускает Container    (реальный процесс)
```

Scheduler — это чистое **decision-making**, без единого байта фактического запуска контейнера. Это ключевая идея всей темы: он ничего не создаёт, он только присваивает Pod'у имя Node.

---

## 🏗️ 2. Где находится Scheduler?

Scheduler — часть **Control Plane**, наравне с API Server и etcd.

```
                    🧠 CONTROL PLANE
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   API Server            etcd            Scheduler
        │                                      │
        │                                      │
        └──────────────────┬───────────────────┘
                           │
                           ▼
                     Worker Nodes
```

Почему Scheduler — это Control Plane, а не kubelet-подобный компонент:

- kubelet работает **на каждой** Worker Node — это локальный агент.
- Scheduler работает **централизованно** — он видит весь кластер целиком (все Pods, все Nodes), и поэтому физически не может "жить" внутри одной Node.
- Scheduler узнаёт о состоянии кластера **только** через Kubernetes API (не читает диск Node, не спрашивает kubelet напрямую).

---

## 🔗 3. Как Scheduler взаимодействует с API Server?

Scheduler никогда не хранит собственное состояние кластера "в себе" на постоянной основе — он всегда сверяется с API Server (а тот, в свою очередь, — с etcd).

```
                       API Server
                       /        \
                      /          \
                     ▼            ▼
                Pod Objects    Node Objects
                     │            │
                     └─────┬──────┘
                           ▼
                       Scheduler
```

Обратный путь — как решение возвращается в кластер:

```
Scheduler
    │
    │ "Этот Pod → Node-02"
    ▼
API Server
    │
    ▼
Pod.spec.nodeName
```

**Важно:** Scheduler НЕ идёт напрямую к kubelet сказать "запусти Pod". Он просто записывает решение через API Server. kubelet сам следит (через watch) за Pod'ами, у которых `nodeName` стал равен его собственной Node — и тогда забирает Pod себе.

---

## 🔄 4. Scheduling Lifecycle

Полный путь Pod'а от `kubectl apply` до запущенного контейнера:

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
Pod created
    │
    │ nodeName = empty
    ▼
Pending
    │
    ▼
Scheduler
    │
    ▼
Find suitable Nodes
    │
    ▼
Select Node
    │
    ▼
Binding
    │
    ▼
API Server
    │
    ▼
Pod assigned to Node
    │
    ▼
kubelet
    │
    ▼
Container Runtime
    │
    ▼
Running Pod
```

Ключевой переход всей схемы:

```
Pod created
     ↓
nodeName = not assigned
     ↓
Scheduler
     ↓
nodeName = assigned
```

Всё, что делает Scheduler, сводится к одному полю: он заполняет `spec.nodeName`.

---

## 🧩 5. Почему Pod попадает в Pending?

```
Pod

metadata:
  name: backend

spec:
  containers:
    ...
```

После создания у Pod'а есть желаемое состояние, но нет физического места:

```
Pod
 │
 ├── Desired State ✅
 │
 └── Node Assignment ❌
```

```
nodeName = empty
       ↓
Pod Pending
       ↓
Scheduler должен выбрать Node
```

**Важно понимать:** Pending — это не всегда ошибка. Это нормальная промежуточная стадия жизненного цикла, которая обычно длится доли секунды. Проблемой она становится только тогда, когда Pod "застревает" в Pending надолго.

---

## 🔍 6. Как Scheduler выбирает Node?

Фундаментальная модель — два последовательных этапа:

```
                    Pod
                     │
                     ▼
               Scheduler
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
       Filter                  Score
          │                     │
          ▼                     ▼
  Suitable Nodes          Rank Nodes
          │                     │
          └──────────┬──────────┘
                     ▼
                Best Node
                     │
                     ▼
                  Binding
```

- **Filter** отвечает на вопрос: "Может ли Pod физически быть размещён на этой Node?" (да/нет)
- **Score** отвечает на вопрос: "Из тех Node, что подошли — какая лучше?" (ранжирование)

Это разделение — один из главных концептов всей темы: Filter отсеивает невозможное, Score выбирает оптимальное среди возможного.

---

## 🚫 7. Filter Phase

```
Pod
 │
 ├── needs 2 CPU
 ├── needs 4 GB RAM
 └── requires label: zone=west
```

```
Node-01          Node-02          Node-03
CPU: 1           CPU: 4           CPU: 8
RAM: 8 GB        RAM: 8 GB        RAM: 16 GB
zone: west       zone: east       zone: west
```

Результат Filter:

```
Node-01 ❌ CPU insufficient
Node-02 ❌ wrong zone
Node-03 ✅ suitable
```

Filter удаляет Node'ы, на которых Pod физически или по правилам не может быть размещён (не хватает ресурсов, не совпадают label'ы, есть непереносимый taint и т.д.).

---

## ⭐ 8. Score Phase

Допустим, все три Node прошли Filter:

```
Node-01 ✅
Node-02 ✅
Node-03 ✅
```

Scheduler должен выбрать лучшую из них:

```
Node-01 → score 50
Node-02 → score 80
Node-03 → score 95

                    ↓

                Node-03
```

Score НЕ отвечает на вопрос "можно ли сюда поставить Pod?" — на это уже ответил Filter. Score отвечает на вопрос: **"какая из подходящих Node предпочтительнее?"** (например, где меньше загрузка, где Pod'ы того же ReplicaSet ещё не стоят, и т.д.)

---

## 🧠 9. Scheduler Framework

Современная архитектура kube-scheduler построена как **pipeline из плагинов**, а не монолитный алгоритм:

```
                 kube-scheduler
                       │
                       ▼
              Scheduler Framework
                       │
       ┌───────────────┼────────────────┐
       ▼               ▼                ▼
     Filter           Score           Bind
       │               │                │
       ▼               ▼                ▼
  Feasibility      Preference       Assignment
```

- **Scheduler Framework** — набор "точек расширения" (extension points), через которые проходит каждый Pod при планировании.
- **Plugins** — конкретные реализации логики на каждой точке (например, `NodeResourcesFit`, `NodeAffinity`, `TaintToleration`, `PodTopologySpread`).
- Filter-плагины отвечают за фильтрацию, Score-плагины — за ранжирование, Bind-плагины — за фиксацию решения.

Практический смысл: если стандартной логики не хватает — можно писать/подключать свои плагины, не переписывая весь Scheduler с нуля.

---

## 💻 10. Resource Requests и Scheduler

Это один из самых важных практических разделов.

**Ключевая мысль:** Scheduler ориентируется на **resource requests**, а не на реальное текущее потребление ресурсов контейнером.

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
```

```
Pod requests:
CPU    = 0.5
Memory = 512Mi

        ↓

Scheduler ищет Node,
на которой достаточно allocatable resources.
```

Цепочка понятий:

```
Node Capacity
      ↓
Node Allocatable
      ↓
Pod Requests
      ↓
Can Pod fit?
```

- **Capacity** — физические ресурсы Node целиком.
- **Allocatable** — то, что реально доступно для Pod'ов (Capacity минус зарезервированное под систему/kubelet).
- Scheduler сравнивает сумму **requests** уже размещённых Pod'ов + requests нового Pod'а с Allocatable.


`limits` вступает в игру только **после** того, как Pod уже запущен — это ограничение времени выполнения (enforced kubelet/cgroups), а не критерий выбора Node.

---

## 🧮 11. CPU и Memory Scheduling — на пальцах

```
Node
CPU: 4
RAM: 8Gi

Already allocated:
CPU: 3
RAM: 6Gi

Pod requests:
CPU: 1
RAM: 2Gi
```

```
CPU:
3 + 1 = 4 ✅

RAM:
6 + 2 = 8Gi ✅
```

Теперь другой Pod:

```
Pod requests:
CPU: 2
RAM: 1Gi

CPU:
3 + 2 = 5 ❌
```

Node отсеивается по Filter — не хватает CPU allocatable. Scheduler всегда считает арифметику "уже занято + нужно новому ≤ allocatable".

---

## 🏷️ 12. Node Labels

```
Node
  │
  ├── zone=west
  ├── disk=ssd
  └── type=compute
```

```yaml
nodeSelector:
  disk: ssd
```

```
Pod
 │
 │ nodeSelector: disk=ssd
 ▼
Scheduler
 │
 ├── Node-01 → disk=hdd ❌
 ├── Node-02 → disk=ssd ✅
 └── Node-03 → disk=hdd ❌
```

```
Labels
   +
Selectors
   ↓
Node Selection
```

`nodeSelector` — самый простой (и самый грубый) способ ограничить размещение: строгое совпадение key=value, без "или", без "предпочтительно".

---

## 🧲 13. Node Affinity

Node Affinity — более выразительная версия nodeSelector, с поддержкой операторов (`In`, `NotIn`, `Exists` и т.д.) и, главное, с двумя уровнями строгости:

```
Pod
 │
 ▼
Node Affinity
 │
 ├── required
 └── preferred
```

- **required** (`requiredDuringSchedulingIgnoredDuringExecution`) — Node **обязательно** должна соответствовать условию.
- **preferred** (`preferredDuringSchedulingIgnoredDuringExecution`) — Node **желательно** должна соответствовать, но это не блокирует размещение.

```
required
   ↓
Filter

preferred
   ↓
Score
```

Это прямая связка с разделами 7–8: `required` работает как жёсткий фильтр, `preferred` — как бонус к очкам на этапе Score.

---

## 🚫 14. Taints и Tolerations

**Аналогия:** Taint — это табличка на двери Node: "Не входить (если у тебя нет пропуска)". Toleration — это "пропуск" у Pod'а.

```
Node
 │
 └── Taint
       │
       ▼
   "NoSchedule"
```

```
Pod
 │
 └── Toleration
       │
       ▼
    "Я могу сюда"
```

```
Node
  │
  └── taint
       │
       ▼
Pod ────────► ❌

Pod + matching toleration
       │
       ▼
       ✅
```

Три вида эффекта taint:

| Effect             | Смысл                                                                    |
| ------------------ | ------------------------------------------------------------------------ |
| `NoSchedule`       | Новые Pod'ы без toleration не будут размещены                            |
| `PreferNoSchedule` | Scheduler постарается избежать этой Node, но не гарантирует              |
| `NoExecute`        | Новые Pod'ы не размещаются, а уже работающие без toleration — выселяются |

**Частая ошибка:** toleration НЕ означает, что Pod обязан попасть именно на эту Node. Toleration лишь **разрешает** размещение там, если остальные условия (ресурсы, affinity и т.д.) тоже подходят. Taint/toleration — это про "запрет/разрешение", а не про "притяжение".

---

## 🔀 15. Pod Affinity / Anti-Affinity

Иногда важна не сама Node, а то, **какие Pod'ы уже на ней стоят**.

```
Pod A
  │
  │ affinity
  ▼
Pod B
```

```
Pod A
  │
  │ anti-affinity
  ▼
Pod B ❌
```

Пример affinity — держать связанные сервисы рядом:

```
Frontend
   │
   └── предпочитает находиться рядом с Backend
```

Пример anti-affinity — разносить реплики по разным Node для отказоустойчивости:

```
Replica 1 ── Node-01
Replica 2 ── Node-02
Replica 3 ── Node-03
```

Anti-affinity — один из главных инструментов, чтобы не получить ситуацию "уронили одну Node и потеряли все реплики сразу".

---

## 🌍 16. Topology Spread Constraints

Проблема, которую решает эта фича:

```
             Cluster
          /     |     \
        Node1  Node2  Node3

Pod1 ──► Node1
Pod2 ──► Node1
Pod3 ──► Node1
```

Все реплики оказались на одной Node — Score без явных ограничений мог посчитать её "лучшей" три раза подряд.

Желаемая модель:

```
Node1 → Pod1
Node2 → Pod2
Node3 → Pod3
```

Ключевые параметры:

- **topologyKey** — по какому измерению распределять: `zone`, `hostname` и т.д.
- **maxSkew** — максимально допустимая разница в количестве Pod'ов между доменами.
- **whenUnsatisfiable** — `DoNotSchedule` (жёстко, работает как Filter) или `ScheduleAnyway` (мягко, работает как Score).

Topology Spread Constraints — более гибкая и предсказуемая альтернатива pod anti-affinity для равномерного распределения.

---

## 🏷️ 17. Manual Scheduling

```yaml
spec:
  nodeName: node-01
```

```
Pod
 │
 ├── nodeName = node-01
 │
 ▼
API Server
 │
 ▼
kubelet on node-01
```

**Важно:** если `nodeName` задан вручную ещё на этапе создания Pod'а — обычный Scheduler вообще **не участвует** в выборе, потому что для него уже "нечего решать" (поле не пустое).

```
Normal:                    Manual:

Pod                        Pod
 ↓                          ↓
Scheduler                  nodeName
 ↓                          ↓
Node                       Node
```

---

## 🔄 18. Binding

Что происходит сразу после того, как Scheduler выбрал Node:

```
Scheduler
    │
    │ "Pod → Node-02"
    ▼
API Server
    │
    ▼
Pod.spec.nodeName = node-02
    │
    ▼
kubelet on Node-02
    │
    ▼
Container Runtime
    │
    ▼
Pod
```

**Binding** — это фиксация решения Scheduler'а: специальный API-объект/запрос, который атомарно проставляет `nodeName` у Pod'а через API Server. С этого момента решение необратимо записано в кластер (в etcd), и kubelet на выбранной Node может его увидеть.

---

## 👀 19. Scheduler и Watch

```
API Server
    │
    │ WATCH
    ▼
Scheduler
```

```
New Pod
   │
   ▼
API Server
   │
   │ event
   ▼
Scheduler
   │
   ▼
Schedule
```

Scheduler не опрашивает API Server поллингом в цикле "спросил — подождал — спросил снова". Он подписан на watch-поток событий об объектах Pod (и Node) — это часть общей event-driven природы Kubernetes: все контроллеры (и Scheduler в том числе) реагируют на изменения состояния, а не постоянно "дёргают" API.

---

## 💥 20. Что происходит, если Scheduler упал?

```
Scheduler ❌
```

```
Existing Pods
      │
      ▼
Running ✅

New Pods
      │
      ▼
Pending ⏳
      │
      ▼
No Scheduler
```

Разбор по компонентам:

- **Existing Pods** — продолжают работать как ни в чём не бывало: их уже запустил kubelet, Scheduler для их работы больше не нужен.
- **New Pods** — застревают в Pending, потому что некому назначить им Node.
- **kubelet** — продолжает работать независимо, следит за уже назначенными ему Pod'ами.
- **Controllers** (Deployment, ReplicaSet и т.д.) — продолжают создавать новые Pod-объекты по требованию (например, если Pod упал и нужно его пересоздать), но эти новые Pod'ы тоже просто копятся в Pending.

**Вывод:** Scheduler — не единственная точка отказа для уже запущенной нагрузки. Он критичен только для **новых** размещений.

---


## ⚠️ 21. Почему Pod может быть Pending?

| Причина              | Что происходит                                          |
| -------------------- | ------------------------------------------------------- |
| Недостаточно CPU     | Filter отсеивает все Node — не хватает allocatable CPU  |
| Недостаточно Memory  | Filter отсеивает все Node — не хватает allocatable RAM  |
| Node Selector        | Ни одна Node не имеет нужного label                     |
| Node Affinity        | Не выполнено `required`-условие ни на одной Node        |
| Taints               | На всех Node есть непереносимый taint                   |
| Pod Affinity         | Нет Node, где уже стоит "нужный сосед"                  |
| Anti-Affinity        | Все подходящие Node уже заняты "запрещённым соседом"    |
| Topology constraints | `DoNotSchedule` + maxSkew не позволяет разместить нигде |
| Все Nodes недоступны | NotReady, cordoned, drain и т.д.                        |
| Scheduler проблема   | Сам компонент не работает / перегружен                  |

```
Pod Pending
     │
     ▼
Scheduler
     │
     ▼
Filter
     │
     ▼
0 suitable Nodes
     │
     ▼
Pod остаётся Pending
```

---

## 🔎 22. Troubleshooting Scheduler

Практический алгоритм диагностики:

```
Pod Pending
    │
    ▼
kubectl get pod
    │
    ▼
kubectl describe pod
    │
    ▼
Events
    │
    ▼
Почему Scheduler не смог выбрать Node?
```

Полезные команды:

bash

```bash
kubectl get pods -o wide
kubectl describe pod <pod>
kubectl get nodes
kubectl describe node <node>
kubectl get events
```

Смотреть нужно на строку события:

```
Events:
  FailedScheduling
```

Типичное сообщение и его разбор:

```
0/3 nodes are available:
1 Insufficient cpu,
2 node(s) had untolerated taint
```

```
3 Nodes
 │
 ├── Node-01 → CPU ❌
 ├── Node-02 → Taint ❌
 └── Node-03 → CPU ❌

Suitable Nodes = 0
```

Читать такие сообщения нужно буквально: Kubernetes прямо перечисляет, сколько Node из скольких отсеялось и по какой причине — это почти всегда готовый ответ на вопрос "почему Pending".

---

## 🧪 23. Практика (лабораторная)

1. Создать Deployment с несколькими replicas.
2. Посмотреть размещение:

bash

```bash
   kubectl get pods -o wide
```

3. Посмотреть доступные Node:

bash

```bash
   kubectl get nodes
```

4. Создать Pod с явными requests:

yaml

```yaml
   resources:
     requests:
       cpu: "..."
       memory: "..."
```

5. Навесить label на Node:

bash

```bash
   kubectl label node <node> disk=ssd
```

6. Использовать nodeSelector:

yaml

```yaml
   nodeSelector:
     disk: ssd
```

7. Проверить результат размещения.
8. Специально создать ситуацию, где Pod не может быть запланирован (например, попросить больше CPU, чем есть на любой Node), и разобрать:

bash

```bash
   kubectl describe pod <pod>
```

найти в Events строку `FailedScheduling` и объяснить её своими словами.

---

## 🔬 24. Under the Hood

```
                       New Pod
                          │
                          ▼
                  Scheduler Queue
                          │
                          ▼
                       Filter
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
           Node-01     Node-02     Node-03
              ❌          ✅           ✅
                          │
                          ▼
                        Score
                          │
                    ┌─────┴─────┐
                    ▼           ▼
                 Node-02     Node-03
                   60           90
                                │
                                ▼
                            Node-03
                                │
                                ▼
                             Bind
                                │
                                ▼
                           API Server
```

Последовательность внутри Scheduler:

1. **Queue** — новые/неразмещённые Pod'ы попадают в очередь на планирование (приоритизированную).
2. **Filter** — прогон каждой Node через набор Filter-плагинов; остаются только допустимые.
3. **Score** — прогон оставшихся Node через Score-плагины; каждый плагин выставляет баллы, они суммируются (с весами).
4. **Select** — выбирается Node с максимальным итоговым баллом.
5. **Bind** — решение фиксируется через API Server.

Не нужно знать это на уровне исходного кода — но нужно уверенно держать в голове именно эту последовательность стадий.

---

## 🧠 25. Scheduler vs Controller vs kubelet

| Компонент  | Главный вопрос                  |
| ---------- | ------------------------------- |
| Scheduler  | На какую Node поставить Pod?    |
| Controller | Что должно существовать?        |
| kubelet    | Как запустить Pod на этой Node? |
| Runtime    | Как запустить Container?        |

```
Controller
    │
    │ "Нужен Pod"
    ▼
API Server
    │
    ▼
Scheduler
    │
    │ "Pod → Node-02"
    ▼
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

Это разделение ответственности — одна из ключевых идей архитектуры Kubernetes вообще: каждый компонент отвечает за один узкий вопрос и общается с остальными только через API Server.

---

## 🏭 26. Scheduler в Production

```
                 Control Plane
                      │
             ┌────────┴────────┐
             ▼                 ▼
        Scheduler-01      Scheduler-02
             │                 │
             └────────┬────────┘
                      ▼
                 Leader Election
```

- В production обычно запускают **несколько инстансов** kube-scheduler для отказоустойчивости (HA).
- Но активно принимает решения только **один лидер** (leader election через lease-объект в API), остальные — в режиме standby.
- **Почему не могут работать все одновременно:** если два Scheduler'а одновременно решат разместить два разных Pod'а на одну и ту же Node с ограниченными ресурсами — они могут "не увидеть" решение друг друга и одновременно "зарезервировать" одни и те же ресурсы, что приведёт к перегрузке Node. Leader election исключает эту гонку.
- При большом количестве Pod'ов/Node важна производительность самого алгоритма — поэтому Scheduler не всегда проверяет вообще все Node (например, использует sampling подмножества Node при большом кластере), чтобы не деградировать по времени планирования.

---

## 🧩 27. Custom Scheduling

```
Default Scheduler
       │
       ▼
Scheduler Framework
       │
       ├── Plugins
       ├── Filter
       ├── Score
       └── Bind
```

- **Scheduler Profiles** — можно настроить несколько именованных конфигураций Scheduler'а (например, один профиль оптимизирован под batch-нагрузку, другой — под latency-sensitive сервисы), и Pod может явно указать, каким профилем его планировать.
- **Scheduler Plugins** — можно писать собственные Filter/Score/Bind плагины под специфичную бизнес-логику размещения.
- Зачем это может понадобиться: специфичные требования (GPU-топология, кастомные метрики загрузки, сложная бизнес-логика co-location), которые стандартные плагины не покрывают.
- В **подавляющем большинстве** случаев стандартного Scheduler'а с nodeAffinity/taints/topology spread более чем достаточно — custom scheduling это скорее нишевый production-кейс, а не типичная практика.

---

## ⚠️ 28. Типичные ошибки (заблуждения)

```
❌ Scheduler запускает Containers
        ↓
✅ Scheduler только выбирает Node; запускает kubelet + Container Runtime
```

```
❌ Scheduler создаёт Pods
        ↓
✅ Pod создают Controllers (Deployment/ReplicaSet/…) через API Server
```

```
❌ Scheduler работает на Worker Node
        ↓
✅ Scheduler — компонент Control Plane
```

```
❌ Scheduler выбирает Node только по свободному CPU
        ↓
✅ Учитывает CPU, память, affinity, taints, topology и десятки плагинов
```

```
❌ limits — главный параметр для Scheduler
        ↓
✅ Scheduler ориентируется на requests; limits применяется уже во время выполнения
```

```
❌ Toleration заставляет Pod попасть на Node
        ↓
✅ Toleration только разрешает размещение, не притягивает к ней
```

```
❌ nodeSelector и nodeAffinity — одно и то же
        ↓
✅ nodeAffinity — более выразительная версия, с required/preferred и операторами
```

```
❌ Pending всегда означает поломку
        ↓
✅ Pending — нормальная кратковременная стадия lifecycle
```

```
❌ Scheduler напрямую общается с kubelet
        ↓
✅ Всё взаимодействие идёт только через API Server
```

```
❌ Scheduler напрямую пишет в etcd
        ↓
✅ Пишет только через API Server, который уже сам работает с etcd
```

```
❌ Если Scheduler упал — все Pods остановятся
        ↓
✅ Уже запущенные Pods продолжают работать; страдают только НОВЫЕ размещения
```

---

## 🎤 29. Interview Questions

### Junior

- Что такое Kubernetes Scheduler?
- Где он работает?
- За что он отвечает?
- Что происходит с новым Pod после создания?
- Что такое Pending?

### Middle

- Как Scheduler выбирает Node?
- Что такое Filter?
- Что такое Score?
- Что такое Binding?
- Как Scheduler взаимодействует с API Server?
- Что такое resource requests?
- Чем requests отличаются от limits?
- Что такое nodeSelector?
- Что такое nodeAffinity?
- Что такое taint?
- Что такое toleration?
- Почему Pod может остаться Pending?

### Middle+

- Как работает Scheduling Framework?
- Как Scheduler узнаёт о новых Pods?
- Почему Scheduler не обращается напрямую к kubelet?
- Что произойдёт, если Scheduler упадёт?
- Как работает Scheduler HA?
- Как работают Filter и Score plugins?
- Как topology constraints влияют на scheduling?
- Как anti-affinity помогает распределять replicas?
- Как диагностировать FailedScheduling?
- Как Scheduler использует resource requests?
- Почему limits не являются главным фактором при scheduling?

**Пример разбора одного Middle+ вопроса** ("Что произойдёт, если Scheduler упадёт?"):

- Короткий ответ: уже запущенные Pod'ы продолжат работать, новые будут копиться в Pending.
- Подробно: Scheduler нужен только на этапе присвоения `nodeName`. kubelet и Container Runtime от него не зависят в рантайме.
- ASCII: см. раздел 20.
- Production example: при недоступности Scheduler в момент скачка нагрузки (HPA создаёт новые реплики) — новые Pod'ы будут копиться в Pending до восстановления лидера Scheduler (обычно секунды при штатном HA-развёртывании с leader election).

---

## 🗺️ 30. Финальная архитектурная схема

```
                         ☸️ Kubernetes Cluster

                              Client
                                │
                                ▼
                            API Server
                                │
                                ▼
                               etcd
                                │
                                ▼
                          Desired State
                                │
                                ▼
                              Pod
                         nodeName = empty
                                │
                                ▼
                         📅 Scheduler
                                │
                       ┌────────┴────────┐
                       │                 │
                    Filter             Score
                       │                 │
                       ▼                 ▼
                 Suitable Nodes    Best Node
                       │                 │
                       └────────┬────────┘
                                ▼
                             Binding
                                │
                                ▼
                            API Server
                                │
                                ▼
                         Pod → Node-02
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

---

## 🏆 31. Если запомнить только 10 вещей

1. Scheduler выбирает Node для Pod.
2. Scheduler не запускает Container.
3. Scheduler работает в Control Plane.
4. Scheduler взаимодействует только с API Server (не с kubelet, не с etcd напрямую).
5. Pod без назначенной Node находится в Pending.
6. Filter определяет, какие Node вообще подходят.
7. Score определяет, какая из подходящих Node предпочтительнее.
8. Binding закрепляет решение — Pod окончательно привязан к Node.
9. Resource requests — ключевой фактор размещения (не limits).
10. Taints, Tolerations, Affinity и Topology Constraints — инструменты тонкого управления размещением.

---

## 🎯 Итоговая ментальная модель

```
Pod
 ↓
Scheduler
 ↓
Filter
 ↓
Score
 ↓
Node
 ↓
Binding
 ↓
kubelet
 ↓
Container Runtime
 ↓
Running Pod
```

Три голоса кластера:

- **Controller:** "Мне нужен Pod."
- **Scheduler:** "Этот Pod должен работать на Node-02."
- **kubelet:** "Я запускаю его на Node-02."
- **Container Runtime:** "Я запускаю Container."