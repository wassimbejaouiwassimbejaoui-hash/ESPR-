# 🚀 Guide de Déploiement sur GitHub Pages

## 📦 Préparation

Votre site ESPR est maintenant prêt à être déployé sur GitHub Pages avec :
- ✅ Police professionnelle Roboto pour l'industrie mécanique
- ✅ Formulaire de contact fonctionnel
- ✅ Envoi d'emails via FormSubmit

## 🔧 Étapes de déploiement

### 1. Créer un repository GitHub

1. Allez sur [GitHub](https://github.com)
2. Connectez-vous à votre compte
3. Cliquez sur le bouton **"New"** pour créer un nouveau repository
4. Nommez-le : `espr-website` (ou un autre nom de votre choix)
5. Laissez-le **Public**
6. Ne cochez PAS "Initialize with README"
7. Cliquez sur **"Create repository"**

### 2. Uploader vos fichiers

#### Option A : Via l'interface web GitHub (Plus simple)

1. Sur la page de votre nouveau repository, cliquez sur **"uploading an existing file"**
2. Glissez-déposez TOUS les fichiers et dossiers de votre projet :
   - `index.html`
   - `about.html`
   - `contact.html`
   - `services.html`
   - `software.html`
   - `realisations.html`
   - Dossier `css/`
   - Dossier `js/`
   - Dossier `assets/`
   - Tous les autres fichiers
3. Ajoutez un message de commit : "Initial commit - ESPR website"
4. Cliquez sur **"Commit changes"**

#### Option B : Via Git (Pour utilisateurs avancés)

```bash
cd "d:\APPLICATION\ESPR WEBSITE\model 2"
git init
git add .
git commit -m "Initial commit - ESPR website"
git branch -M main
git remote add origin https://github.com/VOTRE-USERNAME/espr-website.git
git push -u origin main
```

### 3. Activer GitHub Pages

1. Dans votre repository, cliquez sur **"Settings"** (Paramètres)
2. Dans le menu de gauche, cliquez sur **"Pages"**
3. Sous "Source", sélectionnez :
   - Branch: **main**
   - Folder: **/ (root)**
4. Cliquez sur **"Save"**
5. Attendez quelques minutes (généralement 1-5 minutes)
6. Votre site sera disponible à : `https://VOTRE-USERNAME.github.io/espr-website/`

### 4. Activer le formulaire de contact

**IMPORTANT** : Lors de la première utilisation du formulaire :

1. Visitez votre site déployé
2. Allez sur la page Contact
3. Remplissez le formulaire avec des données de test
4. Soumettez le formulaire
5. Vérifiez l'email **bejaouiwassim74@gmail.com**
6. **Cliquez sur le lien de confirmation** dans l'email de FormSubmit
7. Le formulaire est maintenant activé !

## 🌐 URL personnalisée (Optionnel)

Si vous souhaitez utiliser un nom de domaine personnalisé (ex: www.espr-engineering.com) :

1. Achetez un nom de domaine
2. Dans les paramètres GitHub Pages, ajoutez votre domaine personnalisé
3. Configurez les DNS de votre domaine pour pointer vers GitHub Pages

## 🔄 Mettre à jour le site

Pour mettre à jour votre site après le déploiement initial :

### Via l'interface web :
1. Allez dans le fichier à modifier
2. Cliquez sur l'icône crayon (Edit)
3. Faites vos modifications
4. Cliquez sur "Commit changes"
5. Les changements seront visibles en quelques minutes

### Via Git :
```bash
git add .
git commit -m "Description de vos modifications"
git push
```

## ✅ Vérification

Après le déploiement, vérifiez que :
- [ ] Le site s'affiche correctement
- [ ] Toutes les pages sont accessibles
- [ ] Les images se chargent
- [ ] La police Roboto s'affiche correctement
- [ ] Le formulaire de contact fonctionne
- [ ] Les emails sont bien reçus

## 🆘 Problèmes courants

### Le site ne s'affiche pas
- Attendez 5-10 minutes après l'activation de GitHub Pages
- Vérifiez que la branche "main" est bien sélectionnée
- Videz le cache de votre navigateur (Ctrl + F5)

### Les images ne s'affichent pas
- Vérifiez que le dossier `assets/` a bien été uploadé
- Vérifiez les chemins dans le code (doivent être relatifs)

### Le formulaire ne fonctionne pas
- Vérifiez que vous avez activé FormSubmit via l'email de confirmation
- Vérifiez que l'email dans `contact.html` est correct

## 📞 Support

Pour toute question :
- GitHub Pages : https://docs.github.com/pages
- FormSubmit : https://formsubmit.co/

---
**Bonne chance avec votre déploiement ! 🚀**
