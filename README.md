🛍️ Modern E-Commerce Platform
Une application e-commerce moderne, rapide et responsive construite avec React, Vite et du CSS3 moderne. Ce projet propose une expérience d'achat fluide avec gestion globale de l'état (panier et authentification) grâce à l'API Context de React.

🚀 Fonctionnalités
Catalogue Produits : Affichage dynamique des produits à partir d'un fichier de données dédié.

Détails du Produit : Fiche détaillée de chaque article avec description et prix.

Gestion du Panier : Ajout, modification des quantités et calcul du total en temps réel (CartContext).

Authentification Utilisateur : Gestion de l'état de connexion/déconnexion (AuthContext).

Processus de Commande (Checkout) : Résumé de la commande et validation d'achat.

Design High-Tech & Ultra Responsive : Interface moderne, fluide et optimisée pour tous les écrans.

🛠️ Technologies Utilisées
Front-end : React 18, JSX

Build Tool : Vite

Gestion d'état : React Context API (AuthContext, CartContext)

Styling : CSS3 moderne (Variables CSS, Glassmorphic Design, Flexbox, CSS Grid)

Linter : ESLint

📂 Structure du Projet
Plaintext
Ecommerce-Website/
├── public/
├── src/
│   ├── assets/          # Images et ressources SVG (hero, logos)
│   ├── components/      # Composants réutilisables (Navbar, ProductCard)
│   ├── context/         # Gestion de l'état global (AuthContext, CartContext)
│   ├── data/            # Données locales des produits (products.js)
│   ├── pages/           # Pages de l'application (Home, ProductDetails, Auth, Checkout)
│   ├── App.css
│   ├── App.jsx          # Configuration des routes et layout principal
│   ├── index.css        # Styles globaux et variables du thème
│   └── main.jsx         # Point d'entrée React
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
💻 Installation et Lancement Local
Suivez ces étapes pour exécuter le projet sur votre machine locale :

Cloner le dépôt

Bash
git clone h[ttps://github.com/votre-nom-utilisateur/Ecommerce-Website](https://github.com/Ryan-ux-bot/Ecommerce-Website).git
cd Ecommerce-Website
Installer les dépendances

Bash
npm install
Lancer le serveur de développement

Bash
npm run dev
Accéder à l'application
Ouvrez votre navigateur à l'adresse indiquée par Vite (généralement http://localhost:5173).

⚙️ Scripts Disponibles
npm run dev : Lance l'application en mode développement.

npm run build : Compile l'application pour la production dans le dossier dist.

npm run preview : Prévisualise la version de production localement.

npm run lint : Vérifie la qualité du code avec ESLint.

📝 Licence
Ce projet est sous licence MIT. Vous êtes libre de le modifier et de le redistribuer.
