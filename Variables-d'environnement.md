## Variables d'Environnement

Les variables d'environnement sont des paramètres configurables qui influencent le comportement d'une application. Elles sont généralement stockées en dehors du code source et sont chargées au moment de l'exécution. Voici un aperçu des variables d'environnement utilisées dans ce projet :

### Fichier `.env` (backend)

* **SECRET_KEY**: Clé secrète utilisée par Django pour le chiffrement des données sensibles.
* **DEBUG**: Paramètre qui active ou désactive le mode de débogage de l'application. Doit être défini sur `False` en production.
* **ALLOWED_HOSTS**: Liste des hôtes autorisés à accéder à l'application.
* **CORS_ALLOWED_ORIGINS**: Liste des origines autorisées pour les requêtes CORS.
* **ENVIRONMENT**: Environnement dans lequel l'application est exécutée (permet de définir quel type de base de données est utilisé.

### Fichier `.env` (frontend)

* **VITE_API_LINK**: Lien de l'API utilisé par l'application frontend.