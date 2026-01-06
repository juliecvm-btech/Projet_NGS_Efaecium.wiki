# Résultats du Contrôle Qualité (FastQC)  

Voici les rapports HTML obtenus à la suite de l'analyse avec FastQC :  
[E745.CHR.paired_dat1_fastqc.html](https://github.com/user-attachments/files/24450970/E745.CHR.paired_dat1_fastqc.html)  
[E745.CHR.paired_dat2_fastqc.html](https://github.com/user-attachments/files/24450973/E745.CHR.paired_dat2_fastqc.html)  
[E754.CHR_fastqc.html](https://github.com/user-attachments/files/24450977/E754.CHR_fastqc.html)  

## 1. Analyse des données Illumina (Short Reads)

Les rapports FastQC des fichiers `E745.CHR.paired_dat1` et `dat2` montrent une excellente qualité globale.
* **Qualité des bases (Phred Score) :** Les scores restent supérieurs à Q30 (1 erreur pour 1000 bases) sur l'ensemble des 150 nucléotides. Aucune chute significative n'est observée en fin de lecture.
* **Contenu en adaptateurs :** Aucun adaptateur résiduel n'a été détecté automatiquement par FastQC.

## 2. Analyse des données PacBio (Long Reads)
Le rapport du fichier `E754.CHR` présente un profil caractéristique des technologies "Long Read". PacBio est utilisé pour des longs reads. Cette technologie produit plus d'erreurs de séquençage, mais nous ne cherchons pas la précision exacte. Le but est de séquencer le génome en entier pour assembler les régions répétées :
* **Qualité des bases :** Les scores sont faibles (moyenne ~Q12), ce qui est attendu pour cette technologie. Les nombreuses "erreurs" signalées par FastQC sont dues au bruit de fond aléatoire du séquençage PacBio.
* **Distribution des longueurs :** Les lectures atteignent plus de 20 kbp, ce qui permettra de franchir les zônes répétées et d'assurer la continuité de l'assemblage (contiguité).

**Conclusion :** La qualité des données est de très bonne qualité, le séquençage avec la technologie illumina s'est déroulé correctement. Effectivement, illumina est performant et fiable sur des shorts reads. Cependant, la qualité des données avec PacBio est plus faible, mais il s'agit de très longs reads, ce qui est plutôt normal. Le taux d'erreur en général avec PacBio est entre 10 et 15%.
La cause des faibles scores PacBio est intrinsèque à la physique du séquençage en molécule unique, c'est-à-dire le bruit du signal.
La combinaison des deux technologies est nécessaire car sans PacBio, le génome serait assemblé mais rempli de frameshifts, c'est pourquoi illumina est utilisé pour corriger la séquence finale.

## 3. Résultat du nettoyage avec trimmomatic 

Les données d'illumina de base sont d'une excellente qualité. Afin que nos données soient correctes, nous avons nettoyé nos données tout de même avec Trimmomatic.

**Résultats du Trimming :**  

**Input Read Pairs :** 184330  

**Both Surviving :** 184328 (100.00%)  

**Dropped :** 0 (0.00%)  
  
**Conclusion :** La qualité exceptionnelle des données brutes est confirmée ; aucune perte significative n'a été engendrée par le filtrage.
100% des lectures ont survécu au nettoyage; le nettoyage n'a rien jeté.  

## 4. Analyse de l'assemblage du génome *de novo* avec Canu  

L'exécution du pipeline Canu n'a pas permis de générer l'assemblage final (*contigs*). Comme le montre la sortie du terminal ci-dessous, le processus s'est interrompu automatiquement après l'étape de correction avec le message d'erreur : `Unitigging skipped; no corrected reads to assemble`.

![Echec assemblage Canu](https://github.com/user-attachments/assets/3a2cdabf-4799-4e9f-8b2a-c951be1a6dd4)
**Figure 1 :** Script du résultat de l'échec de l'assemblage avec Canu du génome d'E745 

Cet échec technique s'explique par deux facteurs limitants :
1.  **Une couverture de séquençage initiale insuffisante (~22x)** : Après l'étape de correction des erreurs et de nettoyage (*trimming*), la quantité de séquences de haute qualité restantes est tombée sous le seuil critique nécessaire à l'algorithme pour construire des chevauchements fiables.
2.  **Des contraintes matérielles (Mémoire RAM)** : L'environnement d'exécution local ne dispose pas des ressources suffisantes pour utiliser des paramètres de correction plus sensibles (et donc plus coûteux en mémoire) qui auraient pu compenser la faible couverture.

**Conclusion :**
L'assemblage *de novo* n'étant pas réalisable dans ces conditions, nous utiliserons pour la suite des analyses le fichier d'assemblage validé et fourni par l'encadrement : `E754.fasta`.

## Étape 5 : Évaluation de l'assemblage (QUAST)

**Objectif :** Valider la qualité métrique de l'assemblage fourni (`E754.canu.contigs.fasta`) avant de procéder aux analyses fonctionnelles.
**Outil :** QUAST (Quality Assessment Tool for Genome Assemblies).

### 4.1 Résultats des métriques d'assemblage

L'analyse QUAST révèle un assemblage de très haute continuité, caractérisé par un nombre réduit de fragments (contigs) et un N50 couvrant la quasi-totalité du génome principal.

| Métrique | Valeur | Interprétation |
| :--- | :--- | :--- |
| **Nombre de contigs** | 7 | Indique un génome quasi-complet, composé probablement d'un chromosome et de 6 éléments extrachromosomiques (plasmides). |
| **Taille totale** | 3 168 410 pb (~3.17 Mb) | Correspond à la taille attendue pour *Enterococcus faecium*. |
| **Plus grand contig** | 2 765 010 pb | Correspond à la séquence complète du chromosome. |
| **N50** | 2 765 010 pb | Indique une continuité parfaite du chromosome (assemblé en un seul tenant). |
| **GC (%)** | 37.7 % | Contenu en GC typique de l'espèce *E. faecium*. |

![Graph_quast_E745](https://github.com/user-attachments/assets/4e9e0eb0-3f55-4253-bd3c-b45fc503037a)

**Figure 2 :** Graphique cumulatif représentant le nombre de contigs en fonction de leurs longueurs nécessaire pour reconstruire le génome de E745.

## 6. Discussion et Interprétation

> **Problématique :** *Dans quelle mesure l'analyse bio-informatique du génome hybride d'Enterococcus faecium E745 permet-elle de valider l'architecture plasmidique complexe et le profil de multi-résistance décrit par Zhang et al. ?*

L'analyse des données de séquençage, confrontée aux limitations techniques rencontrées et à la littérature (Zhang *et al.*, 2017), permet de valider la pertinence du modèle hybride sur trois points critiques :

### 1. La nécessité absolue des Long Reads pour la structure génomique
La tentative d'assemblage avortée démontre *a contrario* la complexité structurelle du génome d'*E. faecium* E745. L'échec de la reconstruction sous faible couverture confirme que les éléments répétitifs et les plasmides (vecteurs de la résistance) ne peuvent être résolus linéairement sans une profondeur de séquençage **PacBio** suffisante. La longueur des lectures validée lors du contrôle qualité (>20 kbp) est le seul levier technique capable de franchir ces zones répétées (*scaffolding*) pour théoriquement circulariser les plasmides, là où les *short reads* seuls échouent.

### 2. La synergie Hybride pour la précision du Résistome
La validation fonctionnelle des gènes de résistance (notamment le cluster *vanA*) repose sur l'intégrité de la séquence nucléotidique. Bien que la technologie PacBio apporte la continuité structurelle, son taux d'erreur intrinsèque génèrerait des décalages de phase (*frameshifts*) fatals pour l'annotation. L'excellente qualité des données **Illumina**, démontrée par nos analyses post-trimming, est donc indispensable pour "polir" l'assemblage final. C'est cette correction qui transforme une structure brute en une séquence biologiquement interprétable.

### 3. Conclusion : De la technique à la validation biologique
L'utilisation de l'assemblage consensus `E745.fasta` pour la suite du projet est donc justifiée non pas comme un simple palliatif technique, mais comme la seule représentation valide de la biologie de la souche. Ce fichier incarne la réussite de l'approche hybride préconisée par Zhang *et al.* : il combine la **géographie** du génome (position des plasmides via PacBio) avec la **précision** de l'information génétique (séquence des gènes via Illumina), permettant ainsi l'étude fiable des mécanismes de dissémination de la résistance à la vancomycine.