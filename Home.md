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



Now, build a BLAST database:

```{!}
makeblastdb -in bin40.fasta -dbtype nucl -out Gdb -max_file_sz 100000000 -parse_seqids
```
-That was fast!<br />

Let's have a look at the output: <br />
```{!}
ls
```
Note that the "database" is split into different files that all start with "Gdb."

Next, we can finally execute the BLAST command! <br />
(which blast algorithm and why?)... <br />

Also, this is you most complex command thus far. What do you think the options mean?

```{!}
tblastx -query recA.fasta -db Gdb -evalue 1e-60 -max_target_seqs 50 -outfmt "6 qseqid sseqid qlen length pident evalue bitscore qstart qend sstart send" -out GBlast_RecA.txt
```
The output is stored here: GBlast_RecA.txt <br />

Let's have a look:
```{!}
ls
less GBlast_RecA.txt
```
Note: pressing lowecase "q" will get you out of view mode.

To interpret the output, we have to recall this: <br />

qseqid sseqid qlen length **pident** **evalue** bitscore qstart qend sstart send<br />

which matches to this:
MG194538.1 gb|MPMQ01000015.1| 618 206 **76.214 1.98e-96** 346 1 618 24238 2362<br />

**Final interpretation**: A RecA homologue is present in this genome!<br />


# Using BLAST to find a gene within a Metagenome <br />

Let's go back to the home directory with:

```{!}
cd 
```
Look around [ie: "list" (ls) the contents]:
```{!}
ls
```
Now, navigate into the **Metagenome** directory to within the BLAST directory as before: <br />

Can be done in one step: 

```{!}
cd BLAST/Metagenome/
```

or two steps:

```{!}
cd BLAST
cd Metagenome
```

List the contents:
```{!}
ls
```
You should see two files here: "ChickenGutMG.fasta", sequences for all the DNA collected from chicken ceca, and "recA.fasta" which we copied over earlier! :chicken: <br />

Now, build a BLAST database, as before:<br />

Note: Keep in mind what changes below (input file name & your db's prefix):

```{!}
makeblastdb -in ChickenGutMG.fasta -dbtype nucl -out MGdb -max_file_sz 100000000 -parse_seqids
```

-That was fast! (It almost always is, else, why use a computer... lol) <br />

Please note we that, for human-reader purposes, we changed the db's to MGdb for "MetaGenome". <br />

have a look:
```{!}
ls
```

Moving on to the alignment(s):<br />

Take a second to understand what's changed this time around...

```{!}
tblastx -query recA.fasta -db MGdb -evalue 1e-60 -max_target_seqs 50 -outfmt "6 qseqid sseqid qlen length pident evalue bitscore qstart qend sstart send" -out MGBlast_RecA.txt
```
Cool! - do we see an output file?:

```{!}
ls
```
There it is!<br />

Let's have a inside look:

```{!}
less MGBlast_RecA.txt
```

How many homologues do we have significant alignments against?<br />

Given that we are working with a metagenome, does this result make sense?<br />

Note: press "q" to exit view mode. <br />

Clear your screen if you haven't already...

```{!}
clear
```
And... remember, all of your activity during the session is stored and may be accessed as follows:


```{!}
history
```
and cleared again...

```{!}
clear
```

**Final interpretation**: A RecA homologues are present in this metagenome!<br />



# Takehome points: <br />
i) Blast is easy to use in a command line format!<br />
ii) Just make a db and execute the command. <br />
iii) Today we only BLASTed a single gene but this can also be done with a library of genes. This is particularly useful when the query sequences are gene markers for known functions/metabolism (eg: methanogenesis, photosynthesis, antimicrobial resistance, etc.)! <br />
iv) Your custom db can be anything you want.<br />
v) Gold mine for very specific hypothesis generation and testing, as we'll further discuss briefly. <br />



</pre>
</details>
