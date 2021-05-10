# Pros y Contras de Cypress

Al inicio del desarrollo de las actividades de esta semana, se escogió Cypress como segunda herramienta para la creación y ejecución de las pruebas E2E. Sin embargo, a medida que se avanzaba en el desarrollo de las tareas, se encontraron diferentes problemas asociados a Cypress, entre los que se puede resaltar la generación de errores en la instalación de la herramienta y ejecución de las pruebas generadas. La mayor problemática asociada al uso de Cypress para el desarrollo de este tipo de pruebas fue encontrada al intentar realizar acciones sobre la aplicación cliente de Ghost como registro de un nuevo usuario o creación de un Post, puesto que al ejecutar alguna de estas acciones, se generaba una redirección que Cypress no podía manejar, por lo que se detenía la ejecución de las pruebas y se mostraba el siguiente error en la pantalla:

![image](https://user-images.githubusercontent.com/53870195/117580619-68980480-b0be-11eb-93e7-277ba3d4523e.png)

Debido a estos inconvenientes, el uso de Cypress para para el desarrollo de las actividades de esta semana fue descartado, y se consideró Puppeteer como segunda herramienta a utilizar.

# Pros y Contras de Puppeteer

Siguiendo el modelo de la industra de pruebas, se hace el uso del framework [Jest](https://jestjs.io/), que nos permite agregar métodos descriptivos y la pre y post configuración de la prueba. La documentación de Jest muestra que es posible integrarlo con [Puppeteer](https://jestjs.io/docs/puppeteer). 

La combinación de estos dos frameworks de trabajo realmente disminuyó en gran medida los errores inesperados que se evidenciaron con Cypress.

Las dificultades que se presentaron fueron al momento de seleccionar elementos de la página que no contienen un id. Para esto Puppeteer provee con métodos para aplicar XPath pero aún así complejos de depurar para conocer si se está haciendo el proceso correctamente. En cada iteración para conocer si el método o la forma era correcta, era correr toda la prueba nuevamente.

Sin ahondar mucho en el framework de Puppeteer, con los métodos más comunes de este se pudo crear los escenarios de pruebas necesarios para su correcta ejecución.