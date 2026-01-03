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
