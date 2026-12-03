# 💊 FarmaGest

> Aplicación de escritorio para gestionar una farmacia: catálogo, compras, ventas, inventario por lotes con caducidad y auditoría, con control de acceso por roles.

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-3874B8?style=flat-square&logo=java&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-00758F?style=flat-square&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Tests](https://img.shields.io/badge/tests-JUnit_5-2ea44f?style=flat-square&logo=junit5&logoColor=white)
![Coverage](https://img.shields.io/badge/cobertura-JaCoCo-blue?style=flat-square)

## ✨ Qué hace

- 🔐 **Login con roles** (`WORKER`, `ADMIN`, `DEVELOPER`). Contraseñas con **PBKDF2-HMAC-SHA256** y sal aleatoria; nunca se guardan en claro.
- 🏠 **Dashboard** con alertas de **stock bajo** y de **caducidad**.
- 📦 **Catálogo**: productos, categorías, fabricantes, proveedores y clientes (CRUD con validación).
- 🛒 **Compras**: pedidos con varias líneas y recepción de mercancía repartida en **lotes**.
- 🧾 **Ventas**: líneas con precio e IVA, pago en efectivo o tarjeta, cancelación con reposición de stock.
- 🧪 **Inventario por lotes con política FEFO**: las ventas consumen primero los lotes que caducan antes.
- 🔄 **Movimientos de stock** trazables: recepción, venta, cancelación, ajustes y caducados.
- 🕵️ **Auditoría** de acciones administrativas (solo anexado, sin credenciales).
- 👥 Gestión de usuarios y cambio de contraseña (solo administradores y desarrolladores ven Compras, Usuarios y Auditoría).

## 🏗️ Arquitectura

Capas separadas: **vista (JavaFX + FXML) → servicios → DAO → MySQL**.

```mermaid
flowchart LR
    UI["JavaFX + FXML + CSS"] --> S["Servicios · validación y reglas de negocio"]
    S --> T["Transacciones · commit / rollback"]
    S --> D["DAOs · JDBC"]
    D --> P["HikariCP"]
    P --> DB[("MySQL 8.4")]
```

- Los servicios validan entradas, bloquean filas (`FOR UPDATE`) y ejecutan las operaciones de stock dentro de **transacciones**, con rollback ante cualquier fallo.
- Conexiones gestionadas con **HikariCP**; credenciales por **variables de entorno**, nunca en el código.
- Excepciones propias: `ValidationException`, `BusinessException`, `DatabaseException`.

## 🗄️ Base de datos

`db/schema.sql` crea 15 tablas y 2 vistas con restricciones `CHECK`, `UNIQUE` y claves foráneas.

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : clasifica
    MANUFACTURERS ||--o{ PRODUCTS : fabrica
    PRODUCTS ||--o{ PRODUCT_SUPPLIERS : "se compra a"
    SUPPLIERS ||--o{ PRODUCT_SUPPLIERS : suministra
    SUPPLIERS ||--o{ PURCHASES : recibe
    PURCHASES ||--o{ PURCHASE_ITEMS : contiene
    PURCHASE_ITEMS ||--o{ PRODUCT_BATCHES : genera
    PRODUCTS ||--o{ PRODUCT_BATCHES : tiene
    CUSTOMERS ||--o{ SALES : realiza
    SALES ||--o{ SALE_ITEMS : contiene
    SALE_ITEMS ||--o{ SALE_ITEM_BATCHES : consume
    PRODUCT_BATCHES ||--o{ SALE_ITEM_BATCHES : "sale de"
    PRODUCT_BATCHES ||--o{ INVENTORY_MOVEMENTS : registra
    USERS ||--o{ AUDIT_LOGS : genera
```

Vistas: `v_product_stock` y `v_low_stock_products`.

## ⚙️ Puesta en marcha

**Requisitos:** JDK 21, Maven 3.9+ y MySQL 8.4+.

```bash
git clone https://github.com/celguanche/FarmaGest.git
cd FarmaGest

# 1. Crear la base de datos
mysql -u root -p < db/schema.sql

# 2. Configurar credenciales (variables de entorno)
export DB_URL="jdbc:mysql://localhost:3306/farmagest"
export DB_USER="tu_usuario"
export DB_PASS="tu_contraseña"

# 3. Primer arranque: crea el administrador inicial
mvn javafx:run -Djavafx.args="--init-admin"

# Arranques posteriores
mvn javafx:run
```

<details>
<summary>Windows (PowerShell)</summary>

```powershell
$env:DB_URL  = "jdbc:mysql://localhost:3306/farmagest"
$env:DB_USER = "tu_usuario"
$env:DB_PASS = "tu_contraseña"
mvn javafx:run "-Djavafx.args=--init-admin"
```
</details>

## 🧪 Tests

```bash
mvn test
```

Pruebas con JUnit 5 y Mockito sobre la capa de servicios (autenticación, usuarios, productos, compras, ventas, inventario, auditoría, transacciones). No necesitan MySQL: los DAO y la conexión JDBC se simulan. JaCoCo genera el informe en `target/site/jacoco/index.html`.

Detalles y límites de la suite en [TESTING.md](TESTING.md).

## 📁 Estructura

```
FarmaGest/
├── db/schema.sql
├── src/main/java/com/farmagest/
│   ├── config/       # Conexión (HikariCP)
│   ├── dao/          # Acceso a datos (JDBC)
│   ├── service/      # Reglas de negocio y transacciones
│   ├── model/        # Entidades y enums
│   ├── exception/
│   └── *.java        # Pantallas JavaFX
├── src/main/resources/ # FXML, CSS, imágenes, logback
└── src/test/java/      # Tests de servicios
```

## 🛣️ Próximos pasos

- [ ] Tests de integración con Testcontainers (SQL, bloqueos, concurrencia)
- [ ] Informes de ventas exportables (PDF/CSV)
- [ ] Empaquetado con `jpackage`
- [ ] GitHub Actions para ejecutar `mvn test` en cada push

## 👤 Autor

**Luis Ernesto Guanche** · [LinkedIn](https://www.linkedin.com/in/celguanche) · [celguanche@gmail.com](mailto:celguanche@gmail.com)
