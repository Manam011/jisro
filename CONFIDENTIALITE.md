# Politique de confidentialité de Jisro

Dernière mise à jour : 21 décembre 2026

Jisro est une application qui échange des fichiers, des liens, du texte copié et des captures d'écran entre ton téléphone Android et ton PC Windows, **directement sur ton réseau Wi-Fi**.

## En bref

- **Aucun compte**, aucune inscription.
- **Aucune donnée collectée** par l'éditeur de Jisro : tes fichiers, textes et photos ne sont jamais envoyés sur Internet, ni à nous, ni à personne d'autre.
- Seule exception : l'outil de Google qui lit le QR code et le texte (ML Kit) envoie à Google des **données techniques de diagnostic** (voir « Services tiers »).
- **Aucune publicité**, aucun pisteur publicitaire.
- Tes fichiers vont **seulement de ton téléphone à ton PC** (et inversement), par une connexion **chiffrée**.

## Ce que Jisro utilise, et pourquoi

| Donnée | À quoi elle sert | Où elle va |
|---|---|---|
| Fichiers, dossiers, liens, textes que **tu choisis** d'envoyer | Les transférer | Uniquement vers ton PC appairé, sur ton Wi-Fi |
| Captures d'écran (seulement si tu actives « Envoyer les captures automatiquement ») | Les envoyer à ton PC dès qu'elles sont prises | Uniquement vers ton PC appairé |
| Photo prise avec le Lecteur | Lire le texte pour que tu le copies | Lue sur ton téléphone puis effacée aussitôt ; elle n'est jamais envoyée |
| Dernières photos de ton téléphone (seulement si tu autorises l'accès aux photos) | Les afficher en petit dans l'onglet Envoyer, pour que tu choisisses celles à envoyer | Restent sur ton téléphone ; une photo ne part que si tu l'envoies |
| Nom du téléphone, marque, modèle, niveau de batterie, état de charge, espace de stockage libre, prénom (si tu l'indiques) | Afficher ton téléphone dans Jisro sur ton PC | Uniquement vers ton PC appairé |
| Historique des transferts | Te permettre de retrouver, rouvrir ou renvoyer un fichier | Reste sur ton téléphone et sur ton PC |
| Adresse de ton PC sur le Wi-Fi, clé d'appairage, empreinte du certificat | Reconnaître ton PC et chiffrer la connexion | Reste sur ton téléphone |

Jisro n'envoie **jamais** tes photos, fichiers ou textes copiés sans que tu le demandes. Si tu l'autorises, il affiche tes dernières photos dans l'onglet Envoyer (sans les envoyer) ; pour les captures d'écran automatiques, il regarde seulement le dossier des captures d'écran.

## Autorisations Android

- **Internet / état du réseau** : parler à ton PC sur ton Wi-Fi local (pas à Internet).
- **Notifications** (demandée avec une explication) : te prévenir quand un fichier arrive.
- **Photos** (version .apk de GitHub seulement ; la version Play Store ne la demande pas ; demandée seulement quand tu actives les captures automatiques ou touches « Autoriser » sous les photos récentes) : trouver les nouvelles captures d'écran et afficher tes dernières photos dans l'onglet Envoyer.
- **Service en arrière-plan, démarrage du téléphone** (seulement si tu actives la réception en arrière-plan) : recevoir les fichiers du PC même quand Jisro est fermé.

Tu peux retirer ces autorisations à tout moment dans les paramètres d'Android.

## Services tiers

- **Google ML Kit** (services Google Play) : lit le QR code affiché par ton PC pour l'appairage, et le texte des photos prises avec le Lecteur. L'image est analysée **sur le téléphone** : elle n'est jamais envoyée.
  Pour son fonctionnement, ML Kit envoie à Google des **données de diagnostic et d'utilisation** : marque, modèle et version d'Android du téléphone, nom et version de l'application, un identifiant technique, performances et erreurs. Elles sont chiffrées pendant le transfert (HTTPS) et Google ne les transmet pas à des tiers. Voir la [politique de confidentialité de Google](https://policies.google.com/privacy) et [les données collectées par ML Kit](https://developers.google.com/ml-kit/android-data-disclosure).
- **Mises à jour de Jisro pour PC** : le PC vérifie sur GitHub s'il existe une nouvelle version et la télécharge. Aucune donnée personnelle n'est envoyée ; GitHub voit seulement une demande de téléchargement, comme pour tout site web.

## Sécurité

L'appairage se fait par QR code (ou par un code à 6 chiffres affiché par ton PC). Ensuite, la connexion entre ton téléphone et ton PC est chiffrée (TLS), et ton téléphone n'accepte que le certificat de ton PC. « Retirer cet appareil », sur le téléphone ou sur le PC, coupe l'accès.

## Conservation et suppression

Toutes les données restent sur tes appareils. Pour tout effacer : supprime l'historique dans Jisro, ou désinstalle l'application (sur le téléphone et sur le PC). Les fichiers reçus restent dans le dossier Téléchargements › Jisro jusqu'à ce que tu les supprimes.

## Enfants

Jisro ne s'adresse pas spécialement aux enfants. L'éditeur ne collecte aucune donnée, y compris sur eux (seules les données de diagnostic de Google ML Kit décrites plus haut partent vers Google).

## Contact

Pour toute question : ouvre une demande (« Issue ») sur https://github.com/Manam011/jisro.
