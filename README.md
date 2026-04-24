# Pruebas Automatizadas (Selenium & Cypress)

Este proyecto contiene las pruebas automatizadas para el flujo de compras de [SauceDemo](https://www.saucedemo.com) implementadas en dos tecnologías distintas: Java (con Selenium WebDriver) y JavaScript (con Cypress).

A continuación se detallan las extensiones y dependencias necesarias para ejecutar el proyecto correctamente en Visual Studio Code.

---

## 1. Selenium (Java)

**Carpeta del proyecto:** `Selenium/TestSelenium`

### Extensiones a instalar en Visual Studio Code:
- **Extension Pack for Java**: Búscala en la tienda de extensiones de VS Code (creada por Microsoft). Esta extensión incluye soporte para Maven, compilación de Java y ejecución con un solo clic.

### Dependencias / Librerías (Instalación automática):
- El proyecto utiliza **Maven** como gestor de dependencias (ver archivo `pom.xml`).
- Visual Studio Code leerá automáticamente el archivo `pom.xml` y descargará la librería **Selenium WebDriver (versión 4.16.1)**.
- **Nota:** No es necesario descargar ChromeDriver manualmente, ya que Selenium 4.x trae consigo Selenium Manager, que administra el driver automáticamente.

### ¿Cómo ejecutarlo?
1. Abre la carpeta `TestSelenium` en VS Code (es importante abrir esta carpeta directamente para que se active Maven).
2. Abre el archivo en `src/main/java/org/mario/ecoapi/SauceDemoTest.java`.
3. Haz clic en el botón de **"Run"** o **"Play"** que aparece justo arriba de la línea `public static void main...` en el código fuente.

---

## 2. Cypress (JavaScript)

**Carpeta del proyecto:** `Cypress/TestCypress`

### Extensiones (Opcionales, pero recomendadas) en Visual Studio Code:
- **Cypress Snippets**: Para tener autocompletado del código de Cypress (`cy.get`, etc.).

### Librerías y Herramientas a instalar:
- **Node.js**: Debes tener Node.js instalado en tu computadora (lo puedes descargar desde [nodejs.org](https://nodejs.org/)).
- **Cypress**: Es la librería principal de pruebas. Se instala usando npm (el gestor de paquetes de Node.js).

### ¿Cómo instalar y ejecutarlo?
1. Abre la terminal en Visual Studio Code (`Ctrl + ñ` o `Terminal -> New Terminal`).
2. Navega hasta la carpeta del proyecto de Cypress:
   ```bash
   cd Cypress/TestCypress
   ```
3. Instala las dependencias y Cypress ejecutando:
   ```bash
   npm install
   ```
   *Si tienes problemas o Cypress no se instaló completamente, puedes forzar la instalación con:*
   ```bash
   npx cypress install
   ```
4. Para ejecutar las pruebas en consola (sin abrir el navegador) usa:
   ```bash
   npx cypress run
   ```
5. Para abrir la interfaz gráfica de Cypress y ver cómo se ejecuta paso a paso en el navegador, usa:
   ```bash
   npx cypress open
   ```
   *(Ahí seleccionarás "E2E Testing", tu navegador de preferencia, y darás clic a `prueba_sauce.cy.js`)*.
