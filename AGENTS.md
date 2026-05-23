# AGENTS.md — Last Breath

Guía de referencia para agentes de IA (Copilot, Claude, Cursor, etc.) que trabajen en este repositorio.

---

## Descripción del proyecto

**Last Breath** es una plataforma web de servicios para el hogar construida con **Flask** (Python) y **SQLite**. Conecta a clientes con técnicos especializados en áreas como plomería, electricidad, pintura, carpintería y más.

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Python 3 + Flask |
| Base de datos | SQLite (via SQLAlchemy) |
| Templates | Jinja2 (HTML) |
| Estilos | CSS puro con variables (`--cyan`, `--card`, `--border`, etc.) |
| Autenticación | Flask sessions + Werkzeug password hashing |
| Servidor | `server.py` (entry point) |

---

## Estructura de carpetas

```
last_breath/
├── server.py                  # Entry point — ejecutar con: python server.py
├── src/
│   ├── app.py                 # Factory de la app Flask
│   ├── config/
│   │   ├── database.py        # Configuración SQLAlchemy + SQLite
│   │   └── settings.py        # Variables de entorno y config general
│   ├── controllers/
│   │   ├── web_controller.py  # Rutas públicas (index, servicios, solicitar)
│   │   └── admin_controller.py# Panel de administración
│   ├── middlewares/
│   │   └── auth.py            # Decoradores de autenticación
│   ├── models/
│   │   └── models.py          # User, Servicio, SolicitudServicio, Admin
│   ├── routes/
│   │   ├── web_routes.py      # Rutas cliente
│   │   ├── admin_routes.py    # Rutas admin
│   │   └── api_routes.py      # Rutas API REST
│   ├── seeds/
│   │   └── initial_data.py    # Datos iniciales (admin + servicios)
│   ├── services/
│   │   └── solicitud_service.py # Lógica de negocio de solicitudes
│   └── utils/
│       └── helpers.py         # Funciones utilitarias
└── templates/
    ├── base.html              # Layout principal con navbar y footer
    ├── index.html             # Landing page con hero + servicios
    ├── login.html             # Login de clientes
    ├── registro.html          # Registro de nuevos clientes
    ├── servicios.html         # Catálogo de servicios
    ├── solicitar.html         # Formulario de solicitud
    ├── mis_solicitudes.html   # Panel del cliente
    └── admin/
        ├── login.html         # Login de administrador
        ├── dashboard.html     # Panel principal admin
        ├── clientes.html      # Listado de clientes
        ├── ver_solicitud.html # Detalle de solicitud
        └── editar_solicitud.html # Editar estado de solicitud
```

---

## Modelos de datos

### `Servicio`
```python
id, nombre, descripcion, icono (emoji), precio_base (float), disponible (bool)
```
Los servicios se muestran en `index.html` y `servicios.html` iterando `{% for servicio in servicios %}`.

### `SolicitudServicio`
```python
id, user_id, servicio_id, descripcion, direccion, estado, fecha_solicitud, fecha_servicio, notas_admin
```
Estados válidos: `Pendiente` | `En Proceso` | `Completado` | `Cancelado`

### `User`
```python
id, nombre, email, telefono, direccion, password_hash, rol (cliente|admin), activo, creado_en
```

### `Admin`
```python
id, username, password_hash, nombre
```

---

## Cómo agregar un nuevo servicio

1. Abre `src/seeds/initial_data.py`
2. Agrega una tupla al array `servicios`:
   ```python
   ('Nombre del Servicio', 'Descripción detallada.', '🔩', 95000),
   ```
   El cuarto valor es el precio base en pesos colombianos (COP).
3. Reinicia la app. Si la base de datos ya existe con registros, inserta manualmente vía SQL o vacía el archivo `.db`.

---

## Sistema de diseño (CSS)

Las variables de color están definidas en `templates/base.html` dentro del `:root`:

| Variable | Uso |
|---|---|
| `--cyan` (`#00d4d4`) | Acento principal, precios, hover, iconos |
| `--black` (`#0a0a0a`) | Fondo principal |
| `--dark` (`#111`) | Secciones alternas |
| `--surface` (`#161616`) | Superficies elevadas |
| `--card` (`#1a1a1a`) | Fondo de tarjetas |
| `--border` (`rgba(255,255,255,0.08)`) | Bordes sutiles |
| `--text` (`#f0f0f0`) | Texto principal |
| `--muted` (`rgba(240,240,240,0.45)`) | Texto secundario |

### Efecto hover en tarjetas de servicio (`.service-card`)

Las tarjetas tienen una línea superior (`::before`) que aparece con animación al hacer hover:
- Se expande con `scaleX` desde la izquierda
- La línea tiene un degradado con efecto shimmer sobre `--cyan`
- El icono escala levemente y recibe un `drop-shadow` cian

No modificar `transform: scaleX(0)` en estado base ni el `transform-origin: left` — son necesarios para la animación de entrada.

---

## Convenciones del código

- **Python**: snake_case para variables y funciones. Docstrings en español.
- **HTML/Jinja2**: Clases CSS en kebab-case. Siempre usar `{% block %}` para extensión de templates.
- **SQL**: Acceso directo con `sqlite3` en seeds; SQLAlchemy ORM en el resto.
- **Precios**: Siempre en COP (pesos colombianos). Formatear con `"{:,.0f}".format(precio)`.

---

## Comandos útiles

```bash
# Instalar dependencias
pip install -r requirements.txt

# Correr el servidor en desarrollo
python server.py

# El servidor corre en http://localhost:5000
# Panel admin en http://localhost:5000/admin
# Credenciales por defecto: admin / admin123
```

---

## Reglas para agentes

1. **No tocar `base.html`** sin revisar primero qué bloques sobreescriben los templates hijos.
2. **Al agregar servicios**, actualizar también el contador en `index.html` (el stat card `Tipos de Servicio`).
3. **Los estilos por página** van en `{% block extra_css %}` del template correspondiente, nunca en `base.html`.
4. **No cambiar los nombres de las variables CSS** — están referenciadas en múltiples templates.
5. **El efecto hover de las tarjetas** está en `index.html` (`extra_css`). Si se replica en otros templates, copiar el bloque completo de `.service-card::before` y el `@keyframes shimmer-line`.
6. **Credenciales de admin por defecto** son solo para desarrollo. En producción, cambiar `admin123` antes del primer despliegue.
