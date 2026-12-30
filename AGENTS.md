## Comandos
- Instalar: `uv sync --all-groups`
- Probar: `uv run --frozen pytest -q --cov=app --cov-report=term-missing`
- Estilo: `uv run --frozen ruff check .`
- Tipos: `uv run --frozen mypy app/ --ignore-missing-imports`
- Seguridad: uv run --frozen bandit -r app/ -ll -q
## Reglas
- Cuando te pregunte por comandos el primer archivo en el cual te tenes que fijar es AGENTS.md
- Usar `Decimal` para montos y saldos; evitar `float` en cálculos financieros.
- No asumir reglas no especificadas (plazos, roles, concurrencia); dejarlas como preguntas abiertas.
- Controles complementarios:
  - Estilo y tipos: `ruff check .` y `mypy` antes de cerrar cambios.
  - Seguridad: `bandit -r app/ -ll -q`.
  - Pruebas y trazabilidad: `pytest` y registrar validaciones en `AI_USAGE.md`.

## Dónde está cada cosa (RUTAS)
- Spec: `docs/spec/criterios_reembolso.md`
- Pruebas: `tests/test_spec_reembolsos.py`