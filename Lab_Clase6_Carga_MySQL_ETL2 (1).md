# Laboratorio Clase 6 – Cargar CSV a **MySQL** con carga inicial e incremental (UPSERT)

## 🎯 Objetivo
- Leer un dataset **CSV** con `pandas`.
- Cargarlo a una base de datos **MySQL** local:
  - **Carga inicial** (reemplazo total de la tabla).
  - **Carga incremental** con **UPSERT** (`ON DUPLICATE KEY UPDATE`).

---

## 0) Requisitos

### Python
```bash
pip install pandas sqlalchemy pymysql python-dotenv
```
> Usaremos **SQLAlchemy** + **PyMySQL** como driver.

### MySQL local (elige una opción)
**Opción A – Docker (recomendada)**
```bash
docker run -d --name mysql-lab -p 3306:3306   -e MYSQL_ROOT_PASSWORD=root   -e MYSQL_DATABASE=dw_lab   -e MYSQL_USER=etluser   -e MYSQL_PASSWORD=etlpass   mysql:8.0
```
> Espera ~15-30s a que MySQL inicialice.

**Opción B – Instalación nativa**
- macOS: `brew install mysql` → `brew services start mysql`
- Windows: Instalar MySQL (MySQL Installer), crea base `dw_lab` y usuario `etluser` con permisos.

### Credenciales (.env)
Crea un archivo **`.env`** en tu carpeta de trabajo:
```
DB_HOST=localhost
DB_PORT=3306
DB_NAME=dw_lab
DB_USER=etluser
DB_PASS=etlpass
```

---

## 1) Archivos CSV
Coloca estos archivos junto al notebook/script:

- `ventas.csv` (carga inicial)
- `ventas_incrementales.csv` (carga incremental)

> Si no los tienes, puedes usar los que te compartieron o crear los tuyos con el mismo esquema.

**Esquema esperado (cabecera):**
```text
venta_id,cliente,producto,categoria,precio_unitario,unidades,fecha
```

---

## 2) Conexión a MySQL y creación de tabla

```python
import os
import pandas as pd
from sqlalchemy import create_engine, text
from dotenv import load_dotenv

load_dotenv()

DB_HOST = os.getenv("DB_HOST", "localhost")
DB_PORT = os.getenv("DB_PORT", "3306")
DB_NAME = os.getenv("DB_NAME", "dw_lab")
DB_USER = os.getenv("DB_USER", "etluser")
DB_PASS = os.getenv("DB_PASS", "etlpass")

engine = create_engine(f"mysql+pymysql://{DB_USER}:{DB_PASS}@{DB_HOST}:{DB_PORT}/{DB_NAME}")

ddl = """
CREATE TABLE IF NOT EXISTS ventas (
  venta_id INT PRIMARY KEY,
  cliente VARCHAR(100),
  producto VARCHAR(100),
  categoria VARCHAR(100),
  precio_unitario DECIMAL(12,2),
  unidades INT,
  fecha DATE
);
"""
with engine.begin() as conn:
    conn.execute(text(ddl))

print("✅ Conectado y tabla 'ventas' lista.")
```

---

## 3) Carga inicial desde **ventas.csv** (REPLACE)

```python
# Lee CSV
df = pd.read_csv("ventas.csv")

# Casts / limpieza
df["precio_unitario"] = pd.to_numeric(df["precio_unitario"], errors="coerce")
df["unidades"] = pd.to_numeric(df["unidades"], errors="coerce")
df["fecha"] = pd.to_datetime(df["fecha"], errors="coerce").dt.date  # tipo date

# Carga inicial: reemplazar contenido de la tabla
with engine.begin() as conn:
    conn.execute(text("TRUNCATE TABLE ventas"))
df.to_sql("ventas", con=engine, if_exists="append", index=False, method="multi", chunksize=1000)

print(f"✅ Carga inicial completada. Registros: {len(df)}")
```

---

## 4) Carga incremental desde **ventas_incrementales.csv** (UPSERT)

Para evitar duplicados y actualizar registros existentes, usamos `ON DUPLICATE KEY UPDATE` en MySQL.

```python
from sqlalchemy import text

df_inc = pd.read_csv("ventas_incrementales.csv")
df_inc["precio_unitario"] = pd.to_numeric(df_inc["precio_unitario"], errors="coerce")
df_inc["unidades"] = pd.to_numeric(df_inc["unidades"], errors="coerce")
df_inc["fecha"] = pd.to_datetime(df_inc["fecha"], errors="coerce").dt.date

# Convertimos a lista de dicts para ejecuciones masivas
records = df_inc.to_dict(orient="records")

upsert_sql = text("""
INSERT INTO ventas (venta_id, cliente, producto, categoria, precio_unitario, unidades, fecha)
VALUES (:venta_id, :cliente, :producto, :categoria, :precio_unitario, :unidades, :fecha)
ON DUPLICATE KEY UPDATE
  cliente=VALUES(cliente),
  producto=VALUES(producto),
  categoria=VALUES(categoria),
  precio_unitario=VALUES(precio_unitario),
  unidades=VALUES(unidades),
  fecha=VALUES(fecha);
""" )

# Inserción por lotes (chunks) para eficiencia
batch = 1000
with engine.begin() as conn:
    for i in range(0, len(records), batch):
        conn.execute(upsert_sql, records[i:i+batch])

print(f"🔁 UPSERT aplicado. Filas procesadas: {len(df_inc)}")
```

---

## 5) Validación con SQL

```python
# Muestra primeras y últimas filas
all_rows = pd.read_sql("SELECT * FROM ventas ORDER BY venta_id", con=engine)
print(all_rows.head(10))
print(all_rows.tail(10))
print("Total registros:", len(all_rows))

# Top 5 productos por ventas (precio * unidades)
top5 = pd.read_sql("""
SELECT producto, SUM(precio_unitario * unidades) AS total
FROM ventas
GROUP BY producto
ORDER BY total DESC
LIMIT 5;
""", con=engine)
print("
Top 5 productos por total vendido:")
print(top5)
```

---

## 6) Actividad de entrega
1. Ejecuta la **carga inicial** con `ventas.csv`.
2. Ejecuta la **carga incremental** con `ventas_incrementales.csv` (incluye un ID existente y nuevos).
3. Incluye capturas de:
   - Confirmación de conexión MySQL.
   - Resultado de `SELECT COUNT(*)` antes y después del UPSERT.
   - `Top 5` por ventas.
4. Entrega el notebook y los CSV usados.

---

## 🧩 Notas y resolución de problemas
- **Error de conexión**: confirma host/puerto/credenciales; con Docker usa `localhost:3306`.
- **Tipos incorrectos**: asegurarse de castear `precio_unitario` a numérico y `fecha` a `date`.
- **Rendimiento**: usa `chunksize` y `method="multi"` al escribir con `to_sql`. Para UPSERT masivo, mantiene `batch=1000`.
- **Permisos**: el usuario debe tener `INSERT` y `UPDATE` sobre la tabla `ventas`.

---

## (Opcional) Crear base y usuario desde SQL
```sql
CREATE DATABASE IF NOT EXISTS dw_lab;
CREATE USER 'etluser'@'%' IDENTIFIED BY 'etlpass';
GRANT ALL PRIVILEGES ON dw_lab.* TO 'etluser'@'%';
FLUSH PRIVILEGES;
```
