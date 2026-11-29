VOIPbuntu 0.16.0

- Ajout d'un appareil repensé autour d'une seule question (Téléphonie > Postes > « Ajouter un appareil ») : téléphone SIP (un appareil, un numéro), base DECT et ses combinés (la base n'a pas de numéro, chaque combiné a le sien) ou téléphone logiciel. Une base se déclare avec ses combinés en une seule fois, et « Ajouter des combinés » ouvre le même formulaire avec la base choisie.
- Les bases DECT sont listées avec les postes (onglet Postes), avec les numéros de leurs combinés.
- Un combiné appartient toujours à une base : plus de « poste DECT » sans base ; supprimer une base supprime ses combinés (confirmation qui les liste).
- Une seule règle reconnaît un appareil (téléphone, combiné derrière une base, base elle-même) pour la découverte, les postes enregistrés et les corrections proposées. « C'est la base, pas un combiné » n'apparaît plus que si l'identifiant n'envoie que les OPTIONS d'une base ; sinon la correction se fait depuis « Modifier ». Refusée pour un poste enregistré.
- Un combiné découvert est ajouté avec sa base (déclarée avec lui si besoin) en une seule application.
