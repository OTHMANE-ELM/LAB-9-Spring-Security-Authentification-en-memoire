# TP LAB9 — Spring Security : Authentification et Autorisation


## Objectif du TP

Ce TP a pour but de comprendre et mettre en œuvre les mécanismes de **sécurité** dans une application Spring Boot. À la fin du TP, l'étudiant est capable de :

- Configurer Spring Security avec des utilisateurs en mémoire
- Protéger des routes selon les rôles (ADMIN, USER)
- Créer un formulaire de login personnalisé avec Thymeleaf
- Gérer la déconnexion (logout) et les redirections

---

## Technologies utilisées

| Technologie | Version | Rôle |
|---|---|---|
| Spring Boot | 3.2.0 | Framework principal |
| Spring Security | 6.2.0 | Gestion de la sécurité |
| Thymeleaf | 3.x | Moteur de templates HTML |
| Java | 17+ | Langage |
| Maven | 3.x | Gestion des dépendances |

---

## Structure du projet

```
SpringSecurityDemo/
├── src/
│   └── main/
│       ├── java/ma/fstg/security/springsecuritydemo/
│       │   ├── SpringSecurityDemoApplication.java   ← Point d'entrée
│       │   ├── config/
│       │   │   └── SecurityConfig.java              ← Configuration sécurité
│       │   └── web/
│       │       └── HomeController.java              ← Contrôleur des routes
│       └── resources/
│           ├── application.properties               ← Port : 8081
│           └── templates/
│               ├── login.html                       ← Formulaire de connexion
│               ├── home.html                        ← Page d'accueil
│               ├── user-dashboard.html              ← Dashboard USER
│               └── admin-dashboard.html             ← Dashboard ADMIN
└── pom.xml
```


##  — Tests et validation

### Test 1 — Connexion avec le compte ADMIN

**Identifiants :** `admin` / `1234`

**Formulaire de connexion :**

<img width="722" height="655" alt="admin" src="https://github.com/user-attachments/assets/796bf0ad-5ba1-4d75-aa0f-37714ab09ac7" />



**Résultat après connexion :**

<img width="721" height="387" alt="admin2" src="https://github.com/user-attachments/assets/f23c30d1-593b-4740-be43-c69665a61808" />




### Test 2 — Connexion avec le compte USER

**Identifiants :** `user` / `1111`

**Formulaire de connexion :**

<img width="1002" height="732" alt="user" src="https://github.com/user-attachments/assets/be69f3f8-8c41-46ef-aca9-ebae0c55eebf" />

**Résultat après connexion :**

<img width="602" height="412" alt="user2" src="https://github.com/user-attachments/assets/2a5a984c-757f-465d-9a28-c26fe64093d0" />






