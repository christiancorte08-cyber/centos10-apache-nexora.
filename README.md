# Instalación de Apache (`httpd`) y Configuración de Dominio `nexora.local` en CentOS Stream 10

Documentación del despliegue permanente del servidor web Apache mediante `dnf` y configuración de VirtualHost para el dominio ficticio **Nexora** (proyecto universitario).

---

## 1. Instalación y Activación Permanente de Apache

En CentOS Stream 10, el paquete de Apache se gestiona bajo el nombre `httpd` utilizando `dnf`.

```bash
# Instalar el servidor web Apache
sudo dnf install -y httpd

# Iniciar el servicio y habilitar su arranque automático al reiniciar
sudo systemctl enable --now httpd

# Verificar estado del servicio
systemctl status httpd --no-pager
-------------------------------------
# 2. Configuración del Firewall (firewalld)
Apertura permanente del puerto HTTP (80) para permitir peticiones web externas o desde el equipo anfitrión.

Bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
# 3. Estructura de Directorios y Página Web de Nexora
Creación de la ruta del proyecto y asignación de permisos al usuario apache.

Bash
sudo mkdir -p /var/www/nexora/html
sudo chown -R apache:apache /var/www/nexora
sudo chmod -R 755 /var/www/nexora
Creación del archivo index.html:

Bash
sudo tee /var/www/nexora/html/index.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Nexora - Proyecto Universitario</title>
</head>
<body>
    <h1>Bienvenido al servidor web de Nexora</h1>
    <p>Apache funcionando permanentemente en CentOS Stream 10.</p>
</body>
</html>
EOF
# 4. Configuración del VirtualHost (nexora.conf)
Definición del host virtual en /etc/httpd/conf.d/nexora.conf para responder al dominio nexora.local.

Bash
sudo tee /etc/httpd/conf.d/nexora.conf > /dev/null << 'EOF'
<VirtualHost *:80>
    ServerName nexora.local
    ServerAlias www.nexora.local
    DocumentRoot /var/www/nexora/html

    <Directory /var/www/nexora/html>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/httpd/nexora_error.log
    CustomLog /var/log/httpd/nexora_access.log combined
</VirtualHost>
EOF

# Validar sintaxis y reiniciar Apache
sudo apachectl configtest
sudo systemctl restart httpd
# 5. Resolución Local del Dominio (hosts)
En el servidor CentOS Stream 10 (/etc/hosts)
Bash
echo "127.0.0.1 nexora.local www.nexora.local" | sudo tee -a /etc/hosts
curl [http://nexora.local](http://nexora.local)
En el equipo cliente / anfitrión (Windows)
Abrir Bloc de notas como Administrador.

Abrir el archivo C:\Windows\System32\drivers\etc\hosts (seleccionando Todos los archivos).

Agregar al final la IP del servidor CentOS seguida del dominio:

Plaintext
192.168.1.50 nexora.local www.nexora.local
Guardar y verificar en el navegador ingresando a http://nexora.local.


---

### Paso 3: Previsualizar y guardar (Commit) los cambios

1. Haz clic en la pestaña **Preview** (en la parte superior izquierda del editor) para verificar que los títulos, divisores y bloques de código en negro se visualicen correctamente.
2. Haz clic en el botón verde **Commit changes...** en la esquina superior derecha.
3. En la ventana emergente:
   * En **Commit message**, escribe una descripción breve, por ejemplo: `Añadir documentación de Apache y dominio nexora.local`.
   * Asegúrate de que esté marcada la opción **Commit directly to the `main` branch**.
4. Haz clic en **Commit changes** para publicar la documentación. Tu repositorio quedará listo y formateado para compartir su URL.

<ElicitationsGroup message="Si quieres enriquecer tu repositorio de GitHub para la entrega del proyecto:">
  <Elicitation label="Incluir IP estática con nmcli en el README" query="Dame el bloque en Markdown para agregar también la configuración de IP estática con nmcli a este README de GitHub."/>
  <Elicitation label="Subir capturas de pantalla al README" query="¿Cómo subo capturas de pantalla de mi navegador cargando [http://nexora.local](http://nexora.local) directamente en la página de GitHub y las muestro en el README?"/>
  <Elicitation label="Añadir script automatizado al repositorio" query="¿Cómo creo un archivo instalar_nexora.sh directamente en el repositorio de GitHub con todo el proceso de Apache y nexora.local automatizado?"/>
</ElicitationsGroup>
