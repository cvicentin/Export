# Generación de CSV de Clientes

Este repo genera dos archivos a partir de `input/Clientes.txt`:

- `output/Clientes_normalizado.csv`
- `output/Clientes_reporte_validacion.csv`

## Reglas aplicadas

- **A2**: CUIT/DNI -> solo dígitos (se eliminan puntos, espacios, guiones, etc.)
- **B2**: saldo vacío -> `0`

Normalización de texto (correcciones típicas):
- `PEÃ‘A` -> `PEÑA`
- `NÂ°` -> `N°`

## Ejecutar localmente

```bash
python scripts/normalizar_clientes.py
```

## Ejecución automática

Hay un workflow que corre al pushear a la rama `clientes-csv` y commitea los CSV generados en `output/`.