#cursor #mcp #approval #run-modes #security

# ✋ Approval tools и Run Modes

## 📌 Суть

Агент с доступом к MCP — помощник с **ключами от внешних систем**. Cursor встраивает в продукт вопрос «выполнять ли сейчас?»: **tool approval** в чате и **Run Modes** для shell, MCP и Fetch.

Этот топик — про то, сколько автономии сознательно отдаёшь агенту.

---

![[Pasted image 20260918211715.png]]

## ✅ Approval в чате

По документации MCP в Cursor: инструменты вызываются автоматически при релевантности запроса, но **approval по умолчанию включён**. Прежде чем отправить сообщение или создать задачу во внешней системе, агент показывает, что собирается сделать, и ждёт «да».

> Это не недоверие к модели «в принципе», а страховка: ИИ ошибается непредсказуемо, а запись во внешнюю систему стоит дороже секунды на подтверждение.

Run Mode для MCP работает по той же логике, что и для терминала: сколько действий проходит без спроса, решает режим в **Settings → Agents → Approvals & Execution**.

---

## 🚦 Три Run Modes

| Mode | Без спроса | Sandbox (shell) | Classifier | Когда уместен |
|---|---|---|---|---|
| **Auto-review** | Allowlisted сразу; прочий shell — в sandbox если можно; иначе classifier | Да | Да | Рекомендуемый default: меньше промптов + review риска |
| **Allowlist** | Только allowlist (+ опционально sandboxed shell) | Optional | Нет | Детерминизм, узкий trusted set |
| **Run Everything** | Всё автоматически | Нет | Нет | Zero prompts, полный риск |

> С Cursor 3.6 **Auto-review — recommended default**. Старый «Ask Every Time» deprecated; «Run in Sandbox» эволюционировал в Allowlist + sandbox.

---

## 🔄 Как работает Auto-review

Порядок для shell / MCP / Fetch:
1. В allowlist → выполнить
2. Shell, который можно в sandbox → выполнить в песочнице
3. Иначе → classifier (allow / block)
4. При block агент ищет другой путь или показывает approval

```
Вызов shell / MCP / Fetch
          │
          ▼
     В allowlist? ──да──→ Выполнить
          │
         нет
          │
          ▼
  Shell и можно в sandbox? ──да──→ Выполнить в песочнице
          │
         нет
          │
          ▼
      Classifier ──allow──→ выполнить
          │
        block
          │
          ▼
Другой путь или approval у вас
```

> ⚠️ Classifier — **не security boundary**. Он ошибается в обе стороны. Не считать Auto-review заменой здравому смыслу и корпоративным регламентам. Модели classifier (Claude 4.5 Haiku / GPT-5.4 Mini) управляет Cursor; если обе запрещены enterprise-политикой, Auto-review недоступен и остаётся Allowlist.

---

## 📄 permissions.json и sandbox.json

Два разных файла — две разные задачи:

| Файл | Вопрос, на который отвечает |
|---|---|
| **permissions.json** | Что Auto-review пропускает или блокирует (plain-English `allow_instructions` / `block_instructions`) |
| **sandbox.json** | Что песочница может достигать (домены, пути) |

### Расположение permissions.json
- `~/.cursor/permissions.json` — все проекты на машине
- `<project>/.cursor/permissions.json` — один проект (можно коммитить)

Файлы объединяются; **team dashboard config** имеет приоритет и игнорирует локальные настройки.

**Пример идеи** (не копировать слепо в прод без согласования с политикой команды):
```json
{
  "autoRun": {
    "allow_instructions": [],
    "block_instructions": [
      "Every AWS CLI command should go through approval first."
    ]
  }
}
```

> Sandbox по умолчанию ограничивает произвольную сеть и запись вне approved paths; защищены чувствительные пути вроде `.git/config` и части конфигов Cursor. Даже при «авто» остаются **Browser Protection**, **File-Deletion Protection**, **External-File Protection**.

---

## 🎯 Как выбрать режим на практике

| Ситуация | Режим | Почему |
|---|---|---|
| Только осваиваешь MCP | Allowlist или Auto-review | Каждый рискованный вызов под контролем |
| Типовое чтение (поиск в БЗ, список задач) | Auto-review / allowlist «безопасных» tools | Чтение дешевле ошибки |
| Запись во внешние системы | Не отключать approval на эти tools | Ошибка записи дороже клика «да» |
| Отладка «почему тормозит» | Не включать Run Everything «чтобы быстрее» | Скорость ≠ безопасность |

> **Золотое правило Effective Mobile**: никаких операций записи в production-системы без человека в контуре.

---

## 🏢 Team controls и Cloud Agents

Админы на team-тарифе переопределяют доступные modes, sandbox networking и MCP Allowlist. **Командная политика сильнее личного permissions.json**.

> ⚠️ **Cloud Agents** не используют локальные Run Modes — у них своя машина и своя модель approval. Не переносить привычку «у меня локально всё само» на облачный агент один в один.

---

## ✅ Мини-чеклист перед делегированием

- [ ] Что агент сделает — чтение или запись?
- [ ] Какой Run Mode включён?
- [ ] Какие права у MCP-сервера в худшем случае?
- [ ] Нет ли в промпте секретов и персональных данных?
- [ ] Как проверить результат после «да»?

> При подозрении: остановить агента, проверить, что изменилось во внешней системе, отключить сомнительный сервер в Customize → MCPs при необходимости.

---

## ❓ Q&A (для повторения)

**В: Какой Run Mode рекомендован как default с Cursor 3.6?**
О: Auto-review — баланс между меньшим числом промптов и review риска.

**В: Почему classifier в Auto-review не считается security boundary?**
О: Он ошибается в обе стороны (может пропустить рискованное или заблокировать безопасное) — это дополнительный слой, а не гарантия защиты, заменяющая здравый смысл и корпоративные регламенты.

**В: Чем permissions.json отличается от sandbox.json по назначению?**
О: permissions.json определяет, что Auto-review пропускает или блокирует (allow/block instructions); sandbox.json — что песочница может достигать (домены, пути).

**В: Что происходит при конфликте между личным permissions.json и team dashboard config?**
О: Team dashboard config имеет приоритет и игнорирует локальные настройки.

**В: Почему привычку «у меня локально всё само» нельзя переносить на Cloud Agents?**
О: Cloud Agents не используют локальные Run Modes — у них своя машина и своя отдельная модель approval.

**В: Какое золотое правило EM действует для операций записи в production-системы?**
О: Никаких операций записи в production-системы без человека в контуре — approval на такие tools не отключается.

---

## 🔗 Связанные темы
- [[24-mcp-json-Marketplace-и-транспорты]]
- [[22-Tools-resources-и-prompts]]
- [[15-Контроль-diff-ревью-Stop-и-чекпоинты]]
- [[09-Первый-чат-и-безопасный-старт]]

## 📚 Источник
Курс: *Cursor для всех: MCP, скиллы и AI-инструменты* — раздел "Approval tools и Run Modes" (Effective Mobile / Cursor Learn, документация Cursor 3.6)
