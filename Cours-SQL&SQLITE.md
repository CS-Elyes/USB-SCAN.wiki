Cours SQL et SQLite
1. Signification de SQL
SQL signifie Structured Query Language (Langage de Requête Structuré).
C'est un langage standardisé utilisé pour :

Gérer des bases de données relationnelles
Créer, lire, mettre à jour et supprimer des données
Définir la structure des données (tables, colonnes, relations)

2. Formulaire SQL de base
2.1 Créer une table
sqlCREATE TABLE utilisateurs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nom TEXT NOT NULL,
    email TEXT UNIQUE,
    age INTEGER
);
2.2 Insérer des données
sqlINSERT INTO utilisateurs (nom, email, age) 
VALUES ('Alice', 'alice@example.com', 25);
2.3 Lire des données
sqlSELECT * FROM utilisateurs;

SELECT nom, email FROM utilisateurs WHERE age > 18;

SELECT * FROM utilisateurs ORDER BY nom ASC;
2.4 Mettre à jour des données
sqlUPDATE utilisateurs 
SET age = 26 
WHERE nom = 'Alice';
2.5 Supprimer des données
sqlDELETE FROM utilisateurs WHERE id = 1;
2.6 Autres commandes utiles
sqlSELECT COUNT(*) FROM utilisateurs;

SELECT * FROM utilisateurs WHERE nom LIKE 'A%';

SELECT commandes.id, utilisateurs.nom 
FROM commandes 
JOIN utilisateurs ON commandes.user_id = utilisateurs.id;
3. Site Officiel de SQLite
SQLite est un moteur de base de données SQL léger, sans serveur, et auto-contenu.
Site officiel : https://www.sqlite.org/
Avantages de SQLite :

Pas de serveur à installer
Base de données dans un seul fichier
Idéal pour applications mobiles, desktop, prototypes
Très rapide pour des projets de petite et moyenne taille

4. Formulaire SQLite en Python
4.1 Connexion à la base de données
pythonimport sqlite3

conn = sqlite3.connect('mabase.db')
cursor = conn.cursor()
4.2 Créer une table
pythoncursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE
    )
""")
conn.commit()
4.3 Insérer des données
pythoncursor.execute("INSERT INTO users (name, email) VALUES (?, ?)", 
               ("Alice", "alice@example.com"))
conn.commit()
4.4 Lire des données
pythoncursor.execute("SELECT * FROM users")
rows = cursor.fetchall()
for row in rows:
    print(row)
4.5 Mettre à jour des données
pythoncursor.execute("UPDATE users SET email = ? WHERE name = ?", 
               ("newemail@example.com", "Alice"))
conn.commit()
4.6 Supprimer des données
pythoncursor.execute("DELETE FROM users WHERE id = ?", (1,))
conn.commit()
4.7 Fermer la connexion
pythonconn.close()
4.8 Exemple complet
pythonimport sqlite3

conn = sqlite3.connect('mabase.db')
cursor = conn.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE
    )
""")

cursor.execute("INSERT INTO users (name, email) VALUES (?, ?)", 
               ("Alice", "alice@example.com"))
conn.commit()

cursor.execute("SELECT * FROM users")
rows = cursor.fetchall()
for row in rows:
    print(row)

cursor.execute("UPDATE users SET email = ? WHERE name = ?", 
               ("newemail@example.com", "Alice"))
conn.commit()

cursor.execute("DELETE FROM users WHERE id = ?", (1,))
conn.commit()

conn.close()
5. Ressources supplémentaires

Documentation SQLite : https://www.sqlite.org/docs.html
Tutoriel SQL W3Schools : https://www.w3schools.com/sql/
SQLite Browser (outil graphique) : https://sqlitebrowser.org/
Documentation Python sqlite3 : https://docs.python.org/3/library/sqlite3.html