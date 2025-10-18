# Guide d'Utilisation - Site ESPR

## 🚀 Démarrage Rapide

```bash
npm install
npm run dev
```

Le site s'ouvrira automatiquement à `http://localhost:3000`

## 🎨 Fonctionnalités Interactives

### 1. Cartes de Services Cliquables

Chaque carte de service dans la section "Nos Services" est **cliquable**:

- **Méthodes d'usinage** → Ouvre une galerie avec 3 exemples
- **Études d'outillages** → Ouvre une galerie avec 3 exemples
- **Programmation machines-outils** → Ouvre une galerie avec 3 exemples
- **Contrôle tridimensionnel** → Ouvre une galerie avec 3 exemples
- **Optimisation** → Ouvre une galerie avec 3 exemples
- **Palpage** → Ouvre une galerie avec 3 exemples

**Comment utiliser:**
1. Cliquez sur n'importe quelle carte de service
2. Une fenêtre modale s'ouvre avec des exemples d'images
3. Fermez en cliquant sur le X, en dehors de la fenêtre, ou en appuyant sur Échap

### 2. Logiciels Cliquables

Les deux boîtes de logiciels sont également **cliquables**:

- **Solutions Standard** → Exemples d'applications prêtes à l'emploi
- **Solutions Personnalisées** → Exemples de développements sur mesure

### 3. Navigation Fluide

- **Scroll smooth**: Navigation fluide entre les sections
- **Menu responsive**: S'adapte automatiquement aux mobiles
- **Footer sticky**: Toujours visible avec les informations importantes

## 📸 Images Utilisées

Le site utilise les images **1.jpg à 14.jpg** du dossier `assets/img`:

| Service | Images |
|---------|--------|
| Méthodes d'usinage | 1, 2, 3 |
| Études d'outillages | 4, 5, 6 |
| Programmation | 7, 8, 9 |
| Contrôle 3D | 10, 11, 12 |
| Optimisation | 13, 14, 1 |
| Palpage | 2, 3, 4 |
| Solutions Standard | 5, 6, 7 |
| Solutions Personnalisées | 8, 9, 10 |

**Note**: Certaines images sont réutilisées pour avoir suffisamment d'exemples.

## 🎨 Design & Animations

### Thème Unique
- **Couleurs**: Rouge (#dc143c), Noir (#000), Turquoise (#40e0d0)
- **Mode**: 100% Dark Mode sur toutes les sections
- **Gaussian Blur**: Arrière-plans animés avec effets de flou

### Animations Smooth
- **Transitions cubiques**: `cubic-bezier(0.4, 0, 0.2, 1)` pour un rendu professionnel
- **Hover effects**: Sur toutes les cartes et éléments cliquables
- **Modal animations**: Fade-in + Slide-up
- **Scroll reveal**: Éléments qui apparaissent au scroll

### Badges de Logiciels 3D
Les 5 logiciels (AutoCAD, Vericut, CATIA, SolidWorks, Mastercam) sont présentés dans des cartes professionnelles avec:
- Icônes Font Awesome
- Effets de survol
- Bordures turquoise
- Animation au hover

## 📱 Responsive Design

Le site s'adapte automatiquement:
- **Desktop**: Layout complet avec toutes les animations
- **Tablet**: Layout adapté avec animations réduites
- **Mobile**: Layout vertical avec animations optimisées

## 🔧 Personnalisation

### Changer les Images

1. Placez vos images dans `assets/img/`
2. Nommez-les de 1.jpg à 14.jpg (ou modifiez les chemins dans `index.html`)
3. Les images s'afficheront automatiquement dans les modals

### Modifier les Textes

Tous les textes sont dans `index.html`:
- **Services**: Lignes 100-216
- **Logiciels**: Lignes 218-248
- **Contact**: Lignes 295-354
- **Footer**: Lignes 356-362

### Ajuster les Couleurs

Les couleurs sont définies dans `css/themes.css`:
```css
:root {
  --primary-color: #dc143c;    /* Rouge */
  --secondary-color: #1cabc4;  /* Bleu-vert */
  --accent-color: #40e0d0;     /* Turquoise */
  --dark-bg: #0a0a0a;          /* Fond sombre */
  --darker-bg: #000000;        /* Fond très sombre */
}
```

## 📊 Structure des Modals

Chaque modal suit cette structure:
```html
<div class="service-modal" id="modal-[nom]">
    <div class="modal-content">
        <span class="modal-close">×</span>
        <h2>Titre</h2>
        <p>Description</p>
        <div class="modal-gallery">
            <!-- 3 images avec captions -->
        </div>
    </div>
</div>
```

## ✅ Checklist de Vérification

Avant de déployer:
- [ ] Toutes les images (1-14.jpg) sont présentes dans `assets/img/`
- [ ] Les informations de contact sont correctes
- [ ] Le nom du directeur est correct (Mr. MOHAMMED JAMEL EDDINE)
- [ ] Les crédits sont visibles (WB° et Wassim)
- [ ] Tous les modals s'ouvrent correctement
- [ ] Le site est responsive sur mobile
- [ ] Les animations fonctionnent bien

## 🆘 Dépannage

### Les modals ne s'ouvrent pas
- Vérifiez que JavaScript est activé
- Vérifiez la console pour les erreurs
- Assurez-vous que les attributs `data-service` correspondent aux IDs des modals

### Les images ne s'affichent pas
- Vérifiez que les fichiers existent dans `assets/img/`
- Vérifiez les chemins dans le HTML
- Vérifiez les permissions des fichiers

### Les animations sont saccadées
- Testez sur un navigateur moderne (Chrome, Firefox, Edge)
- Désactivez les extensions de navigateur
- Vérifiez les performances de votre ordinateur

## 📞 Support

Pour toute question:
- **Email**: ESPR2025@outlook.com
- **Téléphone**: +216 29 407 693 / +216 29 938 616

---

**Développé par Wassim | Professional License by WB° © 2025**
