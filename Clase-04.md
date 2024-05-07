## CLASE 04 - APRENDIENDO COUCHDB
Nombre: Carolina ALvarado

Fecha: 06/05/2024

### ¿Cómo instalar couchdb?
Para hacer uso correcto de couchdb primer es esencial instalarlo, para eso existen dos formas. Una de ellas es instalando en el sistema operativo, y la otra opción es instalarlo con docker.

#### INSTALACIÓN SO
Siempre antes de instalar cualquier cosa debemos hacer uso de **sudo apt update.**
Ahora para poder instalar debemos hacer uso de comandos: 

**sudo apt install -y curl apt-transport-https gnupg**

**curl https://couchdb.apache.org/repo/keys.asc | gpg --dearmor | sudo tee /usr/share/keyrings/couchdb-archive-keyring.gpg >/dev/null 2>&1**

**echo "deb [signed-by=/usr/share/keyrings/couchdb-archive-keyring.gpg] https://apache.jfrog.io/artifactory/couchdb-deb/ jammy main" | sudo tee /etc/apt/sources.list.d/couchdb.list >/dev/null**

*la sentencia -y es para que las preguntas se acepten sin problema cada que el sistema lo pida*



