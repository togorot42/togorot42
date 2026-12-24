<a href="https://togorot42.github.io/bench-llm-local/site/"><img align="right" width="400" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/graphiques/resume.svg" alt="Tokens générés par seconde par une RTX 4090 et une Arc Pro B70 sur quatre modèles : la 4090 est devant partout, de 64 contre 56 sur Mistral 5 Nano IQ3 à 138 contre 70 sur Qwen4 non censuré"></a>

Je fais tourner des **LLM en local**, sur mes propres cartes graphiques, et je mesure tout.

## En bref

Un chiffre de vitesse sans la commande, la version et le fichier exact ne sert pas à grand-chose. Je publie donc les trois, avec les données brutes, pour que chacun puisse refaire la mesure ou la contredire.

Tout passe par [llama.cpp](https://github.com/ggml-org/llama.cpp), sur NVIDIA et Intel pour l'instant. D'autres cartes suivront.

<br clear="right">

## Résultats marquants

- 🚀 Fait tourner un modèle de **95 milliards de paramètres sur une carte de 24 Go**, à 82 tokens par seconde : Mistral 5 Nano, une RTX 4090 et [le cache d'experts de llama.cpp](https://togorot42.github.io/bench-llm-local/site/#generation).

- 🎯 Vérifié sur 1 150 questions que [passer de Q4 à IQ3](https://togorot42.github.io/bench-llm-local/site/#qualite) ne coûtait rien de mesurable en code, en raisonnement et en appels d'outils.

- 🥊 Mis une [Arc Pro B70 face à une RTX 4090](https://togorot42.github.io/bench-llm-local/site/#cartes) : l'Intel génère à 51 à 87 % de la vitesse de la NVIDIA, selon le modèle.

- 🐌 Découvert qu'une optimisation peut ralentir : le même cache d'experts, si utile sur la 4090, fait perdre 13 à 30 % à l'Arc. Le décodage spéculatif double la vitesse d'un modèle dense de 27 milliards de paramètres, et freine Mistral 5 Nano.

- 🔧 Gagné 7 à 8 % sur Qwen4 sans changer un réglage : il suffisait de mettre llama.cpp à jour.

- 🧯 Coupé l'ECC de la 4090 pour voir. C'est 4 à 16 % plus rapide, et plus rien ne corrige les erreurs de mémoire.

## En graphiques

<p align="center">
<a href="https://togorot42.github.io/bench-llm-local/site/#cartes"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/graphiques/generation.svg" alt="Tokens générés par seconde : RTX 4090, Arc Pro B70 en SYCL et en Vulkan, quatre modèles"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#cartes"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/graphiques/lecture.svg" alt="Tokens lus par seconde sur un prompt long : RTX 4090, Arc Pro B70 en SYCL et en Vulkan, quatre modèles"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#generation"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/graphiques/cache.svg" alt="Répartition standard contre cache d'experts sur la RTX 4090, quatre modèles"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#qualite"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/graphiques/qualite.svg" alt="Questions réussies par Mistral 5 Nano en Q4 et en IQ3 : code, raisonnement, appels d'outils"></a>
</p>

## Projets

- 📊 [**bench-llm-local**](https://github.com/togorot42/bench-llm-local) - Vitesse et qualité de LLM en local : données brutes, graphiques, scripts et marche à suivre. [Voir le site](https://togorot42.github.io/bench-llm-local/site/).

- 📏 [**Le protocole**](https://github.com/togorot42/bench-llm-local/tree/main/protocole) - Le même test pour toutes les cartes : dix répétitions, dispersion, consommation, empreinte des modèles, et la mesure des tableaux publics de llama.cpp ([CUDA](https://github.com/ggml-org/llama.cpp/discussions/15013), [Vulkan](https://github.com/ggml-org/llama.cpp/discussions/10879), [ROCm](https://github.com/ggml-org/llama.cpp/discussions/15021)). Premiers résultats à venir.

## Fabricants, contactez-moi

- 🤝 Vous voulez faire mesurer une carte graphique ou un accélérateur ? [Proposez-la ici](https://github.com/togorot42/bench-llm-local/issues/new?template=proposer-une-carte.yml). Même protocole pour tout le monde, résultats publiés tels quels, prêt ou don signalé.

- 🇬🇧 *Hardware vendor? [Submit your card](https://github.com/togorot42/bench-llm-local/issues/new?template=proposer-une-carte.yml): same protocol for everyone, results published as measured, loans and donations disclosed.*

## Contact

Une erreur, une mesure différente chez toi ? [Ouvre une issue](https://github.com/togorot42/bench-llm-local/issues).
