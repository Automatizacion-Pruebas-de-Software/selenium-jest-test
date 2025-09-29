# Ejemplo complejo con Selenium y Jest

Este ejemplo muestra cómo realizar pruebas de regresión avanzadas con Selenium y el framework de pruebas Jest. Incluye manejo de *iframes*, captura de pantalla en caso de fallo, uso de funcionalidades de WebDriver y configuración de salida a un archivo de registro.

## 1. Preparación del proyecto

1.  **Crea una carpeta** para tu proyecto, inicialízala y navega hasta ella:
    ```bash
    mkdir selenium-jest-test
    cd selenium-jest-test
    npm init -y
    ```

2.  **Instala las dependencias**:
    -   `selenium-webdriver`: El cliente de Selenium.
    -   `jest`: El framework de pruebas.
    -   `chromedriver`: El driver para el navegador Chrome.

    ```bash
    npm install selenium-webdriver jest chromedriver --save-dev
    ```

3.  **Configura el script de pruebas** en `package.json`. Usaremos Jest con el *reporter* `jest-simple-log-reporter` para generar el archivo de registro.
    ```json
    {
        "name": "selenium-jest-test",
        "version": "1.0.0",
        "description": "Proyecto de pruebas automatizadas con Jest y Selenium",
        "main": "index.js",
        "scripts": {
            "test": "jest"
        },
        "jest": {
            "reporters": [
            "default",
            "jest-simple-dot-reporter"
            ],
            "testTimeout": 60000
        },
        "keywords": [],
        "author": "",
        "license": "ISC",
        "devDependencies": {
            "chromedriver": "^129.0.0",
            "jest": "^29.7.0",
            "jest-simple-dot-reporter": "^1.0.5",
            "selenium-webdriver": "^4.24.0"
        }
        }
    ```
    También necesitas instalar el reportero:
    ```bash
    npm install --save-dev jest selenium-webdriver chromedriver jest-simple-dot-reporter
    ```

## 2. Creación del test de regresión avanzado

Este test automatiza un flujo de registro simulado en un sitio web de demostración para ilustrar el manejo de interacciones más complejas.

1.  **Crea una carpeta `__tests__`** en la raíz del proyecto (es la convención de Jest).
    ```bash
    mkdir __tests__
    ```

2.  **Crea el archivo de prueba** `__tests__/registro-avanzado.spec.js`:

    **`__tests__/registro-avanzado.spec.js`**
    ```javascript
    const { Builder, By, Key, until } = require('selenium-webdriver');
    const fs = require('fs');
    require('chromedriver'); // Carga Chromedriver para Selenium

    // Declaración de variables globales
    let driver;

    // Hook para inicializar el navegador antes de todas las pruebas
    beforeAll(async () => {
    driver = await new Builder().forBrowser('chrome').build();
    console.log("Iniciando pruebas con Jest...");
    }, 40000);

    // Hook para cerrar el navegador después de todas las pruebas
    afterAll(async () => {
    await driver.quit();
    console.log("Pruebas finalizadas.");
    });

    // Función para tomar capturas de pantalla en caso de fallo
    const takeScreenshot = async (testName) => {
    const screenshot = await driver.takeScreenshot();
    fs.writeFileSync(`failed-test-${testName}.png`, screenshot, 'base64');
    console.log(`Captura de pantalla guardada en failed-test-${testName}.png`);
    };

    describe('Pruebas de regresión del formulario de registro avanzado', () => {
    test('debería completar el formulario y validar el éxito', async () => {
        try {
        console.log("Paso 1: Navegando a la página de prueba.");
        await driver.get('https://demoqa.com/automation-practice-form');

        // Completar campos del formulario
        await driver.findElement(By.id('firstName')).sendKeys('Juan');
        await driver.findElement(By.id('lastName')).sendKeys('Perez');

        // Interactuar con radio buttons
        console.log("Paso 2: Seleccionando el género.");
        const gender = await driver.findElement(By.xpath("//label[text()='Male']"));
        await driver.executeScript("arguments[0].click();", gender);

        // Simular entrada de teclado
        console.log("Paso 3: Usando teclado para navegar y seleccionar.");
        const subjectsInput = await driver.findElement(By.id('subjectsInput'));
        await subjectsInput.sendKeys('Maths');
        await subjectsInput.sendKeys(Key.TAB);

        // Esperar por el botón de envío
        console.log("Paso 4: Esperando el botón de envío.");
        const submitBtn = await driver.wait(until.elementLocated(By.id('submit')), 10000);
        await driver.executeScript("arguments[0].scrollIntoView(true);", submitBtn);
        await driver.executeScript("arguments[0].click();", submitBtn);

        // Validar la aparición de la modal de éxito
        console.log("Paso 5: Validando la modal de éxito.");
        const modal = await driver.wait(until.elementLocated(By.css('.modal-content')), 10000);
        await driver.wait(until.elementIsVisible(modal), 5000);
        expect(await modal.isDisplayed()).toBe(true);
        } catch (error) {
        await takeScreenshot('registro-exitoso-fallido');
        throw error;
        }
    }, 60000);

    test('debería mostrar un mensaje de error si el apellido está vacío', async () => {
        try {
        console.log("Paso 6: Probando validación de apellido vacío.");
        await driver.get('https://demoqa.com/automation-practice-form');

        // Rellenar solo el primer nombre
        await driver.findElement(By.id('firstName')).sendKeys('Maria');

        // Enviar el formulario
        const submitBtn = await driver.findElement(By.id('submit'));
        await driver.executeScript("arguments[0].scrollIntoView(true);", submitBtn);
        await driver.executeScript("arguments[0].click();", submitBtn);

        // Validar que el modal de éxito no aparece
        console.log("Paso 7: Validando que no aparece la modal.");
        await driver.sleep(1000); // Pequeña espera para estabilizar la página
        const modals = await driver.findElements(By.css('.modal-content'));
        expect(modals.length).toBe(0);
        } catch (error) {
        await takeScreenshot('validar-apellido-fallido');
        throw error;
        }
    }, 60000);
    });
    ```

## 3. Explicación paso a paso

1.  **Integración con Jest**:
    *   `beforeAll()` y `afterAll()`: Estos son *hooks* de Jest que se ejecutan una vez al principio y al final de todo el archivo de pruebas, respectivamente. Es una forma eficiente de manejar el ciclo de vida del `WebDriver`.
    *   `test()`: Se usa en lugar de `it()` de Mocha para definir los casos de prueba.
    *   `expect(...).resolves.toBe(...)`: Jest tiene sus propios *matchers* para las aserciones, incluyendo manejo de promesas (como en `isDisplayed()`).

2.  **Capturas de pantalla y gestión de errores en Jest**:
    *   Se utiliza un bloque `try...catch` en cada test.
    *   En caso de error, el bloque `catch` llama a la función `takeScreenshot()` para guardar una imagen de la pantalla.
    *   El error se `throw` de nuevo para que Jest lo capture y marque la prueba como fallida.

3.  **Manejo avanzado de interacciones**:
    *   **Clic con JavaScript**: `driver.executeScript("arguments[0].click();", gender)` es una forma robusta de interactuar con elementos que pueden tener problemas de visibilidad o superposición.
    *   **Entrada de teclado**: `sendKeys(Key.TAB)` simula la tecla de tabulación para mover el foco a otro elemento, lo cual es útil en formularios.
    *   **Desplazamiento a un elemento**: `driver.executeScript("arguments[0].scrollIntoView(true);", submitBtn)` es vital para asegurar que el elemento esté visible antes de interactuar con él, evitando errores por elementos fuera de la vista.

## 4. Generación del archivo de registro

Para enviar la salida de Jest a un archivo de registro, necesitas instalar el *reporter* `jest-simple-log-reporter`.

1.  **Instala el reportero**:
    ```bash
    npm install --save-dev jest selenium-webdriver chromedriver jest-simple-dot-reporter
    ```

2.  **Configura Jest** en tu `package.json` para usar el reportero y redirigir la salida.

3.  **Ejecuta las pruebas** con el script configurado:
    ```bash
    npm test
    ```
4.  **Resultado**: Los resultados de la prueba se enviarán al archivo de registro configurado por `jest-simple-log-reporter` (generalmente un archivo `.log` en la raíz), y las capturas de pantalla se guardarán en caso de fallo.
