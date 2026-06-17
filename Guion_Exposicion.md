# Guion de exposición — Sistema Bancario de Cuentas y Transferencias
**Materia: Bases de Datos · Duración objetivo: 20–25 min**

> Cómo usar este guion: lo que está en *cursiva entre corchetes* son indicaciones para ti (qué hacer o mostrar), no se dice en voz alta. El resto es lo que puedes decir, adaptándolo a tus palabras. No lo leas literal: úsalo como apoyo.

---

## 0. Apertura (1 min)
*[Diapositiva de portada en pantalla.]*

"Buenas tardes. Soy Vanessa López Aguado Ramírez y voy a presentar nuestro proyecto final de Bases de Datos: el diseño e implementación de una base de datos para un **sistema bancario de cuentas y transferencias** en SQL Server.

La idea central del proyecto es resolver un problema muy concreto del mundo financiero: lograr que **cada peso que entra o sale de una cuenta quede registrado de forma exacta, trazable y consistente**, incluso cuando una operación falla a la mitad."

---

## 1. Presentación del problema (3 min)
*[Diapositiva con el planteamiento del problema.]*

"Antes de tener una base de datos dedicada, el control de cuentas y transferencias se llevaba con hojas de cálculo y registros parcialmente manuales. Cada sucursal tenía su propia copia de saldos, y la conciliación se hacía al cierre del día.

Eso provocaba cuatro problemas graves:
1. **Descuadres de saldo** cuando una operación se interrumpía: se descontaba el dinero de una cuenta pero no se alcanzaba a abonar en la otra.
2. **Clientes duplicados** con datos ligeramente distintos.
3. **Falta de un historial confiable e inmutable** de movimientos.
4. **Imposibilidad de auditar** quién cambió un saldo y cuándo.

En un banco, un solo descuadre rompe la confianza del cliente y expone a la institución a sanciones. Por eso decidimos resolverlo desde la base de datos."

---

## 2. Objetivos y alcance (1.5 min)
*[Diapositiva de objetivos.]*

"El **objetivo general** fue diseñar, implementar y administrar una base de datos relacional que garantice la **integridad, consistencia, seguridad y trazabilidad** de las operaciones, aplicando modelado, normalización, restricciones, procedimientos almacenados y transacciones ACID.

El **alcance** abarca el modelo entidad-relación, el modelo relacional normalizado hasta tercera forma normal, la implementación física, la carga de datos, las consultas, los procedimientos, los triggers, las vistas, la seguridad y las transacciones. Quedó fuera la interfaz gráfica, que proponemos como trabajo futuro."

---

## 3. Modelo Entidad-Relación (3 min)
*[Mostrar el diagrama E-R — Diapositiva o el archivo Diagrama_ER.]*

"El sistema se compone de **nueve tablas**, organizadas en tres grupos:
- **Catálogos:** TIPO_CUENTA, TIPO_TRANSFERENCIA y SUCURSAL.
- **Entidades principales:** CLIENTE, EMPLEADO y CUENTA.
- **Entidades operativas:** TRANSFERENCIA y MOVIMIENTO, más una tabla de auditoría, BITACORA_AUDITORIA.

Las relaciones clave son:
- Un **cliente** puede tener **varias cuentas** (uno a muchos).
- Una **transferencia** conecta **dos cuentas**: una origen y una destino.
- Cada **cuenta** y cada **transferencia** generan **movimientos**, que son el historial financiero.

*[Señalar en el diagrama: CLIENTE → CUENTA → TRANSFERENCIA → MOVIMIENTO.]*

Fíjense que toda transferencia produce **exactamente dos movimientos**: un cargo en la cuenta origen y un abono en la cuenta destino. Esa es la regla que garantiza que el dinero nunca se pierda ni se duplique."

---

## 4. Modelo relacional y normalización (3 min)
*[Diapositiva del modelo relacional / normalización.]*

"El modelo relacional traduce cada entidad a una tabla con su llave primaria y sus llaves foráneas. Por ejemplo, CUENTA tiene tres llaves foráneas: hacia CLIENTE, hacia TIPO_CUENTA y hacia SUCURSAL.

Sobre la **normalización**, el modelo cumple las tres formas normales:
- **Primera forma normal:** cada campo tiene un valor único; los movimientos no se guardan dentro de la cuenta, sino en su propia tabla.
- **Segunda forma normal:** como todas las llaves primarias son simples, no hay dependencias parciales. Datos como la comisión viven en TIPO_TRANSFERENCIA, no se repiten en cada transferencia.
- **Tercera forma normal:** no hay dependencias transitivas. La tasa de interés vive en TIPO_CUENTA y la dirección en SUCURSAL; no se duplican en cada cuenta.

Esto elimina la redundancia: si cambia un dato de un catálogo, se cambia en un solo lugar."

---

## 5. Base de datos implementada (2 min)
*[Cambiar a SSMS. Mostrar el Explorador de objetos con las tablas.]*

"Pasemos a la base ya implementada en SQL Server.

*[Expandir Bases de datos → SistemaBancario → Tablas.]*

Aquí están las nueve tablas con sus restricciones: llaves primarias y foráneas, restricciones CHECK que validan dominios —por ejemplo, que el estatus de una cuenta solo pueda ser *activa*, *bloqueada* o *cerrada*— y restricciones UNIQUE que impiden duplicar CURP, RFC, correo o número de cuenta.

El esquema se creó con CREATE DATABASE, CREATE TABLE, se evolucionó con ALTER TABLE y se optimizó con índices CREATE INDEX sobre las columnas más consultadas."

---

## 6. Demostración en vivo (6–7 min)
*[Esta es la parte más importante. Ten las consultas ya abiertas en pestañas para no perder tiempo.]*

### 6.1 Datos cargados
*[Ejecutar el conteo por tabla.]*

"Primero, los datos cargados. *[Ejecutar el SELECT de conteos.]* Tenemos 24 clientes, 28 cuentas, 31 transferencias y 64 movimientos. Y lo importante: **los saldos cuadran al centavo** —el saldo final de cada cuenta coincide exactamente con el último saldo de su historial de movimientos."

### 6.2 Consultas
*[Ejecutar 2 o 3 consultas representativas y mostrar la pestaña Resultados.]*

"Implementamos 20 consultas en cuatro categorías. Muestro algunas:
- Una **básica:** cuentas activas con saldo mayor a diez mil.
- Una con **agregación:** saldo total y promedio por tipo de cuenta.
- Una **avanzada con función de ventana:** el saldo de cada cuenta comparado con el promedio del sistema."

### 6.3 Procedimiento almacenado
*[Ejecutar sp_Transferencia_Create o tu sp de consulta, mostrando @mensaje.]*

"La lógica de negocio está en procedimientos almacenados. El más importante es el de transferencia: valida saldo, estatus y monto máximo, y dentro de **una sola transacción** debita el origen, abona el destino y registra los dos movimientos. Si algo falla, revierte todo."

### 6.4 Trigger
*[Intentar borrar un movimiento para mostrar que el trigger lo impide.]*

"Tenemos triggers que protegen el sistema. Por ejemplo, el historial de movimientos es **inmutable**. *[Ejecutar: DELETE FROM MOVIMIENTO WHERE id_movimiento = 1;]* Como ven, el motor lo rechaza con el mensaje de que los movimientos no pueden eliminarse. *[Luego mostrar SELECT * FROM BITACORA_AUDITORIA para ver la auditoría de un cambio de saldo.]*"

### 6.5 Vista
*[Ejecutar SELECT * FROM VW_ResumenCliente.]*

"Las vistas entregan reportes en segundos. Esta es la vista ejecutiva: número de cuentas y saldo total por cliente."

### 6.6 Seguridad y transacciones
*[Mostrar los roles en Seguridad → Roles, o el script de GRANT.]*

"Por último, la seguridad se basa en tres roles —administrador, operador y consulta— con permisos por mínimo privilegio; incluso negamos la lectura de CURP y RFC al rol de consulta. Y demostramos dos casos de transacciones con COMMIT y ROLLBACK que garantizan las propiedades ACID."

---

## 7. Resultados obtenidos (2 min)
*[Volver a diapositivas.]*

"¿Qué logramos?
- **Eliminamos los descuadres:** ahora es imposible debitar una cuenta sin abonar la otra, porque ocurre dentro de una transacción atómica.
- **Trazabilidad total:** cada cambio de saldo queda auditado y ningún movimiento puede borrarse.
- **Integridad garantizada por el motor:** las restricciones impiden datos inconsistentes desde la base.
- **Reportes inmediatos** gracias a las vistas, y **seguridad por roles** que protege los datos sensibles."

---

## 8. Conclusiones (1.5 min)
*[Diapositiva de conclusión.]*

"Como conclusión personal: este proyecto me permitió integrar todos los temas del curso en una solución funcional. Lo que más me marcó fue ver cómo una **transacción ACID evita un descuadre de saldo**: ahí entendí que una buena base de datos no solo guarda información, sino que **protege la integridad** en cada operación. La normalización, los triggers de auditoría y la seguridad por roles me mostraron que, al final, una base de datos bien diseñada es una **garantía de confianza** para la organización y sus clientes."

---

## 9. Cierre (30 seg)
"Con esto cerramos. La base de datos es funcional, íntegra y auditable, y constituye una base sólida para cualquier aplicación bancaria que se construya encima. Quedo atenta a sus preguntas. Muchas gracias."

---

## Preguntas que te pueden hacer (prepara estas respuestas)

- **¿Por qué SQL Server y no otro motor?** Porque soporta transacciones ACID robustas, procedimientos almacenados en T-SQL y un buen control de seguridad por roles; es estándar en entornos empresariales.
- **¿Qué pasa si dos transferencias tocan la misma cuenta al mismo tiempo?** Las transacciones usan bloqueos (UPDLOCK) para serializar el acceso al saldo y evitar condiciones de carrera.
- **¿Por qué los movimientos son inmutables?** Porque son el registro contable; permitir editarlos rompería la trazabilidad y la auditoría. Si hay un error, se corrige con un movimiento de ajuste, no borrando.
- **¿Cómo garantizan que el saldo nunca quede negativo?** El procedimiento valida que haya saldo suficiente (monto más comisión) antes de ejecutar la transacción.
- **¿Por qué normalizaron hasta 3FN y no más?** Porque 3FN elimina la redundancia y las anomalías sin sobre-fragmentar las tablas, manteniendo buen rendimiento en las consultas.
- **¿Qué mejorarían?** Una interfaz gráfica, particionamiento de la tabla de movimientos por fecha para escalar, y réplica para alta disponibilidad.

---

## Checklist antes de exponer
- [ ] Tener SSMS abierto con las consultas de la demo ya en pestañas.
- [ ] Haber corrido `02_datos_carga.sql` para que los conteos den 24/28/31/64.
- [ ] Probar la demo completa una vez de principio a fin (que nada falle en vivo).
- [ ] Tener el diagrama E-R a la mano.
- [ ] Cronometrar: no pasar de 25 minutos.
