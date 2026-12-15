# Звіт до роботи

**Тема:** Автоматизація за допомогою GitHub Actions.

**Мета роботи:** Навчитися створювати та редагувати Workflow у GitHub Actions через веб-інтерфейс і YAML-файли (`.github/workflows/*.yml`), налаштовувати запуски вручну (`workflow_dispatch` із вхідними параметрами) та за розкладом (`schedule` / `cron`), створювати кілька Workflow і завдань (`jobs`), застосовувати умови (`if:`), додавати баджі статусів до `README.md` та інтегрувати звіт покриття коду (`coverage` / `Codecov`).

---

## Виконання роботи

1. Через вкладку **Actions** у GitHub обрали шаблон *Python application*, змінили назву Workflow (`name`) та закомітили файл у репозиторій.
2. Додали крок запуску коду з попередніх лабораторних робіт, а для зручної роботи у VS Code встановили розширення GitHub Actions.
3. Налаштували ручний запуск (`workflow_dispatch`) з вхідним параметром (`inputs`) та запуск за розкладом (`schedule` з виразом `cron` для конкретного дня тижня та години), виконавши запуск один раз.
4. Створили два окремі Workflow-файли в `.github/workflows/` з різними іменами та назвами `name`, а також описали декілька завдань (`jobs`) в одному Workflow.
5. Додали умову виконання `if:` на основі переданого параметра, розмістили баджі статусів у `README.md` та налаштували кроки генерації `coverage.xml` і передачі звіту в Codecov (`codecov/codecov-action@v4`).

### Приклади рисунків та шляхів підключення

* Локальний шлях: `![Workflow у вкладці Actions](pictures/gh_actions_list.png)` та `![Результати jobs](pictures/gh_actions_jobs.png)`
* URL (raw): `![Workflow у вкладці Actions](https://raw.githubusercontent.com/username/repo/main/Zvit/pictures/gh_actions_list.png)`

### Приклад баджів для `README.md`

```markdown
[![Manual & Scheduled CI](https://github.com/<username>/<repo>/actions/workflows/ci_manual_cron.yml/badge.svg)](https://github.com/<username>/<repo>/actions/workflows/ci_manual_cron.yml)
[![Multi-Job Workflow](https://github.com/<username>/<repo>/actions/workflows/multi_job.yml/badge.svg)](https://github.com/<username>/<repo>/actions/workflows/multi_job.yml)
[![codecov](https://codecov.io/gh/<username>/<repo>/branch/main/graph/badge.svg)](https://codecov.io/gh/<username>/<repo>)
```

<< Тригер workflow_dispatch дозволяє запускати Workflow вручну (зокрема з вхідними параметрами inputs), schedule із cron задає запуск за розкладом, а умова if: керує виконанням окремих кроків або завдань. >>
### Результати виконання та індивідуальне завдання

#### Результати виконання завдань

* Створено Workflow через стандартний шаблон *Python application* у вкладці **Actions** та закомічено у репозиторій.
* Налаштовано запуск вручну (`workflow_dispatch`) з вхідним параметром `target_label` і розклад `schedule` (`30 10 * * 2` — щотижня у вівторок о 10:30), виконано запуск для економії безкоштовних хвилин.
* Створено два файли у `.github/workflows/` (`ci_manual_cron.yml` та `multi_job.yml`) з різними назвами `name` і реалізовано кілька завдань (`first_job`, `second_job`) із перевіркою умови `if:`.
* Додано баджі статусів у `README.md` та налаштовано кроки формування `coverage.xml` і відправки звіту в Codecov.

#### Здача роботи

1. Переконайтеся, що всі файли (`.github/workflows/*.yml`, `README.md`, ноутбук звіту та скріншоти) закомічені й завантажені у віддалений репозиторій GitHub.
2. Скопіюйте URL-посилання на репозиторій або файл звіту у браузері.
3. Відправте URL-посилання у відповідь на завдання в Google Classroom та дочекайтеся оцінки викладача.

---

## Висновок

* **Що зроблено в роботі:** налаштовано GitHub Actions через шаблон і YAML-файли, додано ручний запуск із параметром та розклад за `cron`, створено кілька Workflow і завдань (`jobs`), застосовано умову `if:`, додано баджі до `README.md` та кроки інтеграції з `coverage` / Codecov.
* **Чи досягнуто мети роботи:** так, мету роботи досягнуто.
* **Які нові знання отримано:** засвоєно структуру Workflow у `.github/workflows/`, тригери `workflow_dispatch` та `schedule` (`cron`), роботу з `jobs`, умовами `if:`, баджами статусів у `README.md` та передачу звіту покриття в Codecov.
* **Чи вдалось відповісти на всі питання задані в ході роботи:** так.
* **Чи вдалося виконати всі завдання:** так.
* **Чи виникли складності у виконанні завдання:** суттєвих складностей не виникло.
* **Чи подобається такий формат здачі роботи (Feedback):** так, єдиний файл `.ipynb` з YAML-шаблонами, перевіркою та звітом зручний у роботі у VS Code.
* **Побажання для покращення (Suggestions):** додати приклад кешування залежностей Python (`actions/cache` або `cache: 'pip'` у `setup-python`) для прискорення повторних запусків Workflow.