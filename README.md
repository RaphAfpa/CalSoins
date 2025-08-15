# CalSoins

## Description
CalSoins est une application mobile-first de suivi quotidien de soins et de symptômes. Elle permet à chaque utilisateur de renseigner ses traitements habituels, crises, douleurs et soins pour chaque jour via un calendrier interactif. Les données sont stockées localement et accessibles uniquement par l'utilisateur connecté.

## Technologies utilisées
- HTML5
- CSS3 (Responsive Design)
- JavaScript (localStorage, SHA-256)
- PHP (structure serveur minimale)

## Fonctionnalités principales
- Authentification (création de compte, connexion, modification du mot de passe, suppression)
- Stockage sécurisé des comptes avec hash SHA-256
- Calendrier mensuel interactif avec navigation par mois et année
- Page journalière avec saisie des traitements, crises, douleurs et soin
- Sauvegarde automatique des données dans localStorage
- Accessibilité : navigation clavier, attributs ARIA
- Composants JS réutilisables

## Instructions d'installation
1. Cloner le dépôt ou copier les fichiers dans un dossier local.
2. Ouvrir `index.html` dans un navigateur moderne.
3. Aucun serveur requis, tout fonctionne en local via le navigateur.

## Instructions d'utilisation
- Créer un compte via la page d’accueil.
- Se connecter pour accéder au calendrier.
- Cliquer sur un jour pour afficher ou modifier les données.
- Les données sont sauvegardées automatiquement.
- Utiliser le menu pour accéder au profil ou se déconnecter.

## Structure des fichiers
- `index.html` : page d’accueil avec formulaire de connexion et création de compte
- `calendrier.html` : page principale affichant le calendrier
- `jour.html` : page de saisie des données pour un jour donné
- `style.css` : styles de l’application
- `script.js` : logique JS pour l’interface et le stockage
- `auth.js` : gestion de l’authentification
- `utils.js` : fonctions JS réutilisables
- `data.js` : gestion des données dans localStorage

## Bonnes pratiques d'accessibilité
- Navigation clavier sur tous les éléments interactifs
- Contrastes suffisants entre texte et arrière-plan
- Utilisation d'attributs ARIA pour les composants dynamiques
- Alternatives textuelles pour les images
- Structure sémantique correcte (titres, paragraphes, listes)
- Indication visuelle du focus clavier
- Libellés explicites pour les champs de formulaire
- Messages d'erreur accessibles et compréhensibles
- Pas de dépendance exclusive à la souris
- Respect de l'ordre logique de navigation
- Présence de titres de page explicites
- Utilisation de `lang="fr"` dans la balise `<html>`
- Pas de contenu clignotant ou animé sans contrôle utilisateur
- Compatibilité avec les lecteurs d'écran

