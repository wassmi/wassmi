[English version](README.md)

# Wasmi Algasim : bioinformaticien consultant, Montréal

Bonjour, je suis Wasmi. Je suis bioinformaticien consultant à Montréal, spécialisé en analyse RNA-seq et en pipelines reproductibles, avec un parcours en recherche préclinique et en qualité des données BPL. J'aime comprendre comment tout fonctionne. La biologie, c'est simplement ce que j'aime comprendre le plus.

Je prends vos données de séquençage et je vous remets trois choses : un rapport d'analyse en langage clair, des figures prêtes à publier, et le code qui permet de relancer l'analyse à l'identique. Chaque décision est documentée. Chaque limite est énoncée. Vous savez ce que vos données permettent de conclure, et ce qu'elles ne permettent pas.

Basé à Montréal. Mandats au Québec et en remote, en français et en anglais.

## Services

- **Bulk RNA-seq, de la matrice de comptage au rapport.** Contrôle qualité des échantillons, expression différentielle, enrichissement fonctionnel, interprétation biologique.
- **Bulk RNA-seq, des FASTQ au rapport.** Quantification, contrôle qualité de séquençage, analyse différentielle et interprétation, en un seul mandat.
- **Pipelines reproductibles.** Automatisation et documentation de vos analyses récurrentes. Le prochain jeu de données prend des heures, pas des semaines, et le résultat ne dépend pas de la personne qui lance le calcul.
- **Réanalyse et vérification.** Reprise indépendante d'une analyse existante avant soumission, publication ou décision. Les choix qui comptent sont examinés un à un : design, réplicats, effets de lot, seuils.
- **Mechanism Brief.** À partir d'une liste de gènes, un document de décision court qui classe les mécanismes candidats et indique quoi poursuivre, quoi écarter, quoi surveiller. Offre en validation continue; sa portée et ses limites sont énoncées avant tout mandat.

Forfaits à prix fixe pour les mandats définis. Soumission écrite avant de commencer. Aucun travail ne débute sans périmètre convenu.

## Travaux sélectionnés

- [lnt-sovereign](https://github.com/wassmi/lnt-sovereign) : validation déterministe par logique temporelle et preuve par théorème (Z3). Des vérifications qui bloquent, pas des promesses.
- [spec-ops-serving](https://github.com/wassmi/spec-ops-serving) : pipeline d'inférence et d'intégration continue avec seuils de qualité bloquants. Un résultat qui ne passe pas les seuils ne part pas.
- [nodimus-memory](https://github.com/wassmi/nodimus-memory) : couche de mémoire local-first, sans dépendance au cloud. La confidentialité par architecture, pas par politique.

Le travail client se fait sur pipeline privé. Ce qui est public ici, ce sont les outils et les méthodes.

## Parcours

DESS en bioinformatique, UQAM. Baccalauréat en biologie. Plus de sept ans en recherche préclinique sous contrat, en immunologie et en biologie moléculaire, dont le contrôle qualité des données en contexte BPL/GLP.

C'est de là que vient la façon de travailler : décisions tracées, seuils justifiés, limites écrites noir sur blanc. Un résultat n'est livré que s'il peut être défendu devant un réviseur, un comité ou un auditeur.

Travaux antérieurs en phylogénétique computationnelle, dont Bio-Linguistique, l'application de modèles d'évolution et de spéciation biologique à la reconstruction des arbres de langues indo-européennes.

## Ingénierie et validation

Le fond d'ingénierie derrière la rigueur des analyses. Trois systèmes construits et maintenus :

- **LNT Sovereign.** Moteur de vérification formelle en logique temporelle linéaire, avec preuve par théorème. Il détecte les contradictions dans des chaînes de raisonnement générées et produit une trace auditable de chaque vérification.
- **SpecOps Serving.** Pile de service pour modèles de langage, batching dynamique et décodage spéculatif, déployée derrière une intégration continue à seuils bloquants.
- **Nodimus Memory.** Mémoire persistante entièrement locale, intégrée au Model Context Protocol. Aucune donnée ne quitte la machine.

Le point commun : des garde-fous qui s'exécutent, pas des intentions. C'est le même principe appliqué à vos analyses. Un échantillon qui échoue au contrôle qualité est écarté et documenté. Un seuil est justifié ou il n'est pas utilisé.

## Stack

- **Bioinformatique** : DESeq2, edgeR, nf-core/rnaseq, Salmon, STAR, MultiQC, Bioconductor, enrichissement fonctionnel (GSEA, ORA)
- **Langages et outils** : R, Python, Bash, Docker, Git, GitHub Actions, Quarto, Snakemake
- **Méthodes** : expression différentielle, design expérimental et réplicats, contrôle qualité de séquençage, effets de lot, interprétation de listes de gènes

## Travailler avec moi

Disponible pour de nouveaux mandats d'analyse. Pour une soumission rapide, préparez quatre informations : le type de données, matrice de comptage ou FASTQ; le nombre d'échantillons et le design; la question biologique; votre échéance. Réponse sous deux jours ouvrables.

Vos données restent les vôtres. Travail confidentiel, accord de confidentialité sur demande, aucune réutilisation, suppression des copies de travail après livraison.

Montréal, Québec.
