# 👑 Guide Administrateur Pinteract

## Table des matières

1. [Accès Admin](#accès-admin)
2. [Tableau de bord](#tableau-de-bord)
3. [Gestion des inscriptions](#gestion-des-inscriptions)
4. [Gestion des campagnes](#gestion-des-campagnes)
5. [Statistiques](#statistiques)
6. [Gestion des retraits](#gestion-des-retraits)
7. [Logs d'audit](#logs-daudit)
8. [Paramètres](#paramètres)

---

## Accès Admin

### Identifiants par défaut

```
E-mail : admin@pinteract.tn
Mot de passe : Admin@Pinteract2026
```

### Connexion

1. Ouvrir https://votre-domaine.com/auth/login
2. Entrer les identifiants admin
3. Cliquer "Connexion"
4. Redirection automatique vers `/admin/dashboard`

### Sécurité

⚠️ **IMPORTANT EN PRODUCTION** :
- Changer le mot de passe admin immédiatement
- Utiliser une authentification à 2 facteurs (2FA)
- Restreindre l'accès par IP (firewall)
- Auditer régulièrement les logs d'accès

---

## Tableau de bord

### Vue d'ensemble

Affiche les KPIs en temps réel :

```
┌────────────────────────────────────────────────────┐
│  Pinteract Admin Dashboard                         │
├──────────────┬──────────────┬──────────────────────┤
│ Annonceurs   │ Citoyens     │ En attente approbation
│ 42           │ 1,234        │ 8
├──────────────┼──────────────┼──────────────────────┤
│ Campagnes    │ Gains totaux │ Revenus platefor.
│ 15           │ €45,230      │ €2,350
└──────────────┴──────────────┴──────────────────────┘
```

### Actions rapides

- 🔍 Voir inscriptions en attente
- 📢 Valider campagnes
- 💰 Approuver retraits
- 📊 Consulter statistiques
- 📄 Télécharger logs

---

## Gestion des inscriptions

### Processus

1. **Utilisateur remplit formulaire d'inscription**
   - Email
   - Mot de passe
   - Rôle (Entrepreneur ou Citoyen)
   - Données spécifiques au rôle

2. **Admin reçoit notification**
   - Email d'alerte
   - Badge sur le dashboard

3. **Admin valide/rejette**
   - Vérifier informations
   - Cliquer "Approuver" ou "Rejeter"
   - Ajouter commentaire (optionnel)

### Critères de validation

#### Entrepreneur/Annonceur
- ✅ Email valide et unique
- ✅ Entreprise identifiable
- ✅ Données complètes
- ✅ Pas de contenu dupliqué

#### Citoyen
- ✅ Email valide
- ✅ Age >= 18 ans (si applicable)
- ✅ Pays autorisé
- ✅ Pas de compte existant

### Actions

```bash
# Approuver une inscription
Clique sur "Approuver" → Confirmation → Email envoyé à l'utilisateur

# Rejeter une inscription
Clique sur "Rejeter" → Optionnel: ajouter raison → Email envoyé

# Bloquer un compte
Clique sur "Bloquer" → Le compte ne peut plus se connecter
```

---

## Gestion des campagnes

### Workflow de campagne

```
┌──────────────────────────┐
│  en_attente              │ ← Soumise par entrepreneur
└──────────────┬───────────┘
         │ Admin valide/rejette
         ↓
    ┌──────────────────┐
    │  validée         │
    └──────────┬───────┘
         │ Entrepreneur publie
         ↓
    ┌──────────────────┐
    │  publiée         │
    └──────────┬───────┘
         │ Durée/objectif atteint
         ↓
    ┌──────────────────┐
    │  terminée        │
    └──────────────────┘
```

### Validation de campagne

**Onglet : Campagnes → En attente**

1. Consulter détails :
   - Titre et description
   - Budget et pack
   - Vidéo (aperçu)
   - Zone géographique
   - Date de début/fin

2. Vérifier critères :
   - ✅ Contenu approprié
   - ✅ Budget réaliste
   - ✅ Vidéo de qualité acceptable
   - ✅ Zone géographique valide

3. Action :
   - **Approuver** : Campagne dans "Validées"
   - **Rejeter** : Inclure raison de rejet
   - **Demander info** : Message à l'entrepreneur

### Statistiques de campagne

Une fois publiée, voir :
- 📊 Nombre de scans (Pool A)
- 📊 Nombre d'accès web (Pool B)
- 💰 Revenu généré
- 👥 Citoyens engagés
- ⏱️ Durée restante

---

## Statistiques

### Dashboard global

**Métriques affichées** :

```
📈 CROISSANCE
  └─ Utilisateurs par jour
  └─ Campagnes par semaine
  └─ Transactions par jour

💰 FINANCES
  └─ Revenu total plateforme
  └─ Paiements effectués
  └─ Paiements en attente
  └─ Commission prélevée

👥 UTILISATEURS
  └─ Entrepreneurs
  └─ Citoyens
  └─ Utilisateurs actifs
  └─ Utilisateurs inactifs (30j+)

📢 CAMPAGNES
  └─ Actives
  └─ Terminées
  └─ Succès rate
  └─ ROI moyen
```

### Filtrage

- Par date (jour, semaine, mois, année)
- Par type d'utilisateur
- Par géographie
- Par pack de campagne

### Export

```bash
# Télécharger rapport en CSV
Clique sur "Exporter" → Choix format → Téléchargement

# Formats disponibles
- CSV (tableur)
- PDF (rapport formel)
- JSON (API/intégration)
```

---

## Gestion des retraits

### Demandes de retrait

**Onglet : Retraits → En attente**

Chaque citoyen peut demander un retrait de son portefeuille.

### Processus

1. **Citoyen demande retrait**
   - Montant
   - Méthode (Virement bancaire, PayPal, e-wallet)
   - Données bancaires

2. **Admin reçoit notif**
   - Email alert
   - Badge dashboard

3. **Admin valide**
   - Vérifier montant >= minimum (ex: 5€)
   - Vérifier données bancaires
   - Approuver ou rejeter

4. **Paiement effectué**
   - Intégration automatique Stripe/PayPal
   - Email confirmation à citoyen
   - Historique enregistré

### Validation

```bash
✅ Approuver retrait
   → Initier paiement
   → Email confirmation
   → Historique mis à jour

❌ Rejeter retrait
   → Retour de l'argent au portefeuille
   → Email explication
   → Historique mis à jour
```

### Litige/Annulation

En cas de problème :

1. Cliquer "Annuler retrait"
2. Montant retourné au portefeuille
3. Email envoyé au citoyen
4. Log d'audit enregistré

---

## Logs d'audit

### Visualisation

**Onglet : Paramètres → Logs d'audit**

Affiche l'historique complet des actions :

```
TIMESTAMP    | ACTION                 | UTILISATEUR      | DÉTAILS
2026-06-20   | Approuve inscription   | admin@pinteract  | entrepreneur123@email.com
2026-06-20   | Publie campagne        | admin@pinteract  | Campagne #42 - "Promo Été"
2026-06-20   | Approuve retrait       | admin@pinteract  | Citoyen #567 - 25€
```

### Filtrage

- Par type d'action
- Par utilisateur
- Par date (intervalle)
- Par statut (réussi/échoué)

### Export

```bash
Clique "Exporter logs" → CSV/JSON → Téléchargement
```

### Conformité

Les logs sont conservés :
- **Durée minimum** : 1 an
- **Chiffrement** : AES-256
- **Backup** : Quotidien
- **Accès** : Restreint admin uniquement

---

## Paramètres

### Configuration générale

**Onglet : Paramètres → Général**

```
Nom plateforme        : Pinteract
URL publique          : https://votre-domaine.com
Email de support      : support@pinteract.tn
Zones géographiques   : TN, FR, BE, CH...
```

### Pool de distribution

**Onglet : Paramètres → Pool A/B**

```
Pool A (fixe)
  └─ Taux              : 0,00025%
  └─ Seuil activation  : 1 scan

Pool B (dégressif)
  └─ Taux base         : 0,0001%
  └─ Seuil activation  : 10,001 scans
  └─ Formule asympt.   : Configurable
```

### Commission

**Onglet : Paramètres → Commissions**

```
Commission plateforme      : 5% des gains
Commission parrainage      : 10% (à l'entrepreneur)
Frais de retrait           : 0.5€ fixe + 1%
Délai de paiement          : 24-48h
```

### Sécurité

**Onglet : Paramètres → Sécurité**

```
Authentification 2FA       : Activer/Désactiver
Whitelist IP admin         : Ajouter/Retirer IPs
Expiration session         : 30 minutes
Chiffrement données        : AES-256
SSL/TLS                    : Toujours activé
```

### Notifications

**Onglet : Paramètres → Notifications**

```
✅ Email admin - Nouvelle inscription
✅ Email admin - Campagne en attente
✅ Email entrepreneur - Campagne approuvée
✅ Email citoyen - Retrait approuvé
✅ Slack webhook - Statistiques quotidiennes
✅ SMS alert - Problèmes critiques
```

---

## Support

- 📧 Email: support@pinteract.tn
- 💬 Chat: Intégré sur le dashboard
- 📞 Phone: +216 XXXX XXXX
- 🐛 Bugs: Créer issue sur GitHub

---

**Document version 1.0 - Juin 2026**
