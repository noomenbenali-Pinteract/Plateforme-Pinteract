# 🏗️ Architecture Technique de Pinteract

## Vue d'ensemble

Pinteract est une plateforme full-stack Node.js/Express utilisant SQLite pour la persistance des données. Elle implémente un système de distribution hybride (Pool A/B) pour la rémunération des utilisateurs.

## Stack Technologique

### Backend
- **Runtime** : Node.js (v16+)
- **Framework** : Express.js
- **Base de données** : SQLite3
- **Authentification** : bcryptjs + express-session
- **QR Codes** : qrcode

### Frontend
- **Template Engine** : EJS
- **CSS** : Bootstrap 5 + Custom CSS
- **JavaScript** : Vanilla JS + jQuery
- **Mobile** : Progressive Web App (PWA)

### DevOps
- **Versioning** : Git/GitHub
- **CI/CD** : GitHub Actions
- **Déploiement** : Vercel/Railway
- **Monitoring** : Winston Logs

## Architecture en couches

```
┌─────────────────────────────────────┐
│   Couche Présentation (Frontend)    │
│   ├─ Pages HTML/EJS                 │
│   ├─ CSS & JavaScript               │
│   └─ Responsive + PWA               │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Couche Application (Express)      │
│   ├─ Routes & Middleware            │
│   ├─ Validation & Sécurité          │
│   └─ Logique métier                 │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Couche Services                   │
│   ├─ Distribution (Pool A/B)        │
│   ├─ Authentification               │
│   └─ Génération QR                  │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Couche Données (SQLite)           │
│   ├─ Utilisateurs                   │
│   ├─ Campagnes                      │
│   ├─ Transactions                   │
│   └─ Logs d'audit                   │
└─────────────────────────────────────┘
```

## Base de données

### Schéma principal

```sql
USERS
├─ id (PK)
├─ email (UNIQUE)
├─ password (hashed)
├─ role (admin, entrepreneur, citoyen)
├─ status (pending, approved, rejected)
└─ created_at

CAMPAIGNS
├─ id (PK)
├─ entrepreneur_id (FK → USERS)
├─ title
├─ description
├─ status (en_attente, validée, publiée, terminée)
├─ price
├─ location
├─ video_url
├─ qr_code
└─ created_at

TRANSACTIONS
├─ id (PK)
├─ citoyen_id (FK → USERS)
├─ campaign_id (FK → CAMPAIGNS)
├─ amount
├─ type (scan, referral, withdrawal)
└─ created_at

WALLETS
├─ id (PK)
├─ user_id (FK → USERS)
├─ balance
├─ total_earned
└─ updated_at
```

## Moteur de Distribution Hybride

### Pool A (Fixe)
- **Activation** : Premiers 10 000 scans
- **Formule** : `Gain = G × 0,00025% × nombre_scans`
- **Avantage** : Stabilité garantie pour phase de lancement

### Pool B (Dégressif)
- **Activation** : À partir du scan 10 001
- **Formule** : Asymptotique décroissante
- **Avantage** : Maintient l'engagement long terme

### Algorithme de bascule

```javascript
if (totalScans >= POOL_THRESHOLD) {
  remainingBalance = totalPoolBalance - poolAReward
  rewardFromPoolB = calculateAsymptotic(remainingBalance, scanCount)
}
```

## Flux d'authentification

```
┌─────────┐
│ Visiteur│
└────┬────┘
     │
     ▼
┌──────────────┐
│ /auth/login  │
└────┬─────────┘
     │
     ├─ Email + Password
     │
     ▼
┌──────────────────┐
│ Vérification DB  │
└────┬─────────────┘
     │
     ├─ Email existe?
     ├─ Password correct?
     │
     ▼
┌──────────────┐
│ Session OK   │
└────┬─────────┘
     │
     ▼
┌──────────────────┐
│ Redirection Rôle │
├──────────────────┤
│ admin → /admin   │
│ entrepreneur → /e│
│ citoyen → /c     │
└──────────────────┘
```

## Flux de campagne publicitaire

```
1. CRÉATION
   Entrepreneur → Nouvelle campagne
   ↓
   - Upload vidéo
   - Choix pack (Bronze/Argent/Or/Platine)
   - Calcul prix automatique
   - Sélection géographie
   ↓
   Status: en_attente

2. VALIDATION ADMIN
   Admin → Tableau de bord campagnes
   ↓
   - Vérification données
   - Approbation/Rejet
   ↓
   Status: validée (ou rejetée)

3. PUBLICATION
   Entrepreneur → Publier
   ↓
   - Génération QR code
   - Envoi sur écrans DOOH
   - Activation tracking
   ↓
   Status: publiée

4. ENGAGEMENT CITOYEN
   Citoyen → Scanner QR ou Web
   ↓
   - Pool A/B distribution
   - Enregistrement transaction
   - Crédit portefeuille
   ↓
   Gain immédiat

5. CLÔTURE
   Durée dépassée ou Objectif atteint
   ↓
   Status: terminée
   Statistiques finales générées
```

## Sécurité

### Authentification
- Hachage bcryptjs (salage 10 rounds)
- Sessions Express (store en-mémoire ou Redis)
- Timeout de session configurable

### Autorisation
- Middleware de rôles (admin, entrepreneur, citoyen)
- Vérification per-route
- Isolation des données par utilisateur

### Protection des données
- Validation des entrées (express-validator)
- Échappement XSS (EJS)
- Helmet pour headers HTTP
- CORS configuré

## Performance

### Optimisations
- Indexation BD sur email, user_id, campaign_id
- Mise en cache des comptes approuvés
- Compression gzip
- Minification des assets

### Monitoring
- Logs structurés (Winston)
- Audit trail des actions admin
- Métriques KPI en temps réel

## Scalabilité future

1. **Cache** : Redis pour sessions + données fréquentes
2. **BD** : Migration vers PostgreSQL
3. **Queue** : Bull pour jobs asynchrones (QR, emails)
4. **API** : GraphQL en parallèle de REST
5. **Microservices** : Séparation des modules

---

**Document version 1.0 - Juin 2026**
