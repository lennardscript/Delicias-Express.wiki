# Recomendaciones de instalación

Antes de levantar el proyecto, asegúrese que tenga instalado los siguientes programas para así proseguir el levantamiento del proyecto, lo primero es tener [Git](https://git-scm.com/) y lo segundo [Node.js](https://nodejs.org/en), en Node.js debe tener la versión actual, la versión TLS. Una vez que se instala Node.js también se instala automáticamente NPM.

# Levantar el proyecto

Una vez instalado los programas necesarios, puede abrir su terminal de preferencia (cmd, PowerShell, etc), una vez abierto su terminal, pueda moverse su directorio (con cd <nombre_directorio>) que prefiera en descargar el proyecto y ejecute el siguiente comando:

```
# Comando que clona el repositorio del proyecto

git clone https://github.com/lennardscript/Delicias-Express.git
```

Una vez ejecutado el comando de Git, si en que su equipo tiene instalado [Visual Studio Code](https://code.visualstudio.com) puede abrirlo con Visual Studio Code el directorio principal del proyecto.

# Instalar dependencias

Dentro de Visual Studio Code, pueda abrir la consola integrada de Visual Studio Code y ejecute el siguiente comando de NPM:

```
# Comando de NPM

npm install
```

Puede esperar que se instale las dependencias. Al finalizar puede levantar el proyecto ejecutando otro comando de Git:

```
# Levantar el proyecto

npm run dev
```

Una vez ejecutado el comando, en su consola le va aparecer la ruta en que lo esta levantando que es [http://localhost:3000](http://localhost:3000), puede presionar la ruta que aparece en su terminal con CTRL + clic izquierdo, automáticamente se le va abrir su navegador y le mostrara la vista de Iniciar Sesión.

