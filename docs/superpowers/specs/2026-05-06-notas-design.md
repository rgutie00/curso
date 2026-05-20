# Aplicación de Notas — Documento de Diseño

**Fecha:** 2026-05-06  
**Estado:** Aprobado

---

## Resumen

Aplicación web de notas con autenticación de usuarios, organización por categorías y etiquetas, soporte de markdown, imágenes, recordatorios y guardado en la nube. Backend Django REST Framework, frontend React + Bootstrap, base de datos MySQL.

---

## Arquitectura

### Enfoque: Django REST Framework + React SPA (separados)

- **Backend:** Django 5.x + Django REST Framework — API REST pura
- **Frontend:** React (Vite) + React Bootstrap — SPA independiente
- **Autenticación:** JWT con `djangorestframework-simplejwt` (access token 15 min, refresh token 7 días)
- **Base de datos:** MySQL — nombre `Cra53061`, contraseña superusuario `Cra53061`
- **Comunicación:** API REST con JSON, CORS habilitado para desarrollo local

### Estructura de proyectos

```
curso/
├── backend/          # Proyecto Django
│   ├── config/       # Settings, urls, wsgi
│   └── notes/        # App principal
└── frontend/         # Proyecto React
    └── src/
        ├── components/
        ├── pages/
        ├── context/
        └── services/
```

---

## Modelo de datos

### User (Django auth.User — sin modificación)

### UserProfile
| Campo | Tipo | Descripción |
|-------|------|-------------|
| user | OneToOneField → User | Usuario propietario |
| avatar | ImageField | Foto de perfil (opcional) |

### Category
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | AutoField | PK |
| name | CharField(100) | Nombre de la categoría |
| color | CharField(7) | Color HEX (#RRGGBB) |
| owner | ForeignKey → User | Usuario propietario |
| created_at | DateTimeField | Fecha de creación |

### Tag
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | AutoField | PK |
| name | CharField(50) | Nombre de la etiqueta |
| owner | ForeignKey → User | Usuario propietario |

### Note
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | AutoField | PK |
| title | CharField(255) | Título de la nota |
| content | TextField | Contenido en Markdown |
| owner | ForeignKey → User | Usuario propietario |
| category | ForeignKey → Category | Categoría (nullable) |
| tags | ManyToManyField → Tag | Etiquetas |
| image | ImageField | Imagen adjunta (opcional) |
| reminder_at | DateTimeField | Fecha/hora de recordatorio (nullable) |
| is_pinned | BooleanField | Nota fijada al tope |
| created_at | DateTimeField | Fecha de creación |
| updated_at | DateTimeField | Última modificación |

---

## API REST

### Autenticación
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/api/auth/register/` | Registro de usuario |
| POST | `/api/auth/token/` | Login — obtiene JWT |
| POST | `/api/auth/token/refresh/` | Renovar access token |

### Notas
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/notes/` | Listar notas del usuario |
| POST | `/api/notes/` | Crear nueva nota |
| GET | `/api/notes/{id}/` | Obtener nota por ID |
| PUT/PATCH | `/api/notes/{id}/` | Editar nota |
| DELETE | `/api/notes/{id}/` | Eliminar nota |
| GET | `/api/notes/?search=x` | Buscar por texto |
| GET | `/api/notes/?category=y` | Filtrar por categoría |
| GET | `/api/notes/?tag=z` | Filtrar por etiqueta |

### Categorías y Etiquetas
| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET/POST | `/api/categories/` | Listar / crear categorías |
| PUT/DELETE | `/api/categories/{id}/` | Editar / eliminar categoría |
| GET/POST | `/api/tags/` | Listar / crear etiquetas |
| PUT/DELETE | `/api/tags/{id}/` | Editar / eliminar etiqueta |

---

## Interfaz de usuario

### Layout: Dos columnas

```
┌─────────────────────────────────────────────────────────┐
│  Navbar: Logo | Búsqueda                     | Usuario  │
├──────────────────────┬──────────────────────────────────┤
│  Filtros categoría   │  Título nota          [Cat][🗑]  │
│  [Todas][Trabajo]... │  B I H1 ≡ 🖼 ⏰  [Editar][Ver]  │
│  ──────────────────  ├──────────────────────────────────┤
│  [+ Nueva Nota]      │                                  │
│  ──────────────────  │   Contenido Markdown             │
│  📌 Nota 1           │                                  │
│  Nota 2              │                                  │
│  ► Nota activa       │                                  │
│                      ├──────────────────────────────────┤
│                      │  Creada: X  Modificada: Y  ✓ OK  │
└──────────────────────┴──────────────────────────────────┘
```

### Componentes React principales
- `Navbar` — barra superior con búsqueda y menú de usuario
- `NoteList` — columna izquierda con filtros y lista de notas
- `NoteEditor` — columna derecha con toolbar, área editable y footer
- `MarkdownPreview` — renderiza el markdown del contenido
- `CategoryFilter` — chips de filtro por categoría
- `ReminderModal` — modal para configurar recordatorios
- `LoginPage` / `RegisterPage` — páginas de autenticación

### Librerías Frontend
- `react-bootstrap` — componentes UI Bootstrap
- `react-markdown` — renderizado de Markdown
- `axios` — cliente HTTP para la API
- `react-router-dom` — navegación entre páginas
- `React Context API` — estado global (auth, nota activa)

---

## Flujo de autenticación

1. Usuario accede a `/login` — ingresa credenciales
2. POST a `/api/auth/token/` — recibe `access` y `refresh` tokens
3. Tokens guardados en `localStorage`
4. Cada request incluye header `Authorization: Bearer <access>`
5. Si access expira → POST a `/api/auth/token/refresh/` automáticamente
6. Si refresh expira → redirigir a `/login`

---

## Funcionalidades por módulo

### Notas
- CRUD completo con guardado automático (debounce 1 segundo)
- Soporte Markdown con vista previa toggle (Editar / Vista previa)
- Adjuntar una imagen por nota
- Fijar notas al tope de la lista (`is_pinned`)

### Organización
- Categorías con nombre y color personalizable
- Etiquetas (tags) libres por nota
- Filtro por categoría (chips en columna izquierda)
- Búsqueda por texto en título y contenido

### Recordatorios
- Fecha y hora por nota
- Indicador visual en la nota cuando hay recordatorio activo

### Usuarios
- Registro y login con JWT
- Foto de perfil (avatar)
- Cada usuario solo ve sus propias notas, categorías y etiquetas

---

## Manejo de errores

- **401 Unauthorized** → redirigir a login, limpiar tokens
- **404 Not Found** → mostrar mensaje "Nota no encontrada"
- **422 Validation Error** → mostrar errores inline en formularios
- **500 Server Error** → toast de error genérico
- Guardado automático: mostrar "Error al guardar" si falla el PUT

---

## Testing

- **Backend:** `pytest-django` — tests unitarios para modelos y serializers; tests de integración para endpoints API
- **Frontend:** `React Testing Library` — tests de componentes críticos (NoteEditor, NoteList, Login)
- Cobertura mínima objetivo: 70% en backend

---

## Configuración de base de datos (MySQL)

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'Cra53061',
        'USER': 'root',
        'PASSWORD': 'Cra53061',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

Paquete requerido: `mysqlclient`
