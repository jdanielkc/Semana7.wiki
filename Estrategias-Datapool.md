# Estrategias de generación de datos utilizadas en el proyecto implementado
Como parte de los requerimientos de la entrega de la semana 7. Se implementaron tres tipos diferentes de estrategias de generación de pool de datos. Siguiendo las recomendaciones dadas en clases y en Slack. Las tres estrategias de generación de datos requeridas son:

* Pool de datos a priori
* Pool datos pseudo-aletorio dinámico
* Pool de datos aleatorio

# Pool de datos a priori

Para el caso del pool de datos a priori, se hizo uso de una de las características de Cypress que permite el uso de datos almacenados en JSON en la carpeta `fixtures` en el caso de cypress y en la carpeta `features/data` en el caso de kraken. Por lo que se definió un pool de datos a priori para cada uno de los test de funcionalidades a probar, como podemos evidenciar en las imagenes dadas a continuación:

<p align="center">
<img width="332" alt="image" src="https://github.com/user-attachments/assets/bfbd1952-f1e7-4f5a-9bf8-9aa1174d8d15"><br><br>
<img width="295" alt="image" src="https://github.com/user-attachments/assets/e44a82aa-9e51-4acb-878d-09b21ac6442d">
</p>

Esta data fue generada en la API web [Mockaroo](https://www.mockaroo.com/)

# Pool datos pseudo-aleatorios dinámicos

Para el caso del pool de datos pseudo aleatorios se siguieron las recomendaciones y se realizó la implementación de una API en [Mockaroo](https://www.mockaroo.com/) con un esquema predefinido que se ajustaba a los requerimientos de las pruebas implementadas en la herramienta. la configuración de esta API generada se observa a continuación:

<p align="center">
<img width="1123" alt="image" src="https://github.com/user-attachments/assets/95879eaf-4776-49ac-8277-f77733276e28">
</p>

La anterior API puede ser consumida en la siguiente URL: [url API](https://[my.api.mockaroo.com/pseudo_aleatorio.json?key=5c1e2be0](https://my.api.mockaroo.com/pseudo_aleatorio.json?key=5c1e2be0))

# Pool de datos aleatorios

Para el cao del pool de datos aleatorios, se realizó la implementación de _faker_ haciendo uso de las funciones de generación de datos dadas por la librería, algunas de las usadas en el proyecto fueron:

* faker.lorem.word()
* faker.person.fullName()
* faker.commerce.productName()
* faker.commerce.productDescription()
* faker.internet.password()
* ... etc.

La implementación de esta librería se realizó siguiendo las recomendaciones dadas haciendo uso de la siguiente estructura en el caso de cypress:

```
import { faker } from '@faker-js/faker';
...
it("Exxxx - Create Something Ramdom", function () {
    ...
    const tierName = faker.commerce.productName();
    const tierDescription = faker.commerce.productDescription();
    ...
  })
```

En el caso de Kraken se implementó de dos maneras:

* Directamente en el archivo de steps como por ejemplo:
```
const { faker } = require("@faker-js/faker");
...
When("I enter title page with random info over_max_title", async function () {
  let element = await this.driver.$(".gh-editor-title");
  let isVisible = await element.isDisplayed();
  if (isVisible) {
    let randomTitle = faker.lorem.sentence(300);
    await element.setValue(randomTitle);
  }
});
...
```

* Mediante un archivo `data-generator.js`:
```
const { faker } = require("@faker-js/faker");
...
class DataGenerator {
  static generatePost() {
    return {
      title: faker.lorem.sentence(),
      content: faker.lorem.paragraphs(3),
      excerpt: faker.lorem.paragraph(),
      tags: faker.lorem.words(3).split(" "),
    };
  }
...
}
module.exports = DataGenerator;
```

Garantizando así un pool de datos aleatorios.
