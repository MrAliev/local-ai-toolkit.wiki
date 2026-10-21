# Первый репозиторий

[English version](Getting-started) · [Главная](Home.ru)

## 1 · Осознанная установка

Прочитайте [требования и порядок установки](https://mraliev.github.io/local-ai-toolkit/installing.ru.html). Скачайте актуальный релиз
проекта, проверьте по release notes и просмотрите выбор зависимостей и моделей.
Политика по умолчанию требует полного размещения выбранной модели в VRAM.

## 2 · Явное подключение

Используйте установленный launcher. Пошаговое руководство определяет помощник `lai`
и команды; не обращайтесь к модельному backend напрямую.

```powershell
lai localai repo status --root C:\work\myapp
lai localai sync --root C:\work\myapp
lai localai hooks install --root C:\work\myapp
```

Подключение репозитория добровольное. Подключённый репозиторий не обязательно готов:
проверьте этап и счётчики сборки. Не запускайте дублирующие сборки во время синхронизации.

## 3 · Актуальный контекст

После сохранения правок, merge или смены ветки обновляйте индекс рабочего дерева до поиска.
Установленные hooks помогают, но нельзя считать, что они есть во всех репозиториях.
В MCP используйте `index_status`, затем при необходимости `index_refresh`.
Точные параметры — в [руководстве CLI](https://mraliev.github.io/local-ai-toolkit/using-it-from-the-command-line.ru.html)
и установленном навыке LocalAI.

<details>
<summary>Если возникла ошибка</summary>

Сообщите точный отказ и статус. Отсутствующий overlay, недоступная модель и неподходящая
политика размещения требуют разных действий. До изменений проверяйте общий runtime:
его может использовать другой проект. [Диагностика для поддержки](https://mraliev.github.io/local-ai-toolkit/support.ru.html).

</details>


---

Source: [5acfafa57826](https://github.com/MrAliev/local-ai-toolkit/tree/5acfafa5782654597ecc71808bf57f1a7a4e3719/docs/wiki). Changes via pull request.
