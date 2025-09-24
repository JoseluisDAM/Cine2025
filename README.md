#Proyecto Docker: Servidor Nginx

¡Bienvenido a este repositorio! Aquí encontrarás una práctica sencilla y didáctica donde desplegamos una página web llamada Cine usando Docker y Nginx. En lugar del típico index.html por defecto, configuramos Nginx para que al abrir localhost en tu navegador, se muestre directamente nuestra página personalizada.

📚 Descripción

Este proyecto tiene como objetivo aprender a:

Crear una imagen Docker que ejecute Nginx.

Configurar Nginx para servir una página web personalizada.

Sustituir el contenido por defecto de Nginx por nuestra página llamada Cine.

Lanzar el contenedor y acceder a la página desde localhost.

🚀 ¿Cómo usarlo?
Prerrequisitos

Tener instalado Docker

Conocimientos básicos de Docker y Nginx (opcional)

Pasos para ejecutar el proyecto

Clona este repositorio:

git clone https://github.com/tuusuario/tu-repositorio.git
cd tu-repositorio


Construye la imagen Docker:

docker build -t cine-nginx .


Ejecuta el contenedor:

docker run -d -p 80:80 --name cine-container cine-nginx


Abre tu navegador y ve a:

http://localhost


¡Deberías ver la página Cine en lugar del típico índice de Nginx!

🗂 Estructura del repositorio
.
├── Dockerfile           # Archivo para construir la imagen Docker
├── default.conf         # Configuración personalizada de Nginx para servir "Cine"
├── cine/                # Carpeta con archivos de la página Cine (HTML, CSS, JS)
│   ├── index.html
│   └── styles.css
└── README.md            # Este archivo

🔧 Tecnologías usadas

Docker

Nginx

HTML, CSS (para la página web Cine)

📢 Notas

Asegúrate de que el puerto 80 esté libre en tu máquina.

Para detener el contenedor, ejecuta:

docker stop cine-container
docker rm cine-container
