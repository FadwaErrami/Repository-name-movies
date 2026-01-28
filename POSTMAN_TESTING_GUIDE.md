## 🧪 GUIDE TESTING POSTMAN - ROUTES API

### **BASE URL**: `http://localhost:5000`

---

## 📋 PRÉPARATION

### 1️⃣ Ajouter une Variable Postman (Collection)

Dans **Postman → Collections → Edit → Variables**:

| Variable | Initial Value | Current Value |
|----------|---------------|---------------|
| `base_url` | `http://localhost:5000` | `http://localhost:5000` |
| `token` | `` | (à remplir après login) |
| `admin_token` | `` | (depuis `.env` ADMIN_TOKEN) |

### 2️⃣ Script de Login Automatique

Dans le **Post-response script** de Login:
```javascript
if (pm.response.code === 200) {
    var data = pm.response.json();
    pm.environment.set("token", data.access_token);
}
```

---

## 🚀 ROUTES TESTABLES (Ordre recommandé)

### **GROUP 1: AUTHENTIFICATION (Pas de token nécessaire)**

#### 1️⃣ **REGISTER - Créer un compte**
```
POST {{base_url}}/api/register
Content-Type: application/json

{
    "email": "user1@example.com",
    "password": "Password123!",
    "name": "Jean Dupont",
    "age": 30,
    "gender": "M",
    "occupation": "Engineer"
}
```
**Expected Response** (201):
```json
{
    "message": "Utilisateur créé avec succès",
    "user_id": 1
}
```

---

#### 2️⃣ **LOGIN - Se connecter**
```
POST {{base_url}}/api/login
Content-Type: application/json

{
    "email": "user1@example.com",
    "password": "Password123!"
}
```
**Expected Response** (200):
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "user": {
        "id": "507f1f77bcf86cd799439011",
        "user_id": 1,
        "email": "user1@example.com",
        "name": "Jean Dupont",
        "age": 30,
        "gender": "M",
        "occupation": "Engineer",
        "cluster_id": 2
    }
}
```
💾 **Copier le `access_token` dans la variable `token`**

---

#### 3️⃣ **HEALTH CHECK - Vérifier le serveur**
```
GET {{base_url}}/api/health
```
**Expected Response** (200):
```json
{
    "status": "healthy",
    "timestamp": "2026-01-28T10:30:45.123456"
}
```

---

### **GROUP 2: FILMS (Pas de token pour POPULAR)**

#### 4️⃣ **GET POPULAR MOVIES - Films populaires (PUBLIC)**
```
GET {{base_url}}/api/movies/popular
```
**Expected Response** (200):
```json
[
    {
        "movie_id": 1,
        "title": "The Shawshank Redemption",
        "genres": ["Drama"],
        "year": 1994,
        "bayesian_rating": 4.8
    },
    {
        "movie_id": 2,
        "title": "The Godfather",
        "genres": ["Crime", "Drama"],
        "year": 1972,
        "bayesian_rating": 4.7
    },
    ...
]
```

---

#### 5️⃣ **BROWSE MOVIES - Tous les films (avec token)**
```
GET {{base_url}}/api/movies?page=1&limit=20
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
[
    {
        "movie_id": 1,
        "title": "The Shawshank Redemption",
        "genres": ["Drama"],
        "year": 1994,
        "bayesian_rating": 4.8
    },
    ...
]
```

---

#### 6️⃣ **SEARCH MOVIES - Rechercher un film**
```
GET {{base_url}}/api/movies/search?q=godfather
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
[
    {
        "movie_id": 2,
        "title": "The Godfather",
        "genres": ["Crime", "Drama"],
        "year": 1972
    }
]
```

---

#### 7️⃣ **GET MOVIE DETAILS - Détails complet d'un film**
```
GET {{base_url}}/api/movies/1
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "movie_id": 1,
    "title": "The Shawshank Redemption",
    "genres": ["Drama"],
    "year": 1994,
    "bayesian_rating": 4.8,
    "average_rating": 4.8,
    "ratings_count": 100,
    "user_rating": null,
    "in_watchlist": false
}
```

---

#### 8️⃣ **GET MOVIE RATINGS STATS - Stats notes du film**
```
GET {{base_url}}/api/movies/1/ratings
```
**Expected Response** (200):
```json
{
    "movie_id": 1,
    "title": "The Shawshank Redemption",
    "average_rating": 4.8,
    "ratings_count": 100,
    "bayesian_rating": 4.8,
    "rating_distribution": {
        "1": 2,
        "2": 5,
        "3": 10,
        "4": 30,
        "5": 53
    }
}
```

---

### **GROUP 3: RECOMMANDATIONS (Token requis)**

#### 9️⃣ **FIRST-TIME RECOMMENDATIONS - Premières recommandations**
```
GET {{base_url}}/api/recommendations/first-time
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "recommendations": [
        {
            "movie_id": 150,
            "title": "Apollo 13",
            "genres": ["Drama", "Sci-Fi"],
            "score": 4.5,
            "explanation": "Based on cluster popularity"
        },
        ...
    ],
    "user_type": "new",
    "ratings_count": 0
}
```

---

#### 🔟 **PERSONALIZED RECOMMENDATIONS - Recommandations personnalisées**
```
GET {{base_url}}/api/recommendations/personalized
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "recommendations": [
        {
            "movie_id": 250,
            "title": "Inception",
            "genres": ["Action", "Sci-Fi"],
            "score": 4.7,
            "explanation": "Item-based collaborative filtering"
        },
        ...
    ],
    "user_id": 1
}
```

---

### **GROUP 4: RATINGS (Notes) (Token requis)**

#### **1️⃣1️⃣ RATE A MOVIE - Noter un film**
```
POST {{base_url}}/api/rate
Authorization: Bearer {{token}}
Content-Type: application/json

{
    "movie_id": 1,
    "rating": 4.5
}
```
**Expected Response** (200):
```json
{
    "message": "Évaluation enregistrée",
    "movie_id": 1,
    "rating": 4.5
}
```

---

#### **1️⃣2️⃣ GET USER RATINGS - Mes notes**
```
GET {{base_url}}/api/user/ratings?page=1&limit=20
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "ratings": [
        {
            "movie_id": 1,
            "rating": 4.5,
            "timestamp": "2026-01-28T10:30:45.123456",
            "movie_title": "The Shawshank Redemption",
            "movie_year": 1994,
            "movie_genres": ["Drama"]
        },
        ...
    ],
    "total": 5,
    "page": 1,
    "limit": 20
}
```

---

#### **1️⃣3️⃣ DELETE RATING - Supprimer une note**
```
DELETE {{base_url}}/api/rate/1
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "message": "Note supprimée avec succès"
}
```

---

### **GROUP 5: PROFIL UTILISATEUR (Token requis)**

#### **1️⃣4️⃣ GET PROFILE - Mon profil complet**
```
GET {{base_url}}/api/user/profile
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "id": "507f1f77bcf86cd799439011",
    "user_id": 1,
    "email": "user1@example.com",
    "name": "Jean Dupont",
    "age": 30,
    "gender": "M",
    "occupation": "Engineer",
    "cluster_id": 2,
    "created_at": "2026-01-28T10:00:00",
    "ratings_count": 5,
    "preferences": {...}
}
```

---

#### **1️⃣5️⃣ UPDATE PROFILE - Mettre à jour profil**
```
PUT {{base_url}}/api/user/profile
Authorization: Bearer {{token}}
Content-Type: application/json

{
    "name": "Jean Dupont Nouvelle",
    "age": 31,
    "gender": "M",
    "occupation": "Senior Engineer"
}
```
**Expected Response** (200):
```json
{
    "message": "Profil mis à jour avec succès",
    "updates": {
        "name": "Jean Dupont Nouvelle",
        "age": 31,
        "occupation": "Senior Engineer"
    }
}
```

---

#### **1️⃣6️⃣ GET STATS - Mes statistiques**
```
GET {{base_url}}/api/user/stats
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "user_id": 1,
    "name": "Jean Dupont",
    "email": "user1@example.com",
    "cluster_id": 2,
    "ratings_count": 5,
    "preferences": {
        "genre_weights": {"Drama": 0.8, "Action": 0.5},
        "average_rating": 4.2
    }
}
```

---

### **GROUP 6: WATCHLIST (Liste à voir) (Token requis)**

#### **1️⃣7️⃣ GET WATCHLIST - Ma liste à voir**
```
GET {{base_url}}/api/watchlist?page=1&limit=20
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "watchlist": [
        {
            "movie_id": 150,
            "title": "Apollo 13",
            "genres": ["Drama", "Sci-Fi"],
            "year": 1995,
            "bayesian_rating": 4.5,
            "added_at": "2026-01-28T09:30:00"
        },
        ...
    ],
    "total": 3,
    "page": 1,
    "limit": 20
}
```

---

#### **1️⃣8️⃣ ADD TO WATCHLIST - Ajouter film à liste**
```
POST {{base_url}}/api/watchlist
Authorization: Bearer {{token}}
Content-Type: application/json

{
    "movie_id": 150
}
```
**Expected Response** (200):
```json
{
    "message": "Film ajouté à la watchlist",
    "movie_id": 150
}
```

---

#### **1️⃣9️⃣ REMOVE FROM WATCHLIST - Supprimer de liste**
```
DELETE {{base_url}}/api/watchlist/150
Authorization: Bearer {{token}}
```
**Expected Response** (200):
```json
{
    "message": "Film supprimé de la watchlist"
}
```

---

### **GROUP 7: ADMIN (Token Admin requis)**

#### **2️⃣0️⃣ GET ADMIN STATS - Stats globales**
```
GET {{base_url}}/admin/stats
Authorization: Bearer {{admin_token}}
```
**Expected Response** (200):
```json
{
    "users_count": 100,
    "movies_count": 1682,
    "ratings_count": 50000,
    "watchlist_count": 250,
    "top_movies": [
        {"movie_id": 1, "title": "The Shawshank Redemption", "ratings_count": 1000, "bayesian_rating": 4.8},
        ...
    ]
}
```

---

#### **2️⃣1️⃣ INIT DATABASE - Initialiser BD test**
```
POST {{base_url}}/admin/init-db
Authorization: Bearer {{admin_token}}
Content-Type: application/json
```
**Expected Response** (200):
```json
{
    "message": "Base de données initialisée avec des données de test",
    "movies_count": 5
}
```

---

#### **2️⃣2️⃣ RUN OFFLINE - Lancer calculs offline**
```
POST {{base_url}}/admin/run-offline
Authorization: Bearer {{admin_token}}
Content-Type: application/json
```
**Expected Response** (200):
```json
{
    "message": "Calculs offline terminés"
}
```

---

#### **2️⃣3️⃣ RESET WATCHLIST - Réinitialiser watchlist (admin)**
```
POST {{base_url}}/admin/reset-watchlist
Authorization: Bearer {{admin_token}}
Content-Type: application/json
```
**Expected Response** (200):
```json
{
    "message": "Watchlist réinitialisée",
    "deleted_count": 150
}
```

---

## 🧪 SCÉNARIOS DE TEST (Ordre suggéré)

### **SCÉNARIO 1: Flux complet nouvel utilisateur**
1. REGISTER (`user1@example.com`)
2. LOGIN (récupérer token)
3. GET HEALTH (vérifier serveur)
4. GET POPULAR MOVIES (voir films populaires)
5. FIRST-TIME RECOMMENDATIONS (obtenir recommandations)
6. RATE A MOVIE (noter le film #1 = 5 stars)
7. GET USER RATINGS (voir mes notes)
8. GET PROFILE (profil complet)

### **SCÉNARIO 2: Watchlist & Recommandations**
1. ADD TO WATCHLIST (ajouter film #150)
2. GET WATCHLIST (voir liste)
3. PERSONALIZED RECOMMENDATIONS (après une note)
4. SEARCH MOVIES (`q=inception`)
5. GET MOVIE DETAILS (#250)
6. REMOVE FROM WATCHLIST (supprimer #150)

### **SCÉNARIO 3: Admin Operations**
1. GET ADMIN STATS
2. INIT DATABASE (si BD vide)
3. RUN OFFLINE (calculs clustering)

### **SCÉNARIO 4: Gestion Profil**
1. UPDATE PROFILE (change age/occupation)
2. GET PROFILE (vérifier changes)
3. GET USER STATS
4. DELETE ACCOUNT (suppression définitive)

---

## ⚠️ ERREURS À TESTER

### **Test 401 (Unauthorized)**
```
GET {{base_url}}/api/user/profile
(Sans Authorization header)
```
Expect: `401 - Unauthorized`

### **Test 400 (Bad Request - Rating invalide)**
```
POST {{base_url}}/api/rate
Authorization: Bearer {{token}}
{
    "movie_id": 1,
    "rating": 10  # Invalid (should be 1-5)
}
```
Expect: `400 - La note doit être entre 1 et 5`

### **Test 404 (Film non trouvé)**
```
GET {{base_url}}/api/movies/99999
Authorization: Bearer {{token}}
```
Expect: `404 - Film non trouvé`

### **Test 400 (Email déjà utilisé)**
```
POST {{base_url}}/api/register
{
    "email": "user1@example.com",  # Déjà utilisé
    "password": "Password123!"
}
```
Expect: `400 - Email déjà utilisé`

---

## 📥 IMPORTER DANS POSTMAN

### **Option 1: Copier-coller manuel**
Copie chaque route au-dessus dans Postman

### **Option 2: Créer Collection JSON**
J'ai créé un fichier `postman_collection.json` si tu veux

### **Option 3: Utiliser le guide**
Tu peux suivre ce guide directement

---

## 🎯 CHECKLIST AVANT TESTING

- [ ] Backend lancé: `docker-compose up -d` ou `python Backend/run.py`
- [ ] MongoDB connecté ✅
- [ ] `.env` configuré avec `MONGO_URI` ✅
- [ ] Base de données initialisée: `python Backend/scripts/init_db.py` ✅
- [ ] Postman installé ✅
- [ ] Collection crée avec variable `base_url` et `token` ✅

---

## ✅ BON TESTING! 🚀

