📱 Turismed — Documentación Wiki
 
>Aplicación móvil de turismo inteligente para la ciudad de Medellín, Colombia.
 
---
 
## 1. Contexto del Problema
 
Medellín es una ciudad con una oferta turística rica y diversa: bares, restaurantes, parques, museos, circuitos de rumba, experiencias culturales y mucho más. Sin embargo, tanto turistas como residentes enfrentan el mismo problema: **no saben qué hacer, dónde ir, ni cómo aprovechar la ciudad según sus gustos personales**.
 
Las alternativas actuales (Google Maps, TripAdvisor, redes sociales) ofrecen información genérica que no considera las preferencias individuales del usuario: si viaja solo o acompañado, si prefiere salir de noche o de día, qué tipo de experiencias disfruta, o si quiere aprovechar descuentos y promociones.
 
**Turismed** nace para resolver este problema: una app que conoce al usuario, aprende sus preferencias y le recomienda experiencias auténticas en Medellín de forma personalizada.

---
 
## 2. Usuario Final
 
### Perfil Principal
- **Turistas nacionales e internacionales** que visitan Medellín y no conocen la ciudad.
- **Residentes de Medellín** que quieren descubrir nuevos lugares o aprovechar la oferta local.
### Características del usuario:
| Atributo | Descripción |
|---|---|
| Edad | 18 – 45 años |
| Dispositivo | Smartphone (Android) |
| Conectividad | Acceso a internet móvil |
| Motivación | Descubrir lugares, vivir experiencias, ahorrar con cupones |
| Comportamiento | Toma decisiones basadas en recomendaciones personalizadas |
 
### Segmentación por tipo de usuario:
- 🧍 **Viajero solo:** busca actividades seguras, culturales o de relajación.
- 👥 **Grupo de amigos:** busca planes de rumba, restaurantes y experiencias compartidas.
- 🌙 **Usuario nocturno:** interesado en bares, eventos y vida nocturna.
- ☀️ **Usuario diurno:** prefiere museos, parques, gastronomía y cultura.

## 3. Caso de Uso Principal

### CU-01: Recomendación personalizada de lugares

**Actor:** Usuario registrado  
**Precondición:** El usuario ha completado el registro y la encuesta de preferencias.  
**Flujo principal:**

1. El usuario instala la app y se registra (correo).
2. Al ingresar por primera vez, completa una **encuesta de preferencias** que incluye:
   - Tipo de actividad favorita (cultura, gastronomía, rumba, naturaleza, etc.)
   - Horario preferido (día / noche)
   - Estilo de viaje (solo / con amigos / en familia)
   - Presupuesto aproximado (bajo, medio, alto)
3. El sistema procesa las respuestas y genera una **lista de lugares recomendados** en Medellín.
4. El usuario visualiza los lugares en un **mapa interactivo** y en formato de tarjetas.
5. El usuario puede filtrar, redimir **cupones de descuento** en los lugares recomendados.


## 4. Alcance Final
**✅ Incluido en el alcance (MVP):**
 
- Registro e inicio de sesión (correo electrónico / OAuth).
- Encuesta de preferencias al momento del registro.
- Motor de recomendación de lugares basado en preferencias.
- Visualización de lugares en mapa interactivo (Google Maps).
- Listado de lugares con detalle (fotos, descripción, horarios, ubicación).
- Sistema de cupones digitales para redimir en establecimientos.
- Perfil de usuario editable.
- Categorías de lugares: restaurantes, bares, parques, museos, eventos, vida nocturna.


**❌ Fuera del alcance (MVP):**
 
- Reservas en línea directas desde la app.
- Chat entre usuarios.
- Comentarios y reseñas de usuarios.
- Integración con plataformas de pago (para versión futura).
- Soporte multiidioma (inicialmente solo español).

## 5. API REST Documentada

La API de Turismed sigue el estándar REST y está documentada en **Postman**.

### Autenticación
Los endpoints protegidos requieren token JWT en el header:

---

### Referencias
- 🔓 **Público** → no requiere token
- 🔒 **JWT** → requiere token de usuario
- 🔒 **Admin** → requiere token de administrador

---

### 1. Authentication

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| POST | `/users/register` | Registro de nuevo usuario | 🔓 Público |
| POST | `/users/login` | Inicio de sesión | 🔓 Público |

**POST `/users/register`**
```json
// Request
{
  "name": "María López",
  "email": "maria@email.com",
  "password": "Maria123!@",
  "phone": "3001234567"
}
// Response 201
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "id": 1,
    "name": "María López",
    "email": "maria@email.com",
    "role": "user"
  }
}
```

**POST `/users/login`**
```json
// Request
{
  "email": "maria@email.com",
  "password": "Maria123!@"
}
// Response 200
{
  "success": true,
  "data": {
    "user": { "id": 1, "name": "María López", "role": "user" },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

### 2. Users

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| GET | `/users/{id}` | Obtener usuario por ID | 🔓 Público |
| PATCH | `/users/{id}` | Actualizar usuario | 🔒 JWT |
| DELETE | `/users/{id}` | Eliminar usuario | 🔒 Admin |

---

### 3. Questionnaire

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| GET | `/questionnaire/questions` | Obtener preguntas | 🔓 Público |
| POST | `/questionnaire/submit` | Enviar respuestas | 🔓 Público |
| GET | `/questionnaire/answers/{id}` | Respuestas del usuario | 🔒 JWT |

**POST `/questionnaire/submit`**
```json
// Request
{
  "user_id": 1,
  "answers": [
    {"question_id": 1, "answer": "Jazz"},
    {"question_id": 2, "answer": "Tranquilo"},
    {"question_id": 3, "answer": "Italiana"},
    {"question_id": 4, "answer": "Viernes"},
    {"question_id": 5, "answer": "Pareja"},
    {"question_id": 6, "answer": "Alto"}
  ]
}
// Response 200
{
  "success": true,
  "message": "Questionnaire submitted successfully",
  "data": {
    "user_id": 1,
    "category_assigned": "Foodies",
    "category_id": 1
  }
}
```

---

### 4. Places

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| POST | `/places` | Crear lugar | 🔒 Admin |
| GET | `/places` | Listar todos los lugares | 🔓 Público |
| GET | `/places/{id}` | Obtener lugar por ID | 🔓 Público |
| PATCH | `/places/{id}` | Actualizar lugar | 🔒 Admin |
| DELETE | `/places/{id}` | Eliminar lugar | 🔒 Admin |

**Query Params opcionales para GET `/places`:**
- `category_id` → filtrar por categoría
- `type` → filtrar por tipo (restaurant, bar, etc.)
- `search` → búsqueda por nombre

---

### 5. Promotions

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| POST | `/promotions/generate` | Crear promoción | 🔒 Admin |
| GET | `/promotions/validate/{code}` | Validar código | 🔓 Público |
| POST | `/promotions/redeem` | Redimir promoción | 🔓 Público |
| GET | `/promotions/user/{id}` | Promociones del usuario | 🔒 JWT |
| GET | `/promotions/active` | Promociones activas | 🔓 Público |

**POST `/promotions/redeem`**
```json
// Request
{
  "user_id": 1,
  "code": "BIENVENIDA2024"
}
// Response 200
{
  "success": true,
  "message": "Promotion redeemed successfully"
}
```

---

### 6. Recommendations

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| GET | `/recommendations/{user_id}` | Recomendaciones del usuario | 🔒 JWT |

**GET `/recommendations/1`**
```json
// Response 200
{
  "success": true,
  "data": {
    "user": { "id": 1, "category_id": 1 },
    "recommendations": [
      {
        "id": 1,
        "name": "La Trattoria Italiana",
        "rating": 4.5,
        "place_type": "restaurant"
      }
    ],
    "total": 3
  }
}
```

---

> 🔗 **Colección Postman:** *(agregar enlace o adjuntar archivo JSON)*

# 6. Diseño de Pantallas

El diseño de las pantallas de Turismed está desarrollado en **Figma**, 
organizado por flujos de usuario e incluyendo un prototipo interactivo 
navegable entre todas las pantallas.

### Pantallas diseñadas:

| # | Pantalla | Descripción |
|---|---|---|
| 1 | Splash | Pantalla de carga con ilustración de Medellín y animación |
| 2 | Login | Formulario de inicio de sesión y creación de cuenta |
| 3 | Home vacío | Pantalla inicial sin recomendaciones, invita a responder encuesta |
| 4 | Encuesta | 6 preguntas para capturar preferencias del usuario |
| 5 | Modal ¡Listo! | Confirmación de encuesta guardada |
| 6 | Home con recomendaciones | Lista de lugares recomendados según preferencias |
| 7 | Detalle de lugar | Info, contacto rápido y horarios del lugar |
| 8 | Promociones | Lista de cupones disponibles y canjeados |
| 9 | Modal ¡Éxito! | Confirmación de cupón canjeado exitosamente |

### Prototipo interactivo:

El prototipo conecta todas las pantallas simulando el flujo real de la app: 
> 🔗 **Link Figma:** *(https://www.figma.com/proto/VlbJx8h1JFD2asFdCV7bmf/TURISMED---MOVIL?node-id=61-17&t=fJ62OjdQJWL9OPXG-1)*