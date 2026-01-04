Project_Genomics_E_faecium_E745/
├── README.md                   # Documentation principale du projet (Contexte, Méthodes, Résultats)
├── data/
│   ├── raw/                    # Données brutes (Non modifiées)
│   │   ├── illumina/
│   │   │   ├── E745.CHR.paired_dat1.fq.gz
│   │   │   └── E745.CHR.paired_dat2.fq.gz
│   │   └── pacbio/
│   │       └── E754.CHR.fastq.gz
│   └── provided_assembly/      # Assemblage de secours (suite à l'échec de Canu)
│       └── E754.fasta
├── scripts/                    # Scripts Bash/Python pour l'exécution du pipeline
│   ├── 01_quality_control.sh
│   ├── 02_trimming.sh
│   └── 03_assembly_canu.sh
├── results/                    # Sorties des logiciels
│   ├── 01_fastqc/              # Rapports HTML FastQC
│   ├── 02_trimmomatic/         # Reads nettoyés (.val) et orphelins (.unpaired)
│   │   ├── E745.CHR.val_1.fq.gz
│   │   ├── E745.CHR.val_2.fq.gz
│   │   └── logs/
│   └── 03_canu_attempt/        # Logs de l'assemblage échoué
│       └── canu.log
└── docs/                       # Documentation supplémentaire et images
    ├── logbook.md              # Journal de bord
    └── images/                 # Captures d'écran (ex: erreur Canu)
Détail du Pipeline (Inputs / Outputs)
Pour votre documentation (le fichier README.md ou Pipeline.md), voici la description technique rigoureuse de chaque étape basée sur votre travail.
Étape 1 : Contrôle Qualité (Quality Control)
Objectif : Évaluer la qualité des bases brutes (Phred Score) et le contenu en adaptateurs.
Logiciel : FastQC v0.12.1.
Input (Entrée) :
Illumina : data/raw/illumina/E745.CHR.paired_dat1.fq.gz, dat2.fq.gz.
PacBio : data/raw/pacbio/E754.CHR.fastq.gz.
Output (Sortie) :
Rapports HTML (results/01_fastqc/*.html) montrant >Q30 pour Illumina et ~Q12 pour PacBio.
+1
Étape 2 : Nettoyage des données (Trimming)
Objectif : Filtrage sur la qualité (Quality Trimming) uniquement, car aucun adaptateur n'a été détecté.
Logiciel : Trimmomatic v0.39 (Mode PE - Paired End).
Paramètres clés : LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36.
Input (Entrée) :
data/raw/illumina/E745.CHR.paired_dat1.fq.gz
data/raw/illumina/E745.CHR.paired_dat2.fq.gz
Output (Sortie) :
Paired (Conservés) : results/02_trimmomatic/E745.CHR.val_1.fq.gz et val_2.fq.gz (Utilisés pour la suite).
Unpaired (Rejetés/Orphelins) : results/02_trimmomatic/E745.CHR.unpaired_*.fq.gz.
Résultat : 100% de survie des reads (Pas de perte significative).
Étape 3 : Tentative d'Assemblage de novo (Échouée)
Objectif : Assemblage hybride ou Long-Read pour obtenir des contigs.
Logiciel : Canu v2.2.
Paramètres clés : genomeSize=2.8m, maxMemory=12, useGrid=false (Environnement local limité).
Input (Entrée) :
PacBio : data/raw/pacbio/E754.CHR.fastq.gz.
Output (Sortie) :
FAILURE : Le processus s'est arrêté après la correction ("Unitigging skipped; no corrected reads to assemble").
Log file : results/03_canu_attempt/canu.log.
Analyse de l'échec : Couverture insuffisante (~22x) combinée à une limitation de RAM empêchant une correction plus sensible.
Étape 4 : Intégration de l'Assemblage de Référence (Pivot)
Objectif : Poursuivre les analyses génomiques (annotation, recherche de résistance).
Action : Importation de l'assemblage validé externe.
Input (Entrée) : Fichier fourni par l'encadrement.
Output (Sortie stockée) : data/provided_assembly/E754.fasta.

