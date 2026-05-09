# Plateforme de Collecte de Témoignages - JMSF 2026 - TODO

## Architecture et Base de Données
- [x] Schéma Drizzle : table `testimonies` avec champs (id, name, role, text, photoUrl, status, createdAt, updatedAt, userId)
- [x] Schéma Drizzle : rôles enum (étudiante Licence, étudiante Master, enseignante, sage-femme clinique)
- [x] Schéma Drizzle : statut enum (en attente, approuvé)
- [x] Migration SQL générée et appliquée

## Backend (tRPC Procedures)
- [x] Procedure: `testimonies.submit` (public) - soumettre un nouveau témoignage
- [x] Procedure: `testimonies.list` (public) - lister les témoignages approuvés
- [x] Procedure: `testimonies.listPending` (protected admin) - lister les témoignages en attente
- [x] Procedure: `testimonies.approve` (protected admin) - approuver un témoignage avec vérification d'existence
- [x] Procedure: `testimonies.reject` (protected admin) - rejeter un témoignage avec vérification d'existence
- [x] Notification au propriétaire à chaque nouveau témoignage

## Frontend - Pages et Composants
- [x] Page d'accueil (Home.tsx) - présentation élégante du thème "Un million de sages-femmes de plus"
- [x] Page de soumission (SubmitTestimony.tsx) - formulaire avec validation et upload photo optionnelle
- [x] Galerie publique (Gallery.tsx) - affichage des témoignages approuvés avec photos
- [x] Interface d'administration (AdminPanel.tsx) - modération avec gestion complète d'erreurs
- [x] Mode présentation (PresentationMode.tsx) - diaporama plein écran avec gestion fullscreen robuste
- [x] Routes configurées dans App.tsx

## Design et Styling
- [x] Palette de couleurs élégante et raffinée (rose, bleu, slate, pourpre, ambre)
- [x] Typographie cohérente et professionnelle
- [x] Mise en page soignée avec attention aux détails visuels
- [x] Responsive design pour tous les appareils
- [x] Mode présentation optimisé pour projection (texte large, contraste élevé)

## Fonctionnalités Avancées
- [x] Upload et stockage de photos (S3 via /api/upload)
- [x] Validation du formulaire côté client (Zod) et serveur (tRPC)
- [x] Gestion des erreurs utilisateur avec toasts
- [x] Loading states et feedback visuels (skeletons, spinners)
- [x] Accessibilité (navigation au clavier, contraste WCAG AA)

## Tests et Optimisation
- [x] Tests vitest pour les procedures tRPC (testimonies.submit, approve, reject, list, listPending)
- [x] Vérification de la page d'accueil et navigation
- [x] Vérification du mode présentation en projection
- [x] Vérification de la responsivité et design
- [x] Tous les tests vitest passent (13 tests)

## Nouvelles Fonctionnalités - Upload Média
- [x] Endpoint `/api/upload` avec multer pour photos et vidéos
- [x] Validation des fichiers (type, taille: 10MB photos, 100MB vidéos)
- [x] Upload vers S3 avec `storagePut`
- [x] Formulaire SubmitTestimony avec support photo ET vidéo
- [x] Preview des photos et vidéos dans le formulaire
- [x] Affichage des vidéos dans la galerie publique
- [x] Affichage des vidéos dans le mode présentation
- [x] Schéma Drizzle mis à jour (mediaUrl, mediaType)
- [x] Tous les tests vitest passent (13/13)

## Déploiement
- [x] Checkpoint initial (v77edc881)
- [x] Vérification finale avant publication
- [x] Checkpoint avec upload média (vf9d8e96f)

## Nouvelles Fonctionnalités - Partage sur Réseaux Sociaux
- [x] Créer un composant ShareButtons réutilisable
- [x] Implémenter les liens de partage (Facebook, Twitter/X, LinkedIn, WhatsApp, Email)
- [x] Intégrer les boutons dans la galerie publique
- [x] Intégrer les boutons dans le mode présentation
- [x] Générer des URLs de partage dynamiques avec ancres (#testimony-id)
- [x] Créer un texte de partage personnalisé avec nom et extrait du témoignage
- [x] Bouton de copie de lien avec gestion d'erreur et notification
- [x] Tous les tests vitest passent (13/13)
- [x] Checkpoint avec partage sur réseaux sociaux (v834e3c00)

## Version Statique pour GitHub Pages
- [x] Créer un fichier de données de témoignages en dur (mockData avec 6 témoignages)
- [x] Adapter les pages pour utiliser les données locales au lieu de l'API tRPC
- [x] Créer GalleryStatic.tsx et PresentationModeStatic.tsx
- [x] Créer un workflow GitHub Actions pour builder et déployer
- [x] Configurer GitHub Pages pour utiliser la branche gh-pages
- [x] Mettre à jour vite.config.ts pour GitHub Pages
- [x] Tous les tests vitest passent (13/13)
