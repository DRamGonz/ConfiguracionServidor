# Manual Completo: Apache + PHP + Laravel + MySQL

> Una guía detallada paso a paso para desplegar aplicaciones web en servidor Linux

**Tabla de Contenidos**
- [1. Introducción y Conceptos Básicos](#1-introducción-y-conceptos-básicos)
- [2. Estructura de Directorios en Linux](#2-estructura-de-directorios-en-linux)
- [3. Conceptos Clave de Apache](#3-conceptos-clave-de-apache)
- [4. Configuración Básica de Apache](#4-configuración-básica-de-apache)
- [5. Despliegue de Páginas Estáticas HTML](#5-despliegue-de-páginas-estáticas-html)
- [6. Despliegue de Aplicaciones PHP/Laravel](#6-despliegue-de-aplicaciones-phplaravel)
- [7. Configuración de Bases de Datos MySQL](#7-configuración-de-bases-de-datos-mysql)
- [8. Agregar Múltiples Proyectos al Servidor](#8-agregar-múltiples-proyectos-al-servidor)
- [9. Solución de Problemas](#9-solución-de-problemas)
- [10. Referencia Rápida de Comandos](#10-referencia-rápida-de-comandos)

---

## 1. Introducción y Conceptos Básicos

### ¿Por qué se complica con bases de datos y PHP?

Cuando subes una página HTML estática, Apache simplemente sirve los archivos. Sin embargo, cuando tienes PHP o Laravel con bases de datos, necesitas:

- Procesar código PHP en el servidor (no solo servir archivos)
- Configurar rutas correctas para el enrutamiento de Laravel
- Gestionar permisos de archivos para que Apache pueda escribir/leer datos
- Conectar con MySQL y gestionar las variables de entorno

### Las tres capas de una aplicación web dinámica

| Capa | Qué es | Ejemplo |
|------|--------|---------|
| **Frontend** | Lo que ves en el navegador (HTML, CSS, JS) | React, Vue, o HTML puro |
| **Backend** | Lógica del servidor (PHP, Python, Node) | Laravel, Django, Express |
| **Base de Datos** | Almacenamiento persistente de datos | MySQL, PostgreSQL, MongoDB |

En un servidor, todas tres capas corren en la misma máquina.

---

## 2. Estructura de Directorios en Linux

### Rutas importantes en Ubuntu/Debian Server

| Ruta | Propósito | Quién accede |
|------|-----------|--------------|
| `/var/www` | Raíz para archivos web (donde va tu código) | Apache (usuario www-data) |
| `/etc/apache2` | Configuración de Apache | Administrador (root) |
| `/etc/apache2/sites-enabled` | VirtualHosts ACTIVOS | Apache lee esto |
| `/etc/apache2/sites-available` | VirtualHosts DISPONIBLES | Tú guardas aquí |
| `/etc/apache2/mods-enabled` | Módulos de Apache ACTIVOS | Apache carga esto |
| `/etc/letsencrypt` | Certificados SSL (HTTPS) | Apache los usa |

### Flujo de activación de un VirtualHost

```
1. Guardas el archivo en /etc/apache2/sites-available/
                    ↓
2. Lo activas con: a2ensite nombre-del-archivo
                    ↓
3. Apache crea un enlace simbólico en /etc/apache2/sites-enabled/
                    ↓
4. Reinicia Apache: systemctl restart apache2
```

### Estructura típica de tu código en /var/www

```
/var/www/
├── proyecto1/              # Tu primer proyecto
│   ├── public/            # Carpeta que Apache sirve
│   │   ├── index.php
│   │   └── ...
│   ├── app/
│   ├── routes/
│   ├── database/
│   └── .env               # Variables sensibles (NO en git)
│
├── proyecto2/              # Otro proyecto
│   └── ...
│
└── paginas-estaticas/      # Páginas HTML puras
    ├── index.html
    └── ...
```

---

## 3. Conceptos Clave de Apache

### ¿Qué es un VirtualHost?

Un VirtualHost es una configuración que le dice a Apache:
> "cuando alguien acceda a ESTE dominio, sirve ESTOS archivos de ESTA carpeta"

En un servidor puedes tener múltiples VirtualHosts, uno por cada dominio/proyecto.

### Componentes principales de un VirtualHost

- **ServerName:** El dominio principal (ej: midominio.com)
- **ServerAlias:** Alias adicionales (ej: www.midominio.com)
- **DocumentRoot:** La carpeta donde están los archivos (/var/www/miproyecto/public)
- **Directory:** Permisos y opciones para esa carpeta
- **ErrorLog / CustomLog:** Dónde guardar los registros de errores y accesos

### ¿Qué es el DocumentRoot?

Es la carpeta raíz que Apache sirve. Para Laravel, **SIEMPRE debe ser la carpeta /public**. Nunca apuntes al raíz del proyecto.

### ¿Por qué /public para Laravel?

- La carpeta /public contiene index.php (el punto de entrada)
- Las carpetas sensibles (/app, /config, /database) quedan fuera del alcance de internet
- Si apuntas a la raíz del proyecto, expondrías archivos sensibles

### ¿Qué es AllowOverride?

Permite que archivos `.htaccess` en tu proyecto puedan modificar la configuración de Apache. **Laravel necesita esto** para su enrutamiento.

### Opciones de Directory explicadas

- **-Indexes:** No mostrar lista de archivos si no hay index.html
- **+FollowSymLinks:** Permitir enlaces simbólicos
- **AllowOverride All:** Permitir .htaccess (CRÍTICO para Laravel)
- **Require all granted:** Permitir acceso a todos

---

## 4. Configuración Básica de Apache

### Paso 1: Instalar Apache y PHP

```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php php-mysql

# Activar módulos necesarios
sudo a2enmod rewrite  # Necesario para Laravel
sudo a2enmod ssl      # Necesario para HTTPS

# Reiniciar Apache
sudo systemctl restart apache2
```

### Paso 2: Verificar que Apache está corriendo

```bash
sudo systemctl status apache2
# O accede a http://tu-ip en el navegador
```

### Paso 3: Entender el archivo 000-default.conf

Este es el archivo que encontraste. Se ubica en `/etc/apache2/sites-available/` y actúa como VirtualHost por defecto.

```apache
<VirtualHost *:80>
  # El asterisco (*) significa 'en cualquier IP'
  # :80 significa 'en el puerto 80' (HTTP)
  
  ServerAdmin admin@ejemplo.com
  # Email del administrador
  
  DocumentRoot /var/www/html
  # Carpeta raíz que Apache sirve por defecto
  
  # Error and access logs
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
  # Dónde se guardan los errores y accesos
  
</VirtualHost>
```

---

## 5. Despliegue de Páginas Estáticas HTML

### Caso simple: Una página HTML pura

#### Paso 1: Sube tus archivos HTML a /var/www

```bash
sudo mkdir -p /var/www/mi-sitio-web
# Sube tus archivos aquí (por FTP, SCP, git, etc)

# La estructura debe ser:
# /var/www/mi-sitio-web/
# ├── index.html
# ├── css/
# ├── js/
# └── images/
```

#### Paso 2: Establece permisos correctos

```bash
sudo chown -R www-data:www-data /var/www/mi-sitio-web
# www-data es el usuario que ejecuta Apache
# Le damos propiedad total de la carpeta

sudo chmod -R 755 /var/www/mi-sitio-web
# Permisos: 755 = rwxr-xr-x (leer/ejecutar para todos)
```

#### Paso 3: Crea un VirtualHost para este sitio

```bash
sudo nano /etc/apache2/sites-available/mi-sitio-web.conf
```

Pega esto:

```apache
<VirtualHost *:80>
  ServerName mi-sitio-web.com
  ServerAlias www.mi-sitio-web.com
  DocumentRoot /var/www/mi-sitio-web
  
  <Directory /var/www/mi-sitio-web>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/mi-sitio-web-error.log
  CustomLog ${APACHE_LOG_DIR}/mi-sitio-web-access.log combined
</VirtualHost>
```

#### Paso 4: Activa el sitio

```bash
sudo a2ensite mi-sitio-web.conf
sudo systemctl reload apache2

# Verifica que está activo:
ls /etc/apache2/sites-enabled/ | grep mi-sitio-web
```

#### Paso 5: Apunta el dominio a tu servidor

En tu registrador de dominios (Godaddy, Namecheap, etc), crea un registro DNS A que apunte a la IP de tu servidor.

---

## 6. Despliegue de Aplicaciones PHP/Laravel

### Las diferencias clave respecto a HTML puro

- DocumentRoot apunta a `/public` (no a la raíz del proyecto)
- Necesitas mod_rewrite para que funcione el enrutamiento de Laravel
- Los permisos deben permitir que Apache escriba en /storage y /bootstrap/cache
- Necesitas un archivo .env con las credenciales de base de datos

### Paso 1: Sube el proyecto Laravel a /var/www

```bash
sudo mkdir -p /var/www/mi-laravel

# Opción A: git clone
cd /var/www/mi-laravel
sudo git clone https://github.com/tu-usuario/mi-app.git .

# Opción B: Sube archivos vía FTP o SCP
```

La estructura debe quedar así:

```
/var/www/mi-laravel/
├── app/
├── bootstrap/
├── config/
├── database/
├── public/            ← index.php aquí
├── resources/
├── routes/
├── storage/
├── .env               ← Archivo de configuración
├── composer.json
└── artisan
```

### Paso 2: Instala dependencias de PHP

```bash
cd /var/www/mi-laravel

# Si no tienes composer instalado:
sudo apt install composer

# Instala las librerías de Laravel:
sudo composer install --no-dev --optimize-autoloader

# Genera la clave de la aplicación:
sudo php artisan key:generate
```

### Paso 3: Configura permisos para que Apache pueda escribir

```bash
# Apache necesita escribir en storage/ y bootstrap/cache/
sudo chown -R www-data:www-data /var/www/mi-laravel
sudo chmod -R 775 /var/www/mi-laravel/storage
sudo chmod -R 775 /var/www/mi-laravel/bootstrap/cache

# El resto puede ser más restrictivo:
sudo chmod -R 755 /var/www/mi-laravel
sudo chmod -R 775 /var/www/mi-laravel/storage /var/www/mi-laravel/bootstrap/cache
```

### Paso 4: Configura el archivo .env

```bash
cd /var/www/mi-laravel
sudo nano .env
```

Rellena con tus datos:

```env
APP_NAME="Mi App"
APP_ENV=production
APP_DEBUG=false
APP_URL=https://mi-dominio.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mi_base_datos
DB_USERNAME=usuario_db
DB_PASSWORD=contraseña_segura

# Otros que puedas necesitar:
MAIL_DRIVER=...
QUEUE_CONNECTION=...
```

⚠️ **IMPORTANTE:** El archivo .env NUNCA debe estar en git. Contiene secretos. Usa `.env.example` en git con placeholders.

### Paso 5: Crea el VirtualHost de Laravel

```bash
sudo nano /etc/apache2/sites-available/mi-laravel.conf
```

Pega esto (nota: DocumentRoot apunta a /public):

```apache
<VirtualHost *:80>
  ServerName mi-dominio.com
  ServerAlias www.mi-dominio.com
  DocumentRoot /var/www/mi-laravel/public
  # ↑ IMPORTANTE: /public, no la raíz
  
  <Directory /var/www/mi-laravel/public>
    Options +FollowSymLinks -Indexes
    AllowOverride All
    Require all granted
    
    # Reescritura de URL para Laravel (CRÍTICO)
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /
      
      # Si el archivo/carpeta existe, úsalo:
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      
      # Si no, envía a index.php (esto es lo que hace Laravel funcionar):
      RewriteRule ^ index.php [QSA,L]
    </IfModule>
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/mi-laravel-error.log
  CustomLog ${APACHE_LOG_DIR}/mi-laravel-access.log combined
</VirtualHost>
```

**¿Por qué el RewriteRule?** Laravel usa un router que procesa todas las rutas a través de index.php. Sin estas reglas, Apache buscaría archivos/carpetas reales y fallaría.

### Paso 6: Activa el sitio

```bash
sudo a2ensite mi-laravel.conf
sudo a2enmod rewrite  # Asegúrate de que rewrite está activo
sudo systemctl restart apache2
```

### Paso 7: Ejecuta migraciones de base de datos

```bash
cd /var/www/mi-laravel
sudo -u www-data php artisan migrate --force
```

---

## 7. Configuración de Bases de Datos MySQL

### Paso 1: Instalar MySQL

```bash
sudo apt install mysql-server php-mysql
sudo mysql_secure_installation  # Configura contraseña de root
```

### Paso 2: Crear una base de datos y usuario para tu aplicación

```bash
sudo mysql -u root -p
```

Dentro de mysql:

```sql
CREATE DATABASE mi_base_datos;
CREATE USER 'usuario_db'@'localhost' IDENTIFIED BY 'contraseña_segura';
GRANT ALL PRIVILEGES ON mi_base_datos.* TO 'usuario_db'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Paso 3: Verifica la conexión desde PHP

```bash
php -r "
try {
  \$conn = new mysqli('localhost', 'usuario_db', 'contraseña_segura', 'mi_base_datos');
  if (\$conn->connect_error) {
    die('Error: ' . \$conn->connect_error);
  }
  echo 'Conexión OK';
  \$conn->close();
} catch (Exception \$e) {
  echo 'Error: ' . \$e->getMessage();
}
"
```

---

## 8. Agregar Múltiples Proyectos al Servidor

### Escenario: Tienes múltiples aplicaciones en el mismo servidor

Ejemplo: midominio.com, blog.midominio.com y tienda.midominio.com, todos en el mismo servidor.

### Estructura recomendada en /var/www

```
/var/www/
├── midominio.com/
│   ├── public/
│   ├── app/
│   └── .env
│
├── blog.midominio.com/
│   ├── public/
│   ├── app/
│   └── .env
│
└── tienda.midominio.com/
    ├── public/
    ├── app/
    └── .env
```

### Paso 1: Crear directorios para cada proyecto

```bash
sudo mkdir -p /var/www/midominio.com
sudo mkdir -p /var/www/blog.midominio.com
sudo mkdir -p /var/www/tienda.midominio.com

# Sube cada proyecto en su carpeta
```

### Paso 2: Crear un VirtualHost para cada dominio

```bash
sudo nano /etc/apache2/sites-available/midominio.com.conf
sudo nano /etc/apache2/sites-available/blog.midominio.com.conf
sudo nano /etc/apache2/sites-available/tienda.midominio.com.conf
```

### Plantilla de VirtualHost para cada uno

```apache
<VirtualHost *:80>
  ServerName midominio.com
  ServerAlias www.midominio.com
  DocumentRoot /var/www/midominio.com/public
  
  <Directory /var/www/midominio.com/public>
    Options +FollowSymLinks -Indexes
    AllowOverride All
    Require all granted
    
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule ^ index.php [QSA,L]
    </IfModule>
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/midominio.com-error.log
  CustomLog ${APACHE_LOG_DIR}/midominio.com-access.log combined
</VirtualHost>
```

### Paso 3: Activa todos los sitios

```bash
sudo a2ensite midominio.com.conf
sudo a2ensite blog.midominio.com.conf
sudo a2ensite tienda.midominio.com.conf

sudo systemctl restart apache2
```

### Paso 4: Apunta los dominios en tu registrador

Para cada dominio, crea un registro DNS A que apunte a la IP del servidor:

- midominio.com → IP_SERVIDOR
- blog.midominio.com → IP_SERVIDOR
- tienda.midominio.com → IP_SERVIDOR

**Nota:** Si todos apuntan a la misma IP, Apache usa el ServerName para decidir cuál VirtualHost usar. Por eso es importante que cada uno tenga un ServerName único.

### Gestión de permisos para múltiples proyectos

```bash
# Para cada proyecto:
sudo chown -R www-data:www-data /var/www/midominio.com
sudo chmod -R 755 /var/www/midominio.com
sudo chmod -R 775 /var/www/midominio.com/storage
sudo chmod -R 775 /var/www/midominio.com/bootstrap/cache
```

---

## 9. Solución de Problemas

### Error 403 Forbidden

**Problema:** No tienes permisos suficientes para acceder.

```bash
sudo chown -R www-data:www-data /var/www/tu-proyecto
sudo chmod -R 755 /var/www/tu-proyecto
sudo systemctl restart apache2
```

### Error 500 Internal Server Error

**Problema:** Error en el código PHP.

```bash
# Mira los logs:
sudo tail -50 /var/log/apache2/error.log

# O en tiempo real:
sudo tail -f /var/log/apache2/error.log
```

### Error 404 Not Found (en Laravel)

**Problema:** Las rutas de Laravel no funcionan. Falta mod_rewrite.

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Laravel dice "base de datos no encontrada"

**Problema:** El archivo .env no está configurado correctamente o la base de datos no existe.

```bash
# Verifica el .env:
cat /var/www/tu-proyecto/.env | grep DB_

# Verifica que exista la base de datos:
mysql -u usuario_db -p
SHOW DATABASES;
USE mi_base_datos;
SHOW TABLES;
```

### PHP no procesa archivos .php

**Problema:** libapache2-mod-php no está instalado.

```bash
sudo apt install php libapache2-mod-php
sudo systemctl restart apache2
```

### El sitio no es accesible desde internet

**Problema:** El DNS no está apuntando correctamente, o hay un firewall bloqueando.

```bash
# Verifica que Apache escucha en puerto 80:
sudo ss -tlnp | grep :80

# Verifica que el firewall permite puerto 80 y 443:
sudo ufw allow 80
sudo ufw allow 443
sudo ufw allow 22  # SSH
```

---

## 10. Referencia Rápida de Comandos

| Comando | Qué hace |
|---------|----------|
| `sudo a2ensite nombre.conf` | Activa un VirtualHost |
| `sudo a2dissite nombre.conf` | Desactiva un VirtualHost |
| `sudo a2enmod nombre` | Activa un módulo (ej: rewrite, ssl) |
| `sudo a2dismod nombre` | Desactiva un módulo |
| `sudo apachectl configtest` | Verifica si la configuración es correcta |
| `sudo systemctl restart apache2` | Reinicia Apache (aplica cambios) |
| `sudo systemctl reload apache2` | Recarga config (sin desconectar clientes) |
| `sudo systemctl status apache2` | Ver estado de Apache |
| `sudo tail -f /var/log/apache2/error.log` | Ver errores en tiempo real |
| `ls /etc/apache2/sites-enabled` | Ver qué sitios están activos |

---

## Checklist de Despliegue para una Aplicación Laravel

- [ ] Crear carpeta en /var/www/
- [ ] Subir código (git clone o FTP)
- [ ] Instalar dependencias: `composer install`
- [ ] Crear archivo .env con credenciales de BD
- [ ] Generar clave: `php artisan key:generate`
- [ ] Establecer permisos: chown, chmod
- [ ] Crear VirtualHost: /etc/apache2/sites-available/
- [ ] Activar VirtualHost: `a2ensite`
- [ ] Activar mod_rewrite: `a2enmod rewrite`
- [ ] Crear base de datos MySQL
- [ ] Ejecutar migraciones: `php artisan migrate`
- [ ] Reiniciar Apache: `systemctl restart apache2`
- [ ] Apuntar dominio en registrador
- [ ] Verificar en navegador

---

## Recordatorios de Seguridad

⚠️ **IMPORTANTE:**

- Nunca subas el archivo .env a git
- Usa contraseñas fuertes para MySQL
- Instala HTTPS con Let's Encrypt (certbot)
- Actualiza regularmente: `apt update && apt upgrade`
- Configura firewall para limitar acceso
- Haz backups regulares de bases de datos

---

## Resumen: Diferencias Clave entre Tipos

|  | HTML | PHP | Laravel |
|---|------|-----|---------|
| **DocumentRoot** | `/` | `/public` | `/public` ⭐ |
| **mod_rewrite** | NO | NO | **SÍ** ⭐ |
| **.htaccess** | NO | NO | SÍ |
| **Archivo .env** | NO | NO | SÍ |
| **Composer** | NO | NO | SÍ |
| **BD necesaria** | NO | Prob SÍ | SÍ |
| **Permisos storage** | NO | NO | SÍ |
| **Complejidad** | ⭐ | ⭐⭐ | ⭐⭐⭐ |

---

## El Error Más Común: DocumentRoot Incorrecto en Laravel

❌ **MAL:**
```apache
DocumentRoot /var/www/mi-laravel
```
Resultado: Apache busca `/var/www/mi-laravel/index.html` → NO EXISTE  
Error: 404 o lista de archivos visible (¡peligro!)

✅ **CORRECTO:**
```apache
DocumentRoot /var/www/mi-laravel/public
```
Resultado: Apache busca `/var/www/mi-laravel/public/index.php` → FUNCIONA  
Archivos sensibles están a salvo: `/var/www/mi-laravel/app` etc no están accesibles

---

## Preguntas Frecuentes

**P: ¿Cuántos VirtualHosts puedo tener?**  
R: Los que quieras. Cada dominio/subdominio = 1 VirtualHost.

**P: ¿Puedo tener HTML y Laravel en el mismo servidor?**  
R: SÍ. Son VirtualHosts separados. Uno apunta a `/sitio-html/` y otro a `/app-laravel/public/`

**P: ¿Necesito instalar MySQL en el servidor?**  
R: Solo si tu app está en el mismo servidor. Si usas BD externa, no.

**P: ¿Mi .env se verá si alguien accede a mi dominio?**  
R: NO. Está fuera del DocumentRoot. Está seguro.

**P: ¿Qué es AllowOverride All?**  
R: Permite que Laravel (vía .htaccess) reescriba URLs. Sin esto, las rutas no funcionan.

**P: ¿Qué es "Require all granted"?**  
R: Significa "permitir acceso a todos". Es lo normal.

**P: ¿Y si quiero bloquear una carpeta específica?**  
R: Añade:
```apache
<Directory /var/www/proyecto/app>
  Require all denied
</Directory>
```

**P: ¿Puedo cambiar permisos desde FTP?**  
R: Es más fácil por SSH: `sudo chmod`/`chown`

**P: ¿Cómo sé si Apache está corriendo?**  
R: `sudo systemctl status apache2`

**P: ¿Qué es www-data?**  
R: El usuario que ejecuta Apache. Necesita permisos de lectura/escritura en /var/www

---

## Ejemplos de VirtualHosts (Copia-Pega)

### Ejemplo 1: Página HTML Simple

```apache
<VirtualHost *:80>
  ServerName blog.com
  ServerAlias www.blog.com
  DocumentRoot /var/www/blog
  
  <Directory /var/www/blog>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/blog-error.log
  CustomLog ${APACHE_LOG_DIR}/blog-access.log combined
</VirtualHost>
```

### Ejemplo 2: Laravel sin HTTPS

```apache
<VirtualHost *:80>
  ServerName miapp.com
  ServerAlias www.miapp.com
  DocumentRoot /var/www/miapp/public
  
  <Directory /var/www/miapp/public>
    AllowOverride All
    Require all granted
    
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule ^ index.php [QSA,L]
    </IfModule>
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/miapp-error.log
  CustomLog ${APACHE_LOG_DIR}/miapp-access.log combined
</VirtualHost>
```

### Ejemplo 3: Laravel con HTTPS (Let's Encrypt)

```apache
<VirtualHost *:80>
  ServerName tienda.com
  ServerAlias www.tienda.com
  
  # Redirige TODO a HTTPS
  RewriteEngine On
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</VirtualHost>

<VirtualHost *:443>
  ServerName tienda.com
  ServerAlias www.tienda.com
  DocumentRoot /var/www/tienda/public
  
  SSLEngine on
  SSLCertificateFile /etc/letsencrypt/live/tienda.com/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/tienda.com/privkey.pem
  Include /etc/letsencrypt/options-ssl-apache.conf
  
  <Directory /var/www/tienda/public>
    AllowOverride All
    Require all granted
    
    <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule ^ index.php [QSA,L]
    </IfModule>
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/tienda-error.log
  CustomLog ${APACHE_LOG_DIR}/tienda-access.log combined
</VirtualHost>
```

Obtener certificado:
```bash
sudo apt install certbot python3-certbot-apache
sudo certbot certonly --apache -d tienda.com -d www.tienda.com
```

---

## Estructura Completa del Servidor (Ejemplo Final)

```
/var/www/
├── midominio.com/
│   ├── public/
│   │   ├── index.php
│   │   ├── css/
│   │   └── js/
│   ├── app/
│   ├── bootstrap/
│   │   └── cache/    (Apache escribe aquí)
│   ├── config/
│   ├── database/
│   │   └── migrations/
│   ├── routes/
│   ├── storage/      (Apache escribe aquí)
│   ├── .env          (confidencial, NO en git)
│   ├── composer.json
│   ├── artisan
│   └── .gitignore
│
/etc/apache2/
├── sites-available/
│   ├── 000-default.conf     (VirtualHost por defecto)
│   └── midominio.com.conf   (Tu VirtualHost)
└── sites-enabled/
    └── midominio.com.conf   (Enlace simbólico)
```

---

**Última actualización:** Marzo 2026  
**Autor:** Manual de Despliegue Web  
**Licencia:** Libre para usar y compartir
