# LLM en local, mesurés

Je fais tourner des modèles de langage sur mes propres machines, avec [llama.cpp](https://github.com/ggml-org/llama.cpp), et
je publie ce que ça donne : vitesse, qualité, données brutes et commandes exactes.

## [bench-llm-local](https://github.com/togorot42/bench-llm-local)

**[Voir les graphiques](https://togorot42.github.io/bench-llm-local/site/)**

Tokens générés par seconde, contexte de 131 072 tokens, mêmes fichiers et mêmes réglages :

| Modèle | RTX 4090 24 Go | Arc Pro B70 32 Go (SYCL) |
|---|---:|---:|
| Qwen4 35B-A3B non censuré, Q4_K_M | 138 | 70 |
| Qwen4 35B-A3B, UD-Q4_K_M | 120 | 83 |
| Mistral 5 Nano 95B-A7B, UD-IQ3_XXS | 64 | 56 |
| Mistral 5 Nano 95B-A7B, UD-Q4_K_XL | 57 | 45 |

Ce que ces mesures ont montré :

- **Un modèle de 95 milliards de paramètres tourne sur une carte de 24 Go.** Avec le cache d'experts de llama.cpp
  (`--moe-cache-fit`), Mistral 5 Nano passe de 64 à 82 tok/s sur la 4090. Sur l'Arc, le même réglage le ralentit.
- **Passer de Q4 à IQ3 n'a rien coûté de mesurable** en code, en raisonnement et en appels d'outils, sur 1 150 questions.
- **Mettre llama.cpp à jour a rapporté 7 à 8 %** sur Qwen4, sans changer un réglage.
- **Le décodage spéculatif (MTP) n'aide pas partout** : il double la vitesse d'un modèle dense de 27 milliards de
  paramètres, et ralentit Mistral 5 Nano.

D'autres cartes suivront, avec un protocole commun : même machine, mesures répétées, consommation électrique, et le test
de référence des tableaux publics de llama.cpp.

Une erreur, une mesure à comparer ? Les [issues](https://github.com/togorot42/bench-llm-local/issues) sont ouvertes.
