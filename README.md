# Taller 1 - API con FastAPI y MongoDB

API REST para gestionar aprendices (CRUD), desarrollada con FastAPI y MongoDB.

## Enlace de despliegue

- **API (Render):** https://t1-fastapi-3quc.onrender.com
- **Documentación Swagger:** https://t1-fastapi-3quc.onrender.com/docs

> Nota: al usar el plan gratuito de Render, el servicio puede tardar unos segundos en responder la primera vez.

## Tecnologías

- **Lenguaje:** Python
- **Framework:** FastAPI
- **Base de datos:** MongoDB (PyMongo)
- **Validación de datos:** Pydantic
- **Servidor:** Uvicorn

## Estructura del proyecto

`	ext
.
├── src/
│   ├── main.py                 # Punto de entrada de la API
│   ├── models/
│   │   ├── database.py         # Conexión a MongoDB
│   │   └── model.py            # Modelos Pydantic
│   ├── templates/
│   │   └── controllers.py      # Lógica CRUD
│   └── views/
│       └── view.py             # Cliente CLI para consumir la API
├── .env.example                # Ejemplo de variables de entorno
├── .gitignore
├── requirements.txt
└── README.md
`

## Requisitos previos

- Python 3.10+
- MongoDB local o una cuenta en MongoDB Atlas

## Instalación y ejecución local

1. Clonar el repositorio:

   `ash
   git clone https://github.com/AlejoMgz/t1_fastAPI.git
   cd t1_fastAPI
   `

2. Crear y activar un entorno virtual:

   `ash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux/Mac
   source .venv/bin/activate
   `

3. Instalar dependencias:

   `ash
   pip install -r requirements.txt
   `

4. Configurar variables de entorno:

   `ash
   # Windows (PowerShell)
   Copy-Item .env.example .env
   # Linux/Mac
   cp .env.example .env
   `

   Edita .env y define tu cadena de conexión:

   `env
   MONGO_URI=mongodb://localhost:27017
   `

5. Ejecutar la API:

   `ash
   uvicorn src.main:app --reload
   `

6. Abrir la documentación interactiva:

   - http://127.0.0.1:8000/docs

## Endpoints principales

| Método | Endpoint         | Descripción                     |
|--------|------------------|---------------------------------|
| GET    | /              | Mensaje de bienvenida           |
| POST   | /trainee/      | Registrar un aprendiz            |
| GET    | /trainees/     | Listar todos los aprendices     |
| GET    | /trainee/{id}  | Obtener un aprendiz por ID      |
| PUT    | /trainee/{id}  | Actualizar un aprendiz por ID   |
| DELETE | /trainee/{id}  | Eliminar un aprendiz por ID     |

## Cliente CLI

El proyecto incluye una interfaz de consola para consumir la API desplegada:

`ash
python src/views/view.py
`

## Variables de entorno

| Variable    | Descripción                          | Ejemplo                        |
|-------------|--------------------------------------|--------------------------------|
| MONGO_URI | Cadena de conexión a MongoDB         | mongodb://localhost:27017    |

## Autor

- Alejandro (AlejoMgz)
