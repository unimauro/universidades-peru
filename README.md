# 🇵🇪 Observatorio de Universidades del Perú

Ranking de investigación de las universidades peruanas (públicas y privadas) con **datos reales** de [OpenAlex](https://openalex.org) (CC0).

**🔗 En vivo:** https://unimauro.github.io/universidades-peru/

## Qué muestra
- **95 universidades** (37 públicas, 58 privadas) con bibliometría real: publicaciones, citaciones, h-index, citas por publicación.
- **Índice de Investigación** (referencial, 0–100), ponderado hacia impacto: h-index 45%, citas/publicación 25% (tope percentil 95), publicaciones 15% (log) y citaciones 15% (log). Es el que calcula `etl/actualizar.py` y el que muestra el sitio.
- **Ranking SUNEDU 2023-2024 vs. Índice**: puesto oficial dentro de su grupo (públicas/privadas) junto al puesto del Índice entre las mismas universidades (`data/sunedu_2023_2024.csv`).
- **Fecha de corte** visible (`meta.corte`). Última extracción: 1-dic-2026.
- Ranking completo **buscable, filtrable y ordenable**.
- Comparación **pública vs privada** y gráficos de volumen vs impacto.
- Asistente de IA para preguntar a los datos.

## Honestidad / limitaciones
- La bibliometría favorece áreas de alta citación (medicina, ciencias) sobre ingeniería o humanidades.
- Un solo paper muy citado puede inflar el h-index de una universidad pequeña.
- **No** mide docencia, empleabilidad ni infraestructura. Es un retrato de **producción científica**, no un ranking oficial.
- OpenAlex reconstruyó su base entre 2025 y 2026: las cifras de dic-2026 **no son comparables** con extracciones anteriores (jul-2026). Ahora incluye muchas tesis de repositorios.
- La lista de universidades se fija a mano (exclusiones por afiliación contaminada, p. ej. Universidad San Pedro); algunas tienen muy poca producción indexada.

## Datos
`data/universidades.json` — generado por `etl/actualizar.py` (OpenAlex + SCImago + MEF/SIAF). Ver `etl/README.md`.
`data/sunedu_2023_2024.csv` — puestos oficiales del Ranking SUNEDU (V Informe Bienal 2023-2024) con el cruce de nombres a mano.

## Proyecto hermano
🎓 [Hacia el Gemelo Digital de la UNI](https://unimauro.github.io/gemelo-digital-uni/) — observatorio + simulador de impacto de la Universidad Nacional de Ingeniería.

---
Creado por Carlos Cárdenas Fernández. Datos OpenAlex (CC0).
