# Plan 2 - ThumbCounter.update

Ecrire la methode update de ThumbCounter dans code/thumb_detector.py,
a la place du raise NotImplementedError.

Idee : on garde les derniers comptes dans self._history. On change
le compte affiche (self._stable) seulement si l'historique est plein
et que toutes les valeurs sont les memes. Sinon on garde l'ancien.
La methode renvoie toujours self._stable.
Garder la verification du compte negatif deja presente.

Ne pas toucher aux tests ni aux autres fonctions.

Tests vises : test_valeur_repetee_window_fois_est_publiee,
test_valeurs_alternees_ne_publient_jamais, et les autres tests du compteur.
