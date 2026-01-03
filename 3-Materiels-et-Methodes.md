# Logbook

## Environnement de travail
Toutes les analyses ont été réalisées sur un environnement Linux.
Les données brutes sont stockées dans le dossier `data/raw/`.

---

## Étape 1 : Contrôle Qualité des données brutes (Quality Control)

**Objectif :** Vérifier la qualité des lectures de séquençage avant l'assemblage (scores Phred, contenu en adaptateurs).  
**Logiciel utilisé :** FastQC v0.12.1

### 1.1 Analyse des reads Illumina (Short Reads)
Les fichiers analysés sont :
* `E745.CHR.paired_dat1.fq.gz` (Forward)
* `E745.CHR.paired_dat2.fq.gz` (Reverse)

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

### 2.1 Nettoyage des reads Illumina

L'analyse FastQC initiale n'ayant révélé aucune contamination significative par les adaptateurs (Adapter Content: Pass), l'étape de suppression des adaptateurs (ILLUMINACLIP) n'a pas été incluse. Seul un filtrage sur la qualité (Quality Trimming) a été appliqué.
Les fichiers traités sont les paires de reads `dat1` et `dat2` (Illumina).

**Commande exécutée :**
```
# Lancement de Trimmomatic en mode Paired-End (PE)
 java -jar ../software/trimmomatic/Trimmomatic-0.39/trimmomatic-0.39.jar PE -phred33 data/raw/illumina/E745.CHR.paired_dat1.fq.gz data/raw/illumina/E745.CHR.paired_dat2.fq.gz results/trimming/E745.CHR.val_1.fq.gz results/trimming/E745.CHR.unpaired_1.fq.gz results/trimming/E745.CHR.val_2.fq.gz results/trimming/E745.CHR.unpaired_2.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36


