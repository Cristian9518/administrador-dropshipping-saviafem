<h1 align="center">Administrador de dropshipping Saviafem</h1>

<p align="center">
  <strong>Centro operativo para e-commerce y dropshipping: pedidos, logística, rentabilidad, WhatsApp, marketing y automatizaciones</strong>
</p>

<p align="center">
  <img alt="Laravel 12" src="https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white">
  <img alt="PHP 8.3" src="https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0B1736">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Shopify, WooCommerce y Dropi" src="https://img.shields.io/badge/integraciones-Shopify_·_WooCommerce_·_Dropi-6B4EFF">
  <img alt="WhatsApp con WPPConnect" src="https://img.shields.io/badge/WhatsApp-WPPConnect-25D366?logo=whatsapp&logoColor=white">
  <img alt="Servidor MCP con 59 herramientas" src="https://img.shields.io/badge/MCP-59_herramientas-0B1736">
  <img alt="Datos de demostración" src="https://img.shields.io/badge/capturas-datos_de_demostración-5A0FC8">
</p>

> **Proyecto privado en operación.** Este repositorio es la presentación pública del sistema. El código fuente, las credenciales, la configuración interna y los datos operativos **no se publican**.
>
> Las capturas fueron tomadas de un entorno local de demostración con datos sintéticos (`Cliente Demo`, `Saviafem Demo`, cuentas publicitarias y conversaciones de prueba). No contienen clientes, teléfonos, mensajes ni métricas reales.

---

## Índice

- [Visión general](#visión-general)
- [El problema](#el-problema)
- [Módulos y capacidades](#módulos-y-capacidades)
- [Integraciones](#integraciones)
  - [Shopify](#shopify)
  - [WooCommerce](#woocommerce)
  - [Dropi y logística](#dropi-y-logística)
  - [WhatsApp y WPPConnect](#whatsapp-y-wppconnect)
  - [Meta Ads, ofertas y marketing](#meta-ads-ofertas-y-marketing)
  - [n8n y eventos](#n8n-y-eventos)
- [Automatizaciones y recuperación de carritos](#automatizaciones-y-recuperación-de-carritos)
- [Inteligencia artificial y servidor MCP](#inteligencia-artificial-y-servidor-mcp)
- [Arquitectura del software](#arquitectura-del-software)
- [Stack tecnológico](#stack-tecnológico)
- [Seguridad y trazabilidad](#seguridad-y-trazabilidad)
- [Capturas de la plataforma](#capturas-de-la-plataforma)
- [Ecosistema de aplicaciones](#ecosistema-de-aplicaciones)
- [Mi participación en el proyecto](#mi-participación-en-el-proyecto)
- [Alcance de este repositorio](#alcance-de-este-repositorio)

---

## Visión general

**Administrador de dropshipping Saviafem** es una plataforma de software desarrollada desde cero para centralizar, gestionar y automatizar la operación real de comercio electrónico y dropshipping.

Conecta tiendas **Shopify** y **WooCommerce**, la operación logística de **Dropi**, la mensajería de **WhatsApp**, la publicidad de **Meta Ads** y las automatizaciones en un único sistema. Incorpora procesamiento de eventos, reglas de negocio, sincronizaciones programadas y un **servidor MCP** con herramientas de consulta, configuración y ejecución controlada para asistentes de IA.

Nace de combinar experiencia en desarrollo web con la gestión directa de un negocio de e-commerce: los problemas operativos reales se convierten en módulos del sistema. No es un proyecto académico ni un prototipo; es una aplicación privada en uso operativo y evolución continua.

---

## El problema

Una operación de dropshipping trabaja con información dispersa entre la tienda, el proveedor logístico, la transportadora, la publicidad, WhatsApp y hojas de cálculo. Esa fragmentación produce:

- Pedidos duplicados o desactualizados entre tienda y logística.
- Comunicaciones equivocadas durante sincronizaciones.
- Difícil seguimiento de guías, entregas y novedades logísticas.
- Costos, fletes, publicidad y devoluciones que no se consolidan por pedido.
- Tareas repetitivas de atención y seguimiento que consumen tiempo del equipo.
- Decisiones de compra y pauta sin una visión conjunta de ventas, inversión y rentabilidad.

Saviafem Admin centraliza esos procesos y los expone también a asistentes de IA mediante herramientas acotadas y auditables.

---

## Módulos y capacidades

| Módulo | Capacidades verificadas en el sistema |
|---|---|
| **Panel** | Indicadores operativos y comerciales del período: pedidos por estado logístico (por confirmar, en proceso, despachados, en tránsito, en reparto, entregados, cancelados, con novedad, devoluciones), ventas de tienda, gasto publicitario, utilidad realizada, ROI y recaudo de entregas. |
| **Pedidos** | Pedidos comerciales de Shopify/WooCommerce y pedidos logísticos de Dropi; filtros por estado, tienda, búsqueda y rango de fechas; total, utilidad y estado logístico; detalle del pedido, cliente, productos y trazabilidad. |
| **Entregas y novedades logísticas** | Estados de guía generada, despachado, en tránsito, en reparto, entregado, cancelación, devolución y novedad; historial de estados Dropi; sincronización de entregas con Shopify; alertas de pendientes operativos; recaudo por entregas según método de pago Dropi. |
| **Productos y variantes** | Catálogo de las tiendas, variantes, estado, origen, vínculo con Dropi y evidencia de coincidencias; detección de productos sin mapear y asignación de equivalencias para calcular costos y utilidad. |
| **Clientes** | Clientes sincronizados desde Shopify, historial de pedidos, gasto acumulado, datos de contacto y acciones directas de WhatsApp o correo. |
| **Costos y rentabilidad** | Costo del proveedor, flete, precio de venta, descuentos, gasto publicitario y utilidad por pedido y por período; reporte de rentabilidad con filtros por tienda, producto Dropi y rango de fechas. |
| **Caja y recaudo de entregas** | Resumen de pedidos entregados, método de pago del recaudo (`rate_type` de Dropi), dinero por recibir en wallet y conciliación de compras y entregas del período. |
| **Marketing** | Sincronización de **Meta Ads** (campañas, conjuntos y anuncios) con inversión, resultados, costo por resultado, impresiones, alcance, frecuencia, CPM y clics; constructor de **URLs UTM** con enlaces guardados; códigos de marketing para atribución en Control Diario y ofertas por cantidad. |
| **WhatsApp** | Bandeja de conversaciones y clientes, mensajes de texto y adjuntos, plantillas reutilizables, seguimientos configurables, envío manual y automatizado con reglas de seguridad; pedidos asistidos por WhatsApp con confirmación del cliente. |
| **Automatizaciones** | Disparadores de pedidos y logística, condiciones, esperas, acciones de WhatsApp, tareas, n8n y recuperación de carritos; constructor visual de flujo, historial de ejecuciones y modo seguro. |
| **Recuperación de carritos** | Casos de carrito abandonado desde eventos de Quick Order/n8n, enlace seguro de recuperación, etapas de seguimiento, detención por compra, respuesta o baja, edición y confirmación de pedidos recuperados. |
| **Inteligencia artificial (MCP)** | Servidor MCP con **59 herramientas** para consultar, analizar, configurar y —con autorización explícita— ejecutar acciones operativas desde Codex, OpenCode u otros clientes compatibles. |
| **Product Radar** | Módulo en desarrollo para investigación de productos, anuncios, tendencias y oportunidades comerciales. |

---

## Integraciones

### Shopify

- Instalación mediante **OAuth** de la aplicación de Shopify y conexión por tienda.
- Sincronización de **productos, variantes, clientes y pedidos**.
- Procesamiento de eventos y webhooks de la tienda.
- Integración con el e-commerce contraentrega: sincronización de estado de pago COD, entregas y cancelaciones.
- Operación multi-tienda: cada pedido, producto y cliente se asocia a su tienda; el panel permite filtrar por tienda.
- Conexión con **Quick Order** para eventos de intención de compra y carritos abandonados.

### WooCommerce

- Conexión mediante la **API REST de WooCommerce**, con credenciales administradas desde configuración y nunca expuestas en la interfaz.
- Registro de tiendas WooCommerce como origen comercial junto a Shopify.
- Integración con plugins propios de compra contraentrega y ofertas por cantidad del ecosistema Quick Order.
- Estado de sincronización y credenciales disponibles por tienda para el diagnóstico de integraciones.

### Dropi y logística

- Conexión autenticada con Dropi, con soporte para verificación en dos pasos (2FA/OTP) y reconexión controlada.
- Sincronización de **pedidos Dropi, tiendas, productos, guías, transportadora y estados**.
- Historial de estados logísticos y **novedades** para seguimiento de entregas y devoluciones.
- Mapeo entre productos de la tienda y productos/variaciones de Dropi para calcular costos y utilidad.
- Procesos programados de sincronización y resincronización de entregas hacia Shopify.
- Controles para no disparar comunicaciones indebidas durante sincronizaciones o reprocesos.

### WhatsApp y WPPConnect

- Integración con **WPPConnect** como proveedor de sesión de WhatsApp.
- Bandeja operativa con conversaciones, clientes, mensajes entrantes y salientes, adjuntos y plantillas.
- Plantillas configurables con variables del pedido, cliente, envío y logística, reutilizables en automatizaciones.
- Notificaciones de confirmación de pedido, guía generada, pedido despachado, en tránsito, en reparto, entregado y novedad logística.
- Seguimientos configurables con reglas de parada (compra, respuesta, solicitud de baja, expiración).
- **Pedidos por WhatsApp:** un asesor puede preparar un pedido a partir de la conversación, confirmar datos de entrega con el cliente y crear el pedido en Shopify de forma idempotente.

> Las capturas de WhatsApp corresponden al entorno de demostración local; por eso la sesión de WhatsApp aparece como «Desconectado» y los chats son sintéticos.

### Meta Ads, ofertas y marketing

- Conexión OAuth con **Meta Ads** y selección de cuentas publicitarias.
- Sincronización de campañas, conjuntos de anuncios, anuncios e insights por día.
- Métricas de inversión, resultados, costo por resultado, impresiones, alcance, frecuencia, CPM, clics, compras, ROAS y atribución.
- **Constructor UTM:** genera URLs con `utm_source`, `utm_medium`, `utm_campaign`, `utm_term` y `utm_content`, con sugerencias de contenido y enlaces guardados.
- **Códigos de marketing:** atribución de ventas y gasto publicitario por código o campaña para el Control Diario.
- **Ofertas por cantidad:** niveles de oferta y precios para tiendas compatibles; el módulo se integra con Quick Order.

### n8n y eventos

- API de eventos para integrar n8n con pedidos, clientes, productos, pedidos Dropi, capacidades y recuperación de carritos.
- Disparador genérico **Evento de n8n** que inicia automatizaciones con nombre de evento y contexto.
- Acción **Enviar a n8n** para continuar flujos externos.
- La división de responsabilidades es explícita: n8n orquesta eventos externos; Saviafem Admin es dueño de las plantillas, los seguimientos y el estado de las conversaciones para evitar envíos duplicados.

---

## Automatizaciones y recuperación de carritos

El motor de automatizaciones permite construir reglas visuales con:

- **Disparadores verificados:** pedido creado, pedido cancelado, guía generada, pedido despachado, pedido en tránsito, pedido en reparto, pedido entregado, novedad logística y evento de n8n.
- **Condiciones** sobre los datos disponibles del pedido, cliente, envío, logística y tienda.
- **Acciones:** enviar plantilla de WhatsApp, crear tarea para el equipo, enviar a n8n e iniciar recuperación de carrito.
- **Esperas, ramas condicionales y fin de flujo** en un constructor visual basado en nodos.
- **Seguridad:** toda automatización nueva se crea desactivada; las acciones de ejecución requieren autorización explícita y registro de ejecuciones.
- **Historial:** ejecuciones con estado, referencia, resultado, error y pasos.

La **recuperación de carritos** convierte eventos de abandono de Quick Order en casos operativos: obtiene un enlace seguro de recuperación, envía el primer WhatsApp y programa seguimientos configurables. El proceso se detiene automáticamente si el cliente compra, responde, solicita baja o vence la secuencia. Un asesor puede revisar el caso, editar la dirección o los productos y confirmar la creación del pedido en Shopify con clave idempotente.

---

## Inteligencia artificial y servidor MCP

El servidor MCP de Saviafem Admin conecta asistentes de IA con el centro operativo sin darles acceso libre a la base de datos ni a secretos.

- **Transporte:** Streamable HTTP en `/mcp/saviafem` (con token y scopes) o stdio para clientes locales.
- **Catálogo actual:** **59 herramientas** agrupadas por dominio y nivel de riesgo (`read`, `analysis`, `config`, `execute`).
- **Auditoría:** cada llamada se registra con actor, herramienta, riesgo, estado y duración; el historial es consultable incluso por MCP (`mcp_audit_list`), sin guardar argumentos sensibles.
- **Credenciales individuales:** conexiones creadas desde **Configuración → Integraciones → MCP**, con token mostrado una sola vez, permisos por herramienta y scopes; se pueden revocar. La interfaz muestra también la configuración para Codex y OpenCode.

### Qué aporta el MCP

| Dominio | Ejemplos de herramientas |
|---|---|
| **Negocio y rentabilidad** | `business_overview`, `profitability_report`, `marketing_codes` — resumen comercial y logístico, utilidad, ROAS, CPA, gasto Meta y atribución por código. |
| **Pedidos y logística** | `orders_list`, `order_show`, `dropi_orders_list`, `dropi_order_show`, `operational_pending_list` — pedidos comerciales y Dropi, estados, guías y pendientes operativos. |
| **Productos y mappings** | `products_list`, `product_show`, `unlinked_products`, `dropi_products_list`, `dropi_mappings_list`, `dropi_candidate` — catálogo, vínculos con Dropi y evidencia de coincidencias. |
| **Tiendas e integraciones** | `stores_list`, `integrations_status`, `sync_status` — estado de Shopify, WooCommerce, Dropi, Meta, WhatsApp, n8n, recuperación de Quick Order y sincronizaciones. |
| **Meta Ads y marketing** | `meta_accounts`, `meta_performance`, `utm_links_list`, `utm_link_preview`, `utm_content_suggest`, `utm_link_create`, `utm_link_delete` — rendimiento publicitario y gestión de enlaces UTM. |
| **Clientes y WhatsApp** | `customers_list`, `customer_show`, `conversations_list`, `conversation_messages`, `whatsapp_templates_list`, `whatsapp_template_create/update/toggle`, `whatsapp_followups_get/set`, `whatsapp_status`, `whatsapp_preview`, `whatsapp_send`. |
| **Automatizaciones** | `automation_catalog`, `automations_list`, `automation_show`, `automation_runs_list`, `automation_create/update`, `automation_toggle` — consulta el catálogo real, ejecuciones y configuración. |
| **Recuperación de carritos** | `cart_recovery_cases_list`, `cart_recovery_case_show`, `cart_recovery_start/stop`, `cart_recovery_confirm`, `cart_recovery_case_update/sync`, `whatsapp_order_create/retry`. |
| **Plataforma y auditoría** | `platform_status`, `mcp_audit_list` — estado técnico sin secretos e historial de llamadas MCP. |

### Cómo se controla el acceso

1. **Servidor habilitado:** si `MCP_SERVER_ENABLED=false`, las herramientas no operan.
2. **Roles por conexión:** `readonly` solo lectura y análisis; `operator` añade configuración; `admin` añade ejecución. El rol por defecto de una conexión local se define con `MCP_SERVER_ROLE`.
3. **Configuración controlada:** las herramientas `config` pueden deshabilitarse con `MCP_SERVER_ALLOW_CONFIG=false`.
4. **Ejecución desactivada por defecto:** las herramientas `execute` (envíos reales de WhatsApp, activar automatizaciones, iniciar/confirmar recuperaciones, sincronizaciones externas, crear pedidos) requieren `MCP_SERVER_ALLOW_EXECUTE=true` **y** `confirm=true` en la llamada.
5. **Scopes y credenciales:** cada conexión individual puede limitarse a herramientas y scopes concretos; la credencial se revoca desde el panel.
6. **Confirmaciones:** las operaciones sensibles exigen confirmación explícita; las herramientas de lectura y análisis nunca modifican datos.
7. **Auditoría:** las ejecuciones de herramientas y las acciones de negocio quedan registradas para trazabilidad.

> El asistente no debe inventar datos: si una integración o métrica no está disponible, debe reportarlo. El servidor no sustituye la validación humana en operaciones de envío o creación de pedidos.

<p align="center">
  <img src="screenshots/10-mcp-conexion.webp" alt="Configuración de integraciones de Saviafem Admin con MCP disponible, URL de conexión y clientes Codex/OpenCode" width="100%">
</p>

<p align="center"><em>Configuración → Integraciones: estado de Shopify, Dropi, WhatsApp y MCP; conexión y credenciales desde el panel. Captura del entorno local de demostración.</em></p>

---

## Arquitectura del software

```mermaid
flowchart LR
    subgraph Comercio["Comercio y logística"]
        SHOP["Shopify"]
        WOO["WooCommerce"]
        DROPI["Dropi"]
        QUICK["Quick Order / n8n"]
        META["Meta Ads"]
    end

    subgraph Core["Saviafem Admin · Laravel 12"]
        SYNC["Sincronizadores y webhooks"]
        DOMAIN["Pedidos, productos, logística y finanzas"]
        AUTO["Motor de automatizaciones"]
        WA["WhatsApp / WPPConnect"]
        MCP["Servidor MCP · 59 herramientas"]
        DB[(PostgreSQL)]
    end

    subgraph Canales["Salida"]
        INBOX["Bandeja y plantillas WhatsApp"]
        CLIENT["Codex / OpenCode / clientes MCP"]
        PANEL["Panel administrativo"]
    end

    SHOP <--> SYNC
    WOO <--> SYNC
    DROPI <--> SYNC
    META --> SYNC
    QUICK --> SYNC
    SYNC --> DOMAIN
    DOMAIN --> DB
    DOMAIN --> PANEL
    DOMAIN --> AUTO
    AUTO --> WA
    AUTO --> QUICK
    WA --> INBOX
    MCP --> DOMAIN
    CLIENT <--> MCP
```

**Capa de integración:** APIs, OAuth, webhooks y sincronizaciones programadas con Shopify, WooCommerce, Dropi, Meta Ads, WPPConnect y n8n.

**Capa de aplicación:** backend Laravel con lógica de negocio, sincronizadores, reglas de atribución, cálculo de utilidad, automatizaciones y auditoría.

**Capa de datos:** PostgreSQL para pedidos, productos, clientes, logística, publicidad, conversaciones, automatizaciones, credenciales y registros de auditoría.

**Capa de automatización:** eventos de negocio, condiciones, esperas, colas, tareas programadas y acciones sobre WhatsApp, tareas internas y n8n.

**Capa de inteligencia artificial:** servidor MCP con catálogo de herramientas clasificadas por riesgo, permisos, scopes y confirmación.

**Capa de presentación:** panel administrativo React/Inertia y bandeja de WhatsApp.

---

## Stack tecnológico

| Área | Tecnologías |
|---|---|
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | React 18, Inertia.js, Vite, Tailwind CSS, React Flow para el constructor de automatizaciones |
| Base de datos | PostgreSQL |
| Integraciones | APIs REST, GraphQL, OAuth, webhooks, n8n |
| E-commerce | Shopify, WooCommerce, Quick Order |
| Logística | Dropi |
| Mensajería | WhatsApp mediante WPPConnect |
| Publicidad y analítica | Meta Ads, UTMs, códigos de marketing |
| Inteligencia artificial | Model Context Protocol (MCP), Codex, OpenCode |
| Infraestructura | Linux, Docker, Git/GitHub |
| Desarrollo asistido por IA | OpenCode, Codex, Claude Code |

---

## Seguridad y trazabilidad

- Acceso administrativo con **verificación anti-bot (Turnstile)** y **autenticación en dos pasos (2FA)**.
- Roles y permisos: administración de integraciones y usuarios restringida a perfiles autorizados.
- Credenciales de integraciones administradas desde el servidor y **no serializadas** hacia el frontend.
- Tokens MCP individuales mostrados una sola vez, con permisos y revocación.
- Operaciones de ejecución MCP desactivadas por defecto y sujetas a `confirm=true`.
- Registro de auditoría de automatizaciones, ejecuciones y llamadas MCP.
- **Este repositorio no contiene** `.env`, tokens, bases de datos, respaldos, código fuente ni información de clientes.

---

## Capturas de la plataforma

Todas las capturas fueron generadas en el entorno local de demostración con datos sintéticos.

### Panel operativo

![Panel de Saviafem Admin con indicadores de pedidos, entregas, ventas, publicidad y utilidad](screenshots/01-panel.webp)

Resumen del período con pedidos por estado logístico, ventas de tienda, gasto publicitario, utilidad realizada, ROI y recaudo por entregas. En la captura se usa el rango personalizado de demostración.

### Pedidos y logística

![Listado de pedidos con cliente, producto, total, utilidad y estado logístico](screenshots/02-pedidos.webp)

Pedidos sincronizados desde Dropi con filtros por estado, búsqueda y columnas de total, utilidad y estado logístico. Los datos de clientes son sintéticos (`Cliente 451`).

### Estadísticas y rentabilidad

![Estadísticas de pedidos, entregas, cancelaciones y publicidad frente a resultados](screenshots/03-estadisticas.webp)

Evolución diaria de pedidos, entregados y cancelaciones; estado operativo; relación entre gasto publicitario y resultados. Reutiliza el mismo motor de métricas del Control Diario.

### Automatizaciones

![Constructor visual de automatizaciones con disparador Pedido entregado y acción Enviar WhatsApp](screenshots/04-automatizacion-flujo.webp)

Constructor de flujos por nodos: disparador, acción, condiciones, esperas y fin. La captura muestra una regla de demostración que envía una plantilla de WhatsApp al entregar un pedido.

![Listado de automatizaciones con disparador, estado, última ejecución y resultado](screenshots/05-automatizaciones.webp)

Listado de reglas con estado, última ejecución y resultado. Las automatizaciones nuevas se crean desactivadas por seguridad.

### Meta Ads

![Pantalla de Meta Ads con campañas, presupuesto, resultados, costo por resultado e inversión](screenshots/06-meta-ads.webp)

Campañas, conjuntos y anuncios sincronizados desde Meta con métricas de inversión, resultados, costo por resultado, impresiones, CPM y clics. Cuentas y cifras de demostración.

### Constructor UTM

![Constructor de URLs UTM con URL generada y enlaces recientes](screenshots/07-constructor-utm.webp)

Generación y guardado de enlaces parametrizados para campañas, con tienda, URL de destino, fuente, medio, campaña, término y contenido.

### WhatsApp

![Bandeja de WhatsApp con conversaciones sintéticas y mensajes](screenshots/08-whatsapp.webp)

Bandeja con conversaciones, mensajes y clientes. La captura corresponde al entorno local de demostración sin sesión real de WhatsApp conectada; nombres y teléfonos son ficticios.

![Plantillas de WhatsApp configurables para la operación y las automatizaciones](screenshots/09-whatsapp-plantillas.webp)

Plantillas reutilizables para confirmaciones, guías, entregas y novedades logísticas, disponibles para las automatizaciones.

### MCP en el panel

![Herramientas disponibles en el servidor MCP de Saviafem Admin](screenshots/11-mcp-herramientas.webp)

Catálogo de herramientas MCP visible desde configuración, con etiquetas de riesgo (lectura, análisis, configuración, ejecución) y descripción de cada operación.

---

## Ecosistema de aplicaciones

### Quick Order para Shopify

Aplicación para Shopify con formularios de compra personalizables, ofertas por cantidad, checkout contraentrega, recuperación de carritos y webhooks.

[Ver repositorio de Quick Order para Shopify](https://github.com/Cristian9518/compra-rapida-shopify)

### Quick Order para WooCommerce

Plugin privado con formularios modales, promociones y ofertas por cantidad para operaciones contraentrega.

### Product Radar

Módulo en desarrollo para investigación de productos, anuncios, tendencias y oportunidades comerciales con datos e inteligencia artificial.

---

## Mi participación en el proyecto

Como desarrollador y creador de Administrador de dropshipping Saviafem participo en todo el ciclo de vida:

- Análisis de necesidades operativas y diseño de arquitectura.
- Desarrollo Full Stack (Laravel, React, PostgreSQL).
- Diseño e implementación de integraciones con Shopify, WooCommerce, Dropi, WhatsApp, Meta Ads y n8n.
- Modelado de datos, sincronización, idempotencia y control de duplicados.
- Motor de automatizaciones, recuperación de carritos y flujos de mensajería.
- Implementación del servidor MCP con permisos, scopes, confirmaciones y auditoría.
- Infraestructura, despliegue, mantenimiento y evolución.

---

## Alcance de este repositorio

- Es una **presentación pública de portafolio**, no un paquete instalable ni una distribución open source.
- **No incluye** código fuente, variables de entorno, credenciales, bases de datos, datos de clientes ni métricas reales.
- Las capturas y cifras son de demostración y no representan resultados comerciales generales.
- No se afirma que el sistema esté desplegado en un entorno público de pruebas ni se publican detalles internos de seguridad.

© 2026 Cristian Andrés Loaiza Flórez. Todos los derechos reservados sobre el software propietario. La publicación de este material demostrativo no concede una licencia de uso, modificación o distribución del software.

---

**Desarrollado por Cristian Andrés Loaiza Flórez**

Full Stack Developer · Software Integrations · AI & Automation

[GitHub](https://github.com/Cristian9518) · [LinkedIn](https://linkedin.com/in/cristian-loaiza-florez-64ba83246)
