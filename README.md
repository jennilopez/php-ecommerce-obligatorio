# Simple eCommerce

Este repo aloja una aplicación a modo de DEMO para el obligatorio de la materia ** Implementación de Soluciones Cloud **. Es una aplicación desarrollada con fines educativos y no está pensada para ambientes productivos. 

El despliegue se debe hacer sobre la cloud de `Amazon Web Services` usando los servicios:

* Amazon EC2
* Amazon RDS
---

### Requisitos para el despliegue

* AMI Amazon Linux 2 
* MySQL 5.7.x
* PHP 5.4.x

### Setup de PHP 5.4

Se debe usar una AMI con Amazon Linux 2, puesto que se necesita instalar los repositorios de `EPEL` y `REMI` y estos no están soportados por `Amazon Linux 2023`.

Instalación de PHP 5.4

```bash
$ sudo amazon-linux-extras enable epel
$ sudo yum install epel-release
$ sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
$ sudo yum-config-manager --enable remi-php54
$ sudo yum install php php-cli php-common php-mbstring php-xml php-mysql php-fpm
```



### Setup de la aplicación

Instalación de Apache2 y Git

```bash
$ sudo yum install httpd git
$ sudo systemctl enable httpd
$ sudo systemctl start httpd
```

Instalación de la app

```bash
$ git clone https://github.com/ORT-FI-7417-SolucionesCloud/php-ecommerce-obligatorio.git
$ cp -r php-ecommerce-obligatorio/* /var/www/html/
```

Configuración de la base de datos.

Teniendo un servicio de base de datos desplegado, como por ejemplo, RDS con el Engine `MySQL 5.7.x` se debe configurar los parámetros de conexión en el `/var/www/html/config.php` 

```php
<?php
	ini_set('display_errors',1);
	error_reporting(-1);
	define('DB_HOST', 'db_host');
    define('DB_USER', 'db_user');
    define('DB_PASSWORD', 'db_password');
    define('DB_DATABASE', 'database_name');
?>% 
```


