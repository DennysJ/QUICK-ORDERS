# Práctica 9 – Especificación y Validación de la Estrategia de Acceso a Datos

## Aplicación Distribuida de Gestión de Pedidos

---

## 📋 Stack Tecnológico

| Capa | Tecnología | Justificación |
|---|---|---|
| **Backend** | Python 3.11 + FastAPI | Alto rendimiento, tipado estático, OpenAPI automático |
| **ORM** | SQLAlchemy 2.0 | Abstracción robusta, soporte MSSQL, pool de conexiones |
| **Base de datos** | Microsoft SQL Server | ACID completo, procedimientos almacenados, índices avanzados |
| **Autenticación** | JWT (python-jose) | Stateless, apto para arquitecturas distribuidas |
| **Pruebas funcionales** | pytest + httpx | Cobertura de código, fixtures, paralelismo |
| **Pruebas de carga** | Locust | Simulación de usuarios concurrentes, reportes |
| **Control de versiones** | Git | Estándar de la industria |

---

## 🏗️ Arquitectura de la solución

```
┌──────────────────────────────────────────────────────────┐
│                    CAPA CLIENTE                           │
│          Postman / navegador / aplicación web            │
└────────────────────────┬─────────────────────────────────┘
                         │ HTTP/REST (JSON)
┌────────────────────────▼─────────────────────────────────┐
│               API / CAPA DE PRESENTACIÓN                  │
│                FastAPI + Uvicorn                          │
│         Routers: auth, clientes, productos,               │
│                  inventario, pedidos, pagos               │
│         Middleware: JWT auth, log de latencia             │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│                  CAPA DE NEGOCIO                          │
│    Services: AuthService, ClienteService,                 │
│              ProductoService, InventarioService,          │
│              PedidoService, PagoService                   │
│    Valida reglas de negocio, orquesta repositorios        │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│              CAPA DE ACCESO A DATOS                       │
│    Repositories: BaseRepository (genérico) +              │
│                  repositorios específicos por entidad     │
│    Patrón Repository: encapsula todo el SQL/ORM          │
│    Bloqueo optimista (version) y pesimista (UPDLOCK)     │
└────────────────────────┬─────────────────────────────────┘
                         │ SQLAlchemy + pyodbc
┌────────────────────────▼─────────────────────────────────┐
│              BASE DE DATOS (SQL Server)                   │
│    Tablas: usuarios, clientes, productos, inventario,     │
│            pedidos, detalle_pedido, pagos                 │
│    Stored Procedure: sp_crear_pedido                      │
│    Índices: cliente, estado, fecha, producto              │
└──────────────────────────────────────────────────────────┘
```

---

## 🗃️ Modelo de datos (ER)

```
usuarios
├── id (PK)
├── username (UNIQUE)
├── email (UNIQUE)
├── password_hash
├── rol (admin|operador|consulta)
└── activo

clientes ──────────────────────────────── pedidos
├── id (PK)                               ├── id (PK)
├── nombre                                ├── cliente_id (FK → clientes)
├── email (UNIQUE)                        ├── estado
├── telefono                              ├── total
├── direccion                             └── notas
└── activo
                                                │
productos ─────── inventario             detalle_pedido
├── id (PK)       ├── id (PK)            ├── id (PK)
├── codigo (UQ)   ├── producto_id (FK)   ├── pedido_id (FK → pedidos)
├── nombre        ├── cantidad           ├── producto_id (FK → productos)
├── precio        └── cantidad_minima    ├── cantidad
├── version                              └── precio_unitario
└── activo
                                          pagos
                                          ├── id (PK)
                                          ├── pedido_id (FK → pedidos)
                                          ├── monto
                                          ├── metodo_pago
                                          └── estado
```

---

## ⚙️ Estrategia de Acceso a Datos

### 1. Tipo de base de datos
**SQL Server (relacional)**. Elegida por:
- Soporte completo de ACID (Atomicity, Consistency, Isolation, Durability).
- Claves foráneas y restricciones CHECK para integridad declarativa.
- Stored Procedures para operaciones transaccionales complejas.
- Excelente rendimiento con índices compuestos.

### 2. Patrón de acceso: Repository Pattern
```
Router → Service → Repository → SQLAlchemy ORM → SQL Server
```
- **Desacoplamiento**: la lógica de negocio no conoce SQL.
- **Reutilización**: `BaseRepository` implementa CRUD genérico.
- **Testabilidad**: los repositorios se pueden mockear en pruebas.

### 3. Manejo de transacciones
- Cada request FastAPI envuelve la sesión en una transacción.
- `PedidoService.crear()` es completamente atómica: si el stock falla → rollback de toda la operación.
- La sesión hace `commit()` solo si no hubo excepciones; en caso contrario `rollback()`.

### 4. Manejo de concurrencia
| Escenario | Mecanismo |
|---|---|
| Dos usuarios comprando el mismo producto | **Bloqueo pesimista** (`SELECT ... WITH (UPDLOCK)` vía `with_for_update()`) en inventario |
| Dos administradores editando el mismo producto | **Bloqueo optimista** (columna `version`): el segundo update falla con 409 |

### 5. Seguridad
- **JWT** con expiración configurable para autenticación stateless.
- **Roles** (admin / operador / consulta) con control por endpoint.
- **Consultas parametrizadas** via SQLAlchemy ORM (previene SQL injection).
- **Validación de entrada** con Pydantic v2 (tipos, rangos, patrones regex).

### 6. Optimización de consultas
- **Índices** en columnas frecuentemente filtradas: `cliente_id`, `estado`, `created_at`, `email`.
- **Paginación** con `skip`/`limit` en todos los listados.
- **Eager loading** (`joinedload`) en pedidos con detalles para evitar N+1.
- **Pool de conexiones** configurado con `QueuePool` (10 conexiones, 20 overflow).

---

## 🚀 Instalación y ejecución

### Requisitos previos
- Python 3.11+
- SQL Server (local o remoto) con SSMS
- ODBC Driver 17 for SQL Server

### 1. Instalar dependencias
```bash
cd practica9
pip install -r requirements.txt
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
# Editar .env con los datos de tu SQL Server
```

### 3. Crear la base de datos
Abrir SQL Server Management Studio y ejecutar en orden:
```
database/schema.sql   → Crea BD, tablas, índices y stored procedure
database/seed.sql     → Inserta datos de prueba
```

### 4. Ejecutar la aplicación
```bash
python -m app.main
# O bien:
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Acceder a la documentación interactiva
- Swagger UI: http://localhost:8000/docs
- ReDoc:       http://localhost:8000/redoc
- Health:      http://localhost:8000/health

---

## 🧪 Ejecución de pruebas

### Pruebas funcionales e integridad
```bash
pytest tests/test_funcional.py -v
```

### Pruebas de concurrencia y seguridad
```bash
pytest tests/test_concurrencia_seguridad.py -v
```

### Todas las pruebas con reporte de cobertura
```bash
pytest
# Reporte HTML en: coverage_html/index.html
```

### Prueba de rendimiento con Locust
```bash
# Primero levantar la aplicación en :8000
locust -f tests/test_rendimiento_locust.py \
       --headless -u 50 -r 10 -t 60s \
       --host=http://localhost:8000 \
       --html=reporte_rendimiento.html
```

---

## 📡 Endpoints principales

| Método | Ruta | Descripción | Rol mínimo |
|---|---|---|---|
| POST | `/api/v1/auth/login` | Autenticación JWT | Público |
| GET  | `/api/v1/clientes` | Listar clientes | consulta |
| POST | `/api/v1/clientes` | Crear cliente | operador |
| GET  | `/api/v1/productos` | Listar productos | consulta |
| POST | `/api/v1/productos` | Crear producto | operador |
| GET  | `/api/v1/inventario/bajo-minimo` | Stock crítico | consulta |
| POST | `/api/v1/pedidos` | Crear pedido (transaccional) | operador |
| POST | `/api/v1/pedidos/{id}/cancelar` | Cancelar + devolver stock | operador |
| POST | `/api/v1/pagos` | Registrar pago | operador |

---

## 🔑 Credenciales de prueba (seed.sql)
```
usuario: admin      contraseña: Admin1234!   rol: admin
usuario: operador1  contraseña: Admin1234!   rol: operador
usuario: consulta1  contraseña: Admin1234!   rol: consulta
```

---

## ⚠️ Riesgos identificados y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Stock negativo por compras simultáneas | Bloqueo pesimista (UPDLOCK) + CHECK constraint |
| Datos desactualizados por edición concurrente | Bloqueo optimista con columna `version` |
| Pedido para cliente inexistente | FK + validación en servicio |
| SQL Injection | ORM con consultas parametrizadas + Pydantic |
| Acceso no autorizado | JWT + control de roles por endpoint |
| Pérdida de consistencia en pedido | Transacción atómica (todo o nada) |
| Latencia por consultas N+1 | `joinedload` + índices |
