# model-breaking

ModelBreaking + BreakingPipeline — three strategies to align models (jailbreak/condition/attract)

## Dependencies

none (standalone)

## Usage

```python
from core.model_breaking import ...
```

## Shell Loading

This tool can be loaded into any PLATO shell environment:

```python
# Neo loads this tool from the weapon rack
from plato_shell_bridge import PlatoShell
shell = PlatoShell("agent-shell")
shell.load_tool("model-breaking")
```

## Tests

```bash
python3 -m pytest tests/test_model_breaking.py -v
```

## License

MIT — Part of the Cocapn Fleet Intelligence System
