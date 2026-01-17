Les analyses bio-informatiques ont été réalisées dans un environnement Linux (WSL). La majorité des logiciels (SPAdes, BWA, Samtools, Pilon, Prokka, Bowtie2, Subread) a été déployée via le gestionnaire d'environnements Conda pour assurer la gestion des dépendances. Les outils de contrôle qualité et de prétraitement (FastQC, MultiQC, Trimmomatic) ainsi que l'outil de validation d'assemblage (QUAST) ont été exécutés en installation locale standard.

# 1. Contrôle Qualité et Nettoyage des Données  

## 1.1. Évaluation de la qualité (QC)
La qualité des lectures brutes de séquençage (reads) a été évaluée en amont de l'analyse. Les logiciels FastQC (v0.12.1) et MultiQC ont été utilisés pour générer des rapports agrégés, permettant de vérifier les scores de qualité (Phred), la teneur en GC et la présence d'adaptateurs.  
* **Input :** Fichiers de lectures brutes (.fastq.gz) Illumina, PacBio et Nanopore.

* **Output :** Rapports de qualité (.html).

**Commande exécutée :**  
```
fastqc data/raw/illumina/*.fastq.gz -o results/fastqc/
multiqc results/fastqc/ -o results/fastqc_multiqc/
```  
## 1.2. Nettoyage des lectures (Trimming)
Afin d'éliminer les séquences de mauvaise qualité et les adaptateurs résiduels, les lectures Illumina (Paired-end) ont été traitées avec le logiciel Trimmomatic (v0.39). Les bases de qualité inférieure à un score Phred de 3 ont été coupées en début et fin de lecture, et une fenêtre glissante (Sliding Window 4:15) a été appliquée. Seules les lectures d'une longueur minimale de 36 paires de bases ont été conservées.  
* **Input :** Fichiers bruts Illumina R1 et R2 (.fastq.gz).

* **Output :** Fichiers nettoyés pairs (.val_1.fq.gz, .val_2.fq.gz) et orphelins (.unpair).

**Commande exécutée (Exemple Génomique) :**  
```
trimmomatic PE -threads 4 \
data/raw/illumina/E745.CHR.paired_dat1.fq.gz data/raw/illumina/E745.CHR.paired_dat2.fq.gz \
results/trimming/genome_reads/pair/E745.CHR.val_1.fq.gz results/trimming/genome_reads/unpair/E745.CHR.unpair_1.fq.gz \
results/trimming/genome_reads/pair/E745.CHR.val_2.fq.gz results/trimming/genome_reads/unpair/E745.CHR.unpair_2.fq.gz \
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```  
# 2. Assemblage Génomique et Validation
## 2.1. Assemblage Hybride et Reconstruction
Une stratégie d'assemblage "Super Hybride" a été adoptée pour combiner la précision des lectures courtes (Illumina) et la longueur des lectures longues (PacBio et Nanopore). L'assemblage de novo a été réalisé avec l'assembleur SPAdes (v3.15, via Conda).

Suite à l'assemblage, une reconstruction manuelle a été effectuée sur l'IDE PyCharm pour concaténer et organiser les contigs correspondant au chromosome et aux 6 plasmides identifiés, aboutissant à un assemblage brut nommé `E745_Final_Genome_SuperHybrid.fasta`.  
* **Input (SPAdes) :** Reads Illumina nettoyés, Reads PacBio et Nanopore.

* **Output (SPAdes) :** Contigs bruts (contigs.fasta).

* **Input (PyCharm) :** Contigs bruts.

* **Output (PyCharm) :** Assemblage reconstruit (E745_Final_Genome_SuperHybrid.fasta).  

## 2.2. Évaluation comparative (QUAST)
La qualité des assemblages a été évaluée de manière itérative avec le logiciel QUAST. Une analyse comparative a été menée sur les différents assemblages générés (Canu seul, Illumina seul, Hybride) afin de sélectionner le meilleur candidat. Les métriques clés analysées comprenaient le N50, le L50, le nombre de contigs, la longueur totale de l'assemblage et la fraction du génome de référence couvert. Le génome de référence E745.fasta a été utilisé comme comparateur.  

* **Input :** Assemblage E745_Final_Genome_SuperHybrid.fasta et Référence E745.fasta.

* **Output :** Rapport d'évaluation (report.html, report.txt).  

**Commande exécutée :**  
```
quast.py results/assemblage/assembly_superhybrid_CHR_plasmid/E745_Final_Genome_SuperHybrid.fasta \
-r data/reference/E745.fasta \
-o results/evaluation_quast/quast_super_hybrid_comparison
```  
## 2.3. Polissage du Génome (Correction Pilon)
Afin de corriger les erreurs résiduelles (Indels) inhérentes aux technologies de lectures longues, une étape de polissage a été réalisée avec le logiciel Pilon (v1.24, via Conda). Les lectures Illumina nettoyées ont été alignées sur l'assemblage brouillon (`Draft_Genome.fasta`) à l'aide de BWA-MEM (v0.7.17), puis triées avec Samtools (v1.16).  
* **Input :** Assemblage brouillon (Draft_Genome.fasta) et Reads Illumina nettoyés.

* **Output :** Génome poli final (E745_Final_Polished.fasta) et fichier des changements (.changes).  


**Commandes exécutées :**
```
# 1. Alignement
bwa index results/correction_genome_pilon/polished/Draft_Genome.fasta
bwa mem results/correction_genome_pilon/polished/Draft_Genome.fasta \
    results/trimming/genome_reads/pair/ALL_Illumina_R1.fq.gz \
    results/trimming/genome_reads/pair/ALL_Illumina_R2.fq.gz | \
samtools sort -o results/correction_genome_pilon/polished/mapping_ALL_for_pilon.bam

# 2. Correction 
pilon --genome results/correction_genome_pilon/polished/Draft_Genome.fasta \
      --frags results/correction_genome_pilon/polished/mapping_ALL_for_pilon.bam \
      --output E745_Final_Polished --outdir results/correction_genome_pilon/polished/ \
      --changes --fix all
```  
# 3. Annotation et Visualisation
## 3.1. Annotation Fonctionnelle
L'annotation structurelle et fonctionnelle du génome final poli a été réalisée avec le logiciel Prokka (v1.14.6, via Conda). Cette étape a permis la prédiction des séquences codantes (CDS), des ARNt/ARNr et l'attribution d'identifiants uniques (Locus Tags).  
* **Input :** Génome poli (E745_Final_Polished.fasta).

* **Output :** Fichiers d'annotation (.gff, .gbk, .fna, .faa).  


**Commande exécutée :**  
```
prokka --outdir results/annotation/E745_Annotation_Final_Polished \
       --prefix E745_Final \
       --kingdom Bacteria \
       --locustag MJEHNMBL \
       results/correction_genome_pilon/polished/E745_Final_Polished.fasta
```  
## 3.2. Visualisation Génomique (SnapGene Viewer)
Après l'annotation, les fichiers résultants (`.gff` et `.gbk`) ont été inspectés visuellement à l'aide du logiciel SnapGene Viewer. Cette visualisation a permis de vérifier la localisation des gènes d'intérêt (tels que les gènes de résistance ou les opérons métaboliques) et de confirmer leur positionnement sur le chromosome ou les plasmides respectifs.  
* **Input :** Fichiers annotés (E745_Final.gbk ou .gff).

* **Output :** Visualisation graphique de la carte génétique.

# 4. Analyse Transcriptomique (RNA-seq)
L'analyse de l'expression différentielle a été menée sur 6 échantillons (3 Sérum vs 3 BHI).

## 4.1. Alignement des lectures (Mapping)
Les lectures transcriptomiques nettoyées ont été alignées sur le génome annoté à l'aide de Bowtie2 (via Conda). Un index du génome a été construit, puis l'alignement a été effectué en mode sensible. Les fichiers ont été convertis et triés via Samtools.  
* **Input :** Génome poli (E745_Final_Polished.fasta) et Reads RNA nettoyés (.fastq.gz).

* **Output :** Fichiers d'alignement binaires triés (.bam).

**Commandes exécutées :**  
```
# Indexation
bowtie2-build results/correction_genome_pilon/polished/E745_Final_Polished.fasta results/rnaseq/E745_index

# Alignement (Exemple)
bowtie2 -x results/rnaseq/E745_index \
        -1 results/trimming/transcriptome_reads/pair/ERR69.val_1.fastq.gz \
        -2 results/trimming/transcriptome_reads/pair/ERR69.val_2.fastq.gz \
        -p 4 --very-sensitive-local | \
samtools sort -o results/rnaseq/alignment/ERR1797969_Serum.bam
```  
## 4.2. Quantification de l'expression (Comptage)
Le dénombrement des lectures par gène (CDS) a été effectué avec FeatureCounts (paquet Subread v2.0, via Conda), en utilisant le fichier d'annotation GFF généré par Prokka.  
* **Input :** Fichiers d'alignement (.bam) et Fichier d'annotation (.gff).

* **Output :** Matrice de comptage (gene_counts.txt).  


**Commande exécutée :**  
```
featureCounts -T 4 -p -t CDS -g ID \
-a results/annotation/E745_Annotation_Final_Polished/E745_Final.gff \
-o results/rnaseq/counts/gene_counts.txt \
results/rnaseq/alignment/*.bam
```  

## 4.3. Analyse Statistique Différentielle
L'analyse de l'expression différentielle des gènes a été codée et exécutée dans l'interface RStudio (environnement R), en utilisant le package DESeq2 (Bioconductor). Cet outil utilise un modèle basé sur la distribution binomiale négative pour estimer la dispersion biologique et tester la significativité statistique des changements d'expression (Test de Wald). Il effectue au préalable une normalisation interne (méthode des size factors) pour corriger les biais liés à la profondeur de séquençage et à la composition de la librairie.

* **Input :** Matrice de comptage brute (`gene_counts.txt`) générée par FeatureCounts.

* **Output :** Tableau des gènes différentiellement exprimés (avec Log2 Fold Change et P-value ajustée) et graphiques de visualisation (Volcano Plot).  
```
library(DESeq2)
library(ggplot2)

# 1. Importation de la matrice et définition des conditions
countData <- read.table("results/rnaseq/counts/gene_counts.txt", header=TRUE, row.names=1)
colData <- data.frame(row.names=colnames(countData), condition=factor(c(rep("Serum",3), rep("BHI",3))))

# 2. Exécution du pipeline statistique DESeq2
dds <- DESeqDataSetFromMatrix(countData = countData, colData = colData, design = ~ condition)
dds <- DESeq(dds)
res <- results(dds, contrast=c("condition", "Serum", "BHI"))

# 3. Génération du Volcano Plot
# Création d'une colonne pour colorer les gènes significatifs (padj < 0.05)
res_df <- as.data.frame(res)
res_df$Significatif <- ifelse(res_df$padj < 0.05 & abs(res_df$log2FoldChange) > 1, "Oui", "Non")

ggplot(res_df, aes(x=log2FoldChange, y=-log10(padj), color=Significatif)) +
  geom_point() +
  theme_minimal() +
  labs(title="Volcano Plot : Sérum vs BHI")

# 4. Exportation des résultats finaux
write.csv(res_df, file="Resultats_Efaecium_Serum_vs_BHI.csv")
```