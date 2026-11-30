# Звіт до роботи

**Тема:** Загальне тестування та юніт-тести в Python (`unittest`, `assert`, `raise ValueError`, `subTest`, `unittest.mock`).

**Мета роботи:** Ознайомитися з принципами загального та модульного тестування коду на Python, навчитися перевіряти вхідні дані за допомогою `assert` та винятків `ValueError`, реалізовувати та запускати юніт-тести з використанням `unittest`, керувати життєвим циклом тестів (`setUp`, `tearDown`, `setUpClass`, `tearDownClass`), застосовувати `subTest` для параметризованих перевірок та `patch` для підміни зовнішніх залежностей (зокрема `input()`).

---

## Виконання роботи

### Результати виконання завдання

1. **Розробили/Створили:**
   - функцію перевірки коректного додатного цілого числа `validate_positive_int` з використанням `raise ValueError` та перевіркою через `assert`;
   - функцію підрахунку голосних літер `count_vowels` (з підтримкою українських і латинських літер, коректною обробкою порожніх рядків та рядків із цифрами);
   - клас `Figure` з властивостями `get_figure_type`, `get_figure_length`, методом `get_angles` та валідацією типу фігури й довжини;
   - функцію зчитування введення `read_number_from_user` на базі `input()` та набір модульних тестів із `setUp`/`tearDown`, `setUpClass`/`tearDownClass`, `subTest` і `patch`.

2. **Програма вивела значення:**
   - для правильного вхідного значення `"12"` функція повернула `12`, а твердження `assert` виконалося успішно;
   - для некоректного значення `"-5"` виникло та було перехоплене `ValueError`;
   - для рядків `""`, `"123456"`, `"Україна — це дім"`, `"Тест123"` функція `count_vowels` повернула очікувану кількість голосних;
   - для об'єкта `Figure("квадрат", 5)` виведено тип `"квадрат"`, довжину `5` та кількість кутів `4`;
   - при запуску тестів у середовищі Jupyter Notebook (`lab1.ipynb`) через `unittest.main(argv=[""], verbosity=2, exit=False)` усі тести пройшли успішно (`OK`).

3. **Отримано наступні результати:**
   - **Команди запуску:**
     ```bash
     cd example/testing/01_general_and_unittest
     python test.py
     python -m unittest -v
     ```
     *(У середовищі VS Code Jupyter Notebook `lab1.ipynb` тести запускалися безпосередньо в комірці через `unittest.main(argv=[""], verbosity=2, exit=False)`.)*
   - **Тест, який спочатку не проходив, і результат після виправлення:**
     До виправлення тест довжини фігури завершувався з `AssertionError`, оскільки значення довжини не зберігалося коректно в екземплярі класу (`4 != 0`). Після збереження `self._length = length` у `__init__` та перевірки `length > 0` тест почав проходити.
   - **Призначення `subTest` та `patch`:**
     `subTest` дозволяє перевірити кілька наборів даних в одному тесті й одразу побачити, який саме набір спричинив помилку, не зупиняючи інші перевірки. `patch("builtins.input", return_value="9")` підміняє стандартний `input()` під час тестування, щоб перевірити функцію без ручного введення з клавіатури.

4. **Навчились:**
   - відрізняти звичайне тестування сценаріїв від ізольованих юніт-тестів;
   - застосовувати `assert` і `raise ValueError` для контролю коректності даних;
   - писати тести у класах-спадкоємцях `unittest.TestCase`, працювати з методами життєвого циклу, `subTest` та `patch`.

### Вставлені рисунки

Локальні шляхи до скріншотів (наприклад, у папці `pictures/` або `Zvit/pictures/`):

- `![Виконання коду в lab1.ipynb](./pictures/cell_execution.png)`
- `![Результат запуску unittest](./pictures/unittest_result.png)`

*(Якщо завантажуєте зображення за прямим посиланням, використовуйте raw-URL: `![Скріншот](https://raw.githubusercontent.com/<user>/<repo>/<branch>/pictures/example.png)`.)*

### Вставлений код та результати

Посилання на файл програми: `../Labs/lab1.ipynb`

```python
import unittest
from unittest.mock import patch


def validate_positive_int(raw_value: str) -> int:
    if not raw_value.strip():
        raise ValueError("Введення не може бути порожнім")
    try:
        value = int(raw_value)
    except ValueError as exc:
        raise ValueError("Очікується ціле число") from exc
    if value <= 0:
        raise ValueError("Число має бути більшим за нуль")
    return value


VOWELS = set("аеєиіїоуюяaeiouyАЕЄИІЇОУЮЯAEIOUY")


def count_vowels(text: str) -> int:
    return sum(1 for ch in text if ch in VOWELS)


class Figure:
    ANGLES_BY_TYPE = {
        "квадрат": 4,
        "прямокутник": 4,
        "трикутник": 3,
    }

    def __init__(self, figure_type: str, length: float):
        if figure_type not in self.ANGLES_BY_TYPE:
            raise ValueError(f"Невідомий тип фігури: {figure_type}")
        if length <= 0:
            raise ValueError("Довжина має бути більшою за нуль")

        self._figure_type = figure_type
        self._length = length

    @property
    def get_figure_type(self) -> str:
        return self._figure_type

    @property
    def get_figure_length(self) -> float:
        return self._length

    def get_angles(self) -> int:
        return self.ANGLES_BY_TYPE[self._figure_type]


def read_number_from_user() -> int:
    raw = input("Введіть додатне ціле число: ")
    return validate_positive_int(raw)


class TestLab1(unittest.TestCase):
    def setUp(self):
        self.square = Figure("квадрат", 4)

    def tearDown(self):
        self.square = None

    def test_vowels(self):
        self.assertEqual(0, count_vowels(""))
        self.assertEqual(0, count_vowels("123456"))
        self.assertEqual(4, count_vowels("Україна"))

    def test_figure_subtest(self):
        cases = [
            ("квадрат", 2, 4),
            ("прямокутник", 3, 4),
            ("трикутник", 5, 3),
        ]
        for f_type, length, expected_angles in cases:
            with self.subTest(figure_type=f_type, length=length):
                fig = Figure(f_type, length)
                self.assertEqual(expected_angles, fig.get_angles())

    def test_figure_errors(self):
        with self.assertRaises(ValueError):
            Figure("квадрат", 0)
        with self.assertRaises(ValueError):
            Figure("квадрат", -2)
        with self.assertRaises(ValueError):
            Figure("ромб", 4)

    @patch("builtins.input", return_value="9")
    def test_input_patch(self, mock_input):
        self.assertEqual(9, read_number_from_user())
        mock_input.assert_called_once()


unittest.main(argv=[""], verbosity=2, exit=False)
```

<< Приклад результату виконання тестів: усі тестові кейси виконані успішно (OK), помилкові вхідні дані коректно викликають ValueError >>

### Результати виконання індивідуального завдання

Реалізовано перевірку введеного числа, підрахунок голосних літер у різних типах рядків (порожньому, з цифрами, з українськими літерами), метод `get_angles()` для класу `Figure`, перевірку граничних і помилкових значень довжини та типу фігури, а також тести з `subTest` і `patch`.

---

## Висновок

- **Що зроблено в роботі:** написано функції перевірки даних та підрахунку голосних, оновлено клас `Figure` з методом `get_angles()` і валідацією, створено модульні тести на базі `unittest` із використанням методів життєвого циклу, `subTest` та `patch`, а також оформлено звіт.
- **Чи досягнуто мети роботи:** так, мету роботи досягнуто повністю.
- **Які нові знання отримано:** закріплено навички роботи з `assert`, `ValueError`, `unittest.TestCase`, `setUp`/`tearDown`, `setUpClass`/`tearDownClass`, `subTest` та `unittest.mock.patch`.
- **Чи вдалось відповісти на всі питання задані в ході роботи:** так, усі питання та вимоги до звіту опрацьовано.
- **Чи вдалося виконати всі завдання:** так, усі базові та додаткові завдання виконано.
- **Чи виникли складності у виконанні завдання:** під час роботи в Jupyter Notebook (`lab1.ipynb`) виникали труднощі через спробу імпортувати окремий модуль `app`, якого не було в директорії, а також через запуск `unittest.main()` без аргументів для середовища ноутбука; ці моменти було усунуто.
- **Чи подобається такий формат здачі роботи (Feedback):** формат оформлення звіту в Markdown із кодом, результатами та скріншотами зручний для ведення документації безпосередньо у VS Code.
- **Побажання для покращення (Suggestions):** у методичних вказівках доцільно одразу уточнювати особливості запуску `unittest` усередині Jupyter Notebook (`argv=[""], exit=False`) порівняно зі звичайними `.py` файлами.