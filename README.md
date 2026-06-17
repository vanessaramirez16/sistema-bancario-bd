# Sistema Bancario de Cuentas y Transferencias

Proyecto integrador de la materia **Bases de Datos** — diseño, implementación y administración de una base de datos relacional en **SQL Server (T-SQL)** para un sistema bancario de cuentas y transferencias.

- **Institución:** Universidad de Negocios ISEC
- **Carrera:** Ingeniería en IA
- **Equipo:** El Cuchau
- **Integrante:** Vanessa López Aguado Ramírez
- **Docente:** Oscar Raymundo Arroyo Sánchez
- **Fecha:** Junio de 2026

---

## Descripción

El sistema resuelve un problema central del sector financiero: garantizar que **cada operación quede registrada de forma exacta, trazable y consistente**, incluso cuando una transferencia falla a la mitad. Para ello aplica modelado relacional, normalización hasta 3FN, restricciones de integridad, procedimientos almacenados, disparadores (triggers), vistas, seguridad por roles y transacciones ACID.

La base se compone de **9 tablas**:

- **Catálogos:** `TIPO_CUENTA`, `TIPO_TRANSFERENCIA`, `SUCURSAL`
- **Principales:** `CLIENTE`, `EMPLEADO`, `CUENTA`
- **Operativas:** `TRANSFERENCIA`, `MOVIMIENTO`
- **Auditoría:** `BITACORA_AUDITORIA`

---

## Estructura del repositorio

```
.
├── Documento_Tecnico_SistemaBancario.pdf   # Documento técnico completo
├── Documento_Tecnico_SistemaBancario.docx  # Versión editable
├── Diagrama_ER.png                         # Diagrama Entidad-Relación
├── Diagrama_ER.svg                         # Diagrama E-R editable
├── Presentacion_Ejecutiva.pptx             # Presentación para la exposición
├── Guion_Exposicion.md                     # Guion para la defensa
├── Evidencias/                             # Capturas de la base en ejecución
└── SQL/
    ├── 01_esquema_sistema_bancario.sql                 # CREATE DATABASE / TABLE
    ├── 02_datos_carga.sql                              # Carga de datos coherentes
    ├── 03_procedimientos_CRUD.sql                      # 32 procedimientos CRUD
    ├── 04_extensiones_triggers_vistas_seguridad.sql    # ALTER, índices, triggers,
    │                                                   #   vistas, consultas, seguridad,
    │                                                   #   transacciones
    ├── 05_pruebas_CRUD.sql                             # Harness de pruebas
    └── 06_reset_pruebas.sql                            # Limpieza previa a las pruebas
```

---

## Requisitos

- SQL Server 2019 o superior (probado en SQL Server 2022 / 17.0 RTM)
- SQL Server Management Studio (SSMS) o Azure Data Studio

---

## Cómo ejecutar

Ejecuta los scripts de la carpeta `SQL/` **en este orden** (cada uno completo, con F5):

1. **`01_esquema_sistema_bancario.sql`** — crea la base `SistemaBancario` y las tablas con sus restricciones (PK, FK, CHECK, UNIQUE).
2. **`02_datos_carga.sql`** — carga datos coherentes: 24 clientes, 28 cuentas, 31 transferencias y 64 movimientos (saldos cuadrados al centavo).
3. **`03_procedimientos_CRUD.sql`** — crea los 32 procedimientos almacenados (incluye `sp_Transferencia_Create` con lógica transaccional ACID).
4. **`04_extensiones_triggers_vistas_seguridad.sql`** — ALTER TABLE, índices, tabla de auditoría, 3 triggers, 3 vistas, 20 consultas, roles/permisos y 2 casos de transacciones.
5. *(opcional)* **`06_reset_pruebas.sql`** y luego **`05_pruebas_CRUD.sql`** — para demostrar los procedimientos.

> **Nota:** carga los datos (paso 2) **antes** de crear el trigger `TR_Movimiento_NoDelete` (paso 4), ya que ese disparador bloquea el borrado de movimientos.

---

## Qué incluye el proyecto

| Componente | Detalle |
|---|---|
| Modelo E-R y relacional | 9 tablas con cardinalidades y llaves |
| Normalización | 1FN, 2FN y 3FN |
| Implementación física | CREATE DATABASE/TABLE, ALTER TABLE, CREATE INDEX |
| Carga de datos | +20 registros por tabla principal |
| Consultas | 20 (básicas, JOIN, agregación, avanzadas) |
| Procedimientos almacenados | 32 (CRUD de las 8 tablas) |
| Triggers | 3 (auditoría, inmutabilidad, límite de cuentas) |
| Vistas | 3 (operativa, ejecutiva, detalle de transferencias) |
| Seguridad | 3 roles con permisos por mínimo privilegio |
| Transacciones | 2 casos con COMMIT/ROLLBACK y SAVEPOINT |

---

## Autoría

Trabajo desarrollado por **Vanessa López Aguado Ramírez** (equipo El Cuchau) para la materia de Bases de Datos, Universidad de Negocios ISEC.
