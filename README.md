# deng-longwac-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m deng_longwac_kit.cli --help
```

```python
from deng_longwac_kit.core import DengLongwacTool

tool = DengLongwacTool()
print(tool)
```

## Layout

```
deng_longwac_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 deng-longwac
