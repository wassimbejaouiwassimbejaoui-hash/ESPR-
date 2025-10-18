# Configuration FormSubmit pour le Formulaire de Contact

## 📧 Configuration actuelle

Le formulaire de contact est configuré pour envoyer les emails à : **bejaouiwassim74@gmail.com**

## 🚀 Première utilisation

### Étape 1 : Activation de l'email
Lors de la **première soumission** du formulaire après le déploiement sur GitHub Pages :

1. Un utilisateur remplit et soumet le formulaire
2. FormSubmit envoie un email de confirmation à **bejaouiwassim74@gmail.com**
3. **IMPORTANT** : Vous devez cliquer sur le lien dans cet email pour activer le service
4. Après activation, tous les futurs formulaires seront envoyés directement à votre email

### Étape 2 : Test du formulaire
Après l'activation :
- Testez le formulaire en remplissant tous les champs
- Vérifiez que vous recevez bien l'email avec les informations du contact

## ⚙️ Fonctionnalités configurées

- ✅ **Email de destination** : bejaouiwassim74@gmail.com
- ✅ **Sujet de l'email** : "Nouvelle demande de contact - ESPR"
- ✅ **Format** : Tableau HTML (facile à lire)
- ✅ **Captcha** : Désactivé (pour une meilleure expérience utilisateur)
- ✅ **Redirection** : Automatique après soumission

## 📋 Champs du formulaire

Le formulaire collecte les informations suivantes :
- Nom complet (obligatoire)
- Entreprise (optionnel)
- Email (obligatoire)
- Téléphone (obligatoire)
- Service souhaité (optionnel)
- Message (obligatoire)

## 🔒 Sécurité

- Les données sont transmises de manière sécurisée via HTTPS
- FormSubmit ne stocke pas les données de vos utilisateurs
- Chaque soumission est envoyée directement par email

## 🌐 Compatible avec GitHub Pages

Cette solution fonctionne parfaitement avec GitHub Pages car :
- Pas besoin de backend ou de serveur
- Pas de configuration côté serveur requise
- Service gratuit et fiable

## 📝 Modification de l'email de destination

Si vous souhaitez changer l'email de destination :

1. Ouvrez le fichier `contact.html`
2. Trouvez la ligne :
   ```html
   <form class="contact-form" id="contactForm" action="https://formsubmit.co/bejaouiwassim74@gmail.com" method="POST">
   ```
3. Remplacez `bejaouiwassim74@gmail.com` par votre nouvel email
4. Sauvegardez et redéployez
5. N'oubliez pas de confirmer le nouvel email lors de la première soumission

## 🆘 Support

Pour plus d'informations sur FormSubmit : https://formsubmit.co/

---
**Note** : FormSubmit est un service gratuit et fiable utilisé par des milliers de sites web.
