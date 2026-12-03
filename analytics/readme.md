# Analytics & Paid Media Architecture — FitShop

Este directorio documenta la implementación analítica, la gobernanza de datos y la planificación de adquisición paga (Paid Media) diseñadas para **FitShop**, conectando las interacciones del cliente y las validaciones del backend con **Google Tag Manager (GTM)** y **Google Analytics 4 (GA4)**.

---

## 📂 Estructura de Documentación

* **[`tracking-plan.md`](./tracking-plan.md)** — Diccionario de eventos (`dataLayer`), reglas de negocio, prevención de PII, configuración de eventos clave (`purchase` y `generate_lead`) y embudo de conversión en GA4.
* **[`paid-media-plan.md`](./paid-media-plan.md)** *(Planificación de Paid Media)* — Arquitectura full-funnel para Google Ads (Search, Shopping y Remarketing), segmentación geográfica (Argentina / Gran Mendoza), taxonomía de etiquetado UTM, matriz de KPIs y checklist de paso a producción.

---

## 🛠️ Stack y Configuración Técnica

* **Google Analytics 4 (GA4):** Propiedad `G-EBC6QLZ7H4` (Flujo: *Web Tienda*).
* **Google Tag Manager (GTM):** Contenedor conectado al frontend (React + TypeScript) para la captura de eventos personalizados del `dataLayer`.
* **Validación Backend (Python / Flask):**
  * `purchase` disparado únicamente tras confirmación validada contra backend / webhook de Mercado Pago para evitar falsos positivos por cierre de pestaña.
  * `generate_lead` disparado únicamente ante respuesta `HTTP 201` del endpoint `POST /api/suscribir`, evitando duplicados en errores de validación (`HTTP 400 / 409`).
* **Gobernanza y Privacidad (PII):** Prohibición estricta de enviar datos personales identificables (correos, nombres, teléfonos) al `dataLayer`.

---

## 📊 Embudo de Conversión Medido

1. `view_item_list` — Exposición del catálogo de productos (`ProductsSection.tsx`).
2. `add_to_cart` — Intención de compra sobre producto específico (`item_id`, `item_name`, `price`).
3. `begin_checkout` — Transición hacia preferencia de pago en Mercado Pago.
4. `purchase` *(Evento Clave)* — Compra confirmada por backend.
5. `generate_lead` *(Evento Clave)* — Suscripción/contacto validado (`HTTP 201`).

---

## 🚧 Estado del Proyecto y Alcance de Entorno

* **Implementado:** Instrumentación de `dataLayer` + GTM + GA4, definición de eventos clave, exploración de embudo y documentación técnica/estratégica (`tracking-plan.md` y `paid-media-plan.md`).
* **Exploración de Google Ads:** Se configuró la estructura de cuenta Administrador (MCC) y borradores de campaña para validar criterios de puja y conversión.
* **Limitación de Infraestructura:** El MVP corre en un entorno sandbox (`https://9pldt2.csb.app`), el cual no constituye un dominio comercial propio verificable en Google Ads ni Merchant Center; por ello, el proyecto no cuenta con pauta activa ni tráfico pago en producción y documenta el checklist completo para su despliegue comercial.
```[cite: 1, 2]
