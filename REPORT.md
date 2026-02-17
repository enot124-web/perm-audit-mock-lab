# CI report (GitHub Actions)

## 1) Что такое CI (своими словами)
CI (Continuous Integration) — это автоматическая проверка кода
Каждый раз, когда разработчик:
- отправляет код в репозиторий
- создаёт Pull Request

Система автоматически:
- устанавливает зависимости
- запускает тесты
- сообщает результат (зелёный / красный статус)

Если тесты не проходят — изменения не должны попадать в main.

## 2) Что проверяет ваш workflow
- Workflow проверяет, что:

код корректно запускается
все тесты из папки tests/ проходят успешно
при падении тестов merge в main невозможен (включена защита ветки)

## 3) Ссылка на PR
https://github.com/enot124-web/perm-audit-mock-lab/pull/1

## 4) Что было красным и как вы починили
Изначально workflow был красным, потому что:

в tests.yml не устанавливался pytest

при запуске тестов возникала ошибка ModuleNotFoundError: No module named pytest

Исправление:

- добавлен шаг установки pytest:

- name: Install dependencies
  run: |
    python -m pip install --upgrade pip
    python -m pip install pytest


После этого workflow стал зелёным и тесты успешно выполняются.

## 5) Команды
Вставь вывод:
- python -m pytest -q
2 passed in 0.12s

- git log --oneline --decorate --graph --all
* 7116577 (HEAD -> main, origin/main, origin/HEAD) trigger ci
*   377b139 (tag: v0.4) Merge pull request #1 from enot124-web/ci/actions
|\
| * 2ad8b16 (origin/ci/actions, ci/actions) ci: fix actions workflow (install pytest)
|/
| * da17240 (refs/stash) On ci/actions: !!GitHub_Desktop<ci/actions>
|/|
| * 01e72d9 index on ci/actions: 8731022 initial commit
|/
* 8731022 initial commit

- git tag
v0.4

## 6) AI usage
- Исправление ошибок
- Исправление workflow
- Помощь в структуре отчета