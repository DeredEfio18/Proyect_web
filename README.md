# 🐾 VetCare - Sistema Completo de Gestión para Clínica Veterinaria

Sistema web profesional y completo para la gestión integral de una clínica veterinaria, con diseño premium, base de datos MySQL robusta, API REST completa y panel de administración avanzado.

## ✨ Características Principales

### 🎨 Frontend Premium
- **Diseño moderno y responsive** - Se adapta perfectamente a todos los dispositivos
- **Animaciones suaves** - Experiencia de usuario excepcional
- **Interfaz intuitiva** - Fácil navegación y uso
- **Carga dinámica de datos** - Todo desde la base de datos
- **Formularios inteligentes** - Validación en tiempo real

### 🗄️ Base de Datos Completa
- **12 tablas relacionadas** - Estructura profesional
- **Datos iniciales incluidos** - Listo para usar
- **Índices optimizados** - Rendimiento superior
- **Relaciones Foreign Key** - Integridad de datos
- **Funciones MySQL** - Códigos únicos automáticos

### 🔌 API REST Robusta
- **Endpoints completos** - CRUD para todas las entidades
- **Validación de datos** - Seguridad y confiabilidad
- **Manejo de errores** - Respuestas claras
- **CORS configurado** - Compatible con cualquier frontend

### 👨‍💼 Panel de Administración
- **Dashboard con estadísticas** - Vista general completa
- **Gestión de citas** - Control total del sistema
- **Gestión de servicios** - Administración completa
- **Gestión de equipo** - Control del personal
- **Sistema de autenticación** - Seguro y robusto

## 📋 Requisitos

- **XAMPP** (o servidor con PHP y MySQL)
- **PHP 7.4+** con extensiones: PDO, PDO_MySQL
- **MySQL 5.7+** o MariaDB 10.2+
- **Navegador moderno** (Chrome, Firefox, Edge, Safari)

## 🚀 Instalación Rápida

### Paso 1: Importar Base de Datos

**Opción A - phpMyAdmin:**
1. Abre phpMyAdmin: `http://localhost/phpmyadmin`
2. Crea una nueva base de datos (opcional, el script la crea)
3. Selecciona la base de datos
4. Ve a la pestaña "Importar"
5. Selecciona el archivo `database.sql`
6. Haz clic en "Continuar"

**Opción B - Línea de comandos:**
```bash
mysql -u root -p < database.sql
```

### Paso 2: Configurar Conexión

Edita `config.php` si necesitas cambiar credenciales:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'vetcare_db');
```

### Paso 3: Acceder al Sistema

- **Sitio Web:** `http://localhost/Proyect_Web/`
- **Panel Admin:** `http://localhost/Proyect_Web/admin/`

### Credenciales por Defecto

- **Email:** `admin@vetcare.com`
- **Contraseña:** `admin`

⚠️ **IMPORTANTE:** Cambia la contraseña después del primer acceso.

## 📁 Estructura del Proyecto

```
Proyect_Web/
├── index.php              # Página principal (dinámica)
├── config.php             # Configuración centralizada
├── database.sql           # Script de base de datos
│
├── assets/
│   ├── css/
│   │   └── main.css       # Estilos principales
│   └── js/
│       └── main.js        # JavaScript principal
│
├── api/                   # API REST
│   ├── citas.php         # Endpoint de citas
│   ├── servicios.php     # Endpoint de servicios
│   ├── equipo.php        # Endpoint de equipo
│   ├── testimonios.php   # Endpoint de testimonios
│   └── auth.php          # Autenticación
│
└── admin/                # Panel de administración
    ├── index.php         # Dashboard
    ├── login.php         # Login
    ├── logout.php        # Logout
    ├── citas.php         # Gestión de citas
    ├── sidebar.php       # Menú lateral
    ├── admin.css         # Estilos del admin
    └── admin.js          # JavaScript del admin
```

## 🎯 Funcionalidades Detalladas

### Frontend (Página Web)

1. **Hero Section**
   - Presentación impactante
   - Estadísticas animadas
   - Botones de acción

2. **Servicios**
   - Listado dinámico desde BD
   - Servicios destacados
   - Precios y descripciones

3. **Sobre Nosotros**
   - Información de la clínica
   - Características destacadas
   - Estadísticas

4. **Equipo**
   - Listado del equipo veterinario
   - Especialidades
   - Experiencia

5. **Testimonios**
   - Testimonios de clientes
   - Calificaciones
   - Aprobación desde admin

6. **Formulario de Contacto**
   - Agendamiento de citas
   - Validación completa
   - Integración con API

### Panel de Administración

1. **Dashboard**
   - Estadísticas en tiempo real
   - Gráficos de citas
   - Últimas citas
   - Resumen general

2. **Gestión de Citas**
   - Ver todas las citas
   - Filtrar por estado
   - Cambiar estado
   - Eliminar citas
   - Ver detalles

3. **Gestión de Servicios**
   - CRUD completo
   - Activar/desactivar
   - Destacar servicios

4. **Gestión de Equipo**
   - Administrar veterinarios
   - Especialidades
   - Experiencia

5. **Gestión de Testimonios**
   - Aprobar/rechazar
   - Destacar testimonios
   - Moderación

## 🔌 API Endpoints

### Citas
```
GET    /api/citas.php              # Listar citas
GET    /api/citas.php?id=X         # Obtener cita
POST   /api/citas.php              # Crear cita
PUT    /api/citas.php?id=X         # Actualizar cita
DELETE /api/citas.php?id=X         # Eliminar cita
```

### Servicios
```
GET    /api/servicios.php          # Listar servicios
GET    /api/servicios.php?id=X    # Obtener servicio
GET    /api/servicios.php?activos=1 # Solo activos
POST   /api/servicios.php          # Crear servicio (requiere auth)
```

### Equipo
```
GET    /api/equipo.php             # Listar equipo
GET    /api/equipo.php?id=X        # Obtener miembro
```

### Testimonios
```
GET    /api/testimonios.php        # Listar aprobados
GET    /api/testimonios.php?aprobados=0 # Todos
POST   /api/testimonios.php        # Crear testimonio
```

### Autenticación
```
POST   /api/auth.php               # Login (action=login)
GET    /api/auth.php?check=1       # Verificar sesión
```

## 🎨 Personalización

### Cambiar Colores

Edita `assets/css/main.css`:
```css
:root {
    --primary: #4A90E2;
    --secondary: #50C878;
    --accent: #FF6B6B;
}
```

### Agregar Servicios

Desde el panel de administración o directamente en la base de datos:
```sql
INSERT INTO servicios (nombre, slug, descripcion, icono, precio, categoria)
VALUES ('Nuevo Servicio', 'nuevo-servicio', 'Descripción', '🏥', 500.00, 'consultas');
```

## 🔒 Seguridad

- ✅ Contraseñas hasheadas con `password_hash()`
- ✅ Validación de entrada en todos los formularios
- ✅ Protección SQL Injection (PDO prepared statements)
- ✅ Sanitización de datos
- ✅ Sesiones seguras
- ✅ CORS configurado

## 📊 Base de Datos

### Tablas Principales

- **usuarios** - Sistema de autenticación
- **servicios** - Servicios de la clínica
- **equipo** - Equipo veterinario
- **citas** - Sistema de citas
- **testimonios** - Testimonios de clientes
- **mascotas** - Registro de mascotas
- **historial_medico** - Historial clínico
- **blog** - Sistema de blog/noticias
- **configuracion** - Configuración del sistema
- **mensajes_contacto** - Mensajes de contacto
- **suscripciones** - Newsletter
- **galeria** - Galería de imágenes

## 🆘 Solución de Problemas

### Error de conexión a BD
- Verifica que MySQL esté corriendo
- Revisa credenciales en `config.php`
- Asegúrate de que la BD `vetcare_db` exista

### Error 404 en rutas
- Verifica que Apache esté corriendo
- Revisa la configuración de `.htaccess`
- Asegúrate de que las rutas sean correctas

### Problemas con sesiones
- Verifica permisos de escritura
- Revisa configuración de PHP
- Limpia caché del navegador

### Citas no se guardan
- Verifica que la API esté funcionando
- Revisa la consola del navegador
- Verifica logs de PHP

## 📝 Notas Importantes

- El sistema está listo para producción después de configurar HTTPS
- Cambia las credenciales por defecto
- Configura backups regulares de la base de datos
- Personaliza los textos y colores según tu marca
- Agrega más servicios y equipo según necesites

## 🚀 Próximas Mejoras

- [ ] Sistema de notificaciones por email
- [ ] Recordatorios automáticos de citas
- [ ] Sistema de facturación
- [ ] Reportes y estadísticas avanzadas
- [ ] App móvil
- [ ] Sistema de pagos en línea
- [ ] Chat en vivo
- [ ] Sistema de blog completo

## 📄 Licencia

Este proyecto es de código abierto y está disponible para uso educativo y comercial.

## 👨‍💻 Tecnologías Utilizadas

- **Backend:** PHP 7.4+, MySQL
- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Base de Datos:** MySQL 5.7+
- **Librerías:** Font Awesome, Google Fonts
- **Patrones:** MVC, Singleton, REST API

---

**VetCare** - Cuidamos a tu mejor amigo con tecnología y amor 🐾

**Desarrollado con ❤️ para clínicas veterinarias**

