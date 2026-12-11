# 💰 Cotizador de Criptomonedas

Aplicación web desarrollada con **HTML5, CSS3 y JavaScript** que permite consultar cotizaciones de las principales criptomonedas utilizando la API de CryptoCompare.

El usuario puede seleccionar una criptomoneda y una moneda de referencia para obtener información sobre su precio, valor máximo y mínimo del día, variación de las últimas 24 horas y fecha de actualización.

Este proyecto forma parte de mi aprendizaje de JavaScript y está enfocado en reforzar la programación asíncrona mediante `async/await`, el manejo de promesas y el consumo de APIs externas.

## 🚀 Demo

🔗 [Ver aplicación en GitHub Pages](https://cchanamedev.github.io/cotizador-criptomonedas-js/)

> Las consultas requieren una clave válida de CryptoCompare.

## 📸 Vista previa

![Vista previa del Cotizador de Criptomonedas](./img/preview.png)

## ✨ Funcionalidades

- **Selección de moneda:** permite elegir entre dólar estadounidense (USD), peso mexicano (MXN), libra esterlina (GBP) y euro (EUR) y otras monedas.
- **Selección de criptomonedas:** obtiene dinámicamente las 10 principales criptomonedas según su capitalización de mercado.
- **Consulta de cotizaciones:** permite consultar el precio de una criptomoneda en la moneda seleccionada.
- **Información del mercado:** muestra el precio actual, el valor máximo y mínimo del día.
- **Variación de precio:** presenta el porcentaje de variación de las últimas 24 horas.
- **Última actualización:** muestra la fecha y hora de la última actualización proporcionada por la API.
- **Validación del formulario:** comprueba que ambos campos hayan sido seleccionados antes de realizar la consulta.
- **Indicador de carga:** muestra un spinner mientras se procesa la solicitud.
- **Manejo de errores:** utiliza `try...catch` para gestionar posibles errores durante las peticiones asíncronas.

## 🛠️ Tecnologías utilizadas

- **HTML5:** estructura de la aplicación.
- **CSS3:** estilos personalizados.
- **Skeleton CSS:** sistema ligero de diseño y cuadrícula.
- **Normalize.css:** normalización de estilos entre navegadores.
- **JavaScript (ES6+):** lógica de la aplicación y manipulación del DOM.
- **Fetch API:** realización de solicitudes HTTP.
- **CryptoCompare API:** servicio externo para obtener información del mercado de criptomonedas.

## 🧠 Conceptos de JavaScript aplicados

- Programación asíncrona con `async/await`.
- Creación y utilización de promesas.
- Manejo de errores mediante `try...catch`.
- Consumo de APIs con Fetch API.
- Procesamiento de respuestas JSON.
- Manipulación del DOM.
- Gestión de eventos con `addEventListener`.
- Desestructuración de objetos.
- Template literals.
- Métodos de objetos y arreglos.
- Creación dinámica de elementos HTML.
- Validación de formularios.
- Manipulación de clases CSS mediante `classList`.
- Temporizadores con `setTimeout()`.
- Construcción de URLs y parámetros de consulta con `URL` y `URLSearchParams`.

## 🌐 Integración con CryptoCompare API

La aplicación utiliza la [API de CryptoCompare](https://min-api.cryptocompare.com/documentation) para obtener información sobre las criptomonedas.

### Endpoints utilizados

| Endpoint | Funcionalidad |
|---|---|
| `/data/top/mktcapfull` | Obtiene las 10 principales criptomonedas según su capitalización de mercado. |
| `/data/pricemultifull` | Obtiene información detallada sobre la cotización de una criptomoneda. |

### Información obtenida

- Precio de la criptomoneda (`PRICE`).
- Precio máximo del día (`HIGHDAY`).
- Precio mínimo del día (`LOWDAY`).
- Variación porcentual de las últimas 24 horas (`CHANGEPCT24HOUR`).
- Última actualización (`LASTUPDATE`).

## ⚙️ Instalación y ejecución

### Requisitos

- Navegador web actualizado.
- Visual Studio Code (recomendado).
- Extensión Live Server (recomendada).
- API Key de CryptoCompare.

### 1. Clonar el repositorio

```bash
git clone https://github.com/cchanamedev/cotizador-criptomonedas-async-await.git
```

### 2. Acceder a la carpeta del proyecto

```bash
cd cotizador-criptomonedas-js
```

### 3. Configurar la API Key

Obtén una clave de acceso desde [CryptoCompare](https://www.cryptocompare.com/).

En el archivo `js/app.js`, configura tu clave:

```javascript
const API_KEY = 'TU_API_KEY';
```

### 4. Ejecutar la aplicación

Abre el archivo `index.html` directamente en tu navegador o utiliza la extensión Live Server de Visual Studio Code.

No se requiere instalar dependencias adicionales ni iniciar un servidor backend.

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

## 📌 Aprendizajes

Este proyecto me permitió reforzar mis conocimientos sobre programación asíncrona en JavaScript, especialmente mediante el uso de `async/await` para consumir APIs externas y obtener información de manera dinámica.

También practiqué la creación y utilización de promesas, el manejo de errores con `try...catch`, la construcción de URLs con parámetros de consulta y la manipulación del DOM para representar los resultados obtenidos.

## 👨‍💻 Autor

Proyecto desarrollado como parte de mi proceso de aprendizaje y formación en JavaScript y desarrollo web.

**Cristhian Chanamé**  
Estudiante de Ingeniería de Software.