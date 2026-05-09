# Déploiement sur Railway

## Instructions de déploiement

### 1. Prérequis
- Compte Railway (https://railway.app)
- Abonnement Hobby ($5/mois)
- Repository GitHub avec ce projet

### 2. Déploiement automatique

1. Allez sur https://railway.app/dashboard
2. Cliquez sur **"New Project"**
3. Sélectionnez **"Deploy from GitHub repo"**
4. Connectez votre compte GitHub
5. Sélectionnez le repository `idwife-testimonies`
6. Cliquez sur **"Deploy"**

### 3. Configuration des variables d'environnement

Une fois le projet créé sur Railway, allez à **Settings** et configurez :

```
DATABASE_URL=mysql://user:password@host:port/database
JWT_SECRET=votre-clé-secrète-aléatoire
VITE_APP_ID=votre-app-id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://oauth.manus.im
BUILT_IN_FORGE_API_KEY=votre-clé-api
BUILT_IN_FORGE_API_URL=votre-url-api
VITE_FRONTEND_FORGE_API_KEY=votre-clé-frontend
VITE_FRONTEND_FORGE_API_URL=votre-url-frontend
OWNER_NAME=votre-nom
OWNER_OPEN_ID=votre-open-id
VITE_ANALYTICS_ENDPOINT=votre-endpoint
VITE_ANALYTICS_WEBSITE_ID=votre-website-id
```

### 4. Déploiement

- Railway détectera automatiquement `package.json` et `Procfile`
- Il va installer les dépendances avec `pnpm install`
- Builder l'application avec `pnpm build`
- Lancer le serveur avec `node dist/index.js`

### 5. Accéder à votre application

Une fois le déploiement terminé, Railway vous donnera une URL publique :
```
https://your-project-name.railway.app
```

## Troubleshooting

### Le déploiement échoue
- Vérifiez que toutes les variables d'environnement sont configurées
- Vérifiez que la base de données est accessible
- Consultez les logs dans Railway Dashboard

### L'application est lente
- Vérifiez la limite de ressources sur Railway
- Augmentez les ressources si nécessaire (payant)

### Erreurs de base de données
- Vérifiez que `DATABASE_URL` est correcte
- Assurez-vous que la base de données est accessible depuis Railway
- Vérifiez les permissions de la base de données

## Support

Pour plus d'aide, consultez la documentation Railway :
https://docs.railway.app/
