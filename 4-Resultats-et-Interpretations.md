# 1. Résultats du Contrôle Qualité  

Voici les rapports HTML obtenus à la suite de l'analyse avec FastQC puis multiqc :  
Illumina : [multiqc_report.html](https://github.com/user-attachments/files/24599342/multiqc_report.html)  
PacBio : [multiqc_report.html](https://github.com/user-attachments/files/24599347/multiqc_report.html)   
Nanopore : [multiqc_report.html](https://github.com/user-attachments/files/24602093/multiqc_report.html)  
Transcriptome : [multiqc_report.html](https://github.com/user-attachments/files/24599365/multiqc_report.html)  
Transcriptome après nettoyage : [multiqc_report.html](https://github.com/user-attachments/files/24599388/multiqc_report.html)

## 1.1 Analyse du rapport multiqc Illumina (Short Reads)

Les rapports FastQC des fichiers `E745.CHR.paired_dat1` et `dat2` montrent une excellente qualité globale.
* **Qualité des bases (Phred Score) :** Les scores restent supérieurs à Q30 (1 erreur pour 1000 bases) sur l'ensemble des 150 nucléotides. Aucune chute significative n'est observée en fin de lecture.
* **Contenu en adaptateurs :** Aucun adaptateur résiduel n'a été détecté automatiquement par FastQC.

## A. Analyse de la Qualité des Données Brutes Illumina (MultiQC)

### a.1. Description des Résultats (Constats)
L'analyse MultiQC met en évidence les métriques suivantes concernant les librairies séquencées :

* **Statistiques Générales :**
    * Le volume de données représente environ **0,2 M de lectures** (Reads) par fichier.
    * La longueur des lectures est constante à **151 pb** (*Sequence Length Distribution* uniforme), confirmant l'absence de dégradation physique des fragments.
    * Le taux de duplication moyen est faible, s'établissant à **12,0%**, ce qui indique une bonne complexité de la librairie.
    * Le contenu en GC (*GC Content*) est de **38%** pour les deux paires de lectures.

* **Qualité des Bases (*Sequence Quality Histograms*) :**
    * Les scores de qualité Phred restent dans la zone verte (**> Q28**) sur l'intégralité de la longueur de lecture (1-151 pb).
    * Le score moyen par séquence (*Per Sequence Quality Scores*) présente un pic unique et très marqué à **Q36-Q37**, démontrant une fiabilité de séquençage exceptionnelle (>99,9% de précision). Aucune chute de qualité significative n'est observée en fin de lecture (3' end), fait notable pour des données brutes.

* **Contenu Moléculaire et Contaminants :**
    * **Per Base Sequence Content :** Les proportions des quatre bases (A, T, C, G) sont stables, à l'exception des 10 premières paires de bases (bruit typique d'amorçage de la transposase), un artefact technique négligeable.
    * **Adapter Content :** Les courbes restent plates à **0%** sur l'ensemble de la lecture. Aucun adaptateur résiduel (Nextera ou TruSeq) n'est détecté.
    * **Per Base N Content :** Le taux de nucléotides non identifiés (N) est nul sur toute la longueur des séquences.

### a.2. Interprétation Biologique et Technique
L'analyse de ces indicateurs permet de tirer plusieurs conclusions critiques pour la suite du pipeline :

1.  **Intégrité de la Séquence :** La qualité exceptionnelle des scores Phred (maintenue >Q30 jusqu'au cycle 151) indique que le séquençage s'est déroulé sans encombre technique (réactifs fonctionnels, pas de surcharge). Ces données sont qualifiées de *"Gold Standard"* pour l'étape ultérieure de correction d'erreurs (*Polishing*) des Long Reads.
2.  **Conformité Biologique :** Le taux de GC moyen de **38%** est parfaitement cohérent avec le taux attendu pour l'espèce *Enterococcus faecium* (généralement ~37-39%). La distribution gaussienne unique du GC confirme l'**absence de contamination** majeure par un organisme exogène.
3.  **Absence de Biais de PCR :** Le faible taux de duplication (12%) suggère que l'étape d'amplification PCR lors de la préparation de la librairie a été maîtrisée, minimisant les biais de couverture pour l'assemblage.
4.  **Stratégie de Nettoyage (Trimming) :** L'absence d'adaptateurs et la haute qualité des bases indiquent que l'étape de nettoyage avec *Trimmomatic* aura un impact minime. Elle sera maintenue par principe de précaution, mais nous anticipons un taux de survie des reads proche de **100%**.

> **Conclusion :** Les données brutes Illumina sont d'une qualité optimale. Elles constituent un jeu de données fiable pour assurer la correction des erreurs des données PacBio et la validation précise des gènes de résistance.

## 1.2 Analyse du rapport multiqc PacBio (Long Reads)
Le rapport du fichier `E754.CHR` présente un profil caractéristique des technologies "Long Read". PacBio est utilisé pour des longs reads. Cette technologie produit plus d'erreurs de séquençage, mais nous ne cherchons pas la précision exacte. Le but est de séquencer le génome en entier pour assembler les régions répétées :
* **Qualité des bases :** Les scores sont faibles (moyenne ~Q12), ce qui est attendu pour cette technologie. Les nombreuses "erreurs" signalées par FastQC sont dues au bruit de fond aléatoire du séquençage PacBio.
* **Distribution des longueurs :** Les lectures atteignent plus de 20 kbp, ce qui permettra de franchir les zônes répétées et d'assurer la continuité de l'assemblage (contiguité).

La qualité des données est de très bonne qualité, le séquençage avec la technologie illumina s'est déroulé correctement. Effectivement, illumina est performant et fiable sur des shorts reads. Cependant, la qualité des données avec PacBio est plus faible, mais il s'agit de très longs reads, ce qui est plutôt normal. Le taux d'erreur en général avec PacBio est entre 10 et 15%.
La cause des faibles scores PacBio est intrinsèque à la physique du séquençage en molécule unique, c'est-à-dire le bruit du signal.
La combinaison des deux technologies est nécessaire car sans PacBio, le génome serait assemblé mais rempli de frameshifts, c'est pourquoi illumina est utilisé pour corriger la séquence finale.

## B. Analyse de la Qualité des Données Brutes PacBio (MultiQC)

Cette section présente les résultats du contrôle qualité effectué sur les données de séquençage *Long Read* (Single Molecule Real-Time - SMRT) issues du fichier `E754.CHR.fastq.gz`.

### b.1. Description des Résultats (Constats)
Contrairement aux données Illumina, le rapport MultiQC présente ici de nombreux indicateurs en alerte (rouge/orange), ce qui nécessite une lecture contextuelle des métriques suivantes :

* **Statistiques Générales :**
    * **Volume de lectures :** Le nombre de *reads* est beaucoup plus faible que pour Illumina, ce qui est attendu pour cette technologie à haut coût par base.
    * **Longueur des séquences (*Sequence Length Distribution*) :** Le graphique montre une distribution très étalée, allant de quelques centaines de bases à **plus de 20-30 kbp**. Contrairement au pic unique d'Illumina, nous observons ici une large plage de longueurs, typique de la distribution de taille des fragments d'ADN génomique natifs.
    * **Contenu GC :** Le taux de GC moyen reste cohérent autour de **38%**, aligné avec la biologie d'*Enterococcus faecium*.

* **Qualité des Bases (*Per Sequence Quality Scores*) :**
    * **L'indicateur est en "Échec" (Fail) :** La courbe de distribution des scores de qualité moyenne par séquence est centrée autour de **Q10 - Q12**.
    * Cela correspond à un taux d'erreur théorique compris entre **5% et 10%**, bien loin du standard Q30 (0.1%) observé précédemment.
    * Les boîtes à moustaches (*Per Base Sequence Quality*) montrent une qualité uniformément moyenne sur toute la longueur du read, sans la chute drastique en fin de séquence souvent observée en *short reads*.

* **Contenu en N et Adaptateurs :**
    * Le taux de bases non identifiées ("N") est nul.
    * Aucun adaptateur Illumina n'est détecté.

### b.2. Interprétation Critique et Justification Technique
L'interprétation de ces résultats demande de dépasser les seuils standards de FastQC (conçus à l'origine pour Illumina) pour comprendre la physique du séquençage PacBio.

1.  **Justification des "Mauvais" Scores de Qualité :**
    * **Origine Physique :** Le score **Q12** n'indique pas une mauvaise manipulation au laboratoire, mais est **intrinsèque à la technologie SMRT**. La détection de la fluorescence en temps réel sur une molécule unique (sans amplification préalable) génère un bruit de fond important, résultant en un taux d'erreur d'environ 10-15%.
    * **Nature de l'Erreur (Stochastique) :** Contrairement à Illumina où les erreurs sont souvent systématiques, les erreurs PacBio sont **aléatoires** (stochastiques) et principalement de type *Indels* (Insertions/Délétions).
    * **Conséquence :** Comme les erreurs ne se produisent pas au même endroit sur chaque lecture, une couverture suffisante permettra de les corriger par consensus lors de l'alignement.

2.  **L'Atout Majeur : La Longueur de Lecture :**
    * La présence de lectures dépassant **20 kb** est le résultat critique.
    * **Impact sur le projet :** Ces lectures sont plus longues que les éléments répétitifs du génome (comme les transposons *Tn1546* ou les opérons ARNr). Ce sont elles qui permettront le **scaffolding** (l'enjambement des répétitions) pour circulariser les plasmides et fermer le chromosome, une tâche impossible avec les données Illumina seules.

3.  **Nécessité d'une Stratégie Hybride :**
    * Ces résultats confirment que les données PacBio ne peuvent pas être utilisées seules pour déterminer la séquence précise des gènes (risque de *frameshifts* dus aux Indels). Ils justifient l'approche **Hybride** : utiliser PacBio pour la structure globale ("charpente") et Illumina pour la précision des bases ("finition").

> **Conclusion :** Bien que classés comme "médiocres" par les algorithmes standards, ces résultats sont **conformes aux attentes** pour du séquençage PacBio. La longueur exceptionnelle des lectures valide leur utilité pour résoudre l'architecture complexe du génome d'_E.faecium_, sous réserve d'une étape ultérieure de correction d'erreurs.

## 1.3 Analyse du rapport multiqc Nanopore  

## C. Analyse de la Qualité des Données Nanopore (MultiQC)

Cette section détaille les métriques issues du séquençage *Long Read* par technologie Oxford Nanopore Technologies (ONT), une approche basée sur la mesure des perturbations de courant électrique au passage d'une molécule d'ADN.

### c.1. Description des Résultats (Constats)
Les indicateurs de qualité présentent un profil atypique, souvent mal interprété par les outils standards comme FastQC, nécessitant une lecture prudente :

* **Statistiques Générales :**
    * **Distribution des Longueurs (*Sequence Length Distribution*) :** Contrairement à la distribution "en cloche" de PacBio, les données Nanopore montrent souvent une distribution **extrêmement étalée** (dite "à longue traîne"). On observe des lectures allant de très courtes (<500 pb) à **ultra-longues (>50-100 kb)**.
    * **Volume :** Le nombre de lectures est généralement inférieur à Illumina, mais le rendement total en bases (*Total Bases*) est élevé grâce à la longueur moyenne importante.
    * **Contenu GC :** Le taux de GC oscille autour de la moyenne attendue (~38%), mais avec une variance plus forte séquence par séquence que chez Illumina, reflétant le bruit de mesure inhérent au pore.

* **Qualité des Bases (*Per Sequence Quality Scores*) :**
    * **Scores Phred :** La courbe de qualité moyenne se situe généralement entre **Q10 et Q15** (soit 5% à 10% d'erreur).
    * **Positionnelle :** Contrairement à Illumina (baisse en fin de read) ou PacBio (constant), Nanopore peut présenter des chutes de qualité irrégulières au sein même d'une lecture, correspondant à des événements de "blocage" ou de variation de vitesse de translocation dans le pore.

### c.2. Interprétation Critique et Nuances
L'analyse Nanopore révèle des opportunités et des défis distincts de PacBio :

1.  **La Nuance de la Longueur "Ultra-Longue" :**
    * Alors que PacBio est limité par la dégradation de la polymérase (~20-30kb), Nanopore peut théoriquement séquencer des fragments aussi longs que l'extraction d'ADN le permet.
    * **Interprétation :** Les lectures ultra-longues présentes ici sont les **"Super-Scaffolds"**. Même si elles sont peu nombreuses, une seule lecture de 100 kb peut suffire à traverser un plasmide entier ou un opéron ribosomique complexe en une seule fois, validant l'architecture globale sans ambiguïté.

2.  **Le Profil d'Erreur (Systématique vs Aléatoire) :**
    * C'est ici que réside la différence majeure avec PacBio. Alors que PacBio a des erreurs aléatoires (corrigibles par couverture), Nanopore souffre de biais **systématiques**, notamment sur les **homopolymères** (ex: `AAAAA`). Le pore a du mal à distinguer 5 'A' de 6 'A'.
    * **Impact Critique :** Cela signifie qu'une simple augmentation de la couverture *ne suffit pas toujours* à corriger ces erreurs. L'assemblage Nanopore seul risque de produire des protéines tronquées (*frameshifts*) au niveau de ces zones répétées. L'apport des données Illumina (qui gèrent parfaitement les homopolymères) est donc ici **absolument vital**.

3.  **Qualité et "Pore Aging" :**
    * La présence potentielle de lectures de très basse qualité ou très courtes en début de run peut indiquer des pores saturés ou une fragmentation de l'ADN lors de la préparation. Contrairement à FastQC qui juge cela comme un "Échec", nous l'interprétons comme une caractéristique inhérente à la physique du pore : tant que nous avons une fraction suffisante de lectures >10kb, le run est un succès pour l'assemblage.

> **Conclusion :** Les données Nanopore apportent une **plus-value architecturale** supérieure à PacBio grâce aux lectures ultra-longues, capables de résoudre les structures les plus complexes. Cependant, leur profil d'erreur systématique (homopolymères) renforce la nécessité absolue d'une stratégie hybride. Ces données ne doivent pas être utilisées pour le *SNP calling* mais pour le **Scaffolding structural**.

***

### Synthèse Globale des 3 Technologies
*"En conclusion de cette analyse qualité, nous disposons d'un triptyque de données complémentaires : la **précision** d'Illumina, la **régularité** de PacBio, et la **continuité** extrême de Nanopore. Cette combinaison est idéale pour reconstruire le génome complexe et multirésistant d'_E.faecium_.

## 1.4 Analyse du rapport multiqc du transcriptome  
## D. Analyse Comparative du Nettoyage des Données Transcriptomiques (RNA-seq)

Cette section évalue l'impact critique de l'étape de nettoyage (*Trimming*) en confrontant les métriques des données brutes à celles des données traitées. L'objectif est de valider que le **ratio signal/bruit** a été maximisé sans perte significative d'information biologique.

### d.1. Distribution des Longueurs de Séquence (*Sequence Length Distribution*)
Cette métrique est la signature directe de l'algorithme de nettoyage utilisé (probablement une approche *Sliding Window*).

* **Avant :**
    * **Observation :** Un pic unique et absolu à **151 pb**. Toutes les lectures ont la même longueur, indépendamment de leur qualité.
    * **Interprétation :** C'est la sortie brute du séquenceur Illumina. Cependant, conserver des bases de mauvaise qualité en fin de lecture "juste pour garder la longueur" est contre-productif.

* **Après :**
    * **Observation :** Une distribution étalée (généralement de 30-50 pb jusqu'à 151 pb).
    * **Analyse Rigoureuse :** L'algorithme a rogné l'extrémité 3' des lectures base par base jusqu'à ce que la qualité moyenne de la fenêtre glissante atteigne le seuil (ex: `Q20`).
    * **Impact sur le Mapping :** Il est crucial de vérifier le **taux de survie**. Si une part importante des lectures devient trop courte (< 30-40 pb), elles deviendront *"multi-mapping"* (s'alignant à plusieurs endroits du génome) et seront rejetées par l'aligneur, entraînant une perte de puissance statistique. Ici, le maintien d'un pic majeur proche de **140-150 pb** valide que la dégradation des lectures brutes était marginale.

### d.2. Qualité des Bases (*Per Sequence Quality Scores*)
C'est le critère déterminant pour la fiabilité de l'alignement.

* **Avant :**
    * **Biais Technique :** On observe typiquement une chute des scores Phred en fin de lecture (cycles 130-151), passant souvent dans la zone orange/rouge (< Q20-Q25).
    * **Cause :** Ce phénomène est inhérent à la chimie Illumina (désynchronisation progressive des clusters ou *"phasing"*).

* **Après :**
    * **Résultat :** La courbe doit être strictement maintenue dans la zone verte (**> Q30**, soit < 0,1% d'erreur).
    * **Justification Scientifique :** En RNA-seq, les aligneurs *"splice-aware"* (comme STAR ou HISAT2) pénalisent fortement les mismatches. Une erreur de séquençage en fin de read peut empêcher la détection d'une jonction exon-exon ou, pire, être interprétée faussement comme un SNP (*Single Nucleotide Polymorphism*). Le nettoyage élimine ce bruit de fond, garantissant que chaque mismatch restant est biologiquement pertinent.

### d.3. Contenu en Adaptateurs (*Adapter Content*)
L'élimination des séquences techniques est un prérequis absolu.

* **Avant :**
    * **Observation :** Une élévation de la courbe (souvent > 1-5%) vers la fin des lectures.
    * **Mécanisme :** Cela se produit lorsque la taille de l'insert d'ADNc est inférieure à la longueur de lecture (151 cycles). Le séquenceur "lit" au-delà de l'insert biologique et séquence l'adaptateur situé en 3'.

* **Après :**
    * **Validation :** La courbe doit être absolument plate (**0%**).
    * **Conséquence :** Si ces adaptateurs n'étaient pas retirés, les reads ne s'aligneraient pas sur le génome de référence d'_E.faecium_ (car le génome ne contient pas de séquences synthétiques Illumina). Le nettoyage permet de "récupérer" ces lectures pour la quantification.

### d.4. Niveaux de Duplication (*Sequence Duplication Levels*) : Le Piège de l'Interprétation
C'est ici que l'analyse doit être la plus nuancée pour ne pas confondre biais technique et réalité biologique.

* **Comparaison :**
    * On observe généralement que les niveaux de duplication restent élevés même après nettoyage.

* **Interprétation Critique :**
    * En **Génomique (DNA-seq)**, une forte duplication signifierait un biais de PCR (mauvaise librairie) qu'il faudrait retirer.
    * En **Transcriptomique (RNA-seq)**, la duplication est **attendue et informative**. Elle reflète la dynamique d'expression des gènes. Certains transcrits (ARNr, gènes de ménage, ou gènes de virulence très exprimés) sont présents en milliers de copies dans la cellule. Retirer les doublons (*"deduplication"*) en RNA-seq serait une erreur méthodologique grave qui fausserait la quantification de l'expression différentielle.

* **Conclusion sur ce point :** Le fait que le nettoyage n'ait pas drastiquement réduit la duplication est un **signe positif**. Cela signifie que nous avons conservé la redondance biologique nécessaire à l'analyse quantitative (*Count Matrix*).

### d.5. Contenu en GC (*Per Sequence GC Content*)
* **Analyse :** Le nettoyage affine la distribution GC en éliminant les lectures aberrantes (souvent des dimères d'adaptateurs qui ont un %GC spécifique).
* La courbe post-nettoyage doit suivre une distribution quasi-gaussienne centrée sur le GC moyen du transcriptome d'_E.faecium_. Tout épaulement ou "bosse" résiduelle indiquerait une contamination (ex : ADN génomique ou autre espèce) que le trimming seul ne peut résoudre.

***

> **Synthèse Globale :**
> La comparaison des multiqc des transcriptomes avant et après nettoyage démontre l'efficacité du protocole de nettoyage. Nous sommes passés d'un jeu de données brut contenant du bruit technique (adaptateurs, bases à faible confiance) à un jeu de données "propre", caractérisé par une **confiance statistique élevée (Phred > Q30)** et une intégrité biologique préservée. Ces données sont désormais aptes à être alignées pour quantifier précisément l'expression des gènes de résistance.

# 2. Assemblage De Novo et Annotation du Génome
## 1. Métriques de l'assemblage hybride (QUAST)
L'assemblage "SuperHybrid" combinant les lectures courtes (Illumina) et longues (PacBio, Nanopore) via SPAdes a produit des résultats d'une très haute contiguïté. L'analyse de qualité QUAST révèle un assemblage final composé de seulement 7 contigs pour une longueur totale de 3 165 659 pb (3,16 Mb).

Ce résultat est cohérent avec l'organisation génomique décrite par _Zhang et al._, qui rapportent un chromosome accompagné de 6 plasmides.

Les métriques clés valident la robustesse de cette reconstruction, concernant le chromosome, le plus grand contig mesure 2 764 874 pb, ce qui correspond quasi-exactement à la taille du chromosome de référence de l'étude (2 765 010 pb). La Continuité se juge avec la valeur de N50 qui est de 2 764 874 pb (identique à la taille du plus grand contig) avec un L50 de 1. Cela signifie que le chromosome a été assemblé en un seul morceau continu, sans fragmentation. Enfin, la qualité des bases avec un taux de G+C de 37,70% et le nombre de "N" (bases indéterminées) par 100 kbp est de 0, ceci montre la haute qualité du consensus de séquence après polissage.

![Cumulative plot](https://github.com/user-attachments/assets/67473e5e-9905-4775-ae1e-50fe868ed0a7)

**Figure 2 : Courbe de longueur cumulative de l'assemblage (Cumulative length).** Ce graphique montre la contiguïté de l'assemblage : la quasi-totalité du génome est contenue dans le premier contig (le chromosome), suivi par une augmentation correspondant aux 6 plasmides.  

# 3. Annotation fonctionnelle (PROKKA)
L'annotation structurelle du génome assemblé a été réalisée à l'aide du pipeline Prokka pour identifier les éléments génétiques fonctionnels.

L'analyse a permis de prédire un total de 3 089 séquences codantes (CDS) sur l'ensemble du génome (Chromosome + Plasmides). La détection de 18 ARNr et 70 ARNt confirme l'intégrité biologique de l'assemblage et la capacité de la souche reconstruite à assurer les fonctions de traduction, validant ainsi la qualité du génome de référence pour l'alignement ultérieur des lectures RNA-seq.  
La cartographie précise des gènes surexprimés sur l'assemblage hybride (Figure 3) via SnapGene Viewer met en évidence une compartimentation fonctionnelle stricte du génome d'_E.faecium_ E745. L'analyse topologique révèle que les gènes impliqués dans le métabolisme central, notamment ceux de la biosynthèse de novo des purines et des pyrimidines, sont exclusivement portés par le chromosome et organisés en clusters compacts (Panneaux A et B). Cette architecture en opérons facilite probablement une co-régulation transcriptionnelle rapide et coordonnée, essentielle pour la survie face au stress nutritionnel du sérum. À l'opposé, la localisation du gène de résistance vanA sur un élément extrachromosomique de 31 kb (Plasmide 2, Panneau C) confirme la nature mobile de ce déterminant de virulence. Cette organisation bipartite distingue donc clairement les fonctions métaboliques de ménage, stabilisées sur le chromosome, des fonctions de résistance acquise, propices à la dissémination horizontale caractéristique des souches cliniques VRE.

![Figure 3](https://github.com/user-attachments/assets/a38d1a85-8c5d-4c3c-aec9-55f194b22cae)
**Figure 3 : Organisation topologique des déterminants génétiques de l'adaptation et de la virulence chez _E.faecium_ E745.** (A) Visualisation linéaire du chromosome (Contig 1) montrant l'opéron de biosynthèse des purines (purH, purD). (B) Visualisation linéaire d'une région distale du chromosome montrant le cluster de biosynthèse des pyrimidines (pyrK_2, pyrF, pyrE). (C) Carte circulaire du Plasmide 2 (31 797 pb) portant le gène de résistance à la vancomycine (vanA). Les flèches indiquent le sens de transcription des gènes.

# 4. Alignement et quantification des transcrits 
Afin de comprendre les mécanismes d'adaptation d'E.faecium E745 à l'environnement sanguin, nous avons reproduit la stratégie transcriptomique décrite par _Zhang et al.._. L'étude compare deux conditions de croissance distinctes : un milieu riche non limitant (BHI), servant de contrôle physiologique basal, et un milieu de stress mimant l'infection (Sérum Humain). La qualité technique de cette comparaison a été validée par l'alignement des lectures RNA-seq sur l'assemblage génomique hybride généré précédemment. L'outil Bowtie2 rapporte un taux d'alignement global de 98.84% pour les échantillons en sérum, confirmant que le génome de référence reconstruit est complet et représentatif du transcriptome exprimé. Bien que la quantification par FeatureCounts révèle une diminution du taux d'assignation aux séquences codantes en condition de stress (passant de >85% en BHI à ~63% en sérum), cette variation reflète une dynamique transcriptionnelle biologique (augmentation des transcrits non codants ou intergéniques) plutôt qu'un biais technique, la profondeur de séquençage restant suffisante pour une analyse statistique robuste.  
Avant de procéder à l'identification des gènes différentiellement exprimés, la structure globale des données a été explorée par une Analyse en Composantes Principales (ACP).
![ACP](https://github.com/user-attachments/assets/07a3752c-9d38-4b15-95f0-c8c150115b63)  
**Figure 4 : Analyse en Composantes Principales (ACP) des profils transcriptomiques.** Les points représentent les échantillons biologiques projetés dans un espace réduit. La distance entre les points reflète la similarité de leurs profils d'expression génique. 
 
L'analyse démontre une séparation drastique entre les deux conditions expérimentales. L'axe principal (PC1) capture à lui seul 98% de la variance totale, illustrant que le milieu de culture est le facteur déterminant majeur du profil transcriptomique, loin devant la variabilité technique inter-réplicats (PC2 < 1%). Le regroupement compact des réplicats biologiques (Sérum en bleu, BHI en rouge) atteste d'une excellente reproductibilité expérimentale, validant ainsi la pertinence biologique de l'analyse différentielle qui suit.  

#4. Analyse Différentielle : Identification des signatures d'adaptationRéorganisation globale du transcriptome  
L'analyse statistique réalisée avec le package DESeq2 a permis de quantifier les variations d'expression génique entre la condition de croissance optimale (BHI) et la condition de stress (Sérum). La distribution globale des résultats, visualisée sous forme de "Volcano Plot" (Figure 5), indique une modification transcriptomique massive. Une large proportion du génome apparaît différentiellement exprimée, illustrée par la dispersion des points rouges signifiant une régulation statistiquement significative. Cette observation indique qu'_E.faecium_ ne se contente pas de survivre passivement dans le sérum, mais adapte profondément sa physiologie et reprogramme son expression génique pour répondre aux contraintes de cet environnement hostile.

![volcano plot](https://github.com/user-attachments/assets/d688fe29-a8a4-403f-aa7c-9190bae85f70)  
**Figure 5 : Volcano Plot illustrant la régulation différentielle globale.** Chaque point représente un gène. L'axe des abscisses (x) indique l'intensité du changement (Log2 Fold Change) : les points à droite (positifs) sont surexprimés en Sérum. L'axe des ordonnées (y) indique la significativité statistique (-Log10 P-value).  

**Induction des voies de biosynthèse et réponse au stress**
L'examen approfondi des gènes les plus surexprimés confirme clairement les mécanismes d'adaptation nutritionnelle décrits dans la littérature. Conformément aux observations de Zhang et al., la réponse majeure de la bactérie réside dans l'activation du métabolisme des nucléotides pour compenser la pauvreté du sérum en précurseurs libres.

Comme le détaille le Tableau 5, l'induction la plus marquée concerne l'opéron de biosynthèse des purines, avec des gènes comme purD et purH affichant des facteurs de régulation (Log2 Fold Change) supérieurs à 7, ce qui correspond à une surexpression de plus de 128 fois par rapport à la condition contrôle. Cette augmentation massive suggère que la synthèse de novo des purines constitue le facteur limitant principal pour la croissance bactérienne dans le sang. Parallèlement, la voie de biosynthèse des pyrimidines est également sollicitée, comme en témoigne l'induction significative, bien que plus modérée, du cluster pyr (pyrK_2, pyrF, pyrE). Cette régulation coordonnée assure à la bactérie un stock intracellulaire équilibré de nucléotides, indispensable à la réplication de son ADN et à la transcription de ses ARNm en milieu carencé.

**Tableau 1 :**  Surexpression des gènes clés du métabolisme et de la résistance.  

![Tableau gène](https://github.com/user-attachments/assets/deea7035-22cd-4803-a096-e0027e49f40c)  
  
Au-delà du métabolisme central, notre analyse met en évidence un lien intéressant entre le stress environnemental et la virulence. Le gène vanA, responsable de la résistance à la vancomycine et situé sur le Plasmide 2, est significativement surexprimé (+1,52) en présence de sérum, et ce même en l'absence de pression antibiotique. Ce résultat suggère que l'environnement sanguin agit comme un signal de danger global, plaçant la bactérie dans un état de vigilance accrue ("priming"). Cette co-activation du métabolisme de survie et des déterminants de résistance pourrait expliquer la difficulté de traiter les bactériémies à E._faecium_, la bactérie étant déjà pré-adaptée pour résister aux agressions extérieures.


