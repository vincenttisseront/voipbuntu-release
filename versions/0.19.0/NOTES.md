VOIPbuntu 0.19.0
### Ajouter un appareil, pas à pas

- Nouvel assistant « + Ajouter un appareil » (Téléphonie > Postes) en quatre étapes : le type d'appareil (base DECT et combinés, téléphone de bureau, téléphone logiciel), l'essentiel pré-rempli (adresse de la base, nombre de combinés, premier numéro libre), les valeurs à recopier dans l'appareil, puis la vérification en direct.
- Les appareils qui contactent déjà le serveur sont proposés d'un clic (base DECT pas encore déclarée, base déjà configurée dont les comptes sont repris, téléphone inconnu) ; les balayages ne sont jamais proposés.
- Contrôle de l'adresse pendant la saisie : réseau non autorisé (avec le bouton « Autoriser 10.10.10.0/24 » qui l'ajoute aux réseaux des téléphones et l'applique), adresse bannie par la protection SIP (bouton « Lever le bannissement »), appareil déjà vu ou déjà enregistré.
- Base Gigaset N670 / N870 : marche à suivre numérotée dans l'interface web de la base (profil fournisseur ou PBX, compte de chaque combiné, inscription avec le PIN), chaque valeur avec un bouton Copier, lien direct vers la base, transport UDP signalé (en TCP les combinés paraissent hors ligne).
- Vérification en direct toutes les 3 secondes : chaque combiné « en attente », « enregistré » ou « erreur » avec la cause en clair et l'action qui corrige (réseau, bannissement, identifiant, mot de passe), et le diagnostic détaillé du poste à un clic.

### Onglet Postes plus lisible

- En tête, « Vos appareils » : nombre d'appareils enregistrés, en attente et en erreur, et le bouton d'ajout. Puis les nouveaux appareils détectés, les postes et les bases DECT.
- Chaque poste affiche « enregistré », « en attente » ou « mot de passe refusé » avec une pastille de couleur ; les actions rares (nouveau mot de passe, suppression, association) passent dans le menu « Plus ».
- Les réglages secondaires sont repliés : ajout manuel champ par champ, mise en service automatique par DHCP 66 (le volet s'ouvre seul quand un appareil attend une approbation), configuration des téléphones SIP par leur MAC, numéro présenté et codes de service.
- API : `GET /api/pbx/onboarding?address=` (obstacles vus depuis une adresse, sans secret) et `POST /api/networks/allow` (ajoute le /24 d'une adresse aux réseaux des téléphones, audité).
