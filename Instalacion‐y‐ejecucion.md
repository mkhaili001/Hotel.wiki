# 🚀 Instalación y ejecución

## 1. Clonar el repositorio

```bash
git clone https://github.com/tuusuario/hotel-nova.git
```

2. Crear la base de datos

* Ejecuta el script hotel_nova.sql en tu servidor MySQL.

3. Configurar JDBC en los Servlets

* String jdbcURL = "jdbc:mysql://localhost:8800/hotel";
* String usuario = "root";
* String pass = "****";

4. Desplegar en Tomcat

* Importa el proyecto en Eclipse como Dynamic Web Project
* Añade el proyecto al servidor Tomcat
* Accede a: http://localhost:8080/HotelNova/



