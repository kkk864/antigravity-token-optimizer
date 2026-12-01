# Antigravity Token Optimizer

Модернизированный плагин для Google Antigravity, снижающий расход токенов при сохранении максимальной скорости и точности работы. Все правила объединены внутри плагина, чтобы гарантированно загружаться при его включении.

## Структура

- [`plugins/antigravity-token-optimizer/`](plugins/antigravity-token-optimizer/) — плагин с правилами экономии токенов и AST-скелетонизатором кода (`skeletonize.py`):
  - [`rules/AGENTS.md`](plugins/antigravity-token-optimizer/rules/AGENTS.md) — единый набор правил (параллельные вызовы, поиск перед чтением, AST-скелетон для незнакомых файлов `>200` строк, делегирование ресёрча, точечные правки, сжатый вывод терминала и гигиена контекста)
  - [`skills/code-skeletonizer/SKILL.md`](plugins/antigravity-token-optimizer/skills/code-skeletonizer/SKILL.md) — инструкция навыка
  - [`skills/code-skeletonizer/scripts/skeletonize.py`](plugins/antigravity-token-optimizer/skills/code-skeletonizer/scripts/skeletonize.py) — скрипт извлечения AST-структуры (`.py`, `.js`, `.ts`, `.go`, `.rs`, `.java`, `.cpp`)

## Установка

Скопируйте плагин в конфигурацию Antigravity (`~/.gemini/config/plugins/`):

```powershell
Copy-Item .\plugins\antigravity-token-optimizer "$env:USERPROFILE\.gemini\config\plugins\antigravity-token-optimizer" -Recurse -Force
```
