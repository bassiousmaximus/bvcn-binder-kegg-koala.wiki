# Welcome back to the GCBS 5086 Wikipage

## Business for today *March 18th, 2021*<br />
1) File/directory organization <br />
2) Generating seq file summaries using python scripts <br />
3) KEGG decoder “from the top”-Genomes <br />
4) KEGG decoder: Environmental Metagenomes <br />
5) KEGG decoder: Genetic potential vs. activity in animal gut<br />
6) LET'S TALK ABOUT POTENTIAL PROJECTS.

All questions regarding this work can be directed to:  

**Gustavo A. Ramírez**<br />
email: ramirezg@westernu.edu<br />
Twitter: @zombiephylotype<br />
https://orcid.org/0000-0001-8122-4898 <br />

As before, we will get everyone on board with the proper software and data for today via binder! <br />

# Binder

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bassiousmaximus/bvcn-binder-kegg-koala/master?urlpath=lab)<br />
Just click the launch/binder icon and enter a fully-functional UNIX working environment! When ready, click on the $_Terminal icon to start a terminal window. This is your work environment, as before 💻  


## 1. Getting organized!


<details>
<summary> Consolidating files according to data type in new directories </summary>
<br>
Once in your home directory, change directories to /GCBS_data and list the files as follows: 
<br><br>

to enter the directory, type the following command.
```{!, cache=TRUE}
ls
cd GCBS_data/
ls
```

Here you should have the following items: KEGGdecoData,  seq_length.py, summary_stats.sh. <br />
One is a directory and two are "scripts" or files containing executable code. <br />
The code in seq_length.py and summary_stats.sh, is written in the python and shell languages, respectively. <br />

For now let's ignore the executables (programs) and change directories into the KEGGdecoData directory and list the contents as follows: <br />

```{!}
cd KEGGdecoData/
ls
```
Here, we see a total of 15 files. Side note: You can explicitly count the items in a directory using the code below!: <br />
This command uses a "pipe", ie: combines two commands: ls = list stuff [and then "|"] wc -  =  count the lines. <br />

```{!}
ls | wc -l
```
Anyhow, here we see the following: **15 files that either end with .txt, .faa, or .fasta** <br />

FYI: .faa, .fa, .fasta are common extension for the FASTA file type (we've seen this before!) <br />

FASTA means that a line contains ">" followed by a "name" followed by a return and a second line contains the sequence of nucleotides or proteins! <br />

.fasta [also often written with an .fa extension (as opposed to .faa)] files contain nucleic acid sequences.<br />

.faa files contain amino acid sequences. <br />

Examples:<br />
.fasta or .fa file:<br />

&gt; Seq1<br />
ATGCCCCAAT<br />
&gt; Seq2<br />
GGGCCTAAA<br />

Have a look at one file of each fasta extension type:<br />


```{!}
head Alpha_MAG_56.fasta
head ArabianSea_subMG.faa
```

**Bonus**: Look at the top lines of all .faa files using a wild card!:<br />

```{!}
head *.faa
```
Don't forget to clear your screen as needed:<br />

```{!}
clear
```

Also, if you decide to view with "less", pressing the "q" key will get you out of viewer mode! <br />

# Making new directories
Make the following new directories (mkdir command): 

```{!}
mkdir MAGs
mkdir Ocean_MGs
mkdir Gut_MGs
mkdir Sponge_MG_MT
```
Next we will <br />
i) move Alpha_MAG_56.fasta (a metagenome assembled genome!) into the MAGs direcotry <br />
ii) move all ocean files and metagenomes to the Ocean_MGs directory <br />
iii) move all Gut files and metagenomes to the Gut_MGs directory <br />
and finally,<br />
iv) move all Sponge files, metagenome and metatrascriptome to the Sponge_MG_MT directory<br />
as follows: <br />

```{!}
mv Alpha_MAG_56.fasta MAGs
mv *Sea* Ocean_MGs
mv Pacific* Ocean_MGs
mv SpongeM* Sponge_MG_MT
mv *GutM* Gut_MGs
```

Now check that there are no "lost files" in the directory... they should all be in a folder:<br />

```{!}
ls
```
**Bonus BASH points**: list all files within all directories simultaneously: <br />

```{!}
ls ./*
```
 <br />

# Important points here!: <br />

1) Every "metagenome file" here is actually predicted proteins from the metagenome rather than genes. <br />

The sole exception is the MAG file: Alpha_MAG_56.fasta. (why you ask?: I didn't know how much data I could pre-load to binder, that is, adding the nucleotide fasta (largest files) and  amino acid fasta eats up storage space quickly!). Just know that for every AA file there is also a nucleic acid file from which the proteins were predicted!<br />

2) Predicted protein files (.faa) are the input for KEGG annotation using a KOALA (examples coming up!). <br />

**Now, for the MAG nucleotide file (Alpha_MAG_56.fasta), we will generate the AA file (.faa) and get annotations using KEGG Ghost Koala from scratch!** <br />

# BIG PICTURE HERE: The annotation files for each metagenome (.txt files) are what we need to run KEGGdecoder!!!! <br />


# Takehome points: <br />
To annotate a genome/MG/MT and eventually predict metabolic pathways with KEGG decoder you will need to: <br />
i) Take the DNA file (.fasta) and predict proteins using prodigal/prokka <br />
ii) Take the predicted AA file (.faa) and submit it to KEGG Koala <br />
iii) Get the Koala annotations (.txt) and use as input for KEGG decoder <br />
iv) Get a cool KEGG decoder pathway completion heat map and enjoy! 🤓 

</pre>
</details>







## 1. Getting organized!


<details>
<summary> Consolidating files according to data type in new directories </summary>
<br>
Once in your home directory, change directories to /GCBS_data and list the files as follows: 
<br><br>

to enter the directory, type the following command.
```{!, cache=TRUE}
ls
cd GCBS_data/
ls
```

Here you should have the following items: KEGGdecoData,  seq_length.py, summary_stats.sh. <br />
One is a directory and two are "scripts" or files containing executable code. <br />
The code in seq_length.py and summary_stats.sh, is written in the python and shell languages, respectively. <br />

For now let's ignore the executables (programs) and change directories into the KEGGdecoData directory and list the contents as follows: <br />

```{!}
cd KEGGdecoData/
ls
```
Here, we see a total of 15 files. Side note: You can explicitly count the items in a directory using the code below!: <br />
This command uses a "pipe", ie: combines two commands: ls = list stuff [and then "|"] wc -  =  count the lines. <br />

```{!}
ls | wc -l
```
Anyhow, here we see the following: **15 files that either end with .txt, .faa, or .fasta** <br />

FYI: .faa, .fa, .fasta are common extension for the FASTA file type (we've seen this before!) <br />

FASTA means that a line contains ">" followed by a "name" followed by a return and a second line contains the sequence of nucleotides or proteins! <br />

.fasta [also often written with an .fa extension (as opposed to .faa)] files contain nucleic acid sequences.<br />

.faa files contain amino acid sequences. <br />

Examples:<br />
.fasta or .fa file:<br />

&gt; Seq1<br />
ATGCCCCAAT<br />
&gt; Seq2<br />
GGGCCTAAA<br />

Have a look at one file of each fasta extension type:<br />


```{!}
head Alpha_MAG_56.fasta
head ArabianSea_subMG.faa
```

**Bonus**: Look at the top lines of all .faa files using a wild card!:<br />

```{!}
head *.faa
```
Don't forget to clear your screen as needed:<br />

```{!}
clear
```

Also, if you decide to view with "less", pressing the "q" key will get you out of viewer mode! <br />

# Making new directories
Make the following new directories (mkdir command): 

```{!}
mkdir MAGs
mkdir Ocean_MGs
mkdir Gut_MGs
mkdir Sponge_MG_MT
```
Next we will <br />
i) move Alpha_MAG_56.fasta (a metagenome assembled genome!) into the MAGs direcotry <br />
ii) move all ocean files and metagenomes to the Ocean_MGs directory <br />
iii) move all Gut files and metagenomes to the Gut_MGs directory <br />
and finally,<br />
iv) move all Sponge files, metagenome and metatrascriptome to the Sponge_MG_MT directory<br />
as follows: <br />

```{!}
mv Alpha_MAG_56.fasta MAGs
mv *Sea* Ocean_MGs
mv Pacific* Ocean_MGs
mv SpongeM* Sponge_MG_MT
mv *GutM* Gut_MGs
```

Now check that there are no "lost files" in the directory... they should all be in a folder:<br />

```{!}
ls
```
**Bonus BASH points**: list all files within all directories simultaneously: <br />

```{!}
ls ./*
```
 <br />

# Important points here!: <br />

1) Every "metagenome file" here is actually predicted proteins from the metagenome rather than genes. <br />

The sole exception is the MAG file: Alpha_MAG_56.fasta. (why you ask?: I didn't know how much data I could pre-load to binder, that is, adding the nucleotide fasta (largest files) and  amino acid fasta eats up storage space quickly!). Just know that for every AA file there is also a nucleic acid file from which the proteins were predicted!<br />

2) Predicted protein files (.faa) are the input for KEGG annotation using a KOALA (examples coming up!). <br />

**Now, for the MAG nucleotide file (Alpha_MAG_56.fasta), we will generate the AA file (.faa) and get annotations using KEGG Ghost Koala from scratch!** <br />

# BIG PICTURE HERE: The annotation files for each metagenome (.txt files) are what we need to run KEGGdecoder!!!! <br />


# Takehome points: <br />
To annotate a genome/MG/MT and eventually predict metabolic pathways with KEGG decoder you will need to: <br />
i) Take the DNA file (.fasta) and predict proteins using prodigal/prokka <br />
ii) Take the predicted AA file (.faa) and submit it to KEGG Koala <br />
iii) Get the Koala annotations (.txt) and use as input for KEGG decoder <br />
iv) Get a cool KEGG decoder pathway completion heat map and enjoy! 🤓 

</pre>
</details>