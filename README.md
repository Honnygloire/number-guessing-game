#  Number Guessing Game

Projet réalisé dans le cadre du parcours **Relational Databases** de freeCodeCamp.  
L’objectif est de créer un jeu en Bash où l’utilisateur doit deviner un nombre secret entre 1 et 1000, tout en enregistrant ses statistiques dans une base PostgreSQL.

---

## 📌 Fonctionnalités

- Génération aléatoire d’un nombre entre **1 et 1000**
- Saisie d’un **nom d’utilisateur** (22 caractères max)
- Détection automatique :
  - **nouvel utilisateur**
  - **utilisateur existant**
- Suivi des statistiques :
  - nombre total de parties jouées
  - meilleur score (nombre minimal d’essais)
- Messages dynamiques :
  - trop haut / trop bas
  - entrée non valide
- Mise à jour automatique de la base de données

---

## 🗄️ Base de données

Base : **number_guess**

Table utilisée :

```sql
CREATE TABLE users(
  user_id SERIAL PRIMARY KEY,
  username VARCHAR(22) UNIQUE NOT NULL,
  games_played INT DEFAULT 0,
  best_game INT
);
```

Un dump complet de la base est disponible dans :

```
number_guess.sql
```

---

## ▶️ Utilisation du script

Lancer le script :

```
./number_guess.sh
```

Exemple de déroulement :

```
Enter your username:
Honny
Welcome back, Honny! You have played 4 games, and your best game took 7 guesses.
Guess the secret number between 1 and 1000:
It's higher than that, guess again:
It's lower than that, guess again:
You guessed it in 9 tries. The secret number was 527. Nice job!
```

---

## 📂 Fichiers fournis

- `number_guess.sh` — script Bash principal  
- `number_guess.sql` — dump complet de la base PostgreSQL  
- `README.md` — documentation du projet  

---

## 🛠️ Technologies utilisées

- **Bash**
- **PostgreSQL**
- **Git / GitHub**
- **freeCodeCamp CodeRoad**

---

## ✔️ Statut du projet

Projet terminé et validé sur freeCodeCamp.
