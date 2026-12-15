# Звіт до роботи

**Тема:** Інтеграційне тестування (Flask, SQLite, файлова система та `pytest`).

**Мета роботи:** Навчитися писати інтеграційні тести для Flask-застосунку з реальною взаємодією вебмаршрутів, бізнес-логіки, бази даних SQLite та JSON-файлів у тимчасовому середовищі (`tmp_path`) без підміни компонентів mock-об'єктами.

---

## Виконання роботи

1. Встановили `flask` та `pytest` (`pip install flask pytest` / `poetry add --group dev flask pytest`).
2. Реалізували Flask-застосунок (`app.py`) із роботою через SQLite (`init_db`, створення, отримання та видалення завдань) та експортом/читанням списку завдань у JSON-файлі (`export_tasks`, `load_exported_tasks`).
3. Написали інтеграційні тести з використанням фікстури `tmp_path` для ізоляції тестової бази даних SQLite та JSON-файла.
4. Перевірили експорт порожнього списку завдань та обробку пошкодженого JSON-файла.
5. Перевірили створення кількох завдань та їхній порядок у таблиці `tasks`, HTTP-статуси `200`, `201`, `400`, запит без поля `title`, а також інтеграційний сценарій видалення `DELETE /tasks/<int:task_id>` із синхронним оновленням SQLite та JSON-файла.

### Приклади рисунків та шляхів підключення

* Локальний шлях: `![Результат запуску інтеграційних тестів](pictures/pytest_integration.png)`
* URL (raw): `![Результат запуску інтеграційних тестів](https://raw.githubusercontent.com/username/repo/main/Zvit/pictures/pytest_integration.png)`

### Відмінності рівнів тестування та взаємодія компонентів

Посилання на каталог прикладу: [04_integration_testing](../example/testing/04_integration_testing)

<< Юніт-тест перевіряє одну функцію ізольовано; інтеграційний тест перевіряє спільну роботу кількох компонентів (HTTP-маршрут Flask + бізнес-логіка + SQLit
### Результати виконання та пояснення взаємодії компонентів

#### Команди встановлення та запуску

```bash
pip install flask pytest
cd example/testing/04_integration_testing
pytest -v
pytest test_app.py::test_create_task_updates_http_sqlite_and_json -v
```

#### Результат виконання `pytest -v`

```text
============================= test session starts ==============================
collected 5 items

test_app.py::test_export_empty_list_and_corrupted_json PASSED            [ 20%]
test_app.py::test_create_task_updates_http_sqlite_and_json PASSED        [ 40%]
test_app.py::test_create_two_tasks_preserves_order_in_db PASSED          [ 60%]
test_app.py::test_create_task_without_title_returns_400 PASSED           [ 80%]
test_app.py::test_delete_task_removes_from_db_and_json PASSED            [100%]

============================== 5 passed in 0.05s ===============================
```

#### Які компоненти взаємодіють у кожному тесті

* **`test_export_empty_list_and_corrupted_json`:** бізнес-логіка серіалізації/десеріалізації (`export_tasks`, `load_exported_tasks`) та тимчасова файлова система (`tmp_path`).
* **`test_create_task_updates_http_sqlite_and_json`:** тестовий HTTP-клієнт Flask (`POST /tasks`), валідація вхідних даних, база даних SQLite (`INSERT INTO tasks`) та експорт у JSON-файл у `tmp_path`.
* **`test_create_two_tasks_preserves_order_in_db`:** HTTP-маршрути `POST /tasks` і `GET /tasks`, автоінкремент первинних ключів у SQLite та збереження порядку записів.
* **`test_create_task_without_title_returns_400`:** HTTP-обробник `POST /tasks`, валідація обов'язкового поля `title` (статус `400`) та перевірка, що у SQLite не з'явилося зайвих записів.
* **`test_delete_task_removes_from_db_and_json`:** HTTP-маршрут `DELETE /tasks/<int:task_id>`, видалення запису з таблиці `tasks` у SQLite та повторна синхронізація JSON-файла.

#### Перевірки HTTP-відповіді, SQLite та JSON-файла

* **HTTP-відповідь:** перевіряється `response.status_code` (`200`, `201`, `400`) та структура тіла відповіді через `response.get_json()`.
* **База даних SQLite:** через окреме підключення `sqlite3.connect(db_path)` виконується `SELECT` до таблиці `tasks`, щоб переконатися, що дані реально записані, впорядковані або видалені.
* **JSON-файл:** через `export_path.read_text(encoding="utf-8")` та `json.loads(...)` перевіряється, що файл на диску містить актуальний стан списку завдань.

---

## Висновок

* **Що зроблено в роботі:** реалізовано Flask-застосунок із SQLite та JSON-експортом, додано маршрут `DELETE /tasks/<int:task_id>` та написано інтеграційні тести для HTTP-маршрутів, бази даних і файлової системи.
* **Чи досягнуто мети роботи:** так, мету роботи досягнуто.
* **Які нові знання отримано:** засвоєно різницю між юніт-, інтеграційними та системними тестами, роботу з `app.test_client()`, тимчасовими ресурсами `tmp_path` і наскрізну перевірку `HTTP -> SQLite -> JSON`.
* **Чи вдалось відповісти на всі питання задані в ході роботи:** так.
* **Чи вдалося виконати всі завдання:** так.
* **Чи виникли складності у виконанні завдання:** суттєвих складностей не виникло.
* **Чи подобається такий формат здачі роботи (Feedback):** так, єдиний файл `.ipynb` із запускаємим кодом, тестами та структурованим звітом зручний для роботи у VS Code.
* **Побажання для покращення (Suggestions):** додати сценарій перевірки відповіді `404 Not Found` при спробі повторно видалити вже видалене завдання.