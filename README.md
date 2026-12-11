# 📚 Bibliothèque QuizApk

Quiz gratuits pour QuizApk, l’appli de quiz multijoueur en local : un téléphone crée la partie, les joueurs répondent sur le leur.

Dans l'appli, onglet **📚 Biblio** : choisis un quiz, touche **⬇️ Ajouter**, il rejoint tes quiz. Tu peux ensuite le modifier comme tu veux.

## Contenu
- `index.json` : la liste lue par l'appli (titre, catégorie, nombre de questions par niveau, langues…).
- `quizzes/*.json` : un fichier par quiz, au format QuizApk (questions de niveau 1 à 4, la bonne réponse en premier, explication facultative).

## 💡 Proposer un quiz
1. Dans l'appli : **📚 Biblio → 💡 Proposer**, choisis ton quiz : son fichier est enregistré.
2. Le formulaire de proposition s'ouvre : joins-y le fichier.
3. Le quiz est relu (exactitude, niveaux, orthographe) avant d'être ajouté.

Seules les questions **écrites par toi** sont acceptées : pas de questions recopiées d'un jeu, d'un livre ou d'un site.

## Maintenance
L'index est généré par `node tools/build-library.js` dans le dépôt de l'appli, qui vérifie aussi chaque quiz (4 réponses distinctes, niveaux 1 à 4, pas de doublon…).
