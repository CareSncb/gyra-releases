# Politique de confidentialité de Gyra

*Dernière mise à jour : 1er décembre 2026*

Cette politique explique quelles données l’application **Gyra** utilise, pourquoi, et quels sont tes droits. Le responsable du traitement est **Gyrocare** (Belgique). Contact : message au membre **gyrocare** dans l’application (Club → Discussions).

**En bref :** tes trajets restent sur ton téléphone tant que tu ne les partages pas. Nous ne vendons aucune donnée et il n’y a pas de publicité ciblée.

## 1. Ce qui reste sur ton téléphone

Ces données ne quittent pas ton téléphone, sauf si tu les partages ou les sauvegardes toi-même :

- tes trajets complets (tracé GPS, vitesse, batterie, PWM, température) ;
- les données de ta roue (modèle, tension, capacité, réglages, journal de bord) ;
- tes contacts d’urgence ;
- tes réglages.

## 2. Ce que nous gardons sur nos serveurs

Uniquement si tu crées un compte ou utilises les fonctions de communauté :

| Donnée | Pourquoi |
|---|---|
| Nom d’utilisateur, pseudo, photo de profil | Ton profil, visible par les autres membres |
| Adresse e-mail (facultative) et identifiant Google si tu te connectes avec Google | Te connecter, sécuriser ton compte, et t’envoyer les nouveautés **seulement si tu l’as demandé** |
| Mot de passe | Jamais stocké : ton téléphone n’envoie qu’une clé dérivée, dont le serveur ne garde qu’une empreinte |
| Date d’acceptation des conditions | Prouver ton accord |
| Statistiques (km du mois, nombre de trajets, série, modèle de roue, consommation) | Classement, défis, trophées, moyennes par modèle |
| Ce que tu publies : sorties, parcours, endroits, dangers signalés, photos, annonces, messages, territoire des clubs | Le montrer aux autres membres |
| Bridage déclaré (numéro de série, limite) | Vérification du certificat de bridage |
| Enregistrement diagnostic de ta roue (30 s de données Bluetooth), si tu l’envoies | Corriger la lecture de ta marque de roue |

Le début et la fin d’un parcours que tu partages sont masqués (environ 250 m) pour ne pas révéler ton domicile.

## 3. Position en temps réel

Quand tu partages ta position dans un groupe, elle est **chiffrée de bout en bout** avec la clé du groupe et transite par un serveur de messagerie (broker.emqx.io). Seuls les membres du groupe peuvent la lire. La dernière position reste disponible pour le groupe tant que tu n’as pas quitté le groupe.

## 4. Services externes

Pour fonctionner, Gyra contacte ces services. Ils reçoivent techniquement ton adresse IP et la zone de carte ou le lieu demandé, mais pas ton compte :

- **Cloudflare** : hébergement de nos serveurs (gyrocare.be) ;
- **Google** : connexion avec Google, cartes Google Maps et images de carte ;
- **Apple** : cartes sur iPhone ;
- **Stadia Maps** et **OpenStreetMap** : fonds de carte ;
- **Open-Meteo** et **RainViewer** : météo et radar de pluie ;
- **Overpass / OpenStreetMap** et **routing.openstreetmap.de** : parcours, endroits et itinéraires ;
- **ntfy.sh** : alerte envoyée à tes proches si tu l’as configurée ;
- **GitHub** : vérification des mises à jour.

## 5. Durée de conservation

- Compte et contenus publiés : tant que ton compte existe.
- Positions de groupe : remplacées à chaque envoi, effacées quand tu quittes le groupe.
- Enregistrements diagnostic : supprimés une fois le problème analysé.
- Quand tu supprimes ton compte, tes données en ligne sont effacées. Tes trajets restent sur ton téléphone.

## 6. Tes droits

Selon le RGPD, tu peux accéder à tes données, les corriger, les effacer, en demander une copie, t’opposer à un traitement ou retirer ton accord (par exemple pour les e-mails de nouveautés) à tout moment.

- Modifier ton profil ou supprimer ton compte : directement dans l’application (Compte).
- Toute autre demande : message au membre **gyrocare** (Club → Discussions).
- Tu peux aussi porter plainte auprès de l’**Autorité de protection des données** belge (www.autoriteprotectiondonnees.be).

## 7. Enfants

Gyra est réservé aux personnes de **13 ans et plus**. Si tu apprends qu’un enfant de moins de 13 ans a créé un compte, préviens-nous (message au membre **gyrocare**) et nous le supprimerons.

## 8. Changements

Si cette politique change, la date en haut de cette page est mise à jour et les changements importants sont annoncés dans l’application.
