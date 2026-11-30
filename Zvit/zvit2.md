# Звіт до роботи

**Тема:** Тестування з бібліотекою `pytest`.

**Мета роботи:** Ознайомитися з бібліотекою `pytest`, навчитися писати тестові функції з `assert` та `pytest.raises`, застосовувати параметризацію (`@pytest.mark.parametrize`), фікстури (`@pytest.fixture`, `scope="module"`, `conftest.py`) та маркери (`@pytest.mark.unit`).

---

## Виконання роботи

1. Встановили `pytest` та підготували конфігурацію маркерів у `pyproject.toml`.
2. Реалізували клас `Figure` з перевіркою дозволених типів фігур та додатного значення довжини.
3. Створили параметризовані тести для всіх дозволених фігур, неправильних типів і неправильних значень довжини.
4. Реалізували фікстури (зокрема зі `scope="module"` у `conftest.py` та фікстуру фігури з довжиною `10`), позначили тести маркером `unit` і перевірили запуск через `pytest -v`, `pytest -m unit -v`, `pytest --collect-only` та `pytest -x --tb=short`.

### Приклади рисунків та шляхів підключення

* Локальний шлях: `![Результат запуску pytest](pictures/pytest_v.png)`
* URL (raw): `![Результат запуску pytest](https://raw.githubusercontent.com/username/repo/main/Zvit/pictures/pytest_v.png)`

### Код та тести

Посилання на файли тестів: [test_app.py](../example/testing/02_pytest/test_app.py), [conftest.py](../example/testing/02_pytest/conftest.py)

<< Різниця між unittest.TestCase та функцією pytest: unittest вимагає створення класу-спадкоємця TestCase, спеціальних методів self.assertEqual / self.assertRaises і setUp/tearDown, тоді як у pytest тести пишуться як звичайні функції test_*, перевіряються стандартним assert і pytest.raises, а залежності підставляються через фікстури. >>
### Результати виконання та запуск

Команда встановлення:

```bash
pip install pytest
```

Команди запуску:

```bash
cd example/testing/02_pytest
pytest -v
pytest -m unit -v
pytest --collect-only
pytest -x --tb=short
```

Результат `pytest -v`:

```text
test_app.py::test_triangle_type PASSED                                     [  7%]
test_app.py::test_allowed_figure[квадрат] PASSED                           [ 15%]
test_app.py::test_allowed_figure[прямокутник] PASSED                       [ 23%]
test_app.py::test_allowed_figure[трикутник] PASSED                         [ 30%]
test_app.py::test_figure_length_ten_properties PASSED                      [ 38%]
test_app.py::test_module_fixture_reuse_first PASSED                        [ 46%]
test_app.py::test_module_fixture_reuse_second PASSED                       [ 53%]
test_app.py::test_invalid_figure_type[коло] PASSED                         [ 61%]
test_app.py::test_invalid_figure_type[ромб] PASSED                         [ 69%]
test_app.py::test_invalid_figure_type[] PASSED                             [ 76%]
test_app.py::test_invalid_figure_type[None] PASSED                         [ 84%]
test_app.py::test_invalid_figure_length[0] PASSED                          [ 92%]
test_app.py::test_invalid_figure_length[-1] PASSED                         [100%]