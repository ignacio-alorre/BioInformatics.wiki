

# FAQ

## <u>Why is it important to find the origin of replication?</u>

One of our first students on Coursera was Dr. Mate Ravasz, a biologist who was working on replication. The following answer is inspired by his response on the class discussion forum.

Knowing the origin of replication enables detailed studies of **replication initiation**. DNA replication requires various proteins to bind to ```ori```, and once the replication machinery is ready, it activates itself and starts copying DNA. We know some but not all of the proteins involved in this process, and we still don't fully understand how these proteins contribute to replication.

An error during replication can lead to various diseases, including cancer. **To understand how replication initiation works and what causes it to malfunction, we must first know where to look for replication origins**. For this reason, we must accurately locate ```ori``` sites in the genome to study their replication initiation. Things are made even more difficult when we move from bacteria to more complex organisms; the **human genome has thousands of origins of replication.**

As mentioned in the main text, biologists often design **self-replicating DNA segments**, called **plasmids**, by inserting an origin of replication into them. This is a crucial capability for many genetic engineering experiments, since **placing a plasmid into a cell will allow it to replicate**. When a **cell replicates**, its **plasmids are distributed to sister cells**. Therefore, if we know more about replication origins, we can introduce foreign DNA into an organism and have it stably maintained.


## <u>How does DnaA know which DnaA box to bind to?</u>

DnaA does not necessarily bind to just one DnaA box. In fact, it may bind to all of them.

## <u>How would we select the parameter k (the length of the DnaA box) if we did not know that DnaA boxes typically have length 9?</u>


## <u>Why do we count the number of overlapping rather than the number of non-overlapping occurrences of k-mers when we search for DnaA boxes?</u>

Depending on the application, biologists may choose to analyze overlapping or non-overlapping k-mers. In the case when we search for DnaA boxes, this distinction is not very important


## How do we have a standard genome sequence if mutations are introduced at each replication?

**Mutations are the driving force of evolution in all domains of life**, and no cell is immune to them. Moreover, mutations that arise in a child but are not present in either parent may lead to a disease. On **average**, **humans acquire about 100 new mutations (called single nucleotide variants or SNVs) per genome each generation**. Interestingly, the **number of SNVs in a newborn increases with the age of the father but not the mother!**

Also, your **cells continue to mutate after you are born**, and a bad mutation can cause cancer. Nevertheless, the **mutation rate is low enough that a single “genome” can provide a decent sketch of who you are as an individual**.

Although **genomes can mutate during replication, the cell has a number of proofreading mechanisms** (one of which is mismatch repair) because it is under evolutionary pressure to maintain a functional genome. For this reason, there are only about 100 mutations after each replication in a human genome with approximately 3 billion nucleotides.

The mismatch repair mechanism is a little complicated, but basically cells can stick a methyl group, -CH3, onto DNA to mark it in various ways. When an unmethylated cytosine is deaminated, it turns into uracil (U), which is not a valid base in DNA. The cell recognizes this mismatch as the result of deamination damage, and the enzyme uracil-DNA glycosylase chops out the uracil and replaces it with a cytosine, restoring the original G/C pair. If a methylated cytosine is deaminated, it turn into a thymine (T) and results in a T/G base pair. The cell can catch these T/G mismatches and use another enzyme, thymine-DNA glycosylase, to restore the cytosine and the original G/C pair.

Even though the cell can often catch these errors, some will get past anyway. Therefore, there is variation within the population as a result of accumulation of non-lethal variations. For example, on average about 0.1% of bases differ between any two humans.

If a **deamination event occurs during cell replication** (e.g., one DNA **copy** has a **G/C** while the **other** gets an **A/T**), the **mutation will only be preserved** if **it is not lethal to the cell**. Nonlethal mutations build up, which causes our genomes to change among different types of cells over our lifetime. It is the hope of bioinformaticians that future decreases in cost and advances in technology will allow us to identify how different types of cells in your body differ genetically.