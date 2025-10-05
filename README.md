# 🏢 Système de Gestion d'Entreprise - Aramco SA

Une application web complète de gestion d'entreprise pour Aramco SA, basée à Niamey, Niger. Ce système vise à remplacer les processus manuels basés sur Excel par une solution centralisée, sécurisée et performante.

## 📋 Contexte du Projet

**Entreprise :** Aramco SA  
**Localisation :** Niamey, Niger  
**Devise :** Franc CFA (FCFA)  
**Langue :** Français (par défaut)  

## 🎯 Objectifs

- Centraliser les processus de gestion
- Automatiser les workflows d'approbation
- Fournir des tableaux de bord en temps réel
- Améliorer la prise de décision avec des données précises
- Sécuriser l'accès aux informations sensibles

## 🏗️ Architecture Technique

### Stack Principal
- **Framework :** Next.js 15 avec App Router
- **Langage :** TypeScript 5
- **Base de données :** SQLite avec Prisma ORM
- **Authentification :** NextAuth.js
- **Styling :** Tailwind CSS 4 avec shadcn/ui
- **Graphiques :** Recharts
- **Formulaires :** React Hook Form avec Zod

### Modules Développés

#### ✅ Module 1 : Tableau de Bord
- Indicateurs clés de performance (KPIs)
- Graphiques dynamiques et statistiques
- Alertes et notifications
- Activités récentes
- Personnalisation selon le rôle utilisateur

#### ✅ Module 2 : Gestion d'Achats
- **Fournisseurs :** Gestion complète avec évaluation
- **Demandes d'Achat :** Workflow de validation multi-niveaux
- **Bons de Commande :** Génération et suivi des livraisons
- **Inventaire :** Gestion des stocks avec alertes automatiques

#### ✅ Module 3 : Budgets
- Définition des budgets par département
- Suivi en temps réel de la consommation
- Graphiques de visualisation budgétaire
- Alertes de dépassement

#### ✅ Module 4 : Ressources Humaines
- **Gestion du Personnel :** Dossiers employés et informations
- **Gestion des Congés :** Demandes, validation et suivi
- **Paie :** Bulletins de salaire et traitement
- **Évaluations :** Performance et développement

#### ✅ Module 5 : Fiscalité et Impôts
- **Déclarations Fiscales :** TVA, impôts, taxes
- **Suivi des Échéances :** Alertes et rappels
- **Calcul Automatique :** Formules et simulations
- **Archivage :** Historique des déclarations

#### ✅ Module 6 : Rapports
- **Génération Personnalisée :** Modèles configurables
- **Export Multiple :** PDF, Excel, CSV
- **Graphiques Dynamiques :** Visualisations interactives
- **Filtrage Avancé :** Par période, département, type

#### ✅ Module 7 : Archives
- **Archivage Documentaire :** Stockage sécurisé avec politiques de rétention
- **Politiques de Rétention :** Règles configurables par catégorie
- **Recherche Avancée :** Recherche plein texte et filtrage
- **Audit de Conformité :** Suivi de la conformité et alertes

#### ✅ Module 8 : Paramètres
- **Préférences Utilisateur :** Profil, langue, thème, notifications
- **Configuration Système :** Paramètres globaux et maintenance
- **Sécurité :** Politiques de mot de passe, 2FA, audit
- **Sauvegarde et Restauration :** Gestion des backups automatiques

## 👥 Rôles et Permissions

### Rôles Utilisateurs
1. **ADMINISTRATEUR** : Gestion technique du système
2. **DIRECTEUR_GENERAL (DG)** : Accès métier complet
3. **CHEF_DEPARTEMENT** : Supervision départementale
4. **EMPLOYE** : Accès de base pour la création de demandes

### Droits d'Accès
- **Tableau de Bord :** Tous les rôles (données filtrées)
- **Gestion d'Achats :** Tous les rôles (permissions variées)
- **Budgets :** DG, Chef Département, Administrateur
- **Ressources Humaines :** DG, Administrateur (congés pour tous)
- **Fiscalité et Impôts :** DG, Administrateur
- **Rapports :** DG, Chef Département, Administrateur
- **Archives :** DG, Administrateur
- **Paramètres :** Administrateur uniquement

## 🚀 Installation et Démarrage

### Prérequis
- Node.js 18+ 
- npm ou yarn

### Installation

```bash
# Cloner le projet
git clone <repository-url>
cd aramco-management-system

# Installer les dépendances
npm install

# Configurer la base de données
npm run db:push

# Générer le client Prisma
npm run db:generate

# Initialiser les données de démonstration
npx tsx prisma/seed.ts
```

### Démarrage

```bash
# Démarrer le serveur de développement
npm run dev

# Vérifier la qualité du code
npm run lint

# Construire pour la production
npm run build
```

L'application sera disponible sur [http://localhost:3000](http://localhost:3000)

## 🔐 Comptes de Démonstration

| Rôle | Email | Mot de passe |
|------|-------|--------------|
| Administrateur | admin@aramco.sa | admin123 |
| Directeur Général | dg@aramco.sa | dg123 |
| Chef Département | chef@aramco.sa | chef123 |
| Employé | employe@aramco.sa | emp123 |

## 📊 Base de Données

### Schéma Principal
- **Users** : Gestion des utilisateurs et rôles
- **Departments** : Structure organisationnelle
- **Suppliers** : Fournisseurs et contrats
- **PurchaseRequests** : Demandes d'achat et workflow
- **PurchaseOrders** : Bons de commande
- **InventoryItems** : Gestion des stocks
- **Budgets** : Suivi budgétaire
- **Approvals** : Workflow d'approbation

### Relations Clés
- Un utilisateur appartient à un département
- Un département a un manager
- Les demandes d'achat appartiennent à un département
- Les bons de commande sont liés aux demandes approuvées
- Les budgets sont définis par département et par année

## 🎨 Interface Utilisateur

### Conception
- Design moderne et épuré avec shadcn/ui
- Interface responsive (mobile-first)
- Mode sombre/clair supporté
- Accessibilité WCAG 2.1

### Composants Principaux
- Tableaux de bord interactifs
- Formulaires intelligents avec validation
- Graphiques dynamiques (Recharts)
- Système d'alertes et notifications
- Navigation intuitive par module

## 🔧 Fonctionnalités Techniques

### Sécurité
- Authentification sécurisée avec NextAuth.js
- Middleware de protection des routes
- Validation des entrées avec Zod
- Hashage des mots de passe

### Performance
- Optimisation Next.js 15
- Code splitting automatique
- Images optimisées avec Sharp
- Base de données SQLite optimisée

### Internationalisation
- Support multilingue préconfiguré
- Français (par défaut), Anglais, Arabe
- Formatage des dates et nombres localisés

## 📱 Navigation

### Structure des URLs
- `/` : Page d'accueil avec tableau de bord
- `/dashboard` : Tableau de bord détaillé
- `/achats` : Module gestion des achats
- `/achats/fournisseurs` : Gestion des fournisseurs
- `/achats/demandes` : Demandes d'achat
- `/achats/commandes` : Bons de commande
- `/achats/inventaire` : Gestion des stocks
- `/budgets` : Module budgétaire
- `/rh` : Module ressources humaines
- `/rh/conges` : Gestion des congés
- `/rh/paie` : Gestion de la paie
- `/rh/personnel` : Gestion du personnel
- `/rh/evaluations` : Évaluations performance
- `/fiscalite` : Module fiscalité et impôts
- `/rapports` : Module rapports et export
- `/archives` : Module archives documentaires
- `/parametres` : Module paramètres système
- `/auth/signin` : Page de connexion

## 🔄 Workflows Métier

### Workflow d'Achat
1. **Création** : Employé crée une demande
2. **Validation** : Chef de département approuve/réfute
3. **Confirmation** : DG valide les demandes importantes
4. **Transformation** : Génération du bon de commande
5. **Livraison** : Suivi et réception
6. **Inventaire** : Mise à jour automatique des stocks

### Workflow Budgétaire
1. **Définition** : DG crée les budgets annuels
2. **Allocation** : Répartition par département
3. **Suivi** : Monitoring en temps réel
4. **Alertes** : Notifications de dépassement
5. **Rapports** : Export et analyse

## 🚨 Gestion des Erreurs

### Types d'Erreurs Gérées
- Erreurs de validation (formulaire)
- Erreurs d'authentification
- Erreurs de base de données
- Erreurs réseau
- Erreurs de permissions

### Stratégie de Gestion
- Messages d'erreur clairs et informatifs
- Journaux d'audit complets
- Mode dégradation gracieuse
- Notifications utilisateur appropriées

## 📈 Monitoring et Analytics

### Indicateurs Suivis
- Utilisation par module
- Performance des workflows
- Temps de réponse
- Taux d'approbation
- Consommation budgétaire

## 🔮 Évolutions Futures

### Améliorations Techniques
- Notifications par email
- Export PDF/CSV avancé
- API mobile
- Intégrations tierces
- Analytics avancés
- Intelligence artificielle pour les prévisions
- Tableaux de bord personnalisables avancés

## 🤝 Contribution

### Normes de Code
- TypeScript strict
- Components React fonctionnels
- Tests unitaires obligatoires
- Documentation complète

### Processus de Déploiement
- Branch protection
- Revue de code obligatoire
- Tests automatisés
- Déploiement continu

## 📞 Support

### Contact Technique
- Email : support@aramco.sa
- Téléphone : +227 XX XX XX XX
- Documentation : [Wiki interne]

### Heures de Support
- Lundi - Vendredi : 8h - 18h
- Samedi : 9h - 13h
- Dimanche : Fermé

## 📄 Licence

Ce projet est la propriété exclusive d'Aramco SA. Tous droits réservés © 2024.

---

**Développé avec ❤️ pour Aramco SA**  
*Niamey, Niger*