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







## 2. Generating sequence file stats 


<details>
<summary> Scripts (executable code) that will help you summarize the content of your files </summary>
<br>

To generate some basic stats on your fasta files do the following: 
<br><br>

Let's copy (cp) both summary scripts found in the GCBS_data directory (/home/jovyan/GCBS_data) to the MAGs folder, where the metagenome assembled genome (Alpha_MAG_56.fasta) that we are analyzing next resides!:<br />

First let's move to the MAGs directory (just in case you aren't there already): <br />


```{!, cache=TRUE}
cd /home/jovyan/GCBS_data/KEGGdecoData/MAGs

```

Then, cp each file, by providing the path, to your current directory ( .) as follows:<br />

```{!, cache=TRUE}
cp /home/jovyan/GCBS_data/seq_length.py .
cp /home/jovyan/GCBS_data/summary_stats.sh .
```
List the contents of the directory and both files (.sh and .py) should be here now!<br />

```{!, cache=TRUE}
ls
```
If you are curious, check out the contents of the script e.g.: <br />


```{!, cache=TRUE}
less seq_length.py
```
"q" to exit view mode!<br />

Briefly: Again, each sequence in a fasta file occupies two lines: top line contains a carrot followed by a name, second line is the actual sequence.... Thus, if we count the carrots in a fasta file, we have counted the number of sequences!<br />

Here we use "grep" (Global Regular Expression Print) for that, certainly one of the most classic linux commands ever! 😎 💻 <br />

Run it as follows: <br />

Translation: [grep "&gt;"] = look for this regular expression "&gt;", here: [Alpha_MAG_56.fasta],  [-c]  just tally the count.<br />

```{!, cache=TRUE}
grep -c ">" Alpha_MAG_56.fasta 
```

Now we know how many actual sequences our file contains! <br />
Note: MG contigs can be quite long- how long you ask?:<br />

This command will print the length of each of the 102 sequences in Alpha_MAG_56.fasta :<br />

```{!, cache=TRUE}
python3 seq_length.py Alpha_MAG_56.fasta
```
note that the output is not stored (written to a file) but it is just regurgitated by python to the screen and we only have human eyes 😞 !<br />
Fortunately, we can use stats 😄 !<br />

Run the following code: <br />

```{!, cache=TRUE}
python3 seq_length.py Alpha_MAG_56.fasta | cut -f 2 | summary_stats.sh
```
our regurgitated sequence lengths have been separated from into a single numerical column, away from their names [cut -f2], and summarized by summary_stats.sh! 

*March17_22:00: there is a bug in awk version (mawk?)... trouble shoot tomorrow.<br />

Students: In the mean time get your own stats (sequence: count (n), length: median, min, max, etc) using this file: Length_of_each_seq.txt, generated as follows: <br />

```{!, cache=TRUE}
python3 seq_length.py Alpha_MAG_56.fasta | cut -f 2 > Length_of_each_seq.txt
```

# Takehome points: <br />
i) You are now fully capable of providing a description of your initial sequence data (fasta file!)! <br />


</pre>
</details>








## 3. From nucleotide fasta to pathway prediction: KEGG decoder!

<details>
<summary> DNA--> Protein ---> Annotation ---> KEGGdecoder summary, let's do this! </summary>
<br>

Let's copy (cp) both summary scripts found in the GCBS_data directory (/home/jovyan/GCBS_data) to the MAGs folder, where the metagenome assembled genome (Alpha_MAG_56.fasta) that we are analyzing next resides!:<br />

First let's move to the MAGs directory (just in case you aren't there already): <br />

```{!, cache=TRUE}
cd /home/jovyan/GCBS_data/KEGGdecoData/MAGs
```

Run the following command and take a break... It will take ~15-20mins!<br />

```{!, cache=TRUE}
prokka Alpha_MAG_56.fasta
```

Let's talk about prokka: <br />
This programs runs "prodigal" and predicts proteins by finding ORFs in your sequence data. <br />
The ORFs are then aligned (BLAST) against a library of genes with known functions and your ORFs get "annotated" accordingly... <br />

Eventually, prokka generates many cool files, all stored within a newly generated folder called PROKKA_date, but, importantly for us, it generates a .faa file.<br />

```{!, cache=TRUE}
cd PROKKA_03182021
ls

```
Download this PROKKA_03182021.faa file to an easily accessible place in your computer by clicking on the folder icon on the top left of your binder screen, click navigating to the MAGs directory and downloading (hover, right click, for download option!). <br />

**Next:** <br />
i) Open a browser window with the following link: https://www.kegg.jp/ghostkoala/<br />
ii) Click on the Choose File upload option. <br />
iii) Select the .faa file downloaded to your computer. <br />
iv) Enter an email address<br />
v) Click request confirmation<br />
vi) **Important**, go to that email and click on the "Submit Link" and ensure that you get a "Request submitted confirmation"!<br />
vii) Wait ~5-10 mins... You will be emailed with a link to your results!<br />
viii) click the results link - DATA! yeeeeaaaahhhh!<br />
xi) Download annotation data (save as: "Alpha_MAG_56.Koala.txt" or something like that!), where you can see it! <br />
x) On you instance, navigate on the **side panel**, with the folder icon, to the the MAGs directory: /.../KEGGdecoData/MAGs/<br />
xi) Click the "up arrow" to Upload... Select Alpha_MAG_56.Koala.txt from your computer <br />
xii) DONE WITH THIS...! <br />


To finally run KEGG decoder, let's go to the MAGs folder on the command line as follow and ensure that the newly uploaded "Alpha_MAG_56.Koala.txt" file is actually where we think it is:<br />

```{!, cache=TRUE}
cd /home/jovyan/GCBS_data/KEGGdecoData/MAGs
ls

```
Fantastic!<br />

Now, on to KEGGdecoder! <br />

as always: 
```{!, cache=TRUE}

KEGG-decoder --help

```
will provide general information and additional execution options!<br />

For our purposes we will run the following code: <br />


```{!, cache=TRUE}

KEGG-decoder -i Alpha_MAG_56.Koala.txt -o Alpha_MAG_56.Koala.KEGGdecoder -v static

``` 
After a few seconds...<br />
We should have .svg file in the directory!<br />

```{!, cache=TRUE}
ls
``` 

Again, from the top left folder icon, hover over the Alpha_MAG_56.Koala.svg file, right click for download to your computer then open it for inspection....<br />

Great job!<br />

You have now annotated all genes in a metagenome assembled genome and, by organizing the data at the level of metabolism in KEGG, you can now assess the genetic potential for various metabolic activities by this microbe!!! 👩🏽‍🔬 🧪 🧬 💻  - That's Science!




# Takehome points (summary): <br />
Metabolic pathways from scratch: <br />
i) use prokka to generate AA from nucleotide seqs <br />
ii) upload .faa file to GhostKoala (binder --> your computer --> GhostKoala --> email --> Results (rename.txt) --> binder).
iii) use the .txt file to run KEGG decoder- That's it! 😉 


</pre>
</details>






## 4. KEGG decoder: Environmental Metagenomes

<details>
<summary> Let's explore metabolisms across ocean basins! </summary>
<br>

Let's first move to the correct directory:
```{!, cache=TRUE}
cd /home/jovyan/GCBS_data/KEGGdecoData/Ocean_MGs
ls
```
Short hand notation now... (Let's see how this goes): <br />

Next: Combine the three Ocean GhostKoala output files <br />

```{!, cache=TRUE}
cat *koala.txt > OceanCombo.koala.txt
ls -lht
```
Size seems right!

Run KEGGdecoder!
```{!, cache=TRUE}
KEGG-decoder -i OceanCombo.koala.txt -o OceanComboKEGGdecoder -v static
```

Download .sgv file as before and inpect!
(heads up- check the directory listed in the top left if you don't see your file: Directory of the terminal screen and downloads work independently!). 


# Takehome points (summary): <br />
This is getting easy, right? <br />

</pre>
</details>






## 5. KEGG decoder: Genetic potential vs. activity in the most ancient animal gut

<details>
<summary> Let's explore what can happen (metagenome) vs. what happens (metatranscriptome) in marine sponges 🌊 🧽 ! </summary>
<br>

Let's first move to the correct directory:
```{!, cache=TRUE}
cd /home/jovyan/GCBS_data/KEGGdecoData/Sponge_MG_MT
ls
```
Short hand notation now... (Let's see how this goes): <br />

Next: Combine the sponge microbiome metagenome and metatranscriptome Ghost Koala output files: <br />

```{!, cache=TRUE}
cat *koala.txt > Sponge_MG_MT_combo.koala.txt
ls -lht
```
Size seems right!

Run KEGGdecoder!
```{!, cache=TRUE}
KEGG-decoder -i Sponge_MG_MT_combo.koala.txt -o Sponge_MG_MT_KEGGdecoder -v static
```

Download .sgv file as before and inpect!
(heads up- check the directory listed in the top left if you don't see your file: Directory of the terminal screen and downloads work independently!). 


# Takehome points (summary): <br />
Wow, this is easy! <br />
Now, let's think a bit about the science here and start talking about projects! <br />

Back to my ppt presentation... 

</pre>
</details>