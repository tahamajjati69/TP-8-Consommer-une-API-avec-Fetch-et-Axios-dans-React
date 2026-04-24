# React – TP Consommer une API avec Fetch et Axios

## 📖 Description
Ce projet est une **application React** qui illustre deux manières de consommer une API externe :  
- Avec la fonction native **fetch()**.  
- Avec la bibliothèque **axios**.  

L’objectif est de comparer les approches et de comprendre la gestion des états de **chargement**, **erreur**, et **données** dans une application React.

---

## 📂 Structure du projet
```
TP-Consommer-API/
├── src/
│   ├── App.js
│   ├── FetchData.js
│   ├── AxiosData.js
│   └── index.js
└── public/
```
---

## ⚙️ Fonctionnalités

### FetchData
- Utilisation de **fetch()** pour récupérer des articles depuis `https://jsonplaceholder.typicode.com/posts`.  
- Gestion des états :
  - **loading** : affichage d’un message de chargement.  
  - **error** : affichage d’un message d’erreur en cas de problème réseau.  
  - **posts** : affichage des 10 premiers articles sous forme de liste.  
- Bouton permettant de **recharger les données**.  

### AxiosData
- Utilisation de **axios** pour récupérer des utilisateurs depuis `https://jsonplaceholder.typicode.com/users`.  
- Gestion des états similaires à `FetchData`.  
- Affichage des informations détaillées : **nom, email, ville**.  
- Bouton permettant de **rafraîchir les données**.  

### App.js
- Point d’entrée qui combine les deux composants (`FetchData` et `AxiosData`).  
- Affiche un titre général et les deux sections de démonstration.  

---

## 🖥️ Exemple d’exécution


https://github.com/user-attachments/assets/7e8c5fdc-1e92-46ca-8376-0e6a8ef2c32a

---


## 🧑‍💻 Auteur
👤 **Majjati Mohaemd Taha**  
⚛️ Développement React – TP Consommer une API  
🎓 Instructor : **Mr. LACHGAR**  
📅 24 Avril 2026
