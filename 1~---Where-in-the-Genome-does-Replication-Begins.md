### Genome Replication

Two strands of the parent DNA molecule unwind during replication, and then each parent strand acts as a template for the synthesis of a new strand. Like in the figure below.

img

Replication begins in a genomic region called the **replication origin (denoted oriC)** and is performed by molecular copy machines called **DNA polymerases**. 

**Use Case**
Locating *oriC* is also important for some gene therapy methods which use genetically engineered mini-genomes, which are called viral vectors because they are able to penetrate cell walls. The idea behind this therapy is to intentionally infect a patient who lacks a crucial gene with a viral vector containing an artificial gene that encodes a therapeutic protein. Once inside the cell, the vector replicates and eventually produces many copies of the therapeutic protein, which in turn treats the patient's disease. To ensure that the vector actually replicates inside the cell, biologists must know where *oriC* is in the vector's genome and ensure that the genetic manipulations that they perform do not affect it.

### Hidden Messages in the Replication Origin

We are going to focus on bacterial genomes, which in most cases consist of a single circular chromosome. Bacterial genome encoding *oriC* is typically a few hundred nucleotides long. Let's start with a bacterium in which oriC is known, and then determine what makes this genomic region special in order to design a general computation approach to find *oriC* in other bacteria.

As a first example we will use *Vibrio cholerae*, the bacterium that causes cholera. Its chromosome consists of 1,108,250 nucleotides. Below it is just the *oriC* 

```
atcaatgatcaacgtaagcttctaagcatgatcaaggtgctcacacagtttatccacaac
ctgagtggatgacatcaagataggtcgttgtatctccttcctctcgtactctcatgacca
cggaaagatgatcaagagaggatgatttcttggccatatcgcaatgaatacttgtgactt
gtgcttccaattgacatcttcagcgccatattgcgctggccaaggtgacggagcgggatt
acgaaagcatgatcatggctgttgttctgtttatcttgttttgactgagacttgttagga
tagacggtttttcatcactgactagccaaagccttactctgcctgacatcgaccgtaaat
tgataatgaatttacatgcttccgcgacgatttacctcttgatcatcgatccgattgaag
atcttcaattgttaattctcttgcctcgactcatagccatgatgagctcttgatcatgtt
tccttaaccctctattttttacggaagaatgatcaagctgctgctcttgatcatcgtttc
```

Then, there must be some "hidden messages" in this *oriC* region telling the cell to begin replication here. Indeed, we know that the initiation of replication is mediated by **DnaA**, a protein that binds to a short segment within the *oriC* known as a **DnaA box**. You can think of the *DnaA* box as a message within the DNA sequence telling the *DnaA* protein: "bind here!".


**<u>Counting words</u>**<br>

We are going to look for frequent words in the *oriC* because for various biological processes, certain nucleotide strings often appear often in small regions of the genome. For example '**ACTAT**' is a surprisingly frequent substring of 'ACA**ACTAT**GCAT**ACTAT**CGGGA**ACTAT**CCT'.

We use the term **k-mer** to refer to a string of length k and define *COUNT(text,pattern)* as the number of times that a **k-mer** Pattern appears as a substring of Text. 

```
COUNT(ACAACTATGCATACTATCGGGAACTATCCT, ACTAT) = 3.
```

**<u>The Frequent Words Problem</u>**

We say the *Pattern* is a **most frequent k-mer** in Text it it maximizes *COUNT(text,pattern)* among all *k-mers*. For example "**ACTAT**" is a most frequent 5-mer in "ACA**ACTAT**GCAT**ACTAT**CGGGA**ACTAT**CCT"


code

Now we can calculate how frequent is a k-mer inside a text, we are going to analyse again the *oriC* region of *Vibrio cholerae*. Experiments have revealed that bacterial *DnaA boxes* are usually 9 nucleotides long. The probability that a 9-mer appearing 3 or more times in a random DNA string of length 500 is approximately 1/1300.

**Probabilities of patterns in a string**

