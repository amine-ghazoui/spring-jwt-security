# 🔐 Spring Boot JWT Authentication

Une API REST simple avec authentification JWT utilisant Spring Boot et Spring Security.


L'application démarre sur `http://localhost:8080`

## 🔑 Utilisateurs de test

| Username | Password | Rôle |
|----------|----------|------|
| user | password | USER |
| admin | admin123 | ADMIN |

## 📡 Endpoints

### 1️⃣ Login (Obtenir un token)

```http
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{
  "username": "user",
  "password": "password"
}
```

**Réponse :**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### 2️⃣ Endpoint protégé

```http
GET http://localhost:8080/api/hello
Authorization: Bearer <votre_token>
```

**Réponse :**
```json
{
  "message": "Bonjour, endpoint protégé OK"
}
```

## 🧪 Test avec cURL

```bash
# 1. Se connecter
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"user","password":"password"}'

# 2. Accéder à l'endpoint protégé
curl http://localhost:8080/api/hello \
  -H "Authorization: Bearer <votre_token>"
```

## 🛠️ Technologies utilisées

- **Spring Boot 3.x**
- **Spring Security**
- **JWT (jjwt 0.11.5)**
- **Maven**

## 📂 Structure du projet

```
src/main/java/
├── config/
│   └── SecurityConfig.java
├── controller/
│   └── AuthController.java
├── dto/
│   ├── AuthRequest.java
│   └── AuthResponse.java
├── filter/
│   └── JwtAuthFilter.java
└── service/
    ├── JwtService.java
    └── MyUserDetailsService.java
```

