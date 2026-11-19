# ₿ Cotizador de Criptomonedas

Aplicación web desarrollada con **HTML5, CSS3 y JavaScript** que permite consultar cotizaciones de las principales criptomonedas utilizando la API de CryptoCompare.

El usuario puede seleccionar una moneda tradicional y una criptomoneda para obtener información sobre su precio, variación y comportamiento durante las últimas 24 horas.

Este proyecto forma parte de mi aprendizaje de JavaScript y está enfocado en la práctica del consumo de APIs externas, programación asíncrona y manipulación dinámica del DOM.

## 🚀 Demo

🔗 [Ver aplicación en GitHub Pages](https://cristhianychr.github.io/cotizador-criptomonedas-js/)

> Las consultas requieren una clave válida de CryptoCompare.

## 📸 Vista previa

![Vista previa del Cotizador de Criptomonedas](./img/preview.png)

## ✨ Funcionalidades

- **Seleccionar moneda:** permite elegir entre dólares estadounidenses (USD), soles peruanos (PEN), pesos mexicanos (MXN), pesos argentinos (ARG), libras esterlinas (GBP) y euros (EUR).
- **Consultar criptomonedas:** obtiene las 10 principales criptomonedas según su capitalización de mercado.
- **Seleccionar criptomoneda:** permite elegir la criptomoneda que se desea cotizar.
- **Consultar cotizaciones:** obtiene el precio de la criptomoneda en la moneda seleccionada.
- **Visualizar precio actual:** muestra el valor de la criptomoneda.
- **Consultar precio máximo y mínimo:** presenta los valores más altos y bajos registrados durante el día.
- **Consultar variación porcentual:** muestra el cambio porcentual de las últimas 24 horas.
- **Mostrar última actualización:** presenta la información de actualización proporcionada por la API.
- **Validar formulario:** verifica que ambos campos hayan sido seleccionados antes de realizar la consulta.
- **Indicador de carga:** muestra un spinner mientras se obtiene la información.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de la aplicación y formulario de cotización.
- **CSS3:** estilos personalizados y animaciones.
- **Normalize.css:** normalización de estilos entre navegadores.
- **Skeleton CSS:** framework ligero para la estructura y el diseño responsive.
- **JavaScript (ES6+):** lógica de la aplicación y manipulación del DOM.
- **Fetch API:** comunicación con servicios externos.
- **CryptoCompare API:** obtención de información y cotizaciones de criptomonedas.
- **Git y GitHub:** control de versiones y publicación del proyecto.

## 🧠 Conceptos de JavaScript aplicados

- Manipulación del DOM con `querySelector`, `createElement` y `appendChild`.
- Gestión de eventos con `addEventListener`.
- Prevención del comportamiento predeterminado con `preventDefault()`.
- Consumo de APIs mediante `fetch()`.
- Programación asíncrona con promesas y encadenamiento de `.then()`.
- Creación de promesas mediante `new Promise()`.
- Procesamiento de respuestas JSON.
- Desestructuración de objetos.
- Funciones flecha.
- Template literals.
- Métodos de objetos y acceso dinámico a propiedades.
- Construcción de URLs mediante `URL` y `URLSearchParams`.
- Validación de formularios.
- Creación dinámica de elementos HTML.
- Manipulación de clases CSS con `classList`.
- Temporizadores con `setTimeout()`.

## 🌐 API utilizada

El proyecto utiliza **CryptoCompare API**, un servicio que proporciona información sobre precios y datos del mercado de criptomonedas.

Se utilizan los siguientes endpoints:

| Endpoint | Funcionalidad |
|---|---|
| `/data/top/mktcapfull` | Obtiene las 10 principales criptomonedas según capitalización de mercado. |
| `/data/pricemultifull` | Obtiene información detallada de cotización para las criptomonedas y monedas seleccionadas. |

### Información consultada

- Precio actual.
- Precio máximo del día.
- Precio mínimo del día.
- Variación porcentual de las últimas 24 horas.
- Fecha y hora de última actualización proporcionada por la API.

## 📂 Estructura del proyecto

```text
cotizador-criptomonedas-js/
├── css/
│   ├── app.css
│   ├── normalize.css
│   └── skeleton.css
├── img/
│   ├── cryptomonedas.png
│   └── preview.png
├── js/
│   └── app.js
├── index.html
├── .gitignore
└── README.md
```

## ⚙️ Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/cristhianychr/cotizador-criptomonedas-js.git
   ```

2. Accede a la carpeta:

   ```bash
   cd cotizador-criptomonedas-js
   ```

3. Configura una clave válida de CryptoCompare en `js/app.js`:

   ```javascript
   const API_KEY = 'YOUR_API_KEY';
   ```

4. Abre `index.html` en tu navegador.

No es necesario instalar dependencias adicionales ni configurar un servidor backend.

## 📌 Aprendizajes

Este proyecto me permitió practicar el consumo de APIs financieras y comprender cómo obtener y procesar información de cotizaciones mediante solicitudes HTTP.

También reforcé el manejo de promesas, la construcción dinámica de URLs, la validación de formularios y la manipulación del DOM para presentar información actualizada.

## 👨‍💻 Autor

Proyecto desarrollado como parte de mi formación práctica en JavaScript y desarrollo web.

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.