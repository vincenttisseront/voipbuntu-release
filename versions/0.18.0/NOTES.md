VOIPbuntu 0.18.0

### Mise en service sans saisie

- Mise en service automatique (Téléphonie > Postes) : un téléphone Yealink, Snom, Grandstream ou Fanvil, ou une base DECT Gigaset (N670, N870, N610), qui démarre avec l'option DHCP 66 `https://<appliance>:8443/auto/` est reconnu à son adresse MAC (marque et modèle d'après le fichier demandé, le User-Agent et le préfixe constructeur). Approuvé en un clic, il reçoit seul son poste (numéro libre proposé) et sa configuration, puis se reconfigure tout seul, authentifié, sur /prov/. Aucune saisie dans l'appareil.
- Base Gigaset sans saisie : la base récupère seule le serveur SIP et un compte par combiné ; code DECT généré pour enregistrer les combinés. Avec l'IPUI d'un combiné (*#06#), la base l'accepte seule ; sinon chaque combiné prend le compte suivant. Paramètres repris du wiki Gigaset Pro, à vérifier sur une vraie base.
- Quarantaine : tout appareil inconnu est refusé (ni fichier, ni compte SIP) tant qu'un administrateur ne l'a pas approuvé. Approbation liée à l'adresse où l'appareil a été vu, pendant une heure ; « Préparer un appareil par sa MAC » ouvre 7 jours avant le branchement. « Bloquer » le refuse définitivement. Journal des tentatives (fichier servi ou refusé, et pourquoi). La mise en service automatique se coupe d’un clic.
- Le port 8443 reste ouvert aux réseaux des téléphones quand la mise en service automatique est active, même sans téléphone associé.

### Parc et sécurité

- Supervision du parc : un poste ou une base DECT vu en ligne ces 7 derniers jours puis injoignable depuis 5 minutes déclenche un e-mail aux destinataires des alertes (« Poste ou base DECT hors ligne », cause décochable dans Système > Alertes), puis un « rétabli » à son retour. Les combinés d'une base hors ligne sont regroupés sous la base ; les téléphones logiciels ne sont jamais signalés. Le tableau de bord affiche le nombre d'appareils joignables et la liste de ceux hors ligne, avec l'heure où ils ont été vus pour la dernière fois.
- Actions à distance (Téléphonie > Téléphones > « Parc : actions à distance ») : redémarrer ou faire relire leur configuration aux appareils choisis (SIP NOTIFY check-sync, envoyé par Asterisk ; une base DECT le reçoit par un de ses combinés). Administrateurs seulement, demande revalidée en root, chaque action auditée.
- Firmware des téléphones SIP provisionnés : envoi du fichier du fabricant depuis la console (200 Mo au plus, empreinte SHA-256 vérifiée en root), servi aux seuls réseaux des téléphones sur le port 8443, puis « Installer sur la sélection » : la configuration du téléphone indique le firmware et il redémarre pour le télécharger. Clés Yealink et Snom documentées, Grandstream et Fanvil à confirmer sur un appareil réel. Les bases DECT se mettent à jour depuis leur propre interface.
- Double authentification obligatoire (Système > Comptes > « Politique de connexion ») : un compte qui ne l'a pas encore ne peut plus que l'activer ; elle ne peut plus être désactivée tant que la règle est active. L'administrateur doit d'abord activer la sienne.
- Journal d'audit : recherche, filtre par utilisateur et par période, export CSV (administrateurs, ouvert tel quel par Excel), conservation portée à 20 000 événements ; toute modification réussie faite dans la console y figure désormais, même sans événement dédié.
- Sauvegarde automatique : choix des jours de la semaine (tous par défaut).
- Tableau de bord : après une mise à jour de moins de 7 jours, un bandeau propose de revenir à la version précédente en un clic.

### Diagnostic des postes

- Diagnostic d'un poste (Téléphonie > Postes > « Diagnostic ») : assistant « pourquoi mon poste ne s'enregistre pas » (identifiants, réseau et VLAN, pare-feu, bannissement, NAT, port et transport, durée d'enregistrement, combiné DECT non appairé) avec la cause probable et la marche à suivre.
- Historique d'enregistrement par poste : connexions, pertes, changements d'adresse IP, poste injoignable puis joignable, refus regroupés.
- Qualité des appels par poste : gigue, pertes, aller-retour et MOS estimé, dans les deux sens de la voix, pour les 20 derniers appels et l'appel en cours, avec la courbe.
- Trace SIP en direct par poste : bouton « Tracer », messages affichés pendant la trace en diagramme d'échanges, texte complet au clic, pcap du poste (SIP et voix) téléchargeable. Un poste non enregistré se trace sur sa dernière adresse connue ou sur l'adresse saisie.
- Nouveau service `voipbuntu-sipwatch` (événements de l'AMI locale, sans aucune action en écriture) ; le compte AMI de la supervision lit aussi les événements `system` et `security`.
- Repris de la 0.15.2 non publiée : capture réseau autorisée par le profil AppArmor de tcpdump (fichier en cours en .pcap), plus de BrokenPipe dans le journal de la console, une seule lecture de /api/pbx par rafraîchissement.

### Appels depuis la console, statistiques, agenda

- Appeler depuis la console : bouton « Appeler » dans l'annuaire et le journal d'appels. Chaque compte de la console peut être relié à son poste (Système > Comptes) : le poste sonne puis le numéro est composé, avec les droits d'appel du poste. Un compte en lecture seule n'appelle que depuis son propre poste ; chaque appel est audité.
- Téléphone du navigateur (WebRTC) pour les postes « logiciel » : la console devient le téléphone (micro du navigateur, appels entrants et sortants, voix chiffrée DTLS-SRTP, signalisation via la console en HTTPS réservée aux comptes connectés). Le pare-feu n'ouvre la voix qu'aux réseaux d'administration.
- Statistiques (Supervision > Statistiques) sur 1, 7, 30 ou 90 jours : volumes entrants, sortants et internes, taux de réponse, durée et attente moyennes, appels par heure, carte des heures de pointe, détail par poste.
- Agenda Microsoft 365 ou Google Workspace (Téléphonie > Agenda) : un poste suivi « en réunion » est renvoyé vers sa messagerie vocale et ne sonne plus dans les groupes ni les files. Disponibilités relues chaque minute (occupé / libre seulement) ; identifiants chiffrés, jamais renvoyés à la console. Préparation côté Microsoft ou Google : `docs/appels-statistiques-agenda.md`.
- Bibliothèque JsSIP 3.10.1 (MIT) intégrée à la console.

### Messages vocaux, enregistrement, fermeture, rappel, fax

- Transcription des messages vocaux (Téléphonie > Messagerie vocale) : l'e-mail d'un nouveau message contient le texte du message, reconnu sur l'appliance (moteur Vosk, aucun son ne part ailleurs). Le moteur s'installe depuis la console (« Installer le moteur », environ 60 Mo téléchargés : bibliothèque vérifiée par son empreinte, modèle français à l'adresse officielle ou à celle d'un serveur de l'entreprise). Sans moteur, l'e-mail part comme avant avec une note.
- Règles d'enregistrement des appels : pour chaque poste, aucun, tous, seulement les appels extérieurs, seulement les entrants ou seulement les sortants ; pour chaque file d'attente, une part des appels (de 1 à 100 %).
- Fermeture immédiate (Téléphonie > Ligne et accueil) : un clic ferme l'accueil tout de suite (fermeture exceptionnelle, jusqu'à réouverture), avec son propre message (« exceptionnelle » dans les annonces, sinon celui de la fermeture) et une boîte vocale choisie. Aussi depuis un poste avec *77 et un code d'accès. Les numéros directs qui suivent les horaires sont fermés aussi.
- Rappel automatique sur occupation : quand un poste est occupé, l'appelant interne tape 5 ; dès que le poste se libère, son téléphone sonne puis appelle le poste (*5 rappelle le dernier poste occupé, *59 annule). Attente réglable de 5 minutes à 4 heures.
- Fax vers e-mail : un numéro direct peut être dirigé vers le fax ; les fax reçus (T.38 ou audio) partent en PDF aux adresses choisies ; détection des fax sur l'accueil en option ; conservation réglable.

### Paquets

- Paquet ajouté à l'ISO : libtiff-tools (conversion des fax en PDF). Les mises à jour l'installent. WebSocket, SRTP et Opus (téléphone du navigateur) sont déjà dans les modules d'Asterisk d'Ubuntu.
