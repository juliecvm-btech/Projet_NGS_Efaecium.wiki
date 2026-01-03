# Résultats du Contrôle Qualité (FastQC)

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

# Résultat du nettoyage avec trimmomatic 

Les données d'illumina de base sont d'une excellente qualité. Afin que nos données soient correctes, nous avons nettoyé nos données tout de même avec Trimmomatic.

**Résultats du Trimming :**  

**Input Read Pairs :** 184330  

**Both Surviving :** 184328 (100.00%)  

**Dropped :** 0 (0.00%)  
  
**Conclusion :** La qualité exceptionnelle des données brutes est confirmée ; aucune perte significative n'a été engendrée par le filtrage.
100% des lectures ont survécu au nettoyage; le nettoyage n'a rien jeté.  

## 3. Analyse de l'assemblage du génome *de novo* avec Canu  

L'exécution du pipeline Canu n'a pas permis de générer l'assemblage final (*contigs*). Comme le montre la sortie du terminal ci-dessous, le processus s'est interrompu automatiquement après l'étape de correction avec le message d'erreur : `Unitigging skipped; no corrected reads to assemble`.

![
<img width="1567" height="253" alt="image" src="https://github.com/user-attachments/assets/94811cd2-94fe-428f-b3c8-5d8fc5c7e1f4" />
](résultat_assemblage_canu.png)

Cet échec technique s'explique par la conjonction de deux facteurs limitants :
1.  **Une couverture de séquençage initiale insuffisante (~22x)** : Après l'étape de correction des erreurs et de nettoyage (*trimming*), la quantité de séquences de haute qualité restantes est tombée sous le seuil critique nécessaire à l'algorithme pour construire des chevauchements fiables.
2.  **Des contraintes matérielles (Mémoire RAM)** : L'environnement d'exécution local ne dispose pas des ressources suffisantes pour utiliser des paramètres de correction plus sensibles (et donc plus coûteux en mémoire) qui auraient potentiellement permis de compenser la faible couverture.

**Conclusion :**
L'assemblage *de novo* n'étant pas réalisable dans ces conditions, nous utiliserons pour la suite des analyses le fichier d'assemblage validé et fourni par l'encadrement : `E754.canu.contigs.fasta`.
