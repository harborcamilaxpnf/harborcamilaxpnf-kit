# harborcamilaxpnf-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m harborcamilaxpnf_kit.cli --help
```

```python
from harborcamilaxpnf_kit.core import HarborcamilaxpnfTool

tool = HarborcamilaxpnfTool()
print(tool)
```

## Layout

```
harborcamilaxpnf_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 harborcamilaxpnf
