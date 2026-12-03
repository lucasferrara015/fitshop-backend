# Planificación de Paid Media — FitShop (Google Ads)

## 1. Objetivo y Alcance del Documento
Definir la arquitectura de adquisición paga en Google Ads para **FitShop** (e-commerce de equipamiento y accesorios fitness), conectando la estrategia de campañas con el esquema de medición implementado en Google Tag Manager (GTM) y Google Analytics 4 (GA4).

> **Nota de entorno y viabilidad técnica:** El MVP de FitShop opera sobre un entorno de desarrollo (`https://9pldt2.csb.app`). Debido a que Google Ads requiere un dominio comercial propio y método de facturación activo para verificar propiedades web, publicar anuncios y habilitar feeds de Merchant Center, este plan documenta la **arquitectura estratégica y de medición lista para producción**, validando el flujo de atribución en entorno sandbox mediante parámetros UTM y depuración en GA4.

---

## 2. Arquitectura de Campañas (Full-Funnel)

La estructura separa las campañas según la intención de búsqueda y la etapa del embudo para controlar la asignación de presupuesto y optimizar por valor de conversión.

| Campaña | Red / Formato | Objetivo del Embudo | Estrategia de Puja | Presupuesto Sugerido |
| :--- | :--- | :--- | :--- | :--- |
| **1. Search — Alta Intención (Genérica)** | Red de Búsqueda | Captura de demanda activa (usuarios buscando equipamiento específico) | Maximizar conversiones → *tCPA / tROAS tras histórico* | 50% |
| **2. Search — Marca (Brand Protection)** | Red de Búsqueda | Protección de búsquedas directas (`FitShop`) y cierre de tráfico recurrente | Maximizar clics / Cuota de impresiones | 10% |
| **3. Shopping — Catálogo de Productos** | Google Shopping *(requiere Merchant Center)* | Conversión directa mostrando foto, precio y disponibilidad en SERP | Maximizar el valor de conversión | 25% |
| **4. Remarketing — Recuperación de Embudo** | Display / Demand Gen | Recuperación de usuarios que dispararon `view_item` o `add_to_cart` sin `purchase` | Maximizar conversiones | 15% |

### Criterio de Selección de Pujas
* **Fase inicial (sin histórico de conversiones):** Se evita fijar un **ROAS objetivo (tROAS)** o **CPA objetivo (tCPA)** arbitrario desde el día uno, ya que restringe el aprendizaje del algoritmo sin datos previos. Se prioriza **Maximizar conversiones** (o **Maximizar el valor de conversión** una vez validado el paso dinámico de `value` y `currency` en `purchase`).

---

## 3. Segmentación, Palabras Clave y Audiencias

### Segmentación Geográfica y Demográfica
* **Ubicación:** Argentina (con prioridad/ajuste de puja positivo en **Gran Mendoza** por cercanía logística y reducción de costos de envío).
* **Idioma:** Español.
* **Dispositivos:** Todos (con monitoreo diferenciado de tasa de conversión Mobile vs. Desktop).

### Estructura de Grupos de Anuncios (Search)
* **Grupo 1 — Musculación y Pesas:**
  * *Concordancia de frase / exacta:* `"comprar mancuernas"`, `"kit de pesas en casa"`, `[mancuernas hexagonales precio]`, `"barra olimpica equipamiento"`.
* **Grupo 2 — Accesorios y Funcional:**
  * *Concordancia de frase / exacta:* `"colchoneta yoga mat"`, `"bandas elasticas entrenamiento"`, `"rueda abdominal"`, `"accesorios gym en casa"`.
* **Palabras clave negativas (exclusión desde el inicio):**
  * `gratis`, `usado`, `segunda mano`, `alquiler`, `rutinas`, `pdf`, `descargar`, `gimnasio cerca`, `empleo`, `trabajo`.

### Audiencias de Remarketing (vinculadas desde GA4)
1. **Abandonadores de carrito (Alta prioridad):** Usuarios con evento `add_to_cart` en los últimos 7 días y exclusión de `purchase`.
2. **Interesados en catálogo:** Usuarios con `view_item_list` o más de 2 páginas vistas en los últimos 14 días sin `add_to_cart`.
3. **Leads captados:** Usuarios con `generate_lead` (excluidos de campañas de captación inicial y orientados a ofertas de primera compra).

---

## 4. Taxonomía de Etiquetado y Atribución (UTMs)

Para garantizar trazabilidad limpia en GA4 (`session_source`, `session_medium`, `session_campaign`) y evitar tráfico fragmentado o atribuido como `direct / (none)`, todas las URLs finales utilizan una convención estricta en minúsculas y guiones bajos:

* **Estructura base:**
  `https://9pldt2.csb.app/?utm_source=google&utm_medium={medium}&utm_campaign={campaign_name}&utm_content={ad_group_or_creative}`

* **Ejemplos estandarizados por campaña:**
  * **Search Alta Intención:**
    `?utm_source=google&utm_medium=cpc&utm_campaign=ar_mza_search_generica_fitness&utm_content=mancuernas_pesas`
  * **Shopping Catálogo:**
    `?utm_source=google&utm_medium=cpc&utm_campaign=ar_mza_shopping_catalogo&utm_content=feed_general`
  * **Remarketing Carrito:**
    `?utm_source=google&utm_medium=display&utm_campaign=ar_mza_rmkt_carrito_7d&utm_content=oferta_envio`

---

## 5. Conversiones y KPIs de Seguimiento

La medición de rendimiento conecta las métricas de plataforma (Google Ads) con los eventos del `dataLayer` enviados a GA4:

### Eventos de Conversión Configurados
* **Conversión Principal (Macro):** `purchase` (incluye parámetros `transaction_id`, `value`, `currency: "ARS"`, `items`).
* **Conversión Secundaria (Micro / Lead):** `generate_lead` (envío de formulario de contacto/asesoramiento).
* **Micro-conversiones de diagnóstico (observación):** `add_to_cart`, `begin_checkout`.

### Matriz de KPIs por Etapa
| Etapa | Métrica | Fórmula / Origen | Objetivo de Decisión |
| :--- | :--- | :--- | :--- |
| **Atracción** | **CTR** *(Click-Through Rate)* | `Clics / Impresiones` (Google Ads) | Validar relevancia entre palabra clave y copy del anuncio. |
| **Tráfico** | **CPC Promedio** | `Costo Total / Clics` (Google Ads) | Controlar eficiencia de subasta por categoría de producto. |
| **Interés** | **Add-to-Cart Rate** | `Sesiones con add_to_cart / Sesiones totales` (GA4) | Detectar fricciones de precio, stock o UX en ficha de producto. |
| **Conversión** | **CVR** *(Tasa de Conversión)* | `Eventos purchase / Sesiones pagas` (GA4) | Evaluar calidad del tráfico adquirido y efectividad del checkout. |
| **Rentabilidad** | **CPA / ROAS** | `Costo / Conversiones` y `Ingresos purchase / Costo` | Definir escalado de presupuesto o pausa de grupos no rentables. |

---

## 6. Checklist de Paso a Producción (Dominio Comercial)
Para migrar este plan de entorno sandbox a operación real:
1. Migrar la aplicación de `csb.app` a un dominio propio con certificado SSL (`https://fitshop.com.ar`).
2. Verificar propiedad del dominio en **Google Search Console** y **Google Merchant Center**.
3. Activar perfil de facturación en la subcuenta de **Google Ads MCC** y vincular **GA4 ↔ Google Ads** para importar `purchase` y `generate_lead`.
4. Habilitar la etiqueta **Conversion Linker** en Google Tag Manager para preservar el parámetro `gclid` en navegadores con restricciones de cookies.