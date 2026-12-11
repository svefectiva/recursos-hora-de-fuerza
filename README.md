# Recursos Hora de Fuerza

Sitio de consulta con guiones de llamada, mensajes, manejo de objeciones, guías de sesión y buenas prácticas para agendar citas. Es de **Sistemas de Venta Efectiva**.

- **68 recursos** organizados en tres enfoques: **asesoría completa** (30 a 45 min), **diagnóstico express** (15 min) y **ejercicio financiero en vivo** (30 a 40 min), más los recursos que sirven para todos.
- Cada asesor personaliza los guiones con su nombre, su despacho, el nombre del prospecto, quién lo refirió y su ciudad. Esos datos se guardan solo en su navegador.
- Todo está en un solo archivo: `index.html`.

## 1. Dónde está publicado

- Repositorio (público): https://github.com/svefectiva/recursos-hora-de-fuerza
- Sitio para compartir con los agentes: https://svefectiva.github.io/recursos-hora-de-fuerza/
- GitHub Pages publica la rama `main`, carpeta raíz.

**Primera publicación (una sola vez).** Abre en tu computadora el `index.html` de la carpeta `PROJECTS\CONSULTORIA COMERCIAL\recursos-hora-de-fuerza`, da clic en **Administrar**, pega tu token (paso 3), crea tu PIN y luego **Publicar → Publicar en GitHub**. Así quedan en línea el sitio y tu PIN de administrador.

## 2. Entrar como administrador

Al pie de la página está el enlace **Administrar**.

- **La primera vez** te pide tu token de GitHub (ver paso 3) para comprobar que eres el dueño del repositorio, y luego crear un PIN de 6 dígitos o más. Para que el PIN quede guardado, publica (paso 3).
- Después, ese PIN abre el modo administrador. Tras 5 intentos fallidos, la entrada se bloquea un minuto.

En modo administrador puedes:
- **Editar** o **Eliminar** cualquier recurso, desde los botones de la tarjeta abierta.
- Crear un recurso con **+ Nuevo recurso**: elige tipo, enfoque, título, etiquetas, orden y texto.
- Cambiar en **Ajustes** el nombre del sitio, el subtítulo, el contacto del pie, el logo, el despacho por omisión y el PIN.

Los cambios se guardan como **borrador** en tu navegador. Nadie más los ve hasta que publicas. Si cierras la página, el borrador sigue ahí.

## 3. Publicar los cambios

Da clic en **Publicar**. Hay dos opciones:

**Opción 1 · Directo en GitHub (recomendada).** Necesitas un token de GitHub, que se crea una sola vez:
1. En GitHub: foto de perfil → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Nombre: «Recursos Hora de Fuerza». Vencimiento: el que prefieras; al vencer, generas otro.
3. *Repository access*: **Only select repositories** → `recursos-hora-de-fuerza`.
4. *Permissions → Repository permissions → Contents*: **Read and write**.
5. Copia el token. En la ventana **Publicar** de la página, pégalo y marca «Recordar el token en este navegador».

El token se guarda solo en tu navegador. Nunca se escribe dentro del sitio publicado.

**Opción 2 · A mano.** Da clic en **Descargar index.html** y en GitHub reemplaza el archivo con **Add file → Upload files**.

En ambos casos, GitHub Pages muestra la nueva versión en uno o dos minutos. Si no la ves, recarga con Ctrl + F5.

## Sobre la seguridad

- Lo que ven los asesores es solo lectura: nadie puede cambiar el sitio publicado sin acceso a tu cuenta de GitHub.
- Solo quien tenga un token con permiso de escritura en el repositorio puede crear el PIN de administrador y publicar. El PIN abre las herramientas de edición en el navegador; lo que de verdad protege el contenido es tu cuenta de GitHub.
- Como el repositorio es público, el contenido de los guiones es visible para cualquiera que tenga la liga.

## Marcadores que se llenan solos

`[Nombre]`, `[Tu nombre]`, `[Empresa]`, `[Referidor]` y `[Región]`. Cualquier otro texto entre corchetes, como `[día]` u `[hora]`, se resalta en amarillo para que el asesor lo complete.
