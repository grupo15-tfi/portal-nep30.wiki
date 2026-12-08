# 🧪 Pruebas y calidad

Resumen de cómo se probó el sistema. El detalle completo está en el capítulo 8 del Informe Final y en el Informe de pruebas de rendimiento.

| | Prueba | Resultado |
|:---:|---|---|
| 🤖 | **Pruebas automatizadas** (PHPUnit), en cada pull request con GitHub Actions contra MySQL 8 | **479 pruebas en verde** (v0.5.1) |
| 🗄️ | **Pruebas de la base de datos**: restricciones, disparadores y procedimientos | 139 pruebas |
| 🤝 | **Pruebas cruzadas**: otro integrante prueba cada pull request antes de aprobarlo | En cada historia |
| 🚦 | **Lighthouse** (PageSpeed Insights), 9 páginas públicas en celular y computadora, 01/12/2026 | Accesibilidad 96–100 · SEO 100 en 8 de 9 páginas |
| 📈 | **Prueba de carga con Apache JMeter**, 100 usuarios simultáneos, 06/12/2026 | **0 errores** en 12 301 pedidos · 99,8 % por debajo de 3 s |
| 🧑‍🤝‍🧑 | **Evaluación de usabilidad** con usuarios reales (cuestionario SUS) | Protocolo listo; pendiente de aplicar |

## 📈 Prueba de carga (JMeter)

100 usuarios virtuales pidieron cinco páginas públicas (Inicio, Oferta educativa, Sedes, Historia y Calendario) durante unos seis minutos sobre el servidor de demostración en Azure.

| Página | Pedidos | Errores | Mediana | Percentil 95 | Percentil 99 |
|---|---:|---:|---:|---:|---:|
| Inicio | 2503 | 0 | 0,60 s | 0,94 s | 1,93 s |
| Oferta educativa | 2483 | 0 | 0,63 s | 1,19 s | 2,50 s |
| Sedes | 2459 | 0 | 0,41 s | 0,75 s | 1,81 s |
| Historia | 2417 | 0 | 0,39 s | 0,72 s | 1,29 s |
| Calendario | 2439 | 0 | 0,40 s | 0,72 s | 0,93 s |
| **Total** | **12 301** | **0** | **0,51 s** | **0,89 s** | **1,69 s** |

<img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/pruebas/jmeter_tiempos.png" alt="Tiempo de respuesta por página con 100 usuarios simultáneos">

Se cumple el requisito **RNF05** (respuesta menor a 3 segundos): solo 22 pedidos (0,18 %) lo superaron. Durante la prueba, la CPU del servidor no pasó del 30 %.

<img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/pruebas/azure_metricas.png" alt="Uso de CPU y datos enviados por el servidor durante la prueba">

> [!NOTE]
> La prueba midió la respuesta del servidor (la página HTML) en el entorno de demostración. Se repetirá en el servidor de la institución antes de la versión 1.0.

## 🚦 Lighthouse

- **Accesibilidad:** entre 96 y 100 en las 9 páginas públicas.
- **SEO:** 100 en 8 de 9 páginas.
- **Rendimiento:** la única nota por debajo de 90 es Sedes en celular (76), por los mosaicos del mapa de OpenStreetMap, un servicio externo.
- Las correcciones que marcó la auditoría (meta descripción en el ingreso, orden de encabezados en Noticias y conexión anticipada a los mosaicos del mapa) se publicaron en la **v0.5.1**.
