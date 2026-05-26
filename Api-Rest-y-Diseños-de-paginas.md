## 5. API REST Documentada

La API de Turismed sigue el estándar REST y está documentada en **Postman**.

### Autenticación
Los endpoints protegidos requieren token JWT en el header:## 5. API REST Documentada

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