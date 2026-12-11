<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Buscador de videojuegos" width="100%"/>
</a>

<br/>

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-6D28D9?style=for-the-badge&logo=javascript&logoColor=white)
![Fetch API](https://img.shields.io/badge/Fetch-async%2Fawait-6D28D9?style=for-the-badge)
![RAWG API](https://img.shields.io/badge/API-RAWG-6D28D9?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-6D28D9?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-6D28D9?style=for-the-badge&logo=css&logoColor=white)

**Busca juegos en la API de RAWG sin recargar la página.**<br/>
Por ID o nombre, por fechas de lanzamiento y por puntuación de Metacritic.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Página web en **JavaScript** que consulta la API REST de [RAWG](https://rawg.io/apidocs), una base de datos de videojuegos, y muestra los resultados de forma dinámica sin recargar la página. Busca por ID o nombre, por rango de fechas de lanzamiento y por puntuación de Metacritic, y controla los errores de la API y del usuario.

![Búsqueda de juegos por rango de fechas](docs/busqueda-fechas.webp)

<img src="docs/assets/flow.svg" alt="Formulario, petición a RAWG, validación y resultados" width="100%"/>

## El problema

Mostrar datos de un servicio externo en una página exige esperar respuestas asíncronas, transformar JSON en HTML y no romperse cuando algo falla: falta la API key, un campo está vacío, un ID no existe o un dato no viene en la respuesta. Este proyecto practica todo eso contra una API real.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **JavaScript (ES6+)** | `fetch` con `async`/`await`, `try`/`catch`, template literals y `map().join("")` para pintar resultados. |
| **API REST de RAWG** | Endpoints `/api/games/{id o slug}` y `/api/games` con los filtros `dates` y `metacritic`. |
| **HTML5 y CSS3** | Formulario con tres buscadores y una zona de resultados. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Por ID, por fechas, por Metacritic y con manejo de errores" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Buscar por ID o slug** (`consultarId`): trae un juego y muestra nombre, fecha de lanzamiento y descripción completa.
- **Buscar por rango de fechas** (`consultarFechaReleased`): usa el filtro `dates=inicio,fin` y lista los juegos lanzados en ese intervalo.
- **Filtrar por Metacritic exacto** (`consultarRating`): pasa el mismo valor como mínimo y máximo (`metacritic=85,85`) para obtener solo los juegos con esa nota.
- **Manejo de errores:**
  - aviso si falta la API key (en la búsqueda por fechas y por rating) o un campo obligatorio;
  - se comprueba `respuesta.ok` y si la respuesta trae contenido, así que un ID inexistente o una búsqueda vacía muestran un mensaje claro en rojo;
  - si un dato no viene (por ejemplo, la descripción en los listados), se muestra un texto alternativo con `||` en lugar de `undefined`.

</details>

## Evidencias

| Validación sin API key | Búsqueda por fechas |
| :---: | :---: |
| ![Mensaje de error por falta de API key](docs/validacion-api-key.webp) | ![Resultados de la búsqueda por fechas](docs/busqueda-fechas.webp) |

> La captura de resultados usa una respuesta simulada de la API (juegos reales de 2023 con sus fechas de lanzamiento) para no publicar una API key. La de validación es el comportamiento real sin clave.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant P as Página (script.js)
    participant R as API RAWG
    U->>P: Escribe API key + filtros y pulsa buscar
    P->>P: Valida campos obligatorios
    alt Falta un dato
        P-->>U: MostrarError("…")
    else Datos completos
        P->>R: fetch(/api/games?key=…&dates=… | metacritic=…)
        R-->>P: JSON
        alt respuesta.ok y con resultados
            P-->>U: Tarjetas con nombre, fecha y detalle
        else Error o sin resultados
            P-->>U: Mensaje de error en rojo
        end
    end
```

## Instalación y uso

1. Consigue una API key gratuita en [rawg.io/apidocs](https://rawg.io/apidocs).
2. Clona el repositorio y abre la página:

   ```bash
   git clone https://github.com/Eidan210/Control-De-Apis-JS.git
   cd Control-De-Apis-JS
   ```

   Abre `Consumo de apis/index.html` en el navegador (o con **Live Server**).
3. Pega tu API key en el primer campo y usa cualquiera de los tres buscadores. Ejemplos: ID `3498`, fechas `2023-01-01` a `2023-12-31`, rating `85`.

```text
Consumo de apis/
├── index.html   # Formulario con los tres buscadores
├── script.js    # Peticiones a RAWG, render y errores
└── styles.css
```

## Aprendizajes

- **Programación asíncrona legible** con `async`/`await` en lugar de cadenas de `.then()`.
- **Que una petición no lance error no significa que funcionó:** hay que revisar `respuesta.ok` y el contenido del JSON, no solo envolver el `fetch` en `try`/`catch`.
- **Leer la documentación de una API** para aprovechar sus filtros, como el rango `metacritic=85,85` para pedir una nota exacta.
- **Generar HTML desde datos** con template literals y `map()`, y proteger la interfaz de campos ausentes con valores por defecto.
- **Siguiente paso identificado:** unificar el render repetido en `MostrarResultados()`, que ya está empezada en el código.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
