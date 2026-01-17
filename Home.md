# Projet de Génomique : Assemblage de Enterococcus faecium

**Étudiante :** Julie Van Meer, Alix Badoix, Nourine Faiz
**Année :** 2025-2026
**Université :** ESTBB - École Supérieure de Biologie-Biochimie-Biotechnologies

## Contexte du Projet
Ce projet étudie l'adaptation de la souche clinique Enterococcus faecium E745 au sérum humain via une approche de génomique intégrative. Un assemblage hybride de novo (Illumina/PacBio/Nanopore) a d'abord permis de reconstruire un génome de référence complet, constitué d'un chromosome et de six plasmides, validant l'architecture complexe décrite par Zhang _et al._ (2017). L'analyse transcriptomique comparative (RNA-seq : Sérum vs BHI) a ensuite révélé une reprogrammation métabolique majeure en condition de stress. Les résultats mettent en évidence l'induction critique des voies de biosynthèse des nucléotides (pur, pyr) et l'activation en parallèle du gène de résistance vanA, soulignant le lien étroit entre adaptation nutritionnelle et virulence chez ce pathogène opportuniste.

## Objectifs
* Analyser la qualité des données brutes de séquençage (FastQC, Trimmomatic).

* Réaliser un assemblage hybride performant pour reconstituer le chromosome et les plasmides (SPAdes).

* Annoter le génome pour identifier les gènes codants et les facteurs de résistance (Prokka, Abricate).

* Aligner et quantifier les données transcriptomiques sur ce nouveau génome de référence (Bowtie2, FeatureCounts).

* Identifier les gènes différentiellement exprimés entre le milieu BHI et le Sérum pour comprendre la réponse au stress (DESeq2, R).  

## Problématique :
Comment l'approche de génomique intégrative, couplant l'assemblage de novo à l'analyse transcriptomique (RNA-seq), permet-elle de caractériser l'architecture génomique d'E. faecium E745 et de décrypter ses mécanismes d'adaptation et de virulence dans le sérum humain ?


