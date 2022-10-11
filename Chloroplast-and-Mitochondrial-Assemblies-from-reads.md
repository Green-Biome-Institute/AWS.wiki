To do an assembly of the chloroplast or mitochondrial assembly from our sequencing reads, we use a program called [GetOrganelle](https://github.com/Kinggerm/GetOrganelle). This program and its default databases are already installed on the GBI Bioinformatics AMI. If you need help installing it somewhere else, please follow the instructions on their Github page linked above.

The executable within GetOrganelle that we will be using is a python script named `get_organelle_from_reads.py`

There are many examples of this commands usage, so I will just show three copies of the command here, one for a chloroplast assembly and one for a mitochondrial assembly both using the default embryophyta database, and one for a chloroplast assembly using a custom database.

Chloroplast assembly:

```
get_organelle_from_reads.py -1 GBI-2_Cmolli_S78_R1_001_val_1.fq.gz -2 GBI-2_Cmolli_S78_R2_001_val_2.fq.gz  -t 8 -o CMollis_PT_embplantseed -F embplant_pt -R 10
```

Mitochonrdial assembly:
```
get_organelle_from_reads.py -1 GBI-2_Cmolli_S78_R1_001_val_1.fq.gz -2 GBI-2_Cmolli_S78_R2_001_val_2.fq.gz -t 8 -o CMollis_MT_embplantseed -F embplant_mt -R 10
```

Chloroplast assembly with custom database named `Clinariifolia_NADH_HQ384819.fasta`:
```
get_organelle_from_reads.py -1 GBI-2_Cmolli_S78_R1_001_val_1.fq.gz -2 GBI-2_Cmolli_S78_R2_001_val_2.fq.gz -t 8 -o CMollis_PT_customseed -F embplant_mt -R 10 -s Clinariifolia_NADH_HQ384819.fasta
```
