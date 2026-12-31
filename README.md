# li-yangbr-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m li_yangbr_kit.cli --help
```

```python
from li_yangbr_kit.core import LiYangbrTool

tool = LiYangbrTool()
print(tool)
```

## Layout

```
li_yangbr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 li-yangbr
