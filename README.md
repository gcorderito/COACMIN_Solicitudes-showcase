# 🖥️ Sistema de Escritorio para Gestión de Solicitudes, Presupuestos y Boletos

> **Nota de confidencialidad:** Este repositorio funciona como documentación y vitrina técnica (*showcase*) de una aplicación de escritorio en producción. El código fuente, los scripts de base de datos y los parámetros de infraestructura son propietarios y no se incluyen en este repositorio.

Aplicación de escritorio desarrollada en **Python** y **PyQt5** con persistencia en **PostgreSQL**, orientada a centralizar la importación de datos desde el sistema core, la gestión de solicitudes de crédito, el control presupuestario mensual y la emisión/consulta de boletos para sorteos.

---

## 🎯 Contexto y Problema Resuelto
La operación requería un punto de trabajo unificado en escritorio para sincronizar información de socios y solicitudes desde la base del sistema core, registrar y actualizar expedientes crediticios con tablas de amortización y formularios en PDF, controlar presupuestos mensuales con cierres definitivos y administrar boletos de sorteos con reglas de antigüedad.

---

## 🧩 Módulos y Funcionalidades

* **Acceso y Selección de Oficina:** Autenticación de usuario y selección de oficina al iniciar sesión, con menú principal modular y cierre de sesión.
* **Importación desde el Sistema Core:**
  * Sincronización de **socios** nuevos que existen en el core pero aún no en la base del módulo[cite: 6].
  * Importación de **solicitudes de crédito nuevas** y actualización incremental de **solicitudes existentes** (garantes, garantías y cuotas faltantes).
* **Gestión de Solicitudes de Crédito:**
  * Búsqueda y filtrado por cédula/código, nombres y rango de fechas[cite: 10].
  * Registro y edición de solicitudes: propósito, tipo y clasificación de crédito, montos, aportes, cupo disponible, plazos, tasas, tipo de cuota y forma/fecha de pago.
  * Gestión de **garantes** y **garantías** (con o sin fecha de vencimiento).
  * Generación de **tablas de amortización** (capital, interés, seguros, cuota, saldos y fechas).
  * Formularios detallados de datos personales, domicilio, cónyuge, actividad económica, referencias comerciales/bancarias/personales y estado financiero/patrimonial para solicitante y garantes.
  * Generación de **expedientes en PDF** (para solicitante, garante o ambos).
* **Control de Presupuestos Mensuales:**
  * Registro y consulta por rango de mes/año con cálculo de presupuesto inicial, porcentaje/monto a utilizar, reserva, aumentos, consumos y saldo disponible.
  * Registro de movimientos (`Aumento` / `Consumo`) con validación de saldo disponible.
  * **Cierre de presupuestos** irreversible para bloquear modificaciones posteriores.
* **Gestión de Boletos para Sorteos:**
  * Emisión de boletos consultando datos y antigüedad del socio (aplicando bonificación por antigüedad cuando corresponde) e impresión.
  * Consulta individual por número de boleto (con reimpresión) y consulta general por socio y sorteo.

---

## 🛠️ Stack y Herramientas

* **Lenguaje:** Python 3.11
* **Interfaz Gráfica:** PyQt5 y Qt Designer
* **Base de Datos:** PostgreSQL (`psycopg2`)
* **Generación y Manipulación de PDF:** ReportLab y pdfrw
* **Entorno de Trabajo:** Visual Studio Code, pgAdmin 4 y Git

---

## 🏗️ Aspectos Técnicos Destacados

* **Separación entre flujo operativo y exportación documental:** Combina formularios multi-pestaña en PyQt5 con generación y completado de documentos PDF mediante `ReportLab` y `pdfrw`.
* **Control de estados y reglas de negocio:** Validación de disponibilidad antes de registrar consumos presupuestarios y bloqueo/cierre definitivo de periodos cerrados.
* **Sincronización incremental:** Distinción entre registros nuevos y actualizaciones de componentes asociados (garantes, garantías, cuotas) al importar desde el sistema core.

---

## 📸 Capturas de Referencia

### Menú Principal

![Opciones de la aplicación](docs/screenshots/menu-principal.png)

### Importación de socios

![Importación de socios desde el core financiero](docs/screenshots/importacion-socios.png)

### Importación de solicitudes existentes

![Importación de solicitudes existentes desde el core financiero](docs/screenshots/importacion-solicitudes.png)

### Formulario Solicitud de crédito

![Formulario Solicitud de crédito](docs/screenshots/formulario-solicitudes.png)

### Detalle Solicitud de crédito

![Formulario Solicitud de crédito](docs/screenshots/detalle-solicitudes.png)

### Formulario Solicitud de crédito generado en PDF

![Formulario Solicitud de crédito generado en PDF](docs/screenshots/reporte-solicitudes.png)

### Presupuesto

![Presupuesto](docs/screenshots/presupuesto.png)

### Formulario Información General Presupuesto

![Formulario Información General Presupuesto](docs/screenshots/presupuesto-info.png)

### Consumos Presupuesto

![Consumos Presupuesto](docs/screenshots/presupuesto-consumos.png)

### Formulario Boletos

![Formulario Boletos](docs/screenshots/formulario-boleto.png)

### Consulta de Boleto por número

![Consulta de Boleto por número](docs/screenshots/boleto-consultaxnumero.png)

### Consulta de Boletos por socio

![Consulta de Boletos por socio](docs/screenshots/boleto-consultaxsocio.png)

---
*Documentación técnica elaborada por [Gabriel Cordero](https://github.com/gcorderito)*