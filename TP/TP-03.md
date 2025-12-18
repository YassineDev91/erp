# TP 03 - Introduction à Odoo : Workflow Achat-Stock-Vente

**Module :** Systèmes d'Information et ERP  
**Niveau :** DI-CAPI3  
**Évaluation :** Automatique via module (configuration + scénarios)

---

## 🎯 Objectifs du TP

À l'issue de ce TP, vous serez capable de :

1. **Installer** un environnement Odoo opérationnel (Docker)
2. **Configurer** un système ERP complet (produits, partenaires, stock)
3. **Manipuler** le workflow Achat-Stock-Vente dans Odoo
4. **Réagir** à des événements imprévus en contexte ERP réel

---

## ⚠️ Important : Système d'évaluation automatique

Un **module d'évaluation** sera installé à la fin du TP. Ce module :
-  Vérifie que votre configuration est conforme (produits, partenaires, stock)
-  Déclenche des événements imprévus aléatoires
-  Calcule automatiquement votre note (configuration + réactivité)
-  Mesure votre temps de réaction et exactitude des manipulations

**Il est donc crucial de suivre les spécifications exactes de configuration.**

---

## Partie 1 : Installation Odoo 

### Objectif
Avoir un environnement Odoo 19 Community fonctionnel avec PostgreSQL.

### Méthode recommandée : Docker

#### Étape 1.1 : Préparer l'environnement

Créez un répertoire de travail :
```bash
mkdir ~/odoo-tp-seance3
cd ~/odoo-tp-seance3
mkdir addons
```

#### Étape 1.2 : Créer le fichier docker-compose.yml

Créez un fichier `docker-compose.yml` avec le contenu suivant :

```yaml
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: odoo
      POSTGRES_PASSWORD: odoo
      POSTGRES_DB: postgres
    volumes:
      - odoo-db:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  odoo:
    image: odoo:19.0
    depends_on:
      - db
    ports:
      - "8069:8069"
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo
    volumes:
      - odoo-data:/var/lib/odoo
      - ./addons:/mnt/extra-addons

volumes:
  odoo-db:
  odoo-data:
```

#### Étape 1.3 : Lancer les conteneurs

```bash
docker-compose up -d
```

**Vérification :** Les deux conteneurs doivent être démarrés (db et odoo).

#### Étape 1.4 : Accéder à Odoo

1. Ouvrez votre navigateur : **http://localhost:8069**
2. Première connexion = création de base de données
3. Remplissez le formulaire :
   - **Database Name :** `erp_tp_seance3`
   - **Email :** votre email étudiant
   - **Password :** choisir un mot de passe
   - **Language :** French / Français
   - **Country :** Morocco
   - **Demo data :** ❌ **Décocher (important !)**

4. Cliquez sur **"Create database"**

⏱️ **Patientez 2-3 minutes** pendant l'initialisation.

#### Étape 1.5 : Activer les modules nécessaires

Une fois connecté :
1. Menu principal (☰) → **Applications**
2. Rechercher et **Installer** (dans l'ordre) :
   - **Achats** (Purchase)
   - **Inventaire** (Inventory / Stock)
   - **Ventes** (Sales)

**✅ Validation Phase 1 :** Vous devez voir les 3 applications installées dans le menu principal.

---

## 📦 Partie 2 : Configuration du système (25 min)

### Objectif
Créer une configuration complète et standardisée pour permettre l'évaluation automatique.

⚠️ **ATTENTION :** Respectez **exactement** les spécifications ci-dessous (noms, prix, quantités). Le module d'évaluation vérifiera la conformité.

---

### 2.1 Configuration des Produits

**Menu :** Inventaire → Produits → Produits → Créer

Créez les **4 produits suivants** :

#### Produit 1
- **Nom :** `Routeur Cisco 2901`
- **Type de produit :** Produit stockable
- **Catégorie :** Équipement Réseau
- **Prix de vente :** `18000.00`
- **Coût (Prix d'achat) :** `14000.00`
- **Unité de mesure :** Unités
- Onglet **Inventaire** :
  - **Règles de réapprovisionnement :** Configurer
    - Min Quantity : `5`
    - Max Quantity : `20`

#### Produit 2
- **Nom :** `Switch HP 24 ports`
- **Type :** Produit stockable
- **Prix de vente :** `5500.00`
- **Coût :** `4500.00`
- **Règles réappro :** Min `10`, Max `30`

#### Produit 3
- **Nom :** `Cable RJ45 Cat6 100m`
- **Type :** Produit stockable
- **Prix de vente :** `400.00`
- **Coût :** `250.00`
- **Règles réappro :** Min `15`, Max `50`

#### Produit 4
- **Nom :** `Onduleur APC 1500VA`
- **Type :** Produit stockable
- **Prix de vente :** `2200.00`
- **Coût :** `1500.00`
- **Règles réappro :** Min `3`, Max `15`

**✅ Validation :** Vous devez avoir exactement 4 produits avec les noms et prix spécifiés.

---

### 2.2 Configuration des Partenaires

**Menu :** Achats → Commandes → Fournisseur

Créez les **4 partenaires suivants** :

#### Fournisseur 1
- **Nom :** `TechnologyDistrib SARL`
- **Type :** ☑️ Fournisseur (cocher)
- **Adresse :** `123 Rue de l'Industrie, 75015 Casablanca, Maroc`
- **Email :** `contact@techdistrib.com`
- **Téléphone :** `+212 6 10 20 30 40`

#### Fournisseur 2
- **Nom :** `ElectricSupply`
- **Type :** ☑️ Fournisseur
- **Adresse :** `45 Avenue des Technologies, Casablanca, Maroc`
- **Email :** `ventes@electricsupply.com`
- **Téléphone :** `+212 6 11 22 33 44`

**Menu :** Ventes → Commandes → Clients

#### Client 1
- **Nom :** `Entreprise Emeraude`
- **Type :** ☑️ Client (cocher)
- **Adresse :** `78 Boulevard Palestine, Casablanca, Maroc`
- **Email :** `comptabilite@Emeraude-sa.com`
- **Conditions de paiement :** 30 jours

#### Client 2
- **Nom :** `SARL Oasis Electrique`
- **Type :** ☑️ Client
- **Adresse :** `12 Rue Sidi maarouf, Casablanca, Maroc`
- **Email :** `contact@oasis-elec.com`
- **Conditions de paiement :** 15 jours

**✅ Validation :** 2 fournisseurs + 2 clients configurés avec les noms exacts.

---

### 2.3 Vérification Stock Initial

**Menu :** Inventaire → Produits → Produits

Pour chaque produit, vérifiez que :
- **Quantité en stock :** `0`
- **Quantité prévue :** `0`

Si des quantités existent, les remettre à zéro via un ajustement d'inventaire :
- Inventaire → Opérations → Ajustements d'inventaire

**✅ Validation Phase 2 :** 4 produits, 4 partenaires, stock initial = 0 partout.

---

## 🔄 Partie 3 : Simulation du Workflow (30 min)

### Objectif
Exécuter un cycle complet Achat → Réception → Vente → Livraison et observer les automatisations d'Odoo.

---

### 3.1 Cycle Achat → Réception

#### Mission 3.1.1 : Créer une commande d'achat

**Menu :** Achats → Commandes → Créer

- **Fournisseur :** TechnologyDistrib SARL
- **Date de commande :** Aujourd'hui
- **Lignes de commande :**
  - Routeur Cisco 2901 : Quantité `10`
  - Switch HP 24 ports : Quantité `15`
  - Cable RJ45 Cat6 100m : Quantité `25`

**Actions :**
1. Sauvegarder le brouillon
2. Observer le **montant total** (devrait être : 10×800 + 15×350 + 25×45 = ?)
3. **Confirmer la commande** (bouton)

**❓ Question de réflexion :** Que s'est-il passé au niveau du statut ? Quel bouton est apparu ?

#### Mission 3.1.2 : Réceptionner la marchandise

1. Depuis la commande d'achat, cliquez sur le bouton **"Réception"** (ou badge indiquant "À recevoir")
2. Vérifiez les quantités à recevoir
3. **Validez** la réception

**❓ Challenge :** Vérifiez que le stock a été mis à jour. Où regarder ?

**✅ Validation :** Stock doit afficher : Routeur=10, Switch=15, Cable=25

---

### 3.2 Cycle Vente → Livraison (Commande 1)

#### Mission 3.2.1 : Créer une commande de vente

**Menu :** Ventes → Commandes → Créer

- **Client :** Entreprise Emeraude SA
- **Date de commande :** Aujourd'hui
- **Lignes de commande :**
  - Routeur Cisco 2901 : Quantité `3`
  - Switch HP 24 ports : Quantité `5`

**Actions :**
1. Sauvegarder
2. Observer le **montant total**
3. **Confirmer la vente**

**❓ Question :** Odoo a-t-il vérifié le stock disponible avant de confirmer ?

#### Mission 3.2.2 : Livrer la marchandise

1. Depuis la commande de vente, accédez à la **livraison** (badge "À livrer")
2. Vérifiez les quantités
3. **Validez** la livraison

**❓ Challenge :** Calculez mentalement le stock restant avant de vérifier dans Odoo.

**✅ Validation :** Stock doit afficher : Routeur=7, Switch=10, Cable=25 (inchangé)

---

### 3.3 Test de Réservation (Commande 2)

#### Mission 3.3.1 : Créer une deuxième commande client

**Menu :** Ventes → Commandes → Créer

- **Client :** SARL Oasis Electrique
- **Lignes :**
  - Routeur Cisco 2901 : Quantité `4`
  - Onduleur APC 1500VA : Quantité `2`

**Actions :**
1. **Confirmer** la commande
2. **NE PAS LIVRER** pour l'instant

#### Mission 3.3.2 : Observer la réservation de stock

**Menu :** Inventaire → Produits → Produits

Pour le **Routeur Cisco 2901**, observez :
- Quantité en stock (On Hand) : ?
- Quantité réservée (Reserved) : ?
- Quantité disponible (Available) : ?

**❓ Challenge :** Que se passerait-il si un troisième client commande 5 routeurs maintenant ?

**⚠️ Problème :** Vous venez de constater que l'Onduleur a un stock = 0. Que faire ?

**Mission :** Créez une commande d'achat express pour recevoir 10 onduleurs du fournisseur ElectricSupply, puis réceptionnez-les.

**✅ Validation :** Une fois fait, livrez la commande de SARL Oasis Electrique.

---

### 3.4 Analyse et Traçabilité

#### Mission 3.4.1 : Consulter l'historique des mouvements

**Menu :** Inventaire → Rapports (ou Analyse) → Historique des mouvements de stock

**Tâche :** Identifiez tous les mouvements pour le produit "Routeur Cisco 2901" :
- Combien de lignes apparaissent ?
- Quelles sont les quantités (+ et -) ?
- D'où viennent les mouvements (fournisseur, client) ?

#### Mission 3.4.2 : Calculer la valorisation du stock

La valorisation des stocks est une procédure comptable essentielle qui permet de calculer la valeur du stock disponible. Une fois déterminé, le montant de la valorisation des stocks est ensuite compté dans la valeur globale de l’entreprise.


**Menu :** Inventaire → Rapports → Valorisation du stock

**Tâche :** Calculez manuellement la valorisation totale de votre stock actuel :
- Routeur : ___ unités × 18000 = ___MAD
- Switch : ___ unités × 4500 = ___MAD
- Cable : ___ unités × 400 = ___MAD
- Onduleur : ___ unités × 2200 = ___MAD
- **Total valorisation :** ___MAD

**❓ Challenge :** Ce montant correspond-il au rapport d'Odoo ? Si différence, pourquoi ?

**✅ Validation Phase 3 :** Workflow complet exécuté, stocks cohérents, traçabilité comprise.

---

## 🎯 Partie 4 : Évaluation Automatique (15 min)

### 4.1 Installation du Module d'Évaluation

#### Étape 4.1.1 : Copier le module

```bash
# Depuis votre machine hôte, placez-vous sur ~/odoo-tp-seance3/addons/
git clone https://github.com/YassineDev91/eval-erp.git
```

#### Étape 4.1.2 : Redémarrer Odoo

```bash
cd ~/odoo-tp-seance3
docker-compose restart odoo
```

#### Étape 4.1.3 : Activer le module

1. Menu → **Applications**
2. Cliquez sur **"Mettre à jour la liste des applications"** (coin haut)
3. Recherchez : `Evaluation`
4. Installez le module **"Évaluation ERP - TP Séance 3"**

---

### 4.2 Lancement de l'Évaluation

#### Étape 4.2.1 : Vérification de la configuration

**Menu :** Évaluation TP → Vérifier Configuration

Le module vérifie automatiquement :
- ✅ 4 produits avec noms et prix exacts
- ✅ 4 partenaires (2 fournisseurs, 2 clients)
- ✅ Cohérence des stocks
- ✅ Workflow exécuté (au moins 1 achat et 1 vente)

Si des erreurs apparaissent, corrigez-les avant de continuer.

---

#### Étape 4.2.2 : Démarrer le scénario d'évaluation

**Menu :** Évaluation TP → Démarrer Scénario

**⚠️ IMPORTANT :**
- Vous allez recevoir **3 événements imprévus** aléatoires
- Chaque événement nécessite une action dans Odoo
- Le module mesure votre **temps de réaction** et **exactitude**


---

## 📊 Grille d'Évaluation Récapitulative

| Critère | Points | Détail |
|---------|--------|--------|
| **Configuration produits** | 3 pts | 4 produits conformes (noms, prix) |
| **Configuration partenaires** | 2 pts | 2 fournisseurs + 2 clients conformes |
| **Workflow achat** | 2 pts | Commande créée, confirmée, réceptionnée |
| **Workflow vente** | 2 pts | Commande créée, confirmée, livrée |
| **Cohérence stocks** | 1 pt | Stocks exacts après opérations |
| **Événement 1** | 3 pts | Action correcte, temps < seuil |
| **Événement 2** | 3 pts | Action correcte, temps < seuil |
| **Événement 3** | 3 pts | Action correcte, temps < seuil |
| **Bonus créativité** | 1 pt | Solution optimale non évidente |
| **TOTAL** | **20 pts** | |

---



---

## 🔧 Dépannage

### Problème : Odoo ne démarre pas
```bash
# Vérifier les logs
docker-compose logs odoo

# Redémarrer proprement
docker-compose down
docker-compose up -d
```

### Problème : Module d'évaluation introuvable
```bash
# Vérifier que le module est bien copié
ls ~/odoo-tp-seance3/addons/module_evaluation_erp/

# Vérifier les permissions
chmod -R 755 ~/odoo-tp-seance3/addons/
```

### Problème : Stock incohérent
- Menu → Inventaire → Configuration → Ajustements d'inventaire
- Créer un ajustement pour corriger les quantités
- Valider l'ajustement

### Problème : Impossible de confirmer une vente (stock insuffisant)
- Vérifiez le stock **disponible** (pas juste le stock physique)
- Créez une commande d'achat pour réapprovisionner
- Réceptionnez la marchandise
- Retentez la vente


---


## ✅ Checklist Finale de Validation

Avant de soumettre votre travail, vérifiez :

- [ ] Odoo 19 installé et opérationnel
- [ ] 4 produits créés avec noms et prix exacts
- [ ] 2 fournisseurs + 2 clients créés
- [ ] Au moins 1 cycle Achat complet (commande → réception)
- [ ] Au moins 2 cycles Vente complets (commande → livraison)
- [ ] Stocks cohérents et traçables
- [ ] Module d'évaluation installé
- [ ] Scénario d'évaluation complété
- [ ] Note globale ≥ 15/20

---

**Fin du TP 03**


**Bon courage ! 🚀**

