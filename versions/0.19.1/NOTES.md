VOIPbuntu 0.19.1
### Plus de faux « mot de passe refusé »

- Un poste n'est plus affiché « mot de passe refusé » sur la foi d'anciens refus restés dans le journal d'Asterisk : il faut au moins deux refus, le dernier depuis moins de 15 minutes et après le dernier enregistrement réussi du poste. Un refus isolé (défi d'authentification, nonce périmé) suivi d'un succès n'est plus une erreur, dans la liste des postes, l'assistant et le diagnostic d'un poste.
- Un poste reste « enregistré » tant que son enregistrement est valide dans Asterisk, même pendant un réenregistrement ou avant le premier maintien de connexion ; quand plusieurs contacts coexistent, le meilleur l'emporte. Enregistré mais sans réponse au maintien de connexion : « injoignable », et non plus « non enregistré ».
- Lecture d'Asterisk ratée (commande en échec ou trop lente) : relue une fois, puis « état inconnu » au lieu de « tous les postes perdus ».
