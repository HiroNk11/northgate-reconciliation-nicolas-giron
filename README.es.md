# Conciliación Northgate / Fernhill

[English](README.md) · [Español](README.es.md)

Ejercicio de conciliación de datos en Python con validación, registro por reclamo, resumen ejecutivo y pruebas automatizadas.

## Archivos entregados

- `reconcile.py`: script de conciliación.
- `reconciliation_register.csv`: resultado por reclamo, con notas en inglés.
- `executive_summary_fernhill_northgate.pdf`: resumen ejecutivo de una página, en inglés.
- `test_reconciliation.py`: pruebas parametrizadas, incluida la protección ante la ambigüedad de PO-5521.
- `AI_Working_Log_Final.md`: registro de trabajo con IA.
- `fernhill_claims.csv`, `northgate_ledger.csv` y `requirements-dev.txt`: entradas y dependencias de desarrollo.

Conservar los archivos juntos al extraer el ZIP. Los CSV de entrada son los datos oficiales del ejercicio y se utilizan en la prueba del caso completo. Esta guía no traduce ni altera esos datos o entregables originales.

## Ejecutar la conciliación

```sh
python reconcile.py
```

El script usa solo la biblioteca estándar. Conserva los identificadores como texto y utiliza aritmética decimal exacta para la tolerancia de $1,00.

## Ejecutar las pruebas

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q test_reconciliation.py
```

También se admite `python test_reconciliation.py -q`, que igualmente requiere pytest. Los 14 casos parametrizados se informan por separado. El caso completo busca los CSV respecto del archivo de pruebas, independientemente del directorio de ejecución.

La verificación registrada del 1 de octubre de 2026 aprobó los 14 casos con pytest 9.1.1. El registro generado coincidió con las ocho filas y notas entregadas. `requirements-dev.txt` permite `pytest>=8,<10`. Las verificaciones anteriores permanecen como contexto histórico en el registro de trabajo con IA; no se presentan como una nueva ejecución.

## Interpretación del negocio

`AMOUNT_OVERSTATED` es el indicador exigido para cualquier diferencia absoluta superior a $1,00, incluso cuando el reclamo es menor que la factura. `CLEAN_MATCH` confirma identidad, período e importe; no autoriza automáticamente una concesión financiera.

Los importes conservan el símbolo `$` del caso sin asumir una moneda que la fuente no especifica. Los códigos de resultado se mantienen sin traducir para preservar el contrato y las pruebas.
