# gastrocontrol-tpi-utn
TPI Organización Empresarial (UTN) - Sistema GastroControl
# GastroControl — Trabajo Práctico Integrador (TPI)

**Asignatura:** Organización Empresarial  
**Carrera:** Tecnicatura Universitaria en Programación a Distancia (TUP AD) — UTN  
**Integrante:** Matías López  
**Equipo Docente:** Prof. Gabriela Martínez (Titular), Prof. Carolina Bruno, Prof. Mario Raúl López, Prof. Andrea Ramos (Adjuntos)  

---

## 1. Descripción del Proyecto

**GastroControl** es un sistema orientado a la gestión operativa integral de un establecimiento gastronómico. Su objetivo es automatizar y controlar el flujo de **clientes**, la **toma y seguimiento de pedidos/comandas** y el **control en tiempo real del inventario de insumos**, articulando los conceptos de la **Teoría General de Sistemas (TGS)**, el **Proceso Administrativo** (Planeación, Organización, Dirección y Control), el **modelado de procesos (BPMN 2.0)**, el **diseño de datos SQL** y el **trabajo colaborativo mediante Git, GitHub y metodologías ágiles**.

---

## 2. Enfoque Sistémico y Estructura Organizacional

* **Sistema Abierto (TGS):**
  * **Entradas:** Pedidos de clientes, datos comerciales/fiscales, materias primas e insumos, recursos humanos y financieros.
  * **Procesos de Transformación:** Validación de pedidos, verificación de stock, preparación en cocina, despacho y facturación.
  * **Salidas:** Pedidos entregados, comprobantes, reportes de consumo y alertas de reposición de stock.
  * **Retroalimentación:** Control de niveles mínimos de inventario (`stock_minimo`) y métricas de tiempos de atención.
* **Estructura Formal:** Separación funcional entre Dirección/Gerencia Gastronómica, Administración y Control de Stock, Operación (Salón, Cocina y Despacho) y Desarrollo/Gestión Técnica.

---

## 3. Artefactos del Repositorio

| Artefacto | Ruta en el Repositorio | Descripción |
| :--- | :--- | :--- |
| **Proceso de Negocio (BPMN 2.0)** | [`docs/bpmn/proceso_gestion_pedidos.md`](docs/bpmn/proceso_gestion_pedidos.md) | Modelado del flujo de gestión de pedidos, validación de disponibilidad y excepciones ante quiebre de stock. |
| **Diccionario de Datos SQL** | [`sql/diccionario_datos.sql`](sql/diccionario_datos.sql) | Definición estructural y relacional de las entidades críticas: `CLIENTE`, `PEDIDO` e `INSUMO`. |

---

## 4. Flujo de Trabajo Colaborativo y Gestión Ágil

* **Estrategia de Ramas (Git Flow simplificado):**
  * `main`: Versión estable y consolidada del proyecto.
  * `develop`: Rama principal de integración continua.
  * `feature/*`: Ramas secundarias para el desarrollo aislado de cada artefacto (ej. `feature/modelo-datos`, `feature/bpmn`), integradas mediante **Pull Requests (PR)** con revisión técnica.
* **Tablero Ágil (Kanban):**
  * Gestión del backlog mediante Historias de Usuario en [GitHub Projects](https://github.com/users/MLbuga13/projects/2/views/1) siguiendo los estados `Todo` (Por Hacer), `In Progress` (En Progreso) y `Done` (Listo).

---

## 5. Indicadores de Control y Desempeño

Para auditar el funcionamiento y la calidad operativa del sistema se definen los siguientes indicadores clave:

1. **Tiempo promedio de procesamiento de comanda:** Medición en minutos desde el registro del pedido hasta su ingreso efectivo en cocina.
2. **Tasa de quiebre de stock:** Porcentaje de pedidos demorados o rechazados por falta de insumos respecto del total de pedidos recibidos.
3. **Cumplimiento de umbral de reposición:** Tiempo transcurrido entre la alerta por perforación de `stock_minimo` y la emisión de la orden de compra al proveedor.
4. **Trazabilidad documental y técnica:** 100% de los artefactos versionados mediante ramas `feature/*` e integrados vía Pull Request hacia `develop`/`main`.

---

## 6. Declaración de Uso de IA

En cumplimiento con las pautas metodológicas de la cátedra, se detalla el uso crítico de herramientas de Inteligencia Artificial Generativa (ChatGPT / Gemini) durante el desarrollo del TPI:

* **Propósito y Prompts Utilizados:** Se emplearon asistentes de IA como apoyo para estructurar el borrador inicial del diccionario de datos SQL, revisar la sintaxis de documentación en Markdown/Mermaid para el diagrama BPMN y organizar la redacción de las Historias de Usuario y el presente `README.md`.
* **Validación y Correcciones Humanas Aplicadas:**
  * Se ajustaron los tipos de datos, claves primarias (`PK`), claves foráneas (`FK`) y restricciones de negocio de las entidades `CLIENTE`, `PEDIDO` e `INSUMO` para garantizar coherencia con el dominio gastronómico real y las consignas de la Entrega 3.
  * Se corrigieron las compuertas lógicas y flujos de excepción en el proceso BPMN para reflejar correctamente la validación de stock y la notificación ante faltantes.
  * Se verificó manualmente la estructura de ramas (`main`, `develop`, `feature/*`), los mensajes de commit, los enlaces internos del repositorio y el tablero ágil en GitHub Projects.
