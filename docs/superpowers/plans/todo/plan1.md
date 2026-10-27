# Plan 1 - is_thumb_extended

Ecrire la fonction is_thumb_extended dans code/thumb_detector.py,
a la place du raise NotImplementedError.

Idee : le pouce est tendu si ses articulations s'eloignent du poignet
l'une apres l'autre. La distance au poignet doit donc augmenter
de MCP a IP, puis de IP a TIP (les deux comparaisons, pas juste MCP et TIP).
Les distances sont deja dans metrics.distances_to_wrist.

Ne pas toucher aux tests ni aux autres fonctions.

Tests vises : test_verdict_des_cinq_mains_canoniques,
test_pouce_leve_reste_valide_quelle_que_soit_lechelle,
test_is_thumb_extended_refuse_un_pouce_en_crochet_non_monotone
