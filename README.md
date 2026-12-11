# Esperanza Arcila · Informes de campañas Meta Ads

Cliente: **Esperanza Arcila · Arte que transforma** (esperanzaarcila.com, Instagram @esperanza_arcila_arte) · Agencia: We Rock

Pauta: **$600.000**, 18 nov – 18 dic 2026, cuenta publicitaria CP Artify.
| Campaña | Objetivo | Presupuesto |
|---|---|---|
| C1 · WhatsApp | Conversaciones | $360.000 |
| C2 · Tienda | Visitas a esperanzaarcila.com | $180.000 |
| C3 · Remarketing | Visitantes de la tienda (desde 1 dic) | $60.000 |

## Informes
| Corte | Período | Carpeta |
|---|---|---|
| 26 nov 2026 | 18 – 25 nov (primera semana) | `reportes/2026-11-26/` |
| 3 dic 2026 | Semana 26 nov – 3 dic + acumulado 18 nov – 3 dic (todo a WhatsApp desde el 1 dic) | `reportes/2026-12-03/` |
| 10 dic 2026 | Semana 4 – 10 dic + acumulado 18 nov – 10 dic (C5 personas, C4 empresas, C3 remarketing; 2 ventas web) | `reportes/2026-12-10/` |

## Proceso de cada corte (semanal)
Desde el 3 dic 2026 los comités con Esperanza son **semanales**. Próximo corte: **17 dic 2026** (cierre).

**Estructura fija del informe** (plantilla: `reportes/2026-12-03/index.html`, sección `#semana-acumulado`):
- **Bloque 1 · Esta semana:** los 7 días desde el comité anterior (ej. corte 10 dic = 4 – 10 dic).
- **Bloque 2 · Acumulado:** todo desde el 18 nov 2026.
- Ambos bloques en todas las métricas: conversaciones/leads, visitas a la tienda, gasto, impresiones, alcance, embudo del pixel (PageView → ViewContent → AddToCart → InitiateCheckout → Purchase), redes (seguidores, comentarios) y tabla por anuncio.
- Sección **Productos más vistos** (semana y acumulado): requiere Google Analytics; el pixel no desglosa por producto.

**Pasos:**
1. Ads Manager → Anuncios, dos consultas: `date=<inicio_semana>_<corte+1>` y `date=2026-11-18_<corte+1>` (la fecha final del parámetro es exclusiva). Copiar gasto, impresiones, alcance, resultados, costo por resultado (más clics/CTR/CPM, video e interacción si se profundiza) a `data/AAAA-MM-DD_semana_acumulado.csv` y `data/AAAA-MM-DD_anuncios.csv`.
2. Desgloses de C1 (edad, sexo, plataforma, región) para la semana → `data/AAAA-MM-DD_desgloses_C1.csv`.
3. Administrador de eventos → conjunto de datos de Esperanza Arcila - Artista, mismos dos rangos → `data/AAAA-MM-DD_pixel_semana_acumulado.csv`. Las compras del pixel se confirman contra los pedidos de WooCommerce.
4. Business Suite → Estadísticas (Facebook e Instagram) y comentarios nuevos → `data/AAAA-MM-DD_redes_semana_acumulado.csv`. Nunca publicar el WhatsApp personal de Esperanza ni su dirección.
5. Preguntar a Esperanza por ventas cerradas por WhatsApp en la semana (y acumuladas).
6. Copiar `reportes/<último>/index.html` a `reportes/<fecha>/`, actualizar ambos bloques y exportar el PDF:
   ```bash
   "/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf="reportes/<fecha>/EsperanzaArcila_Informe_<fecha>.pdf" "file:///<ruta>/reportes/<fecha>/index.html"
   ```
7. Agregar la fila del corte en la tabla de Informes, commit y push; verificar en GitHub Pages.
