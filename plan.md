# Plan de Développement : Site Vitrine "Project Vitrine"

## 🎯 Objectif du Projet

Créer un site vitrine ultra-moderne et épuré pour la vente de produits au détail et en gros. Le design doit casser les codes traditionnels du B2B. L'interface de commande principale se fera via une redirection intelligente vers WhatsApp, avec un message adapté à la demande (devis ou achat direct). Une interface d'administration permettra la gestion complète des produits.

## 🛠️ Stack Technique

* **Framework**: Next.js (avec App Router)
* **Langage**: TypeScript
* **Styling**: Tailwind CSS
* **Déploiement**: Vercel

## 🎨 Instructions de Design & Adaptation des Templates

#### Source des Templates

Le dossier `templates/` contient les codes sources des templates Framer. La mission est de les adapter en composants React/Next.js, en préservant fidèlement leur esthétique, leurs animations et leur logique fonctionnelle.

#### Style Global (Baseweb)

* **Inspiration Principale**: Le template **Baseweb** est la référence absolue pour l'ensemble du site public (accueil, catalogue, page produit). Son style minimaliste et moderne doit être appliqué de manière cohérente.
* **Thème Visuel**: Le site public utilisera **uniquement un thème clair sur fond blanc**. L'élégance et la lisibilité sont prioritaires.

#### Dashboard Admin (Coursey)

* **Inspiration Principale**: Le template **Coursey** servira de squelette pour l'interface d'administration (`/admin`).
* **Composants**: Adapter les composants de `Coursey` (tableaux, formulaires, cartes) pour les besoins de gestion.

#### Uniformité du Style

Un fichier `tailwind.config.js` commun garantira la cohérence visuelle sur tout le projet, en définissant une palette de couleurs, des polices et des espacements partagés.

## 📚 Bibliothèques de Composants UI

**Principe fondamental : utiliser en priorité les composants natifs adaptés des templates `Baseweb` et `Coursey`.**

Les bibliothèques suivantes sont des ressources complémentaires à utiliser **uniquement** si un besoin fonctionnel ou visuel spécifique n'est pas couvert par les composants des templates :

* **shadcn/ui**
* **Aceternity UI**
* **Magic UI**
* **Hero UI**

## 🗂️ Arborescence Cible des Fichiers (à partir de `src/`)

src
├── app
│   ├── (public)
│   │   ├── produits
│   │   │   ├── [slug]
│   │   │   │   └── page.tsx
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx      // Page d'accueil
│   ├── admin
│   │   ├── produits
│   │   │   └── page.tsx  // Dashboard de gestion des produits
│   │   └── layout.tsx      // Layout du dashboard admin
│   ├── api
│   │   └── ...           // Routes API pour la gestion des produits
│   └── layout.tsx        // Layout racine
├── components
│   ├── (ui)              // Composants shadcn générés ici
│   ├── home              // Composants spécifiques à la page d'accueil
│   ├── layout            // Header, Footer...
│   ├── admin             // Composants pour le dashboard
│   └── ProductCard.tsx
├── data
│   └── products.ts       // Fichier de données initial
├── lib
│   ├── types.ts          // Définitions des types (interface Product)
│   └── utils.ts          // Fonctions utilitaires
└── middleware.ts         // Middleware pour la protection de la page admin


## 🗺️ Feuille de Route Détaillée

### Phase 0 : Initialisation & Configuration

1.  [x] **Mise en Place du Projet**: Initialiser un projet Next.js avec la configuration technique requise (App Router, TypeScript, Tailwind CSS).
2.  [x] **Versionnement et Déploiement**: Configurer le dépôt Git et le lier à Vercel pour un déploiement continu.
3.  [x] **Intégration des Outils UI**: Préparer le projet à l'utilisation des bibliothèques UI complémentaires, si nécessaire.
4.  [x] **Configuration du Thème Global**: Définir les variables de design (couleurs, polices, etc.) dans `tailwind.config.js` pour refléter l'esthétique de `Baseweb`.
5.  [x] **Création de l'arborescence**: Générer l'ensemble des dossiers et fichiers de l'arborescence cible pour préparer le développement.

### Phase 1 : Modèle de Données & Composants Clés

1.  [x] **Définir le Modèle de Données `Product` Évolué**:
    * Dans `lib/types.ts`, définir l'interface `Product`. Elle doit supporter les deux types de vente :
        * `id`, `name`, `slug`, `description`, `category`, `status`.
        * `images`: Un tableau d'URLs pour une galerie complète.
        * `retailPrice`: Prix pour la vente au détail.
        * `wholesalePrice`: Prix pour la vente en gros (par unité).
        * `minWholesaleQuantity`: Quantité minimale pour débloquer le prix de gros.

2.  [x] **Créer un Fichier de Données Mock**: Dans `data/products.ts`, créer un jeu de données de test complet basé sur la nouvelle interface `Product`.

3.  [x] **Développer le Bloc de Commande Intelligent**:
    * **Composant `QuantitySelector`**: Créer un sélecteur de quantité (+/- et champ numérique) simple et élégant, inspiré de `Baseweb`.
    * **Composant `WhatsAppButton` avancé**:
        * **Props**: Il prendra en props l'objet `product` complet et la `quantity` sélectionnée (via un état partagé avec `QuantitySelector`).
        * **Logique Dynamique**:
            * Si `quantity < product.minWholesaleQuantity`, le bouton affiche le prix total (`product.retailPrice * quantity`) et génère un message d'achat direct.
            * Si `quantity >= product.minWholesaleQuantity`, le bouton affiche "Demander un devis" et génère un message de demande de devis professionnel.
        * **Génération du Message**:
            * **Achat Détail**: "Bonjour, je souhaite commander le produit suivant : \n- Produit : [Nom du produit]\n- Quantité : [Quantité]\n- Prix total : [Prix calculé] €"
            * **Devis Gros**: "Bonjour, nous souhaiterions un devis pour le produit suivant : \n- Produit : [Nom du produit]\n- Référence : [ID Produit]\n- Quantité souhaitée : [Quantité]"

4.  [x] **Créer les Composants de Layout (`Header`, `Footer`)**: Développer les en-tête et pied de page en adaptant le design de `Baseweb`. Le header doit être minimaliste : logo à gauche, liens ("Catalogue", "Devenir Partenaire") et peut-être une icône de contact à droite.

### Phase 2 : Développement des Pages Publiques (Style "Baseweb")

1.  [x] **Landing Page (Accueil)**:
    * **Objectif**: Captiver immédiatement avec une image de marque premium et orienter les deux cibles (détail et gros).
    * **Structure**:
        * **Hero Section**: Un titre percutant ("L'excellence en gros. La simplicité au détail.") sur une vidéo ou une image de très haute qualité en fond. Deux boutons clairs : "Découvrir le catalogue" (pour tous) et "Devenir partenaire" (pour le B2B).
        * **Section Proposition de Valeur**: 3 à 4 blocs avec icônes (style `Baseweb`) mettant en avant les avantages : "Design exclusif", "Tarifs dégressifs", "Logistique simplifiée", "Support dédié".
        * **Section Produits Phares**: Une grille élégante et aérée présentant une sélection de 4 produits avec le composant `ProductCard`.
        * **Section Partenaires (CTA B2B)**: Un bloc pleine largeur avec un titre comme "Rejoignez notre réseau de distributeurs." et un bouton menant à une future page de contact ou expliquant les avantages.

2.  **Page Catalogue (`/produits`)**:
    * **Objectif**: Offrir une expérience de navigation fluide et visuellement agréable, loin des catalogues B2B traditionnels.
    * **Structure**:
        * **Titre de la Page**: Un titre simple et grand, ex: "Notre Catalogue".
        * **Filtres (Optionnel pour v1, mais à prévoir)**: Prévoir un emplacement pour de futurs filtres par catégorie.
        * **Grille de Produits**: Une grille responsive et aérée. Chaque `ProductCard` affiche l'image principale, le nom du produit, et le prix au détail ("À partir de XX €"). Un subtil label "Tarif pro disponible" peut être ajouté.

3.  **Page Détail Produit (`/produits/[slug]`)**:
    * **Objectif**: Présenter le produit sous son meilleur jour et rendre le processus de commande (ou de devis) intuitif.
    * **Structure**:
        * **Layout à Deux Colonnes**:
            * **Colonne Gauche**: Une galerie d'images du produit, occupant une place importante. Les images doivent être en haute résolution.
            * **Colonne Droite**:
                1.  **Nom du produit (`h1`)**.
                2.  **Courte description engageante**.
                3.  **Bloc de commande**:
                    * Affichage du prix au détail.
                    * Une phrase informative : "Bénéficiez du tarif partenaire à partir de [minWholesaleQuantity] unités."
                    * Le composant `QuantitySelector`.
                    * Le composant `WhatsAppButton` intelligent, dont le texte et l'action s'adaptent à la quantité.
                4.  **Détails Supplémentaires**: Utiliser un composant d'accordéon ou d'onglets (style `Baseweb`) pour masquer/afficher les informations détaillées (description longue, spécifications techniques, dimensions).

### Phase 3 : Développement du Dashboard Administrateur (Style "Coursey")

1.  **Mise en Place de l'API CRUD**: Développer les routes API pour la gestion des produits, en s'assurant qu'elles peuvent manipuler tous les nouveaux champs du modèle de données (`retailPrice`, `wholesalePrice`, etc.).
2.  **Sécurisation de l'Accès Admin**: Implémenter la protection de la route `/admin` via le `middleware.ts`.
3.  **Construction du Layout Admin**: Adapter le layout de `Coursey` pour créer une interface de gestion fonctionnelle avec une barre de navigation latérale.
4.  **Développement de la Page de Gestion Produits**:
    * **Tableau de Données**: Utiliser un tableau de données (adapté de `Coursey` ou `shadcn/ui`) pour lister les produits. Afficher les colonnes clés : Nom, Catégorie, Prix Détail, Prix Gros, Statut.
    * **Formulaire de Produit**: Créer un formulaire complet (dans une modale ou une page dédiée) pour la création et l'édition. Ce formulaire doit inclure des champs pour **toutes** les propriétés de l'interface `Product`, y compris les prix spécifiques et la quantité minimale pour le tarif de gros.

### Phase 4 : Finalisation et Optimisation

1.  **Optimisation Responsive**: Tester rigoureusement chaque page et composant sur mobile et tablette pour garantir une expérience utilisateur parfaite.
2.  **SEO Fondamental**: Configurer les métadonnées dynamiques (titres, descriptions) pour les pages publiques, en particulier les pages produits.
3.  **Tests Fonctionnels Critiques**:
    * Valider de bout en bout la logique du `WhatsAppButton` pour plusieurs produits et scénarios de quantité (détail et gros).
    * Effectuer un cycle CRUD complet (Créer, Lire, Mettre à jour, Supprimer) pour un produit depuis le dashboard admin.
4.  **Vérification Finale**: Effectuer une dernière revue du site pour s'assurer de l'absence d'erreurs et de la cohérence globale avant le déploiement final.