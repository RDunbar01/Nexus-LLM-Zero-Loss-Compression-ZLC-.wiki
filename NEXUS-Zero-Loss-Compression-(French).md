# NEXUS Zero Loss Compression
### Une ingénierie assistée par l’IA. Des centaines d’itérations. Des progrès mesurés.

> **Créé par Rich Dunbar grâce au codage assisté par l’IA et à des centaines de cycles « construire, mesurer, apprendre ».**  
> Ce projet s’est développé au fil des implémentations, des captures d’écran, des diagnostics, des tests et des retours des utilisateurs finaux. L’obtention d’un produit minimum viable opérationnel a constitué une étape de ce processus. Le travail d’amélioration continue se poursuit au-delà.

**Axes de travail :** compression de modèles sans perte · inférence personnalisée dans le navigateur · expériences sur le format GGUF  
**Statut :** implémentation expérimentale de recherche

---

## 🧭 L’idée à l’origine de NEXUS ZLC

Je voulais explorer une question pratique :

**Puis-je réduire l’espace occupé par un modèle de langage tout en préservant ses données d’origine, puis exploiter cette représentation compressée avec mon propre moteur d’inférence ?**

L’idée est née d’un assistant bureautique ultracompact intégré dans un tableau de bord HTML personnalisé. Je voulais que l’assistant et le tableau de bord restent faciles à distribuer et à ouvrir. L’étude de motifs répétés dans les données des modèles m’a conduit à expérimenter une représentation des séquences d’octets répétées à l’aide de références compactes et d’un dictionnaire permettant de les reconstruire.

J’ai ensuite étendu ces travaux aux fichiers de modèles GGUF et à mon moteur d’inférence web personnalisé.

Le projet NEXUS Zero Loss Compression qui en résulte explore deux capacités complémentaires :

1. **Reconstruction exacte :** compresser un modèle et restituer ses octets d’origine.
2. **Inférence sur un modèle compressé :** conserver une représentation compressée et reconstituer les données nécessaires pendant l’inférence, au moyen d’un mode d’exécution compatible.

La question centrale est mesurable : **qu’est-ce qui devient plus petit, qu’est-ce qui reste identique et quel est le coût d’exécution ?**

---

## 🔁 Construire → Mesurer → Apprendre : la méthode de développement

### Le codage assisté par l’IA exige toujours un travail d’ingénierie

J’ai utilisé l’IA pour m’aider à écrire, relire, déboguer et réviser le code. J’ai fourni les objectifs, les choix de conception, les défaillances observées, les captures d’écran, les informations de diagnostic et les retours qui ont guidé chaque itération.

Une implémentation générée constitue le point de départ d’une idée que l’on peut tester. Elle doit encore être mise à l’épreuve sur de vrais fichiers, vérifiée et révisée lorsque les observations révèlent un problème.

Pour ce projet, ce processus a nécessité **des centaines d’itérations**.

Certaines itérations ont amélioré l’interface. D’autres ont révélé un import défectueux, une hypothèse erronée, un problème de mémoire ou un écart entre le résultat attendu et le résultat observé. Chaque constat a contribué à orienter la révision suivante.

```mermaid
flowchart LR
    A["CONSTRUIRE<br/>Mettre en œuvre une modification ciblée"] --> B["MESURER<br/>Exécuter les tests et recueillir les observations"]
    B --> C["APPRENDRE<br/>Expliquer le résultat"]
    C --> D["AFFINER<br/>Choisir la modification suivante"]
    D --> A
    B --> E["Captures d’écran<br/>Journaux et diagnostics<br/>Empreintes et évaluation"]
    E --> C
    U["Retours des utilisateurs finaux"] --> C

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
    style E fill:#1e293b,stroke:#94a3b8,color:#ffffff
    style U fill:#4a235a,stroke:#d8b4fe,color:#ffffff
```

### Le cycle n’est pas instantané

Une seule consigne adressée à l’IA ne permet pas d’établir qu’un système de compression est correct, utilisable ou fiable.

Ma méthode revient régulièrement aux mêmes questions :

- Que devait améliorer cette modification ?
- Puis-je reproduire la défaillance ou le résultat ?
- Que montrent réellement la capture d’écran et les données de diagnostic ?
- La modification a-t-elle préservé les comportements qui fonctionnaient auparavant ?
- Un utilisateur final peut-il comprendre les commandes et accomplir la tâche ?
- Que doit tester l’itération suivante ?

**Les captures d’écran et les données de diagnostic font partie du processus d’apprentissage.** Les captures révèlent des problèmes de mise en page, des informations d’état illisibles et des parcours d’utilisation difficiles à comprendre. Les journaux et les vérifications numériques aident à déterminer ce que le programme a réellement fait.

Pour la compression, ces observations doivent être complétées par d’autres éléments : nombres d’octets, vérifications de restauration, empreintes de hachage et comparaisons contrôlées des résultats d’inférence.

### Une itération guidée par les résultats observés

| Étape | Ce que je fais | Ce que cela apporte |
|---|---|---|
| Définir | Identifier un problème ou une amélioration que l’on peut tester | Un objectif clair |
| Construire | Implémenter ou réviser le code concerné avec l’aide de l’IA | Une solution candidate |
| Mettre à l’épreuve | Exécuter le processus concerné avec une entrée connue | Un comportement reproductible |
| Recueillir | Collecter les captures d’écran, les erreurs, les journaux et les diagnostics | Des éléments attestant le résultat |
| Comparer | Vérifier par rapport à la version précédente et au résultat attendu | Une base pour accepter ou rejeter la modification |
| Apprendre | Identifier la cause, la limite ou le nouveau besoin | Une orientation pour le cycle suivant |
| Affiner | Appliquer la modification suivante et répéter les vérifications de non-régression | Une amélioration progressive |

Une capture d’écran ne suffit pas à établir l’exactitude numérique. Une vérification de hachage réussie ne suffit pas à établir que l’interface est facile à utiliser. Les différents éléments de preuve répondent à des questions différentes.

---

## 🚀 Pourquoi le MVP est important

Un **produit minimum viable**, ou MVP, constitue la première version utilisable de l’idée centrale. Il rend le concept suffisamment concret pour être testé, présenté et amélioré.

Pour NEXUS ZLC, un MVP pertinent doit proposer un processus de base complet :

- Charger un modèle pris en charge.
- Le compresser.
- Indiquer avec exactitude les tailles d’origine et compressée.
- Restaurer le modèle.
- Vérifier la restauration.
- Rendre les erreurs et la progression compréhensibles.

Les expériences d’inférence sur les modèles compressés ajoutent un critère de validation : comparer les modes d’exécution d’origine et compressé dans des conditions contrôlées.

Le MVP offre aux utilisateurs quelque chose de concret à essayer. Leur expérience révèle des problèmes difficiles à détecter par la seule lecture du code : boutons peu clairs, progression trompeuse, sélection des fichiers déroutante, options de récupération manquantes et parcours qui aboutissent techniquement, mais restent difficiles à utiliser.

### Le MVP ouvre une nouvelle boucle d’apprentissage

```mermaid
flowchart TD
    A["Processus de base opérationnel"] --> B["MVP"]
    B --> C["Utilisation réelle et retours des utilisateurs finaux"]
    C --> D["Donner la priorité à la fiabilité et à la facilité d’utilisation"]
    D --> E["Développer et tester la révision suivante"]
    E --> F["Vérifications de non-régression et examen des résultats"]
    F --> G["Version améliorée"]
    G --> C

    style B fill:#075985,stroke:#38bdf8,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
    style G fill:#164e63,stroke:#22d3ee,color:#ffffff
```

**L’apprentissage continu consiste à continuer de tester les hypothèses après la première version opérationnelle.**

Les fonctionnalités, les modifications d’interface et les optimisations doivent justifier leur place par les résultats observés et les besoins des utilisateurs. Un MVP opérationnel est précieux précisément parce qu’il rend cette boucle de retours possible.

---

## 🌐 Pourquoi j’ai choisi HTML

J’ai choisi une application dans le navigateur parce que je voulais une interface directe et personnalisable, capable de réunir le chargement des modèles, les commandes, les diagnostics et les résultats au même endroit.

Dans ce contexte, une « application HTML » comprend plusieurs couches :

| Couche | Rôle |
|---|---|
| HTML | Structure de la page, commandes et contenu accessible |
| CSS | Mise en page, hiérarchie visuelle et présentation de l’interface |
| JavaScript | Comportement de l’application, manipulation des fichiers et logique de traitement des modèles |
| WebGPU, lorsque disponible | Calcul sur GPU au moyen d’un navigateur et d’une implémentation compatibles |

HTML m’offre une base souple pour construire une interface graphique personnalisée. Je peux faire évoluer l’interface et son comportement ensemble, puis examiner le résultat dans un navigateur sans reconstruire un exécutable de bureau traditionnel à chaque modification de l’interface.

Dans ma méthode de travail, cela facilite le passage d’une idée à une implémentation testable, puis à la révision suivante.

### Avantages pratiques

- **Itérations rapides sur l’interface :** modifier les commandes, les explications et les diagnostics en même temps que la logique de traitement.
- **Distribution pour navigateur :** fournir une application que les utilisateurs peuvent ouvrir dans un environnement compatible.
- **Diagnostics visibles :** afficher la progression, les erreurs et les mesures directement dans l’interface.
- **Présentation personnalisée :** construire l’interface autour de la tâche, sans se limiter à une boîte à outils graphique de bureau prédéfinie.
- **Traitement de fichiers locaux :** organiser les opérations autour de fichiers sélectionnés par l’utilisateur et de calculs effectués localement.

Les applications dans le navigateur ont néanmoins des contraintes. La prise en charge du GPU, les limites de mémoire, les restrictions de sécurité et les API de fichiers varient selon l’environnement. Le fonctionnement hors ligne exige que les dépendances et les ressources nécessaires soient disponibles localement.

**HTML est un choix délibéré, adapté à ma méthode de développement.** Les applications natives restent utiles pour d’autres exigences de déploiement et de matériel.

---

## 🧩 Pourquoi une structure monolithique ?

NEXUS ZLC adopte une application à fichier unique afin de garder l’interface, les styles et la logique applicative principale proches les uns des autres.

Pour les modifications assistées par l’IA, cette approche peut faciliter la présentation de l’implémentation concernée comme un ensemble complet. Une modification apportée à un bouton, à son gestionnaire d’événements et aux diagnostics qu’il déclenche peut être examinée dans le même fichier.

### Ce que cette structure facilite

- Un fichier applicatif unique à distribuer.
- Moins de problèmes de coordination entre fichiers applicatifs lors des révisions rapides.
- Une comparaison et un retour aux versions complètes précédentes plus simples.
- Un contexte commun entre le comportement de l’interface et la logique de traitement.
- Un fichier facile à identifier pour les tests et les signalements des utilisateurs.

Un fichier unique peut néanmoins contenir des composants logiques clairement séparés.

```mermaid
flowchart TB
    A["Application HTML à fichier unique"] --> B["Interface et styles"]
    A --> C["Analyse et validation des fichiers"]
    A --> D["Compression et reconstruction"]
    A --> E["Intégration de l’inférence"]
    A --> F["Diagnostics et vérification"]

    style A fill:#0f172a,stroke:#38bdf8,color:#ffffff
    style D fill:#164e63,stroke:#22d3ee,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

### Le compromis

À mesure que le fichier grossit, la navigation, la gestion des dépendances et les tests de non-régression deviennent plus exigeants. Un fichier unique ne supprime pas non plus les limites de contexte d’un outil d’IA.

Ma préférence pour cette structure est pratique et propre à ce projet. Son intérêt dépend du maintien de séparations claires, de sauvegardes versionnées et de tests reproductibles.

---

## ⚙️ Ce que signifie « sans perte » ici

### 1. Restauration exacte du fichier

Un codec sans perte doit restituer exactement le fichier d’origine.

Pour un cycle de compression et de décompression GGUF, il faut comparer les séquences d’octets d’origine et restaurée, et enregistrer leurs empreintes cryptographiques. Une simple égalité de taille ne suffit pas.

### 2. Équivalence contrôlée des résultats d’inférence

Une comparaison d’inférence répond à une autre question : le mode d’exécution compressé produit-il les mêmes résultats numériques que le mode d’origine dans les conditions testées ?

Cela exige d’utiliser le même modèle, le même tokeniseur, les mêmes tokens d’entrée, le même contexte, le même moteur d’exécution et les mêmes paramètres de calcul du score.

### 3. Mémoire et performances

Un fichier plus petit ne suffit pas à établir une diminution du pic de RAM, une réduction de l’utilisation de la VRAM ou une inférence plus rapide. Ces points nécessitent des mesures distinctes.

Le mode d’exécution compressé doit convertir les données encodées en opérandes numériques nécessaires au calcul. NEXUS explore la possibilité de le faire à la demande, sans imposer la décompression intégrale du modèle dans une seconde représentation complète de ses poids.

Les besoins précis en tampons temporaires et les coûts d’exécution restent à mesurer.

---

## 📊 Résultats enregistrés de la preuve de concept

Les chiffres suivants proviennent des expériences de compression avec comparaisons appariées précédemment enregistrées pour le projet.

| Entrée GGUF | Octets d’origine | Octets après compression | Réduction de la taille du fichier |
|---|---:|---:|---:|
| F16 | 270 885 952 | 195 676 989 | **27,76 %** |
| Q8 | 144 811 360 | 140 446 944 | **3,01 %** |

**Réduction = 100 × (1 − octets après compression ÷ octets d’origine).**

Les deux entrées ont produit des gains différents. Ces mesures sont propres aux fichiers et à la configuration du codec testés.

### Comparaison contrôlée de la perplexité

| Entrée | Perplexité du mode d’origine | Perplexité du mode compressé |
|---|---:|---:|
| F16 | 22,035450548743963 | 22,035450548743963 |
| Q8 | 22,32640069870509 | 22,32640069870509 |

**Périmètre du test enregistré**

- 128 cibles de prédiction issues de WikiText-2.
- Un contexte réglé sur 128.
- Une exécution sur CPU via SwiftShader et Vulkan.
- 6 291 456 logits comparés pour chaque paire de modèles, avec une correspondance exacte dans les résultats enregistrés.

Ces résultats d’équivalence numérique ont une portée limitée aux conditions testées. Ils n’établissent ni la qualité sur le corpus complet, ni la fiabilité en production, ni le débit sur Radeon, ni des économies de pic de VRAM, ni un taux de compression universel.

Les enregistrements conservés des cycles de compression et de décompression indiquent également une restauration exacte. Ces éléments de preuve concernant la restauration sont distincts du test d’inférence apparié.

### Distinguer les catégories de preuves

| Affirmation | Éléments de preuve nécessaires |
|---|---|
| Modèle stocké plus petit | Nombres d’octets avant et après compression |
| Restauration exacte | Comparaison des octets et des empreintes des fichiers d’origine et restauré |
| Mêmes résultats numériques dans le test | Comparaison des tenseurs ou des logits pour des entrées identiques |
| Même score d’évaluation du modèle de langage | Données d’évaluation et protocole de calcul du score identiques |
| Réduction de la mémoire à l’exécution | Mesure des pics de RAM et de VRAM |
| Exécution plus rapide | Tests de performance contrôlés du chargement et de l’inférence |

---

## 📚 Travaux de recherche connexes

Ces articles apportent un contexte sur la quantification et la compression de modèles sans perte. Ils **ne portent pas tous spécifiquement sur GGUF**, et leurs résultats ne valident pas, à eux seuls, NEXUS ZLC.

### 1. GPTQ
**Frantar et al. · ICLR 2023**  
[GPTQ : quantification précise après entraînement pour les transformeurs génératifs préentraînés](https://arxiv.org/abs/2210.17323)

GPTQ étudie la quantification des seuls poids à faible nombre de bits, à l’aide d’informations approximatives du second ordre. Ces travaux offrent un point de comparaison important pour réduire la taille d’un modèle en acceptant une erreur de quantification.

**Lien avec NEXUS :** aide à distinguer l’approximation à faible nombre de bits de la restauration exacte d’un fichier de modèle existant.

### 2. AWQ
**Lin et al. · MLSys 2024**  
[AWQ : quantification des poids tenant compte des activations pour la compression et l’accélération des grands modèles de langage](https://arxiv.org/abs/2306.00978)

AWQ utilise les statistiques d’activation pour guider la mise à l’échelle des poids et réduire l’erreur de quantification à faible nombre de bits.

**Lien avec NEXUS :** éclaire les compromis entre taille, précision et exécution lors du déploiement de modèles quantifiés.

### 3. QuIP#
**Tseng et al. · ICML 2024**  
[QuIP# : améliorer encore la quantification des grands modèles de langage grâce à l’incohérence par transformation de Hadamard et aux dictionnaires de codes fondés sur des réseaux de points](https://arxiv.org/abs/2402.04396)

QuIP# associe des transformations de Hadamard aléatoires, des dictionnaires de codes fondés sur des réseaux de points et un ajustement fin pour quantifier les modèles à faible nombre de bits.

**Lien avec NEXUS :** montre que les représentations fondées sur des dictionnaires de codes peuvent répondre à des objectifs différents. La présence d’un dictionnaire de codes ne suffit pas, à elle seule, à établir l’absence de perte.

### 4. DFloat11
**Zhang et al. · NeurIPS 2025**  
[70 % de la taille, 100 % de la précision : compression sans perte des grands modèles de langage pour une inférence GPU efficace grâce à des flottants de longueur variable](https://arxiv.org/abs/2504.11651)

DFloat11 étudie la compression sans perte des représentations BF16 avec une prise en charge personnalisée de la décompression sur GPU pendant l’inférence.

**Lien avec NEXUS :** des travaux antérieurs directement pertinents pour la compression sans perte à l’exécution et pour l’ingénierie nécessaire à une utilisation efficace des poids compressés. Leurs résultats sur le format BF16 ne doivent pas être supposés applicables tels quels aux entrées GGUF quantifiées.

### 5. ZipNN
**Hershcovitch et al. · prépublication, 2024 ; révision en 2025**  
[ZipNN : compression sans perte pour les modèles d’IA](https://arxiv.org/abs/2411.05239)

ZipNN étudie une compression sans perte adaptée aux réseaux de neurones pour le stockage et le transfert des modèles, avec une restitution exacte après décompression.

**Lien avec NEXUS :** des travaux antérieurs pertinents pour réduire la taille de distribution tout en préservant les données du modèle. Les économies de stockage et les économies de mémoire pendant l’inférence restent des mesures distinctes.

### Référence du format GGUF

[Spécification officielle du format GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)

GGUF est un format conteneur comprenant des métadonnées, des descriptions de tenseurs et les données de ces tenseurs. Il peut contenir des tenseurs à virgule flottante ou quantifiés.

**GGUF n’est pas, en soi, une méthode unique de quantification.** Compresser sans perte un fichier GGUF Q8 préserve ce fichier Q8 ; cela ne restitue pas les poids à virgule flottante d’origine qui existaient avant la quantification.

---

## 🔬 Contribution et poursuite des recherches

À ma connaissance, l’implémentation particulière de NEXUS et son intégration à mon processus d’inférence dans le navigateur constituent ma propre contribution. Cette affirmation porte sur le travail que j’ai développé ; elle ne signifie pas que la compression de modèles sans perte est née avec ce projet.

Les recherches présentées ci-dessus constituent un contexte important. Pour progresser de manière significative, il faut comprendre les méthodes existantes, documenter les différences et tester soigneusement les affirmations.

Les pistes à approfondir comprennent :

- Une évaluation élargie à davantage de modèles et de représentations de tenseurs.
- Des tests plus vastes d’équivalence des résultats d’inférence sur des données réservées à l’évaluation.
- Des mesures des pics de RAM et de VRAM.
- Des comparaisons du temps de chargement et du débit de tokens.
- La gestion des entrées corrompues et le comportement de récupération.
- Des dictionnaires de motifs partagés entre plusieurs modèles, en tenant compte du surcoût de stockage des dictionnaires.
- Des commandes plus claires, un meilleur suivi de la progression et des améliorations du parcours guidées par les utilisateurs.

---

## 💬 Aidez à améliorer la prochaine itération

Les retours utiles comprennent :

1. La version de l’application et le navigateur.
2. L’identité du modèle et la taille du fichier.
3. Les étapes nécessaires pour reproduire le problème.
4. Le comportement attendu et le comportement observé.
5. Une capture d’écran et les diagnostics pertinents.
6. Une indication précisant si le même processus fonctionnait dans une version précédente.

Supprimez les consignes privées, les informations personnelles et les secrets avant de partager des éléments de diagnostic.

**Chaque signalement reproductible offre un point de départ plus solide au prochain cycle « construire, mesurer, apprendre ».**

---

### Le principe de développement

**Construire quelque chose de testable. Mesurer ce que cela fait réellement. Apprendre des résultats observés. Recommencer.**

Des centaines d’itérations tracent le chemin vers un MVP opérationnel. Les retours des utilisateurs finaux et la poursuite des mesures orientent le travail qui suit.

*Rich Dunbar · NEXUS Emerging Technology*