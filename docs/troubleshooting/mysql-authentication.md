# Resolución de errores de autenticación MySQL

La excepción `Authentication to host '127.0.0.1' for user 'root' using method 'mysql_native_password' failed` indica que las credenciales que la aplicación utiliza para conectarse a MySQL no coinciden con las configuradas en el servidor. Para solucionarlo:

1. **Comprueba que el usuario exista en la base de datos.**
   ```sql
   SELECT user, host, plugin FROM mysql.user WHERE user = 'root';
   ```
   Verifica que el usuario `root` acepte conexiones desde `localhost` y que el plugin de autenticación coincida con el configurado en tu servidor (`mysql_native_password` o `caching_sha2_password`).

2. **Actualiza la contraseña del usuario en MySQL (si es necesario).**
   ```sql
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'admin1A';
   FLUSH PRIVILEGES;
   ```
   Sustituye `admin1A` por la contraseña que quieras usar si es distinta.

3. **Otorga los permisos requeridos.**
   ```sql
   GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost';
   FLUSH PRIVILEGES;
   ```
   Ajusta los privilegios según el nivel de acceso que necesite tu aplicación.

4. **Configura la aplicación para usar las credenciales correctas.**
   Modifica la cadena de conexión para que utilice el usuario y contraseña definidos (`root/admin1A` en este ejemplo). Si la cadena está codificada en la aplicación, actualiza la configuración y recompila. Si está en `OPF-Registros.exe.config`, agrega o ajusta la sección `connectionStrings`, por ejemplo:
   ```xml
   <connectionStrings>
     <add name="OficinaDb" connectionString="Server=127.0.0.1;Port=3306;Database=opf_registros;Uid=root;Pwd=admin1A;SslMode=None;" providerName="MySql.Data.MySqlClient" />
   </connectionStrings>
   ```

5. **Reinicia la aplicación y vuelve a intentar iniciar sesión.**

Si sigue apareciendo el error, comprueba los registros de MySQL para asegurarte de que no haya restricciones adicionales (por ejemplo, bloqueo por dirección IP) y confirma que el servidor esté escuchando en `127.0.0.1`.
