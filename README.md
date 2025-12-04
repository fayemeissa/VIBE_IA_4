# 📝 Mini Todo App (HTML / CSS / JS)

Cette mini-application est une **Todo App** réalisée en pur **HTML, CSS et JavaScript**, sans framework.  
Elle a été développée dans le cadre d’un exercice visant à pratiquer :

- la manipulation du **DOM**,
- la gestion d’une **liste dynamique** (ajout / suppression / mise à jour),
- une structuration simple mais propre du code frontend.

---

## 🎯 Objectif du projet

Créer une petite application web qui permet :

- d’ajouter des tâches,
- de marquer des tâches comme terminées,
- de supprimer des tâches,
- d’effacer toute la liste.

L’application doit être simple, responsive, et facile à comprendre pour un débutant.

---

## 📋 Spécification du projet (simplifiée)

**Nom du projet :** Mini Todo App  
**Technologies :** HTML5, CSS3, JavaScript (Vanilla)  
**Pages :** une seule page `index.html`

### Fonctionnalités :

1. **Ajout de tâches**
   - Un champ de saisie permet d’entrer le texte d’une nouvelle tâche.
   - Un bouton **“Ajouter”** (ou la touche Entrée) ajoute la tâche à la liste.

2. **Liste des tâches**
   - Chaque tâche est affichée sous forme de ligne avec :
     - une **checkbox** pour marquer la tâche comme terminée / non terminée,
     - le texte de la tâche,
     - un bouton **“Supprimer”**.

3. **Gestion de l’état**
   - Le texte d’une tâche terminée est barré (style `line-through`).
   - Un compteur affiche le nombre de tâches en bas de l’application.

4. **Suppression**
   - Bouton **“Supprimer”** pour retirer une tâche individuelle.
   - Bouton **“Tout effacer”** pour vider complètement la liste.

---

## 🧱 Structure du projet

```text
.
├── index.html   # Page principale (HTML + CSS + JS intégrés)
└── README.md    # Documentation du projet
