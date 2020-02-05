For this simple tutorial, we will be comparing the Sequence Similarity in 3D of the small
ubiquitin-related modifier protein (SUMO-1) and the ubiquitin protein (Ub).

At the end, we will be able to use the SS3D output to generate a matrix and also using
as a coloring method when viewing the SUMO-1 pdb structure.

# Getting the structure files

The structure of both proteins are present in the PDB data bank at:
[1ubq(Ub)](https://www.rcsb.org/structure/1ubq) and [1a5r(SUMO-1)](https://www.rcsb.org/structure/1a5r).
Download the structure as PDB format, using the "Download Files" button at the top of the
page.

# Processing the pdb - RMSD

Looking at the ``1a5r.pdb`` file, we can see that there are 10 different models to
represent SUMO-1. We can remove the models from 2 to 10 to facilitate our visualization,
leaving only the first model present in the file using a text editor.

Now, we need to align the tertiary structure of the proteins, and remove disordered and
high RMSD portions of the proteins. There are many ways to accomplish that, but for this
tutorial we used the Matchmaker tool from Chimera software.

At the N-terminus, there is a highly disordered portion in SUMO-1, between the GLY-1 and
TYR21. This portion is marked in green in the image below:

[[/images/rmsd_1.jpg|ALT N-terminus]]

At the C-terminus, we can observe another disordered portion in both proteins, being
between Val101 and GLU93 in SUMO-1 and between GLY76 and ARG72 in Ub. Those portions are
marked in green in the image below:

[[/images/rmsd_2.jpg|ALT C-terminus]]

Using a text editor, remove all residues mentioned above, and you should have an align
like the one in the image below:

[[/images/rmsd_final.jpg|ALT Final result]]

# Processing the pdb - Sequence alignment

First step is to extract a fasta file from our edited pdb files. In the internet you can
easily find online server that do this, or you can utilize some script available
[here](https://github.com/kad-ecoli/pdb2fasta).

You should get this output for the SUMO-1 protein:

>   >1a5r | chain A | 71 aa
>   IKLKVIGQDSSEIHFKVKMTTHLKKLKESYCQRQGVPMNSLRFLFEGQRIADNHTPKELG
>   MEEEDVIEVYQ

And this for the Ub protein:

```
>1ubq | chain A | 71 aa
MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYN
IQKESTLHLVL
```

We now need to align the primary structure of the proteins to remove the gaps from the pdb file.
There are also many online tools to do so, but for this tutorial we are going to use the
EMBOSS Needle, accessible [here](https://www.ebi.ac.uk/Tools/psa/emboss_needle/).

1. Open the link above;
2. For the first protein, paste the fasta of the SUMO-1 protein (1a5r);
3. For the second protein, paste the fasta of the Ub protein (1ubq);
4. At the end of the page, click in Submit, and wait until the job is finished by the
   server;
5. We can see that two gaps are present, one at the beginning and other at the end of the
   sequence. To align the pdb file, we need to remove from ``1a5r.pdb`` the  GLY-1 to the
   TYR21, and the HIS98 to the VAL101.

# Running the SS3D analysis

foo foo bar

# Generating a matrix visualization

foo foo bar

# Mapping the score value to the B-factor

foo foo bar
