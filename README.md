# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.

# SZ

## Control de versiones con Git

Git será utilizado como sistema de control de versiones del proyecto. Permitirá registrar cambios en el código, mantener un historial de modificaciones y trabajar simultáneamente sin sobrescribir el trabajo de otros integrantes.

El código del proyecto será almacenado en GitHub. Todos los integrantes deberán trabajar conectados al mismo repositorio oficial del proyecto.

## Estrategia de ramas

La estructura inicial de ramas será la siguiente:

* **main**: versión estable del proyecto. Esta rama no se modifica directamente, solo se actualiza cuando el avance ya fue verificado.
* **develop**: rama principal de desarrollo, donde se integrarán los cambios antes de pasar a `main`.
* **NombreIntegrante**: rama individual para que cada integrante trabaje sus funcionalidades.

Ejemplos de ramas por integrante:

* `saulram`
* `luisram`
* `oswaram`

## Forma de trabajo con ramas

Cada integrante deberá crear una rama propia antes de comenzar una tarea.

Ningún desarrollador trabajará directamente sobre la rama `main`.

El flujo de trabajo será:

1. Actualizar la rama `develop`.
2. Crear una nueva rama de trabajo.
3. Desarrollar la funcionalidad correspondiente.
4. Subir los cambios al repositorio.
5. Crear un Pull Request.
6. Revisar el código.
7. Integrar los cambios a `develop`.

## Convención de commits

Los commits deberán ser claros y descriptivos.

Formato recomendado:

```bash
tipo: descripción corta
```

Ejemplos:

```bash
feat: crear pantalla de obras
fix: corregir error en formulario
style: mejorar diseño del navbar
docs: actualizar documentación
```

## Tipos de commits

* **feat**: nueva funcionalidad.
* **fix**: corrección de errores.
* **style**: cambios visuales o de formato.
* **refactor**: mejora de código sin cambiar su funcionamiento.
* **docs**: documentación.
* **test**: pruebas.
* **update**: actualización de algun archivo 

## Arquitectura del código

### Objetivo

El proyecto será desarrollado utilizando una arquitectura modular basada en componentes, con el objetivo de mantener una estructura organizada, reutilizable y escalable.

Cada módulo representará una funcionalidad específica del sistema y será independiente de los demás.

## Arquitectura modular

La arquitectura modular consiste en dividir el sistema en módulos separados según su funcionalidad.

Cada módulo podrá incluir:

* Pantallas.
* Componentes.
* Servicios.
* Lógica.
* Modelos.
* Navegación propia.
