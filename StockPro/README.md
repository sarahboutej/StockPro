# 📦 StockPro — Application de gestion de stock

> Application Angular de gestion d'inventaire, de stocks et de commandes fournisseurs.

---

## Table des matières

- [📦 StockPro — Application de gestion de stock](#-stockpro--application-de-gestion-de-stock)
  - [Table des matières](#table-des-matières)
  - [Aperçu](#aperçu)
  - [Stack technique](#stack-technique)
  - [Prérequis](#prérequis)
  - [Installation](#installation)
  - [Lancer le projet](#lancer-le-projet)
  - [Structure du projet](#structure-du-projet)
  - [Modules fonctionnels](#modules-fonctionnels)
  - [Composants partagés](#composants-partagés)
  - [Services](#services)
    - [Core services](#core-services)
    - [Feature services](#feature-services)
  - [Modèles de données](#modèles-de-données)
  - [Routing](#routing)
  - [Gestion d'état](#gestion-détat)
  - [Variables d'environnement](#variables-denvironnement)
  - [Conventions de code](#conventions-de-code)
  - [Roadmap](#roadmap)
  - [Contribuer](#contribuer)

---

## Aperçu

StockPro est une SPA (Single Page Application) Angular permettant de gérer :

- Les **produits** et leur catalogue (catégories, fournisseurs)
- Les **niveaux de stock** en temps réel avec alertes automatiques
- Les **mouvements de stock** (entrées, sorties, transferts, pertes)
- Les **entrepôts** et leur capacité
- Les **commandes fournisseurs** et leur cycle de vie
- Les **réceptions** de marchandises
- Les **rapports** et exports de données
- La **gestion des utilisateurs** et des droits d'accès

---

## Stack technique

| Technologie | Version | Usage |
|---|---|---|
| Angular | 17+ | Framework principal |
| TypeScript | 5.x | Langage |
| Angular Material | 17+ | Composants UI |
| NgRx / Signals | — | Gestion d'état |
| RxJS | 7.x | Flux asynchrones |
| SCSS | — | Styles |
| Jest | — | Tests unitaires |
| Cypress | — | Tests e2e |

---

## Prérequis

- Node.js >= 18.x
- npm >= 9.x ou pnpm >= 8.x
- Angular CLI >= 17.x

```bash
npm install -g @angular/cli
```

---

## Installation

```bash
git clone https://github.com/votre-org/stockpro.git
cd stockpro
npm install
```

---

## Lancer le projet

```bash
# Développement
ng serve

# Avec un environnement spécifique
ng serve --configuration=staging

# Build de production
ng build --configuration=production

# Tests unitaires
ng test

# Tests e2e
ng e2e
```

L'application est accessible sur `http://localhost:4200`.

---

## Structure du projet

```
src/
├── app/
│   ├── core/                        # Singleton services, guards, intercepteurs
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   ├── api.service.ts
│   │   │   ├── notification.service.ts
│   │   │   └── store.service.ts
│   │   ├── guards/
│   │   │   └── auth.guard.ts
│   │   ├── interceptors/
│   │   │   └── token.interceptor.ts
│   │   └── core.module.ts
│   │
│   ├── shared/                      # Composants, pipes, directives réutilisables
│   │   ├── components/
│   │   │   ├── topbar/
│   │   │   ├── sidebar/
│   │   │   ├── kpi-card/
│   │   │   ├── data-table/
│   │   │   ├── search-bar/
│   │   │   ├── badge/
│   │   │   └── alert-strip/
│   │   ├── pipes/
│   │   │   └── currency-fr.pipe.ts
│   │   └── shared.module.ts
│   │
│   ├── features/                    # Modules fonctionnels (lazy-loaded)
│   │   ├── dashboard/
│   │   ├── catalogue/               # Produits + Catégories
│   │   ├── fournisseurs/
│   │   ├── stock/                   # Niveaux + Mouvements + Entrepôts
│   │   ├── achats/                  # Commandes + Réceptions
│   │   └── admin/                   # Rapports + Alertes + Utilisateurs + Paramètres
│   │
│   ├── models/                      # Interfaces TypeScript
│   │   ├── produit.model.ts
│   │   ├── stock.model.ts
│   │   ├── mouvement.model.ts
│   │   ├── commande.model.ts
│   │   ├── fournisseur.model.ts
│   │   └── user.model.ts
│   │
│   ├── app-routing.module.ts
│   └── app.module.ts
│
├── assets/
├── environments/
│   ├── environment.ts
│   └── environment.prod.ts
└── styles/
    ├── _variables.scss
    ├── _mixins.scss
    └── styles.scss
```

---

## Modules fonctionnels

Chaque module est **lazy-loaded** via le routing principal.

| Module | Route | Description |
|---|---|---|
| `DashboardModule` | `/` | Vue d'ensemble, KPIs, activité récente |
| `CatalogueModule` | `/produits`, `/categories` | Gestion du catalogue produits |
| `FournisseursModule` | `/fournisseurs` | Liste et fiche fournisseurs |
| `StockModule` | `/stock`, `/mouvements`, `/entrepots` | Niveaux, mouvements, entrepôts |
| `AchatsModule` | `/commandes`, `/receptions` | Commandes fournisseurs et réceptions |
| `AdminModule` | `/rapports`, `/alertes`, `/utilisateurs`, `/parametres` | Administration |

---

## Composants partagés

Les composants du `SharedModule` sont conçus pour être réutilisés dans tous les modules :

| Composant | Description |
|---|---|
| `TopbarComponent` | Barre de navigation supérieure avec notifications et profil |
| `SidebarComponent` | Menu latéral avec navigation et badges d'alerte |
| `KpiCardComponent` | Carte de métriques avec valeur, label et indicateur de tendance |
| `DataTableComponent` | Tableau générique avec tri, pagination et sélection |
| `SearchBarComponent` | Champ de recherche avec debounce |
| `BadgeComponent` | Badge de statut coloré (success, warning, danger, info) |
| `AlertStripComponent` | Bandeau d'alerte avec lien d'action |

---

## Services

### Core services

| Service | Responsabilité |
|---|---|
| `AuthService` | Authentification, gestion du token JWT, rôles |
| `ApiService` | Classe de base HTTP, gestion des erreurs globales |
| `NotificationService` | Toast messages et alertes en temps réel |
| `StoreService` | État global de l'application (NgRx ou Signals) |

### Feature services

| Service | Module | Responsabilité |
|---|---|---|
| `ProduitService` | Catalogue | CRUD produits, recherche, filtres |
| `CategorieService` | Catalogue | Arborescence, CRUD catégories |
| `FournisseurService` | Fournisseurs | CRUD, stats fournisseurs |
| `StockService` | Stock | Niveaux, alertes, valorisation |
| `MouvementService` | Stock | Historique, entrées/sorties/transferts |
| `EntrepotService` | Stock | Capacité, comparaison entrepôts |
| `CommandeService` | Achats | Cycle de vie commandes |
| `ReceptionService` | Achats | Validation réceptions, litiges |
| `AlerteService` | Admin | Alertes stock, notifications |
| `RapportService` | Admin | Génération exports PDF/Excel |

---

## Modèles de données

```typescript
// Exemple : produit.model.ts
export interface Produit {
  id: string;
  sku: string;
  nom: string;
  description?: string;
  categorieId: string;
  fournisseurId?: string;
  prixUnitaire: number;
  stockDisponible: number;
  stockReserve: number;
  seuilMin: number;
  seuilMax?: number;
  statut: 'actif' | 'inactif';
  createdAt: Date;
  updatedAt: Date;
}

// Exemple : mouvement.model.ts
export type TypeMouvement = 'entree' | 'sortie' | 'transfert' | 'perte';

export interface Mouvement {
  id: string;
  produitId: string;
  type: TypeMouvement;
  quantite: number;
  motif: string;
  reference: string;
  entrepotId: string;
  userId: string;
  createdAt: Date;
}
```

---

## Routing

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: '',
    component: AppLayoutComponent,
    canActivate: [AuthGuard],
    children: [
      { path: '', redirectTo: 'dashboard', pathMatch: 'full' },
      {
        path: 'dashboard',
        loadChildren: () => import('./features/dashboard/dashboard.module').then(m => m.DashboardModule)
      },
      {
        path: 'produits',
        loadChildren: () => import('./features/catalogue/catalogue.module').then(m => m.CatalogueModule)
      },
      {
        path: 'stock',
        loadChildren: () => import('./features/stock/stock.module').then(m => m.StockModule)
      },
      {
        path: 'achats',
        loadChildren: () => import('./features/achats/achats.module').then(m => m.AchatsModule)
      },
      {
        path: 'admin',
        loadChildren: () => import('./features/admin/admin.module').then(m => m.AdminModule),
        canActivate: [AdminGuard]
      }
    ]
  },
  { path: 'login', component: LoginComponent },
  { path: '**', redirectTo: 'dashboard' }
];
```

---

## Gestion d'état

L'application utilise **Angular Signals** (Angular 17+) pour la gestion d'état locale et les données partagées entre composants.

Pour les cas nécessitant un historique d'actions ou un état complexe (ex : panier de commande, filtres persistants), **NgRx** peut être ajouté module par module.

```typescript
// Exemple avec Signals
@Injectable({ providedIn: 'root' })
export class StockStore {
  private _alertes = signal<Alerte[]>([]);
  readonly alertes = this._alertes.asReadonly();
  readonly alertesCount = computed(() => this._alertes().length);

  setAlertes(alertes: Alerte[]) {
    this._alertes.set(alertes);
  }
}
```

---

## Variables d'environnement

```typescript
// environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api/v1',
  appName: 'StockPro',
  version: '1.0.0'
};
```

---

## Conventions de code

- **Nommage** : `kebab-case` pour les fichiers, `PascalCase` pour les classes, `camelCase` pour les méthodes et propriétés
- **Composants** : un dossier par composant avec `.component.ts`, `.component.html`, `.component.scss`, `.component.spec.ts`
- **Commits** : format Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`)
- **Branches** : `feature/nom-feature`, `fix/nom-bug`, `chore/nom-tâche`
- **Lint** : ESLint + Prettier configurés, exécuter `npm run lint` avant chaque commit

---

## Roadmap

- [ ] Mise en place de l'authentification JWT
- [ ] Dashboard — composants KPI et graphiques
- [ ] Module Catalogue — liste et fiche produit
- [ ] Module Stock — niveaux et alertes en temps réel
- [ ] Module Achats — workflow commandes
- [ ] Module Admin — rapports et exports
- [ ] Tests unitaires (couverture cible : 80%)
- [ ] CI/CD (GitHub Actions)
- [ ] PWA / notifications push pour les alertes stock

---

## Contribuer

1. Créer une branche depuis `develop` : `git checkout -b feature/ma-feature`
2. Développer et tester localement
3. Pousser et ouvrir une Pull Request vers `develop`
4. La PR doit passer les checks lint + tests avant merge

---

*Dernière mise à jour : avril 2026*
