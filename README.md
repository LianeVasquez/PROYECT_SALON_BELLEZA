# 💇‍♀️ Sistema de Gestión para Salón de Belleza

Este proyecto es una aplicación web desarrollada en **PHP** y **MySQL** que permite administrar las operaciones principales de un salón de belleza. Incluye funciones de gestión de clientes, servicios, citas, usuarios administrativos y configuración general del sistema.

---

## 📁 Estructura del Proyecto

salon_belleza/
├── config.php
├── database_mejorado.sql
├── index.php
├── logout.php
├── admin/
│ ├── citas.php
│ ├── clientes.php
│ ├── configuracion.php
│ ├── dashboard.php
│ ├── login.php
│ ├── logout.php
│ ├── perfil.php
│ ├── servicios.php
│ ├── usuarios.php
├── uploads/
│ └── servicios/
│ ├── imagen1.jpg
│ ├── imagen2.jpg
│ └── ...

---

## ⚙️ Requerimientos Funcionales

1. **Gestión de Usuarios**
   - Permite el registro, inicio de sesión y cierre de sesión de administradores.
   - Asigna diferentes roles o privilegios según el tipo de usuario.

2. **Gestión de Clientes**
   - Registro, edición, eliminación y búsqueda de clientes.
   - Visualización del historial de citas de cada cliente.

3. **Gestión de Servicios**
   - Creación, modificación y eliminación de servicios ofrecidos.
   - Posibilidad de agregar imágenes descriptivas de los servicios.

4. **Gestión de Citas**
   - Programación de nuevas citas con selección de cliente y servicio.
   - Edición y cancelación de citas programadas.
   - Visualización del calendario o listado de citas por fecha.

5. **Panel de Administración**
   - Dashboard con estadísticas y resumen de actividades del salón.
   - Acceso rápido a módulos principales (clientes, citas, servicios, configuración).

6. **Configuración del Sistema**
   - Modificación de datos generales del salón (nombre, horarios, contacto).
   - Gestión de la base de datos y respaldo de información.

---

## 🧩 Requerimientos No Funcionales

1. **Usabilidad**
   - Interfaz simple, amigable e intuitiva para usuarios no técnicos.
   - Navegación fluida entre los módulos administrativos.

2. **Rendimiento**
   - Respuesta rápida en la carga de datos desde la base de datos MySQL.
   - Optimización de consultas SQL para evitar sobrecarga del servidor.

3. **Seguridad**
   - Validación de sesiones y credenciales de usuario.
   - Protección contra inyección SQL y acceso no autorizado.

4. **Mantenibilidad**
   - Código modular en PHP, separado por funciones y archivos.
   - Uso de configuraciones centralizadas en `config.php`.

5. **Portabilidad**
   - Compatible con servidores locales (XAMPP, WAMP, Laragon) o remotos con soporte PHP 7+ y MySQL.

6. **Escalabilidad**
   - Posibilidad de agregar nuevos módulos (inventario, facturación, reportes) sin afectar el sistema principal.

---

## 🗄️ Base de Datos

El archivo `database_mejorado.sql` contiene la estructura y los datos iniciales del sistema, con tablas principales como:

- `usuarios`
- `clientes`
- `servicios`
- `citas`
- `configuracion`

---

## 🚀 Instalación y Ejecución

1. Copiar la carpeta `salon_belleza` al directorio `htdocs` de XAMPP.
2. Crear una base de datos llamada `salon_belleza` en **phpMyAdmin**.
3. Importar el archivo `database_mejorado.sql`.
4. Configurar las credenciales de la base de datos en `config.php`.
5. Acceder desde el navegador:
6. 
---

## 👩‍💻 Tecnologías Utilizadas

- **Lenguaje:** PHP 7+
- **Base de datos:** MySQL
- **Frontend:** HTML5, CSS3, JavaScript
- **Servidor local:** XAMPP / WAMP
- **Gestor de imágenes:** Carpeta `uploads/servicios/`

---

## 🧠 Autor
Proyecto académico desarrollado como sistema de gestión de salón de belleza, con enfoque en administración eficiente de servicios y atención al cliente.

