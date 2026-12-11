# PANEL · limusin-panel-regional

<!-- Ficha viva de esta carpeta. La lee Datawork cada día. Formato: biblioteca_ixorigue/panel_data/PLANTILLA_PANEL.md -->

## Proyecto: limusin_panel_regional

- nombre: limusin-panel-regional
- vertical: calidad
- fase: idea
- publicar: no
- actualizado: 2026-12-11

> Sin ficha en Datawork todavía. Borrador generado automáticamente del README y los logs: revisarlo, completar Objetivo/Problema/Solución/KPIs y quitar `publicar: no` para publicarlo.

### Resumen
Panel interactivo (Streamlit) con mapas por Comunidad Autónoma/provincia de índice de parición y espacio interpartos (año natural 2025), más "Limusin GPT": un agente conversacional especializado en producción de ganaderías cárnicas que responde preguntas sobre estos datos.

### Hitos
- 2026-12-11 | Aplicado el diseño CowPro a todo el código del proyecto (Figtree, colores, tamaños, sin sombras, degradados ni emojis) y retirados los logos antiguos
- 2026-12-11 | Adoptada la marca CowPro: nombre y logo sustituidos en los textos visibles del código (sin ejecutar los informes)

## Reglas de actualización (obligatorias para quien trabaje en este proyecto, incluido Claude)

1. Cada día que se trabaje aquí, añadir una entrada fechada (AAAA-MM-DD) al log del proyecto (`log_proyecto.md` o `log_diario.md`): qué se hizo, por qué y con qué resultado.
2. El mismo día, reflejarlo en este `PANEL.md`: nueva línea en «Hitos» (`fecha | texto` en pasado, una línea), KPIs si han cambiado (`valor | etiqueta` con su fecha), «Próximos pasos» y `actualizado`.
3. Una cifra, un sitio: si cambia un umbral, una versión o un KPI, actualizarlo en todos los lugares donde aparezca (código, docs, log y este PANEL.md) y anotarlo en «Valores clave». Antes de escribir una cifra, comprobarla contra el código o los datos.
4. Figuras o informes nuevos (PNG, gráficos): añadirlos a «Figuras» con título y ruta relativa a esta carpeta.
5. No borrar historia: lo corregido se anota como «corregido» con su fecha.
6. Al abrir una sesión en este proyecto, leer primero este `PANEL.md` y la última entrada del log.
7. Todo cambio o novedad, por pequeño que sea (código, versión, umbral, análisis, informe, decisión, visita, reunión), se registra el mismo día en el log y en «Hitos». Nada queda sin trackear.
8. Los KPIs de producción (datos reales) y los de backtest o experimento son cosas distintas: se etiquetan siempre `Producción · …` o `Backtest · …` y nunca se mezclan en la misma cifra.

Datawork (`biblioteca_ixorigue/panel_data`) lee este archivo cada día a las 10:00 y avisa de lo que esté desactualizado.
