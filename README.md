# 🛒 Ecommerce Laravel - Sistema Completo de Tienda Online

Un sistema de ecommerce completo desarrollado con Laravel, que incluye tienda online para clientes y panel de administración para gestión de productos, pedidos y contenido.

![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.x-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

## 🚀 Tecnologías Utilizadas

### Backend
- **Laravel 10.x** - Framework PHP principal
- **PHP 8.1+** - Lenguaje de programación
- **MySQL** - Base de datos
- **Eloquent ORM** - Mapeo objeto-relacional
- **Laravel Sanctum** - Autenticación API
- **Laravel Tinker** - REPL para Laravel

### Frontend
- **Blade Templates** - Motor de plantillas de Laravel
- **Bootstrap 5** - Framework CSS
- **jQuery** - Biblioteca JavaScript
- **Vite** - Bundler de assets
- **AdminLTE** - Template para panel de administración
- **Font Awesome** - Iconos

### Paquetes Especializados
- **hardevine/shoppingcart** - Gestión de carrito de compras
- **intervention/image** - Manipulación de imágenes
- **doctrine/dbal** - Abstracción de base de datos

### Herramientas de Desarrollo
- **Laravel Pint** - Formateador de código PHP
- **PHPUnit** - Testing framework
- **Laravel Sail** - Entorno de desarrollo con Docker
- **Faker** - Generación de datos ficticios

## ✨ Funcionalidades Principales

### 🏪 Tienda Online (Frontend)
- ✅ Catálogo de productos con filtros avanzados
- ✅ Carrito de compras persistente
- ✅ Sistema de categorías y subcategorías
- ✅ Búsqueda por precio, marca y categoría
- ✅ Productos relacionados y destacados
- ✅ Proceso completo de checkout
- ✅ Registro y autenticación de usuarios
- ✅ Gestión de direcciones de entrega
- ✅ Diseño responsive

### 🎛️ Panel de Administración
- ✅ Dashboard con estadísticas
- ✅ Gestión completa de productos
- ✅ Manejo de categorías y subcategorías
- ✅ Administración de marcas
- ✅ Subida y gestión de imágenes
- ✅ Control de inventario
- ✅ Gestión de pedidos
- ✅ Sistema de autenticación separado

### 🔧 Características Técnicas
- ✅ Arquitectura MVC
- ✅ Middleware de autenticación
- ✅ Protección CSRF
- ✅ Validación de formularios
- ✅ Manejo de sesiones
- ✅ Optimización de imágenes automática
- ✅ Relaciones de base de datos bien estructuradas

## 🛠️ Instalación y Configuración

### Requisitos Previos
- PHP 8.1 o superior
- Composer
- Node.js y npm
- MySQL 8.0+
- Servidor web (Apache/Nginx)

### Pasos de Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/tu-usuario/ecommerce-laravel.git
cd ecommerce-laravel
```

2. **Instalar dependencias de PHP**
```bash
composer install
```

3. **Instalar dependencias de Node.js**
```bash
npm install
```

4. **Configurar el archivo de entorno**
```bash
# Copiar el archivo de ejemplo
cp .env.example .env

# Generar la clave de aplicación
php artisan key:generate
```

5. **Configurar la base de datos**
Edita el archivo `.env` con tus credenciales de base de datos:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ecommerce_laravel
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_contraseña
```

6. **Crear la base de datos**
```sql
CREATE DATABASE ecommerce_laravel;
```

7. **Ejecutar las migraciones**
```bash
php artisan migrate
```

8. **Ejecutar los seeders (opcional)**
```bash
php artisan db:seed
```

9. **Crear enlaces simbólicos para storage**
```bash
php artisan storage:link
```

10. **Crear directorios necesarios**
```bash
mkdir -p public/uploads/product/large
mkdir -p public/uploads/product/small
mkdir -p public/uploads/category
mkdir -p public/uploads/category/thumb
```

11. **Compilar assets**
```bash
# Para desarrollo
npm run dev

# Para producción
npm run build
```

12. **Iniciar el servidor de desarrollo**
```bash
php artisan serve
```

La aplicación estará disponible en `http://localhost:8000`

## 🔐 Acceso al Sistema

### Tienda Online
- **URL**: `http://localhost:8000`
- **Registro**: `http://localhost:8000/account/register`
- **Login**: `http://localhost:8000/account/login`

### Panel de Administración
- **URL**: `http://localhost:8000/admin/login`
- **Credenciales**: Debes crear un usuario administrador manualmente en la base de datos o mediante seeders

## 📁 Estructura del Proyecto

```
ecommerce-laravel/
├── app/
│   ├── Http/Controllers/
│   │   ├── admin/              # Controladores del panel admin
│   │   ├── AuthController.php
│   │   ├── CartController.php
│   │   ├── FrontController.php
│   │   └── ShopController.php
│   ├── Models/                 # Modelos Eloquent
│   ├── Middleware/             # Middleware personalizado
│   └── Helpers/                # Funciones helper
├── database/
│   ├── migrations/             # Migraciones de BD
│   └── seeders/                # Seeders
├── resources/
│   ├── views/
│   │   ├── admin/              # Vistas del panel admin
│   │   └── front/              # Vistas de la tienda
│   ├── css/
│   └── js/
├── public/
│   ├── admin-assets/           # Assets del panel admin
│   ├── front-assets/           # Assets de la tienda
│   ├── uploads/                # Imágenes subidas
│   └── temp/                   # Imágenes temporales
└── routes/
    ├── web.php                 # Rutas web
    └── api.php                 # Rutas API
```



## 🎯 Lo que Faltó Implementar

### Funcionalidades Pendientes
- ❌ **Sistema de pagos** (PayPal, Stripe, etc.)
- ❌ **Gestión de cupones y descuentos**
- ❌ **Sistema de reviews y calificaciones**
- ❌ **Wishlist (lista de deseos)**
- ❌ **Sistema de notificaciones**
- ❌ **Historial de pedidos del usuario**
- ❌ **Reportes y analíticas avanzadas**
- ❌ **Sistema de envíos y tracking**
- ❌ **API REST completa**
- ❌ **Búsqueda avanzada con Elasticsearch**

### Mejoras Técnicas Sugeridas
- ❌ **Tests automatizados** (PHPUnit, Feature Tests)
- ❌ **Cache de consultas** (Redis)
- ❌ **Optimización de imágenes** (WebP, lazy loading)
- ❌ **Logs estructurados**
- ❌ **Rate limiting**
- ❌ **Dockerización completa**
- ❌ **CI/CD pipeline**

## 🔧 Comandos Útiles

```bash
# Limpiar cache
php artisan cache:clear
php artisan config:clear
php artisan view:clear

# Generar nuevos modelos/controladores
php artisan make:model NombreModelo -m
php artisan make:controller NombreController

# Ejecutar tests
php artisan test

# Ver rutas
php artisan route:list

# Acceder a Tinker
php artisan tinker
```

## 🤝 Contribución

Este es un proyecto de portafolio, pero si deseas contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autores

Este proyecto fue desarrollado colaborativamente por:

**Catalina Barria Otto**
- GitHub: [@c66dx](https://github.com/c66dx)
- LinkedIn: [Catalina Barria Otto](https://www.linkedin.com/in/catalinabarriaotto/)
- Email: cata.barria@gmail.com

**Paulo Vicencio Tello**
- GitHub: [@Pillaulo](https://github.com/Pillaulo)
- LinkedIn: [Paulo Vicencio Tello](https://www.linkedin.com/in/paulo-vicencio-tello-261320306/)
- Email: paulocevite@gmail.com

---
