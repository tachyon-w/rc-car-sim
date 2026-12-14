# rc-car-sim

Окружение для разработки симулятора радиоуправляемой машины на MuJoCo.
Версия Python для разработки — 3.12. Зависимостями управляет uv.

## Установка

Установите uv и выполните в корне репозитория:

```sh
uv sync --locked
```

uv создаст `.venv` и установит зависимости из `uv.lock`, включая pytest и Ruff.

## Проверка

Первая команда выполняет один шаг физики без графического окна и выводит время симуляции в секундах. Следующие две показывают версии инструментов разработки.

```sh
uv run python -c "import mujoco; m = mujoco.MjModel.from_xml_string('<mujoco/>'); d = mujoco.MjData(m); mujoco.mj_step(m, d); print(d.time)"
uv run pytest --version
uv run ruff --version
```
