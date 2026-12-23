# Code-a-reparer — copie de Mahamat

## À quoi correspond ce code
Deux versions HTML autonomes de **CINÉ-GENESIS, studio de films IA** (`cine-genesis-studio (3).html` et `deepseek_html_20261010_28d9b3.html`), que Laurent présente lui-même comme des codes en développement, parfois abandonnés, avec des bugs possibles vers la fin. Le parcours est guidé en étapes : clés API, type de film, synopsis (idée libre, photo importée possible), personnages (3 à 6 proposés par l'IA), scènes avec décors, ambiances et dialogues, découpage en plans de 8 à 10 secondes, puis production vidéo. Chaque image de scène/plan peut être modifiée par prompt, régénérée ou supprimée ; journal, pause, relance et export sont prévus.

On s'en sert ainsi : 1) ouvrir un des deux HTML dans le navigateur ; 2) coller ses clés Agnes (une par ligne) et choisir le type de clés (gratuites : vidéo avec dialogue intégré / 12 fps ; payantes Token Plan : 720P plus rapide) ; 3) écrire l'idée du film ; 4) valider chaque étape (synopsis, casting, scènes, plans) ; 5) lancer la production vidéo et exporter.

Clés API : Agnes uniquement, endpoints `https://apihub.agnes-ai.com/v1` (`/chat/completions` pour l'écriture, `/images/generations` pour les images) et l'API vidéo Agnes. Persistance en localStorage. Limites visibles : doublon des studios CINÉ-GENESIS déjà copiés, versions non finies selon l'auteur, génération vidéo longue et dépendante des quotas.

Utilité pour Mahamat : faible en l'état, ce sont des variantes inachevées d'un studio déjà présent dans d'autres dépôts. À garder comme réserve d'idées (parcours synopsis → plans → vidéo), pas comme brique prioritaire de l'outil autonome.
## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Code-a-reparer
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Code-a-reparer
- Copie prévue : https://github.com/mahamattahir37200-spec/Code-a-reparer
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Brique à tester puis intégrer si elle sert vitrine ia, les vidéos ou les agents.
