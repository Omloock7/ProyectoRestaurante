# 🍽️ Sabor Urbano - Sistema de Gestión de Restaurante

Aplicación web funcional desarrollada para digitalizar el catálogo de productos y gestionar los pedidos de clientes del restaurante **Sabor Urbano**, aplicando Programación Orientada a Objetos (POO), operaciones CRUD, reglas de negocio transaccionales y arquitectura Modelo-Vista-Controlador (MVC).

---

## 👥 Integrantes del Equipo

* **Michael Alexis Tamayo Quintero** – Desarrollo Frontend (HTML5, CSS3, Bootstrap, JavaScript) e integración de vistas.
* **Jose Carlos Robledo Isaza** – Módulo de Clientes y Gestión Transaccional de Pedidos.
* **Juan Jose Giraldo** – Diseño de Modelos de Entidades, Persistencia JPA y Lógica de Negocio.

**Curso:** Técnicas de Programación – Ingeniería de Sistemas (Unidad 7: Desarrollo Web)

---

## 🛠️ Tecnologías Utilizadas

* **Backend:** Java, Spring Boot, Spring MVC, Spring Data JPA, Jakarta Validation.
* **Frontend:** HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, JavaScript (ES6) y motor de plantillas Thymeleaf.
* **Base de Datos:** MySQL.
* **Control de Versiones:** Git y GitHub.

---

## 📋 Funcionalidades Implementadas

### 1. Módulo Maestro (CRUD)
* **Categorías:** Creación, listado, edición y eliminación/desactivación de categorías (*Entradas, Platos fuertes, Bebidas, Postres*).
* **Productos:** Administración del menú con código único, descripción, precio en COP, categoría asociada y control de disponibilidad.
* **Clientes:** Registro y consulta de clientes para asociarlos a las órdenes.

### 2. Gestión de Pedidos (Transacción Principal)
* Selección de cliente y agregado dinámico de productos disponibles con cálculo automático de subtotales y total en tiempo real mediante JavaScript.
* Validaciones en frontend y backend: impedimento de pedidos vacíos, cantidades mayores a cero, bloqueo de productos agotados y recálculo de precios desde el servidor.
* Consulta de historial de órdenes, visualización de líneas de detalle y actualización de estados (*Pendiente, En preparación, Listo, Entregado, Cancelado*).

---

## 📝 Historias de Usuario Adicionales (Equipo)

Además de las 5 historias base (`HU01` a `HU05`), el equipo redactó e implementó las siguientes historias de usuario:

* **HU06 — Filtrar registros en tiempo real**
  * **Como** empleado o administrador del restaurante,
   **quiero** filtrar instantáneamente las tablas de categorías, productos, clientes y pedidos mediante un buscador dinámico en pantalla,
   **para** localizar información específica sin recargar la página y agilizar la atención.

* **HU07 — Visualizar el detalle completo de un pedido registrado**
  * **Como** empleado del restaurante,
   **quiero** consultar el desglose de productos, cantidades, precios unitarios y subtotales de cada orden desde el historial de pedidos,
   **para** verificar exactamente qué solicitó el cliente antes de su preparación o entrega.

---

## ⚙️ Instrucciones de Ejecución

### Prerrequisitos
* JDK 17 o superior instalado.
* Maven (o usar el wrapper `./mvnw` incluido en el proyecto).
* Servidor **MySQL** activo en el puerto `3306`.

### Pasos para ejecutar el proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Omloock7/ProyectoRestaurante.git
   cd ProyectoRestaurante
   code . ```

2. **Configurar la base de datos:**
   En la raiz del proyecto crea una carpeta llamada `.vscode` y adentro un archivo llamado `launch.json` y actualiza las credenciales de tu servidor MySQL (la base de datos `sabor_urbano` se creará automáticamente si no existe):
   ```properties
    {
        "version": "0.2.0",
        "configurations": [
            {
                "type": "java",
                "name": "RestauranteApplication",
                "request": "launch",
                "mainClass": "com.saborurbano.restaurante.RestauranteApplication",
                "projectName": "restaurante",
                "env": {
                    "DB_USERNAME": "root",
                    "DB_PASSWORD": "TU_CONTRASEÑA"
                }
            }
        ]
    }
   ```

3. **Ejecutar la aplicación:**
   * **Desde VS Code / IDE:** Ejecuta la clase principal `RestauranteApplication.java` ubicada en `src/main/java/com/saborurbano/restaurante/`.
   * **Desde la terminal:**
     ```bash
     ./mvnw spring-boot:run
     ```

4. **Acceder en el navegador:**
   Abre tu navegador web e ingresa a:
   ```text
   http://localhost:8080/
   ```

## 🏗️ Arquitectura y Modelos del Sistema

### 1. Diagrama de Clases (Modelo de Dominio) - Modelo Entidad-Relación (Base de Datos MySQL)
![Diagrama de Clases](docs/Diagrama-UML-modelo-entidad-relación.png)

## Evidencias

### Inicio
![inicio](docs/inicio.png)

### Selección Usuario
![inicio](docs/seleccion-usuario.png)

### Creación pedidos
![inicio](docs/creacion-pedido.png)

### Pedidos y Estados
![inicio](docs/pedidos-y-estados.png)

### Registro Clientes
![inicio](docs/registro-clientes.png)

### Registro Categorias
![inicio](docs/registro-categorias.png)

### Registro Productos
![inicio](docs/registro-productos.png)
