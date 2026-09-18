---
topic: docker
subtopic: container-runtime
level: middle
status: done
interview_relevant: true
related: [[OCI]], [[containerd]], [[runc]], [[Docker-Engine]]
date_created: 2026-07-18
---

# 🏃 Container Runtime

## 1. Определение

**Container Runtime** — программный компонент, который непосредственно отвечает за создание и управление жизненным циклом контейнеров на уровне операционной системы. Это зонтичный термин, под которым скрываются **два разных уровня** абстракции — важно чётко их различать.

> [!NOTE] Простыми словами
> "Container runtime" — как слово "двигатель": может означать и весь автомобильный мотор в сборе (высокий уровень), и конкретно поршневой блок внутри него (низкий уровень). В контейнерах то же самое — есть high-level runtime (управляет образами, API, жизненным циклом) и low-level runtime (буквально создаёт изолированный процесс через syscalls).

**Зачем был создан:**
- Нужен был отдельный от Docker слой, который занимается **только** запуском/остановкой контейнеров — чтобы этот слой можно было переиспользовать в других системах (Kubernetes, Podman) без зависимости от всего Docker Engine.

**Какую проблему решает:**
- Разделяет ответственность: "что запускать и как управлять образами" (high-level) от "как физически создать изолированный процесс" (low-level).

---

## 2. Как это работает внутри — два уровня runtime

### High-level runtime
- Управляет **полным жизненным циклом**: pull образов, хранение, снапшоты файловой системы, сеть, API для внешних клиентов (Docker, Kubernetes через CRI).
- Примеры: **[[03 containerd]]**, **CRI-O**.
- Не создаёт контейнер напрямую — делегирует это low-level runtime.

### Low-level runtime
- Занимается **только** непосредственным созданием изолированного процесса: настройка namespaces, cgroups, монтирование rootfs, exec процесса.
- Реализует **OCI Runtime Specification** (см. [[01 OCI]]).
- Примеры: **[[04 Runc]]** (эталонная реализация), crun, gVisor (runsc), kata-runtime.
- Запускается, выполняет свою работу и завершается — не резидентный процесс (кроме containerd-shim, который технически отдельный компонент, следящий за уже созданным процессом).

> [!IMPORTANT] Частая путаница на собеседованиях
> Когда спрашивают "что такое container runtime" — важно уточнить, о каком уровне речь. Ответ "runc" будет неполным, если вопрос подразумевал containerd, и наоборот. Хороший ответ показывает, что ты знаешь про **оба** уровня и разницу между ними.

---

## 3. Архитектура — карта всей экосистемы runtime

```
┌─────────────────────────────────────────────────────────────┐
│                     Оркестраторы / клиенты                     │
│         Docker CLI          Kubernetes (kubelet)                │
└──────────┬─────────────────────────┬──────────────────────────┘
           │                          │ CRI (Container Runtime Interface)
           ▼                          ▼
     ┌───────────┐            ┌─────────────┐
     │  dockerd   │            │  CRI-O /     │
     │            │            │  containerd  │
     └─────┬─────┘            └──────┬──────┘
           │                          │
           └──────────┬───────────────┘
                       ▼
              ┌─────────────────┐
              │   containerd      │  ◀── High-level runtime
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │  containerd-shim  │
              └────────┬────────┘
                       ▼
              ┌─────────────────┐
              │  runc / crun /     │  ◀── Low-level runtime (OCI)
              │  gVisor / kata     │
              └────────┬────────┘
                       ▼
                 Linux Kernel
```

| Уровень            | Отвечает за                                       | Примеры                  |
| ------------------ | ------------------------------------------------- | ------------------------ |
| High-level runtime | Образы, снапшоты, API, сеть, жизненный цикл       | containerd, CRI-O        |
| Low-level runtime  | Непосредственное создание процесса через syscalls | runc, crun, gVisor, kata |

---

## 4. Жизненный цикл (контейнера через призму runtime)

1. **Pull/подготовка образа** — high-level runtime (containerd) скачивает и подготавливает слои.
2. **Формирование OCI bundle** — containerd генерирует `config.json` + `rootfs/`.
3. **Create** — low-level runtime (runc) создаёт namespaces/cgroups, но не запускает пользовательский процесс.
4. **Start** — runc запускает процесс, сразу завершает свою работу.
5. **Мониторинг** — containerd-shim следит за процессом, репортит статус выше по цепочке.
6. **Stop/Delete** — high-level runtime инициирует остановку (сигналы), low-level runtime (или напрямую shim) выполняет фактическую очистку namespaces/cgroups.

---

## 5. Основные понятия

### CRI (Container Runtime Interface)
- **Что это**: gRPC-протокол, через который **Kubernetes kubelet** взаимодействует с container runtime, не завися от конкретной реализации.
- **Зачем нужен**: до появления CRI (2016) Kubernetes был жёстко завязан на Docker через `dockershim` — CRI позволил Kubernetes работать с любым совместимым runtime (containerd, CRI-O) единообразно.
- **Важно**: CRI — это не OCI. CRI — протокол между kubelet и high-level runtime; OCI — стандарт формата образа и поведения low-level runtime. Они на разных уровнях абстракции, но оба нужны для полной картины.

### Shim
- **Что это**: тонкий процесс-посредник между high-level runtime и low-level runtime, который остаётся резидентным после того, как low-level runtime завершил создание контейнера.
- **Зачем нужен**: развязать жизненный цикл контейнера от жизненного цикла high-level runtime — если containerd перезапустится, shim продолжает следить за уже запущенным процессом.
- Подробнее → [[03 containerd]]

### Sandboxed runtime
- **Что это**: категория low-level runtime, добавляющих дополнительный слой изоляции сверх стандартных namespaces/cgroups (gVisor — через user-space перехват syscalls, kata — через lightweight VM).
- **Когда используется**: мультитенантные среды, выполнение недоверенного кода (например, serverless-платформы, CI runners для чужого кода).

---

## 6. Практический пример

**Минимальный пример** — проверить, какой high-level и low-level runtime используются в системе:
```bash
# High-level runtime, используемый Docker
docker info --format '{{.DefaultRuntime}}'   # обычно "runc" — это на самом деле low-level имя,
                                               # dockerd использует containerd как high-level неявно

# Проверить сам containerd
containerd --version
ctr version
```

**Production-пример** — Kubernetes-нода без Docker вообще, используется containerd напрямую через CRI:
```bash
# На узле Kubernetes проверить containerd как CRI runtime
crictl info
crictl ps   # список контейнеров, управляемых через CRI, минуя Docker полностью
```

**Разбор**: `crictl` — это CLI-аналог `docker ps`, но общается напрямую с CRI-совместимым runtime (containerd/CRI-O), без какого-либо участия Docker Engine — именно так устроены современные Kubernetes-кластеры после удаления dockershim.

---

## 7. Что происходит "под капотом"

- До 2016-2017 годов границы между "Docker" и "container runtime" фактически не существовало — всё было единым монолитом.
- Разделение на high-level/low-level произошло как результат стандартизации через OCI и появления CRI в Kubernetes — индустрия осознанно декомпозировала монолит на переиспользуемые части.
- **CRI-O** — high-level runtime, созданный специально Red Hat/сообществом для Kubernetes, минималистичный (в отличие от containerd, который был выделен из Docker и несёт больше "наследия" общего назначения) — реализует ровно то, что нужно CRI, не больше.

---

## 8. Типичные ошибки

| Ошибка | Почему это плохо | Как избежать |
|---|---|---|
| Говорить "container runtime" не уточняя уровень | Неполный/двусмысленный ответ на собеседовании | Явно разделять high-level (containerd/CRI-O) и low-level (runc/crun) |
| Путать CRI и OCI | Разные протоколы/стандарты на разных уровнях | CRI = kubelet↔high-level runtime; OCI = формат образа + поведение low-level runtime |
| Считать, что Kubernetes без Docker "не настоящий" контейнеризованный кластер | Непонимание архитектуры современных кластеров | Docker Engine не нужен Kubernetes с 1.24+ — используется containerd/CRI-O напрямую |

---

## 9. Best Practices

- При проектировании инфраструктуры Kubernetes — использовать containerd или CRI-O напрямую, не разворачивать избыточный Docker Engine на нодах.
- Для workload с повышенными требованиями к изоляции — рассматривать sandboxed low-level runtime (gVisor, kata) точечно, не как дефолт (есть overhead производительности).
- Понимать разницу CRI/OCI — это база для осознанной работы с Kubernetes и Docker одновременно.

---

## 10. Что спрашивают на собеседованиях

**Q: Что такое container runtime?**
A: Общий термин для компонента, отвечающего за создание/управление контейнерами. Делится на high-level (containerd, CRI-O — управляют образами, API, жизненным циклом) и low-level (runc, crun — непосредственно создают изолированный процесс через syscalls по OCI-спецификации).

**Q: В чём разница между CRI и OCI?**
A: CRI (Container Runtime Interface) — протокол между Kubernetes kubelet и high-level runtime. OCI (Open Container Initiative) — стандарт формата образа и поведения low-level runtime. Это разные уровни абстракции: CRI выше по стеку, OCI — ниже.

**Q: Нужен ли Docker для работы Kubernetes?**
A: Нет, начиная с Kubernetes 1.24 (2022) dockershim удалён — kubelet работает с containerd или CRI-O напрямую через CRI. Docker Engine на нодах кластера не требуется.

**Доп. вопросы интервьюера:**
- "Почему Kubernetes отказался от прямой поддержки Docker (dockershim)?" → dockershim был дополнительным слоем трансляции CRI-запросов в Docker API, что добавляло сложность и точку отказа; переход на прямую работу с containerd/CRI-O через CRI упростил архитектуру.
- "Какие есть альтернативы runc и зачем?" → crun (быстрее, C вместо Go), gVisor (усиленная изоляция через syscall interception), kata (VM-уровень изоляции) — разные компромиссы между скоростью и безопасностью.

---

## 11. Сравнение

| | High-level runtime | Low-level runtime |
|---|---|---|
| Примеры | containerd, CRI-O | runc, crun, gVisor, kata |
| Управляет образами | Да | Нет |
| Резидентный процесс | Да | Нет (кроме shim) |
| Соответствует стандарту | Частично (CRI со стороны Kubernetes) | OCI Runtime Spec |

---

## 12. Production

- Практически все managed Kubernetes-платформы (EKS, GKE, AKS) сегодня используют containerd как high-level runtime на нодах.
- CRI-O чаще встречается в OpenShift (Red Hat) и специализированных Kubernetes-дистрибутивах, ориентированных на минимализм.
- Sandboxed runtime (gVisor) активно используются в serverless-платформах (например, Google Cloud Run исторически строился наgVisor-подобной изоляции) — для безопасного мультитенантного выполнения кода клиентов.

---

## 13. Полезные команды

| Команда | Что делает | Когда использовать | Опасность |
|---|---|---|---|
| `crictl ps` | Список контейнеров через CRI (без Docker) | Дебаг Kubernetes-ноды | Безопасно |
| `ctr containers list` | Список контейнеров напрямую через containerd CLI | Низкоуровневая диагностика containerd | Безопасно |
| `runc list` | Список контейнеров, известных runc | Глубокая диагностика low-level уровня | Безопасно |

---

## 14. Визуальная схема

```
                Kubernetes kubelet
                        │
                        │ CRI (gRPC)
                        ▼
         ┌──────────────────────────┐
         │   High-level runtime        │
         │   containerd / CRI-O          │
         └─────────────┬────────────┘
                        │
                        ▼
         ┌──────────────────────────┐
         │   Low-level runtime (OCI)    │
         │   runc / crun / gVisor / kata │
         └─────────────┬────────────┘
                        ▼
                  Linux Kernel
```

---

## 15. Итог

> [!IMPORTANT] Что обязательно запомнить
> - "Container runtime" — зонтичный термин с двумя уровнями: high-level (containerd, CRI-O — образы, API, lifecycle) и low-level (runc, crun, gVisor — непосредственное создание процесса по OCI Runtime Spec).
> - CRI — протокол Kubernetes↔high-level runtime; OCI — стандарт формата образа и поведения low-level runtime. Не путать эти два стандарта.
> - Kubernetes с версии 1.24 работает с containerd/CRI-O напрямую, Docker Engine на нодах не нужен.
> - Sandboxed low-level runtime (gVisor, kata) добавляют изоляцию ценой производительности — используются точечно для недоверенного кода.
