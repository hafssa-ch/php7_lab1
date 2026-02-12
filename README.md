# 📘 LAB 1 : Fondations PHP 7 & Typage Strict
 Cours : Ingénierie Logicielle Web

 Objectif : Standardisation et sécurisation des applications PHP modernes.

---
## 🎯 Objectifs Pédagogiques
Rigueur de Typage : Mise en œuvre du typage strict et des types scalaires.

Fiabilité : Gestion avancée des erreurs via les blocs try/catch.

Architecture Pro : Séparation des responsabilités (Pattern Front Controller).

Modularité : Automatisation du chargement des classes avec l'autoloading.

---
## 📁 Architecture du Projet
Le projet suit une structure professionnelle séparant le point d'accès public de la logique métier.

`/public` : Seul dossier exposé au Web. Contient l'index et les ressources statiques.

`/src`: Coeur de l'application (Classes, fonctions utilitaires). Sécurisé et inaccessible directement par URL.

---
## 🛠 Concepts Abordés
### 1. Sécurisation du Typage
Usage de strict_types=1 pour garantir l'intégrité des données et éviter les erreurs de conversion silencieuses de PHP.

### 2. Gestion des Exceptions
Remplacement des erreurs fatales par une gestion par exceptions, permettant une récupération propre du flux de l'application en cas d'imprévu.

### 3. Autoloading (SPL)
Utilisation du registre de chargement automatique pour lier les classes sans gestion manuelle des dépendances.

### 4. Stratégie d'Affichage des Erreurs
Mode Développement : Rapports complets pour le débogage.

Mode Production : Masquage des erreurs pour la sécurité et activation des logs serveurs.

---
## 🚀 Déploiement & Test
Vérification : S'assurer d'utiliser PHP 7.4 ou supérieur.

Serveur Local : Utilisation du serveur intégré via la commande php -S.

Point d'entrée : Routage vers public/index.php.

---
## 📌 Synthèse des Bonnes Pratiques
Typage systématique des paramètres et retours de fonctions.

Convention de nommage (1 classe = 1 fichier).

Isolation du code source (src/) hors de la racine publique.

Zéro affichage d'erreurs techniques en environnement de production.
## Resulta :
<img width="296" height="125" alt="image" src="https://github.com/user-attachments/assets/31ca9c4d-0ffc-47a7-921c-096fb5bc1dd8" />
