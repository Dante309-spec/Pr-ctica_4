# Pr-ctica_4

# Registro de Autos - Middleware de Registro HTTP

## 1. Descripción del proyecto

Este proyecto es una aplicación web desarrollada con Django que permite registrar y consultar automóviles mediante una base de datos SQLite.

Como parte de la práctica, se implementó un middleware personalizado encargado de registrar automáticamente las solicitudes HTTP que recibe el backend.

El middleware almacena los siguientes datos:

- Método HTTP utilizado (GET, POST, PUT, DELETE, etc.).
- URL solicitada.
- Fecha y hora en que se recibió la solicitud.

Los registros se guardan en un archivo de texto llamado `solicitudes.log`.

## 2. Tecnologías utilizadas

- Python
- Django 6.1.3
- SQLite
- HTML
- Bootstrap
- Postman
- Visual Studio Code

## 3. Estructura del proyecto

```text
registro_autos/
│
├── manage.py
├── db.sqlite3
├── solicitudes.log
│
├── registro_autos/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── autos/
│   ├── migrations/
│   ├── templates/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── signals.py
│   ├── urls.py
│   └── views.py
│
└── middleware/
    ├── __init__.py
    └── request_logger.py
```

## 4. Middleware de registro HTTP

### Ubicación

El middleware se encuentra en:

`middleware/request_logger.py`

Su función es interceptar todas las solicitudes que llegan al backend antes de que sean procesadas por las vistas de Django.

### Funcionamiento

1. Obtiene el método HTTP de la solicitud.
2. Obtiene la URL solicitada.
3. Genera una marca de tiempo utilizando la zona horaria `America/Mexico_City`.
4. Guarda los datos en el archivo `solicitudes.log`.
5. Permite que Django continúe procesando la solicitud normalmente.

### Configuración

Para habilitar el middleware, se agregó la siguiente línea al principio de la lista `MIDDLEWARE` del archivo:

`registro_autos/settings.py`

```python
MIDDLEWARE = [
    'middleware.request_logger.RequestLoggerMiddleware',
    # Middlewares originales de Django...
]
```

No es necesario modificar las vistas existentes para utilizar esta funcionalidad.

## 5. Archivo de registros

Los registros se generan automáticamente en el archivo:

`solicitudes.log`

Este archivo se encuentra en la carpeta principal del proyecto, siempre que el servidor se ejecute desde dicha ubicación.

Cada entrada contiene:

- Método: método HTTP utilizado.
- URL: dirección solicitada.
- Fecha y hora: momento en que se recibió la solicitud.

### Ejemplo de registro

```text
[MIDDLEWARE] Método: GET | URL: / | Fecha y hora: 2026-12-01 13:50:00 CST

[MIDDLEWARE] Método: POST | URL: /agregar/ | Fecha y hora: 2026-12-01 13:51:00 CST

[MIDDLEWARE] Método: GET | URL: /api/autos/ | Fecha y hora: 2026-12-01 13:52:00 CST
```

El archivo conserva los registros anteriores y agrega las nuevas solicitudes al final.

La zona horaria utilizada es `America/Mexico_City`.

## 6. Instalación y ejecución

### Requisitos

- Python instalado.
- Django 6.1.3.
- Visual Studio Code.
- Postman para realizar las pruebas.

### Paso 1. Abrir el proyecto

Abrir una terminal y ubicarse en la carpeta del proyecto:

```powershell
cd C:\Users\dante\Downloads\registro_autos
```

### Paso 2. Activar el entorno virtual

```powershell
.\venv\Scripts\Activate.ps1
```

### Paso 3. Instalar Django

Si las dependencias no están instaladas:

```powershell
python -m pip install Django==6.1.3
```

### Paso 4. Verificar el proyecto

```powershell
python manage.py check
```

### Paso 5. Aplicar migraciones

```powershell
python manage.py migrate
```

### Paso 6. Iniciar el servidor

```powershell
python manage.py runserver
```

El proyecto estará disponible en:

`http://127.0.0.1:8000/`

## 7. Rutas disponibles

| Método | URL | Descripción |
|---|---|---|
| GET | `/` | Consultar el listado de automóviles. |
| GET | `/api/autos/` | Consultar automóviles en formato JSON. |
| POST | `/agregar/` | Registrar un automóvil. |
| GET | `/admin/` | Acceder al administrador de Django. |

## 8. Pruebas del middleware

Las pruebas se realizaron utilizando Postman para comprobar que el middleware registra correctamente las solicitudes.

### Prueba 1. Solicitud GET

- Método: GET
- URL: `http://127.0.0.1:8000/`
- Resultado esperado: consulta correcta del listado de automóviles.
- Estado esperado: 200 OK.

### Prueba 2. Solicitud POST

- Método: POST
- URL: `http://127.0.0.1:8000/agregar/`
- Tipo de contenido: x-www-form-urlencoded.

Datos enviados:

| Campo | Valor |
|---|---|
| marca | Toyota |
| modelo | Corolla |
| anio | 2024 |
| precio | 250000 |

Resultado esperado: el automóvil se registra correctamente en la base de datos.

La respuesta puede ser 302 Found si la vista redirige después de guardar el registro.

### Prueba 3. Solicitudes GET repetidas

- Método: GET
- URL: `http://127.0.0.1:8000/api/autos/`

Se envían tres solicitudes consecutivas, dejando una pausa breve entre cada una.

Resultado esperado: tres entradas independientes en `solicitudes.log`, cada una con su propia fecha y hora.

### Prueba 4. Ruta inexistente

- Método: GET
- URL: `http://127.0.0.1:8000/ruta-inexistente/`

Resultado esperado:
- Django devuelve el código 404 Not Found.
- El middleware registra la solicitud.
- La entrada contiene el método, la URL y la fecha y hora.

## 10. Conclusión

La implementación del middleware permitió registrar automáticamente las solicitudes HTTP recibidas por el backend de Django.

Se comprobó que es posible identificar el método utilizado, la URL solicitada y la fecha y hora de cada petición mediante un archivo de texto.

Además, se verificó que el middleware funciona con diferentes métodos HTTP, solicitudes repetidas y rutas inexistentes, sin modificar el funcionamiento de las vistas existentes.

Esta implementación facilita el seguimiento de las solicitudes y proporciona un mecanismo básico de registro para supervisar la actividad del backend.
