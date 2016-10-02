Para poder correr correctamente el proyecto, se siguen estos pasos:  

1. En PgAdmin III cree la base de datos para el proyecto.  

2. Para conectar el proyecto con la base de datos:  
2.1 Ir al archivo localizado en /lib/config/db_connection.dart  
2.2 Cambiar las variables username, password y database de acuerdo al nombre de su usuario, contraseña y nombre de su base de datos creada en PgAdmin III.  

3. En PgAdmin III, seleccione la base de datos creada y abra el archivo "Tablas de la BD.sql" localizado en la carpeta Artefactos del proyecto.  

4. Corra el archivo para crear las tablas e insertar elementos del respectivo proyecto.  

5. Corra el proyecto en un IDE o bien desde terminal.  

6. Se tiene las siguientes direcciones que comienzan con localhost:9090  
**6.1 Para usuario:**  
6.1.1 /user/v1/user/{id}   
6.1.2 /user/v1/all  
**6.2 Para usuario que registra ventas:**  
6.2.1 /user_ventas/v1/user_ventas/{id}  
6.2.2 /user_ventas/v1/all  
**6.3 Para usuario que registra productos:**  
6.3.1 /user_product_register/v1/user_product_register/{id}  
6.3.2 /user_product_register/v1/user_product_register/account/{account}  
6.3.3 /user_product_register/v1/all  
**6.4 Para el usuario administrador:**  
6.4.1 /user_administrator/v1/user_administrator/{id}  
6.4.2 /user_administrator/v1/all  
**6.5 Para el proveedor:**  
6.5.1 /proveedor/v1/proveedor/{id}  
6.5.2 /proveedor/v1/proveedor/name/{name}  
6.5.3 /proveedor/v1/all  
