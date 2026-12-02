# Práctica DML en SQLite (`practica_dml.db`)

Este repositorio contiene la resolución de la práctica de operaciones DML (*Data Manipulation Language*) ejecutada en SQLite mediante Python (`sqlite3` y `pandas`) desde Google Colab.

## Escenario
Gestión de una tabla `vendedores` con los atributos `id`, `nombre`, `ventas_totales`, `zona` y `fecha_ingreso`.

## Estructura del Notebook (`practica_dml_sqlite.ipynb`)
1. **Preparación y Consulta (`DDL` + `SELECT`):** Crea la base de datos `practica_dml.db`, define la tabla `vendedores` con registros iniciales y filtra los vendedores pertenecientes a la zona `'Norte'`.
2. **Expansión (`INSERT`):** Incorpora dos nuevos registros individuales y realiza una inserción masiva de tres vendedores adicionales en una sola sentencia.
3. **Mantenimiento (`UPDATE`):** Incrementa en 500 unidades las ventas del vendedor con `id = 2` y actualiza a `'Internacional'` la zona de todos los vendedores que superan las 10,000 unidades en ventas, aplicando siempre cláusulas `WHERE`.
4. **Limpieza (`DELETE`):** Elimina el registro de prueba (`id = 8`) y valida el estado final de la base de datos mediante un `SELECT`.

## Ejecución
Abrir el archivo `.ipynb` en Google Colab o Jupyter Notebook y ejecutar todas las celdas en orden (`Entorno de ejecución > Reiniciar y ejecutar todo`). No requiere extensiones externas.
