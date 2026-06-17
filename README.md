# 💯 100 x Dijeron - Juego Interactivo en Tiempo Real 🎮

<img width="500" height="500" alt="Logo" src="https://github.com/user-attachments/assets/c9a215ce-dec4-4cd5-8c88-ac68e47cd411" />

¡Hola! 👋 Bienvenido al repositorio de este proyecto. 

Este es un sistema web completo inspirado en el famoso programa de televisión "100 Mexicanos Dijeron" (Family Feud). Fue diseñado para ser utilizado en eventos en vivo (como posadas, fiestas o dinámicas escolares), permitiendo una experiencia interactiva en tiempo real.

## ✨ Características Principales

* 👑 **Panel de Administrador (Host):** Control total del juego. Carga de preguntas, asignación de puntos, botones de "Strike" (X) y control de rondas.
* 📺 **Vista de TV (Espectador):** Una pantalla diseñada para proyectarse, con animaciones fluidas, marcador actualizado en vivo y revelación de respuestas.
* 📱 **Pulsadores Móviles (Buzzers):** Los jugadores pueden escanear un código o entrar a la red local desde sus teléfonos para presionar el botón y ver quién fue el más rápido.
* 🔊 **Sistema de Audio:** Efectos de sonido integrados sincronizados con la acción (Aciertos, Errores, Fin de Ronda, Ganador).
* ⚡ **Tiempo Real:** Comunicación instantánea entre el Host, la TV y los Celulares gracias a WebSockets.

## 🛠️ Tecnologías Utilizadas

Este proyecto es Full-Stack y utiliza herramientas modernas:
* **Backend:** Laravel (PHP)
* **Frontend:** Vue.js 3
* **WebSockets:** Laravel Reverb + Laravel Echo
* **Estilos:** CSS3 nativo con Flexbox/Grid y animaciones.
* **Empaquetador:** Vite

## 🚀 Cómo instalar y correr este proyecto

Si quieres clonar este proyecto y usarlo en tu propia computadora, sigue estos pasos:

### 1. Requisitos previos
Necesitas tener instalado en tu computadora:
* [PHP](https://www.php.net/) (v8.2 o superior)
* [Composer](https://getcomposer.org/)
* [Node.js y npm](https://nodejs.org/)

### 2. Instalación
Abre tu terminal y ejecuta los siguientes comandos:

```bash
# Clona el repositorio
git clone [https://github.com/TU-USUARIO/TU-REPOSITORIO.git](https://github.com/TU-USUARIO/TU-REPOSITORIO.git)

# Entra a la carpeta del proyecto
cd nombre-del-proyecto

# Instala las dependencias de PHP y Node
composer install
npm install

# Copia el archivo de configuración
cp .env.example .env

# Genera la llave de la aplicación
php artisan key:generate

# Crea la base de datos (SQLite por defecto)
php artisan migrate

3. ¡A jugar! (Las 3 Terminales Sagradas)
Para que la magia del tiempo real funcione en tu red local, necesitas abrir 3 terminales distintas en tu proyecto y correr un comando en cada una:

Terminal 1 (Servidor PHP):
php artisan serve

Terminal 2 (Servidor Frontend / Vite):
npm run dev

Abre tu navegador en http://localhost:8000 y ¡listo!

🌐 Notas sobre Juego en Red Local (Smartphones)
Si quieres que otras personas se conecten con sus celulares, asegúrate de conectarlos a la misma red Wi-Fi y cambiar los comandos de inicio por tu Dirección IP (ejemplo: 192.168.1.100):

php artisan serve --host 192.168.1.100

npm run dev -- --host

php artisan reverb:start --host 0.0.0.0
(Recuerda actualizar tu archivo .env y vite.config.js con la IP correspondiente).

👨‍💻 Desarrollado por
Jeremy Osorio Ramos
Estudiante de Ingeniería en Computación.
