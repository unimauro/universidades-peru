# BACKLOG — Observatorio de Universidades del Perú

Última actualización: 1-dic-2026 (extracción OpenAlex con corte 1-dic-2026).

## Hecho (dic-2026)
- [x] ETL re-ejecutado con OpenAlex actual (sin correo en las solicitudes; venv en ~/.venvs/universidades-peru).
- [x] Fecha de corte visible + aviso de no comparabilidad con jul-2026 (OpenAlex reconstruyó su base).
- [x] Corregido: 8 privadas marcadas como públicas (USIL, UTEC, Ulima, UDEP, USMP, UCSM, UCT, UPRIT).
- [x] Nombres en inglés de OpenAlex → español (UNAMAD, UPAO, ULADECH, UCT, UPRIT, UPLA, UCAL, Leonardo Da Vinci).
- [x] Front: el JSON ahora sale ordenado por rank (antes quedaba en el orden viejo y el podio/top 15 lo asumía).
- [x] Columna y sección «Ranking SUNEDU 2023-2024 vs Índice» (71 de 87 universidades cruzadas).
- [x] README: pesos del Índice corregidos (decía 40/25/20/15; el real es 45/25/15/15).
- [x] Verificación manual del h-index (UPCH, PUCP, UNI, UNSAAC, UCV) contra la lista de trabajos de OpenAlex.

## Pendiente
- [ ] Decidir si excluir tesis (`type:dissertation`) del volumen: en UCV son ~57 % de sus trabajos. Cambiaría la metodología → consultar antes.
- [ ] El `works_count` de la entidad institución no coincide con el conteo de `/works?filter=institutions.id` (UCV 88k vs 35k; UPCH 28.6k vs 23.2k). Evaluar usar el conteo de /works para volumen y citas/pub.
- [ ] Verificar contra el PDF de SUNEDU si U. N. Pedro Ruiz Gallo y otras grandes faltan de verdad en el ranking (la tabla usada viene de plan-peru-2050/ranking-sunedu, que se estaba editando el 1-dic).
- [ ] Re-auditar top-10 trabajos más citados de las universidades que más subieron (UCV, UP, ESAN, USMP, UNHEVAL).
- [ ] Universidades con < 30 trabajos (UPIG, U. Simón Bolívar, Chuluncayani, UPI, UPP): mostrar como «sin datos suficientes» o excluir.
- [ ] Acrónimos faltantes (Juan Mejía Baca, Las Américas, Sergio Bernales, Integración Global, Simón Bolívar, Chuluncayani): confirmar siglas oficiales.
- [ ] og-image.jpg es de junio (dice 96 universidades): regenerar.
- [ ] MEF: el presupuesto sigue siendo PIM/devengado 2025 (año cerrado, desde caché). Agregar 2026 cuando cierre el año.
- [ ] Textos fijos de la sección Patentes (INDECOPI 2025) no se tocaron.
- [ ] Hoja de ruta: método estilo Leiden (conteo fraccional, normalización por campo).
