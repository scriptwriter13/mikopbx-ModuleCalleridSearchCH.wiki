# 🇫🇷 ModuleCalleridSearchCH — Documentation

Bienvenue dans la documentation officielle du module **ModuleCalleridSearchCH** pour MikoPBX. Ce module enrichit votre système téléphonique avec des fonctions avancées de recherche CallerID, des modes d'encodage flexibles pour divers types de téléphones et une gestion professionnelle des rejets d'appels de centres d'appels.

---

## 🔑 Remarque concernant la clé API tel.search.ch (Optionnelle mais recommandée)
Une clé API **n'est pas strictement obligatoire** pour la fonction de recherche de base. Cependant, si vous souhaitez également récupérer **les adresses associées aux numéros de téléphone**, une clé API de `tel.search.ch` est requise. 
* **Gratuit en cas d'utilisation modérée :** Vous pouvez vous inscrire pour obtenir une telle clé API tout à fait gratuitement directement sur <a href="https://search.ch/tel/api/getkey" target="_blank">search.ch/tel/api/getkey</a>, dans la limite d'une utilisation modérée.
* Saisissez ensuite simplement la clé dans les paramètres du module pour activer toutes les fonctionnalités.

---

## 📚 Table des matières

* **[Modes d'encodage (Encoding Modes)](Encoding-Modes-FR)**  
  En savoir plus sur les 4 modes disponibles pour la translitteration et la conversion de jeux de caractères (y compris le mode standard pour les régions germanophones) afin de garantir une compatibilité parfaite avec tous vos téléphones IP et analogiques.
  
* **[Annonces de rejet (Callcenter)](Callcenter-Ansagen-FR)**  
  Configuration et sélection d'annonces audio personnalisées (téléchargées ou enregistrées directement via l'UI MikoPBX) ainsi que des signaux d'occupation standard pour les appels rejetés.

---

## 🚀 Démarrage rapide & Aperçu

1. **Installer le module :** Installez le module via l'interface web de MikoPBX.
2. **Obtenir & configurer la clé API (optionnel) :** Si nécessaire, enregistrez-vous gratuitement pour obtenir une clé pour la résolution d'adresses en usage modéré sur <a href="https://search.ch/tel/api/getkey" target="_blank">search.ch/tel/api/getkey</a> et saisissez-la dans les paramètres du module.
3. **Configurer l'encodage :** Ajustez le *Mode d'encodage* dans les paramètres du module en fonction des modèles de téléphones utilisés.
4. **Définir les annonces :** Configurez optionnellement un son de rejet spécifique pour les appels de centres d'appels.

---
*👉 Retour au [Choix de la langue (Home)](Home)*