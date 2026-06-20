# 🔮 Plateforme Pinteract

**Watch-to-Earn Digital Out-of-Home (DOOH) Platform**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D16-green)](https://nodejs.org/)
[![Code style: ESLint](https://img.shields.io/badge/Code%20style-ESLint-purple)](https://eslint.org/)

## 📋 Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Démarrage](#démarrage)
- [Documentation](#documentation)
- [Tests](#tests)
- [Déploiement](#déploiement)
- [Licence](#licence)

## 🎯 Vue d'ensemble

Pinteract est une plateforme innovante qui combine:

- 📺 **DOOH (Digital Out-of-Home)** : Acquisition d'attention via écrans géants
- 📱 **Watch-to-Earn** : Écosystème mobile rémunérisant les utilisateurs
- 💰 **Modèle publicitaire** : Marché digital en expansion (12,4 milliards d'euros)

### Acteurs principaux

1. **👑 Administrateur** : Validation des comptes et campagnes, gestion des statistiques
2. **🏢 Entrepreneur/Annonceur** : Création et gestion de campagnes publicitaires
3. **👤 Citoyen** : Visualisation de publicités et gain de revenus

## 🏗️ Architecture

```
pinteract/
├── src/
│   ├── server.js              # Point d'entrée Express
│   ├── database.js            # Initialisation SQLite + Super Admin
│   ├── middleware/
│   │   └── auth.js            # Authentification & rôles
│   ├── services/
│   │   └── distribution.js    # Moteur Pool A/B
│   └── routes/
│       ├── auth.js            # Authentification
│       ├── admin.js           # Espace Admin
│       ├── entrepreneur.js    # Espace Annonceur
│       └── citoyen.js         # Espace Citoyen
├── views/                     # Templates EJS
├── public/                    # Assets CSS/JS/Images
├── data/                      # Base de données (gitignored)
├── tests/                     # Tests unitaires & d'intégration
├── docs/                      # Documentation
└── package.json               # Dépendances Node.js
```

## 💾 Installation

### Prérequis

- Node.js >= 16.0.0
- npm >= 8.0.0
- Git

### Étapes

1. **Cloner le dépôt**

```bash
git clone https://github.com/noomenbenali-Pinteract/Plateforme-Pinteract.git
cd Plateforme-Pinteract
```

2. **Installer les dépendances**

```bash
npm install
```

3. **Configurer l'environnement**

```bash
cp .env.example .env
# Éditer .env avec vos paramètres
```

## ⚙️ Configuration

### Variables d'environnement

```env
NODE_ENV=development          # ou production
PORT=3000                     # Port du serveur
SESSION_SECRET=your-secret    # Clé de session (générer une forte en prod)
DATABASE_PATH=./data/pinteract.db
ADMIN_EMAIL=admin@pinteract.tn
ADMIN_PASSWORD=YourStrongPassword
```

### Algorithme de distribution (Pool A/B)

```javascript
// Pool A (Fixe) - Premiers 10 000 scans
Gain = G × 0,00025% × nombre_de_scans

// Pool B (Dégressif) - Au-delà de 10 000
Gain = dégressif asymptotique sur reliquat
```

## 🚀 Démarrage

### Mode développement

```bash
npm run dev
# Accéder à http://localhost:3000
```

### Mode production

```bash
npm start
```

### Comptes de test

| Rôle | Email | Mot de passe |
|------|-------|---------------|
| 👑 Admin | admin@pinteract.tn | Admin@Pinteract2026 |
| 👤 Citoyen | citoyen@test.tn | Test@12345 |

## 📚 Documentation

- [Guide Administrateur](./docs/GUIDE_ADMINISTRATEUR.md)
- [Guide Entrepreneur](./docs/GUIDE_ENTREPRENEUR.md)
- [Guide Citoyen](./docs/GUIDE_CITOYEN.md)
- [Architecture Technique](./docs/ARCHITECTURE.md)
- [API Reference](./docs/API.md)

## 🧪 Tests

```bash
# Lancer tous les tests
npm test

# Avec couverture
npm test -- --coverage

# En mode watch
npm test -- --watch
```

## 🌐 Déploiement

### Vercel

```bash
npm install -g vercel
vercel
```

### Railway

1. Connecter GitHub
2. Sélectionner ce dépôt
3. Configurer les variables d'environnement
4. Déployer

### Heroku (Legacy)

```bash
heroku login
heroku create pinteract-app
git push heroku main
```

## 🔐 Sécurité

- ✅ Hachage des mots de passe (bcryptjs)
- ✅ Sessions sécurisées
- ✅ Validation des entrées
- ✅ Protection CSRF
- ✅ Helmet pour les headers HTTP

## 📊 Métriques

- Marché DOOH : **12,4 milliards d'euros**
- Croissance vidéo : **+22% annuel**
- Utilisateurs cibles : **Citoyens + Entrepreneurs + Annonceurs**

## 🛠️ Contribution

Les contributions sont bienvenues! Veuillez:

1. Forker le dépôt
2. Créer une branche (`git checkout -b feature/amazing-feature`)
3. Commiter vos changements (`git commit -m 'Add amazing feature'`)
4. Pousser la branche (`git push origin feature/amazing-feature`)
5. Ouvrir une Pull Request

## 📞 Support

Pour toute question ou problème:

- 📧 [Email](mailto:support@pinteract.tn)
- 🐛 [Issues GitHub](https://github.com/noomenbenali-Pinteract/Plateforme-Pinteract/issues)
- 💬 [Discussions](https://github.com/noomenbenali-Pinteract/Plateforme-Pinteract/discussions)

## 📄 Licence

Ce projet est sous licence **MIT**. Voir [LICENSE](./LICENSE) pour plus de détails.

---

**Développé avec ❤️ par l'équipe Pinteract**
