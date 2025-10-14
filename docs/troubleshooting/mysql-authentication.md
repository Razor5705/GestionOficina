# Resolución de errores de autenticación MySQL

Cuando aparece la excepción `Authentication to host '127.0.0.1' for user 'root' using method 'mysql_native_password' failed with message: Access denied for user 'root'@'localhost' (using password: YES)` significa que MySQL ha rechazado las credenciales que recibe desde la aplicación OPF-Registros. Sigue los pasos siguientes (en orden) hasta localizar la causa:

## 1. Verifica el estado real de la cuenta `root`

1. Inicia sesión en MySQL desde la línea de comandos (`mysql -u root -p`) o con MySQL Workbench.
2. Comprueba que exista la entrada correcta para la combinación usuario/host que usa la aplicación:
   ```sql
   SELECT user, host, plugin, account_locked FROM mysql.user WHERE user = 'root';
   ```
   * Debe haber una fila para `root@localhost` o `root@127.0.0.1`. Si solo existe `root@localhost`, crea una adicional para `127.0.0.1`:
     ```sql
     CREATE USER 'root'@'127.0.0.1' IDENTIFIED WITH mysql_native_password BY 'TU_CONTRASEÑA';
     GRANT ALL PRIVILEGES ON *.* TO 'root'@'127.0.0.1' WITH GRANT OPTION;
     FLUSH PRIVILEGES;
     ```
   * Si la columna `plugin` muestra `auth_socket`, MySQL permitirá el acceso únicamente al usuario del sistema operativo. Cambia el plugin:
     ```sql
     ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'TU_CONTRASEÑA';
     FLUSH PRIVILEGES;
     ```
   * Si `account_locked` vale `Y`, desbloquéalo:
     ```sql
     ALTER USER 'root'@'localhost' ACCOUNT UNLOCK;
     ```

## 2. Restablece la contraseña (si hay dudas)

Si la contraseña pudo haber cambiado o desconoces la actual, asigna una nueva desde MySQL:
```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'admin1A';
ALTER USER 'root'@'127.0.0.1' IDENTIFIED BY 'admin1A';
FLUSH PRIVILEGES;
```
Sustituye `admin1A` por la contraseña que decidas usar. Asegúrate de aplicarla a todas las filas `root@...` relevantes.

## 3. Comprueba los privilegios

Confirma que `root` tiene permisos sobre la base de datos que usa la aplicación:
```sql
SHOW GRANTS FOR 'root'@'localhost';
SHOW GRANTS FOR 'root'@'127.0.0.1';
```
Si falta el acceso, concédelo de nuevo (ajustando el ámbito según tus políticas):
```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON *.* TO 'root'@'127.0.0.1' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

## 4. Ajusta la cadena de conexión de OPF-Registros

La aplicación puede cargar la cadena de conexión desde `OPF-Registros.exe.config` (ubicado junto al ejecutable) o tenerla codificada en `DataUser.cs`. Comprueba ambos casos:

* **Si existe `OPF-Registros.exe.config`**, edítalo para que coincida exactamente con las credenciales y el plugin configurado.
  * El archivo que acompaña al instalador suele incluir únicamente la sección `<runtime>` (con redirecciones de ensamblados). En ese caso debes agregar una sección `<connectionStrings>` como hermana de `<runtime>` dentro del nodo raíz `<configuration>`:
  ```xml
  <connectionStrings>
    <add name="OficinaDb"
         connectionString="Server=127.0.0.1;Port=3306;Database=opf_registros;Uid=root;Pwd=admin1A;SslMode=None;AllowPublicKeyRetrieval=True;"
         providerName="MySql.Data.MySqlClient" />
  </connectionStrings>
  ```
  * `AllowPublicKeyRetrieval=True` es necesario si el plugin es `caching_sha2_password`.
  * Si el servidor espera `mysql_native_password`, puedes dejar ese parámetro pero no es obligatorio.
  * Asegúrate de no colocar `<connectionStrings>` dentro de `<runtime>`; debe situarse justo antes o después de esa sección, por ejemplo:
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
      <startup>
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.7.2" />
      </startup>
      <connectionStrings>
        <add name="OficinaDb"
             connectionString="Server=127.0.0.1;Port=3306;Database=opf_registros;Uid=root;Pwd=admin1A;SslMode=None;AllowPublicKeyRetrieval=True;"
             providerName="MySql.Data.MySqlClient" />
      </connectionStrings>
      <runtime>
        <!-- resto de tu sección runtime -->
      </runtime>
    </configuration>
    ```
* **Si la cadena está compilada en el código**, abre el proyecto de Visual Studio, localiza la clase `OPF.DataUser` (línea 43 en el stack trace) y actualiza el literal de conexión para que coincida con los valores correctos. Después recompila y reemplaza `OPF-Registros.exe`.

Tras modificar el archivo de configuración o recompilar la aplicación, reiníciala para que la nueva cadena de conexión se cargue.

## 5. Reinicia MySQL y revisa los registros

1. Reinicia el servicio MySQL para aplicar cambios de configuración del lado del servidor.
2. Vuelve a intentar el inicio de sesión desde la aplicación.
3. Si el error persiste, consulta el registro de errores de MySQL (`%PROGRAMDATA%/MySQL/MySQL Server*/Data/*.err` o `/var/log/mysql/error.log`) para detectar bloqueos por IP, expiración de contraseña u otros mensajes que precisen acciones adicionales.

## 6. Crea un usuario dedicado (recomendado)

Como medida final (y más segura), crea un usuario independiente para la aplicación, prueba con él y actualiza la cadena de conexión:
```sql
CREATE USER 'opf_app'@'127.0.0.1' IDENTIFIED BY 'ContraseñaSegura123!';
GRANT ALL PRIVILEGES ON opf_registros.* TO 'opf_app'@'127.0.0.1';
FLUSH PRIVILEGES;
```
Esto te permitirá aislar problemas de autenticación sin afectar a la cuenta administrativa `root`.
