TP-DAO – Sistema de Gestión de Reservas de Canchas
Descripción general

Este proyecto corresponde al TP-DAO y consiste en el desarrollo de un sistema de gestión de reservas para un predio deportivo, que permite administrar canchas, usuarios, turnos, reservas, torneos y pagos.

La solución está implementada con una arquitectura en capas, separando claramente la lógica de negocio, el acceso a datos, la capa de servicios y la interfaz de usuario. El backend está desarrollado en Python, mientras que el frontend utiliza React con Vite.

El sistema se ejecuta en entorno local y no contiene datos sensibles.

Arquitectura del proyecto

El repositorio está organizado de la siguiente manera:

reservas-canchas/
├── README.md
├── .gitignore
├── requirements.txt
├── .env.example
│
├── backend/
│   ├── app/
│   │   ├── main.py                    # Punto de entrada del backend
│   │   ├── core/                      # Configuración general y conexión a base de datos
│   │   ├── bd/                        # Scripts SQL y base de datos SQLite
│   │   ├── domain/                    # Modelo de dominio
│   │   ├── repositories/              # Acceso a datos (CRUD)
│   │   ├── services/                  # Lógica de negocio
│   │   ├── api/                       # Endpoints REST
│   │   ├── validations/               # Reglas y validaciones de dominio
│   │   └── tests/                     # Pruebas unitarias
│   └── venv/                          # Entorno virtual (opcional)
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   ├── components/
│   │   ├── pages/
│   │   ├── api/
│   │   └── styles/
│   └── public/
│
└── docs/
    ├── modelo_ER.pdf
    ├── diagrama_clases.pdf
    ├── diagrama_casos_uso.pdf
    └── plan_trabajo.md

Tecnologías utilizadas
Backend

Python 3.10+

FastAPI

SQLite

Uvicorn

Arquitectura en capas (Domain, Repository, Service)

Frontend

React

Vite

JavaScript

Bootstrap

date-fns

react-datepicker

Requisitos previos

Antes de ejecutar el proyecto, es necesario contar con:

Python 3.10 o superior

pip

Node.js versión 18 o superior

npm

Verificación de versiones:

python --version
pip --version
node -v
npm -v

Ejecución del backend

Instalar dependencias necesarias:

pip install email-validator


Posicionarse en la raíz del proyecto.

Ejecutar el backend con Uvicorn:

python -m uvicorn backend.app.api.api:app --reload


Acceder a la documentación interactiva de la API:

http://127.0.0.1:8000/docs


Esta interfaz permite probar los endpoints sin necesidad de ejecutar el frontend.

Ejecución del frontend

Acceder al directorio del frontend:

cd frontend


Instalar las dependencias:

npm install
npm install bootstrap
npm install react-datepicker date-fns


Iniciar el entorno de desarrollo:

npm run dev


Acceder a la aplicación desde el navegador:

http://localhost:5173

Vistas disponibles

Usuario

http://localhost:5174/


Administrador / Predio

http://localhost:5174/predio

Datos de prueba

Para la generación de datos de prueba se recomienda utilizar herramientas de generación sintética, como:

https://mostly.ai/

Documentación adicional

La carpeta docs/ contiene documentación complementaria del proyecto:

Modelo entidad–relación

Diagrama de clases

Diagrama de casos de uso

Plan de trabajo

Estado del proyecto

Proyecto funcional ejecutado en entorno local, desarrollado con fines académicos y de demostración técnica.