# Biketeam documentation

## Intégration Mapbox

Il est fortement recommandé d'utiliser l'intégration Mapbox pour avoir des fonds de carte plus propre. Pour cela, créer un compte sur Mapbox et récupérer l'API token.

Dans l'administration Biketeam section Intégration, saisissez le token Mapbox.

## Intégration Facebook

L'intégration avec Facebook permet d'envoyer vers un flux facebook les rides et les publications de biketeam.

Pour cela, il est nécessaire de s'inscrire au programme [Facebook developers](https://developers.facebook.com/) et de suivre les étapes suivantes.

### Déclarer une application

Appuyer sur le bouton "Créer une app" pour la déclarer dans facebook. Saisir un nom et un type.

### Facebook login

Dans les produits de l'Application, ajouter le produit Facebook Login.
Dans les paramètres de Facebook login, saisir le champ "URI de redirection OAuth valides" en suivant le template `https://domain.com/admin/integration/facebook/login` (en remplaçant https://domain.com par votre domaine)

### Notez le appId et le appSecret

Dans les paramètres généraux de l'application, notez les champs 
* Identifiant de l’application
* Clé secrète

### Obtenez l'ID de la page cible

Notez l'ID de votre page Facebook où seront publiés les contenus ([Aide](https://www.facebook.com/help/1503421039731588))

### Configurez Facebook dans Biketeam

Dans l'administration de Biketeam, dans la section Integration.

1. Commencez par saisir le AppID et le AppSecret noté plus haut
2. Cliquer ensuite sur le bouton "Connexion avec Facebook" et autorisez l'application
3. Saisissez enfin l'ID de la page facebook

C'est terminé. Les contenus seront publiés sur la page Facebook ciblée.