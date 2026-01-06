# Logbook

## Environnement de travail
Toutes les analyses ont été réalisées sur un environnement Linux.
Les données brutes sont stockées dans le dossier `data/raw/`.

---

## Étape 1 : Contrôle Qualité des données brutes (Quality Control)

**Objectif :** Vérifier la qualité des lectures de séquençage avant l'assemblage (scores Phred, contenu en adaptateurs).  
**Logiciel utilisé :** FastQC v0.12.1  
**Input :** fichier fastq  
**Output :**  rapport html [E745.CHR.paired_dat1_fastqc.html](https://github.com/user-attachments/files/24453935/E745.CHR.paired_dat1_fastqc.html), [E745.CHR.paired_dat2_fastqc.html](https://github.com/user-attachments/files/24453938/E745.CHR.paired_dat2_fastqc.html), [E754.CHR_fastqc.html](https://github.com/user-attachments/files/24453943/E754.CHR_fastqc.html)


### 1.1 Analyse des reads Illumina et Pacbio
Les fichiers analysés sont :
* `E745.CHR.paired_dat1.fq.gz` (Forward)
* `E745.CHR.paired_dat2.fq.gz` (Reverse)
* `E754.CHR.fastq.gz` (PacBio)  

**Commande exécutée :**
```
# Création du dossier de résultats
mkdir -p results/fastqc 
```
```
# Lancement de FastQC sur les données Illumina
fastqc data/raw/illumina/E745.CHR.paired_dat1.fq.gz data/raw/illumina/E745.CHR.paired_dat2.fq.gz -o results/fastqc/
```
```
# Lancement de FastQc sur les données PacBio
fastqc data/raw/pacbio/E754.CHR.fastq.gz -o results/fastqc/ 
```

---

## Étape 2 : Nettoyage des données (Trimming)

**Objectif :** Éliminer les bases de mauvaise qualité et les éventuels adaptateurs de séquençage pour ne conserver que les données de haute fidélité. Cette étape est cruciale pour éviter les erreurs d'assemblage.   
**Logiciel utilisé :** Trimmomatic v0.39.  
**Input :** fichier fastq  
**Output :** fichier fastq

### 2.1 Nettoyage des reads Illumina

L'analyse FastQC initiale n'ayant révélé aucune contamination significative par les adaptateurs (Adapter Content: Pass), l'étape de suppression des adaptateurs (ILLUMINACLIP) n'a pas été incluse. Seul un filtrage sur la qualité (Quality Trimming) a été appliqué.
Les fichiers traités sont les paires de reads `dat1` et `dat2` (Illumina).

**Commande exécutée :**
```
# Lancement de Trimmomatic en mode Paired-End (PE)
 java -jar ../software/trimmomatic/Trimmomatic-0.39/trimmomatic-0.39.jar PE -phred33 data/raw/illumina/E745.CHR.paired_dat1.fq.gz data/raw/illumina/E745.CHR.paired_dat2.fq.gz results/trimming/E745.CHR.val_1.fq.gz results/trimming/E745.CHR.unpaired_1.fq.gz results/trimming/E745.CHR.val_2.fq.gz results/trimming/E745.CHR.unpaired_2.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36  
```

## Étape 3 : Assemblage de novo (Canu)

**Objectif :** Reconstruire la séquence génomique complète (chromosome et éléments extrachromosomiques) à partir des lectures brutes, sans utiliser de génome de référence. Cette étape vise à transformer les lectures longues (Long Reads) en séquences continues appelées "contigs".  
**Logiciel utilisé :** Canu v2.2.  
**Input :** fichier fastq    
**Output :** fichier fasta

### 3.1 Assemblage des reads PacBio

L'exécution a été configurée pour un environnement local avec une contrainte de mémoire (12 Go) sur une capacité totale de 16Go de RAM, il est important d'ajouté une contrainte pour le logiciel afin d'éviter que toutes les ressources soient destiné à l'environnement locale et conserver pour le fonctionnement de la machine.

**Commande exécutée :**

```
# Lancement de l'assemblage Canu 
canu \
 -p efaecium \
 -d results/assemblage_canu \
 genomeSize=2.8m \
 useGrid=false \
 maxMemory=12 \
 maxThreads=4 \
 corOutCoverage=1000 \
 corMhapSensitivity=high \
 -pacbio data/raw/pacbio/*.fastq.gz
```  
## Étape 4 : Évaluation de l'assemblage

**Objectif :** Caractériser les métriques de l'assemblage fourni (taille totale, nombre de contigs, N50) afin de valider sa qualité et sa continuité avant de l'utiliser comme référence pour l'annotation et l'alignement des reads.  
**Logiciel utilisé :** QUAST v5.3.0  
**Input :** fichier fasta (E754.fasta)  
**Output :** rapport htlm [report.html](https://github.com/user-attachments/files/24450830/report.html)

### 4.1 Analyse des métriques d'assemblage

Suite aux limitations matérielles rencontrées lors de l'assemblage local, l'évaluation a été réalisée sur le fichier d'assemblage validé fourni par l'encadrement (`E754.canu.contigs.fasta`). L'outil QUAST a été utilisé pour générer un rapport de qualité sans référence externe, permettant d'identifier la structure du génome (chromosome unique et plasmides potentiels).

**Commande exécutée :**

```bash
# Lancement de l'analyse QUAST sur l'assemblage fourni
# Les résultats sont stockés dans le dossier 'results/quast_evaluation'
quast data/references/E754.fasta -o results/quast_evaluation
```