# COACMIN_Solicitudes-showcase
Sistema para generación de solicitudes de producto, boletos físicos y presupuesto

# 🖥️ Sistema de Escritorio para Gestión de Solicitudes, Presupuestos y Boletos

> **Nota de confidencialidad:** Este repositorio funciona como documentación y vitrina técnica (*showcase*) de una aplicación de escritorio en producción. El código fuente, los scripts de base de datos y los parámetros de infraestructura son propietarios y no se incluyen en este repositorio.

Aplicación de escritorio desarrollada en **Python** y **PyQt5** con persistencia en **PostgreSQL**, orientada a centralizar la importación de datos desde el sistema core, la gestión de solicitudes de crédito, el control presupuestario mensual y la emisión/consulta de boletos para sorteos[cite: 3, 42].

---

## 🎯 Contexto y Problema Resuelto
La operación requería un punto de trabajo unificado en escritorio para sincronizar información de socios y solicitudes desde la base del sistema core, registrar y actualizar expedientes crediticios con tablas de amortización y formularios en PDF, controlar presupuestos mensuales con cierres definitivos y administrar boletos de sorteos con reglas de antigüedad[cite: 3, 6, 16, 27, 38].

---

## 🧩 Módulos y Funcionalidades

* **Acceso y Selección de Oficina:** Autenticación de usuario y selección de oficina al iniciar sesión, con menú principal modular y cierre de sesión[cite: 3, 5].
* **Importación desde el Sistema Core:**
  * Sincronización de **socios** nuevos que existen en el core pero aún no en la base del módulo[cite: 6].
  * Importación de **solicitudes de crédito nuevas** y actualización incremental de **solicitudes existentes** (garantes, garantías y cuotas faltantes)[cite: 7, 9].
* **Gestión de Solicitudes de Crédito:**
  * Búsqueda y filtrado por cédula/código, nombres y rango de fechas[cite: 10].
  * Registro y edición de solicitudes: propósito, tipo y clasificación de crédito, montos, aportes, cupo disponible, plazos, tasas, tipo de cuota y forma/fecha de pago[cite: 12].
  * Gestión de **garantes** y **garantías** (con o sin fecha de vencimiento)[cite: 14, 15].
  * Generación de **tablas de amortización** (capital, interés, seguros, cuota, saldos y fechas)[cite: 16].
  * Formularios detallados de datos personales, domicilio, cónyuge, actividad económica, referencias comerciales/bancarias/personales y estado financiero/patrimonial para solicitante y garantes[cite: 17, 19, 23].
  * Generación de **expedientes en PDF** (para solicitante, garante o ambos)[cite: 25].
* **Control de Presupuestos Mensuales:**
  * Registro y consulta por rango de mes/año con cálculo de presupuesto inicial, porcentaje/monto a utilizar, reserva, aumentos, consumos y saldo disponible[cite: 27, 28].
  * Registro de movimientos (`Aumento` / `Consumo`) con validación de saldo disponible[cite: 28, 31].
  * **Cierre de presupuestos** irreversible para bloquear modificaciones posteriores[cite: 34].
* **Gestión de Boletos para Sorteos:**
  * Emisión de boletos consultando datos y antigüedad del socio (aplicando bonificación por antigüedad cuando corresponde) e impresión[cite: 38, 39].
  * Consulta individual por número de boleto (con reimpresión) y consulta general por socio y sorteo[cite: 40, 41].

---

## 🛠️ Stack y Herramientas

* **Lenguaje:** Python 3.11[cite: 42]
* **Interfaz Gráfica:** PyQt5 y Qt Designer[cite: 42]
* **Base de Datos:** PostgreSQL (`psycopg2`)[cite: 42]
* **Generación y Manipulación de PDF:** ReportLab y pdfrw[cite: 42]
* **Entorno de Trabajo:** Visual Studio Code, pgAdmin 4 y Git[cite: 42]

---

## 🏗️ Aspectos Técnicos Destacados

* **Separación entre flujo operativo y exportación documental:** Combina formularios multi-pestaña en PyQt5 con generación y completado de documentos PDF mediante `ReportLab` y `pdfrw`[cite: 13, 42].
* **Control de estados y reglas de negocio:** Validación de disponibilidad antes de registrar consumos presupuestarios y bloqueo/cierre definitivo de periodos cerrados[cite: 31, 34].
* **Sincronización incremental:** Distinción entre registros nuevos y actualizaciones de componentes asociados (garantes, garantías, cuotas) al importar desde el sistema core[cite: 7, 9].

---

## 📸 Capturas de Referencia
*(Añade aquí capturas recortadas/anonimizadas de las pantallas principales, sin datos sensibles de socios, usuarios ni rutas internas)*

---
*Documentación técnica elaborada por [Gabriel Cordero](https://github.com/gcorderito)*