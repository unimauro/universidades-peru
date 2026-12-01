# ETL — actualización anual de datos

Regenera `data/universidades.json` (bibliometría OpenAlex + %Q1 SCImago + presupuesto MEF).

```bash
python3 -m venv ~/.venvs/universidades-peru
~/.venvs/universidades-peru/bin/pip install requests pandas pyarrow
~/.venvs/universidades-peru/bin/python etl/actualizar.py   # corrida completa (~5 min)
```

Notas:
- Las respuestas de API se cachean en `etl/cache/` (borrar para forzar re-descarga).
- El respaldo del JSON anterior queda en `etl/cache/universidades.prev.json`.
- Para el siguiente año: subir `ANIO_PUBS`, `VENTANA`, `SJR_ANIO` y `MEF_RID`
  (resource id del año en datosabiertos.mef.gob.pe, dataset "presupuesto y ejecución de gasto")
  y el parquet `sjr_journals-<año+1>.parquet` de github.com/ikashnitsky/sjrdata.
- La lista de universidades sale del JSON existente: las exclusiones por perfiles
  contaminados (p. ej. Universidad San Pedro / USP São Paulo) se preservan.
- Cuota OpenAlex sin API key (2026): ~1,000 solicitudes/día por IP. Una corrida completa usa ~450
  (el ISSN de revistas se reutiliza desde la caché). No se envía correo en las solicitudes.
- `--limit N` SOBREESCRIBE data/universidades.json con N universidades: úsalo solo para probar y restaura después.
- Correcciones manuales (tipo pública/privada, nombres en inglés de OpenAlex) en `CORRECCIONES`.
- Cruce SUNEDU: `data/sunedu_2023_2024.csv` (columna `k` = clave de la universidad; vacía = sin perfil OpenAlex).
