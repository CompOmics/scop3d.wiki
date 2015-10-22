# Command line version manual

## Differences with the graphical user interface version

[Emboss](http://www.bioinformatics.nl/emboss-explorer/) is now used to calculate the consensus sequence -> there is no more need to set a threshold
For each possible sequence pair, the percentage of sequence identity and similarity is given in the files _identity_percentage_ and _similarity_percentage_, respectively (this calculation might take some time).
Within the structure part, you can now either opt to choose the chains for which you would like to adjust the B-values or this choice can be made for you (the _B-values_ of the chain with the highest sequence identity with the consensus sequence are replaced).
_B-values_ which are not replaced now have the arbitrary value _120_.
Figures are currently not generated.

## Requirements

* `command_line.py` was written with Python2.7.
* A local installation of [emboss](http://www.bioinformatics.nl/emboss-explorer/) is needed.
  You will have to adjust your emboss-location in the script at lines 66, 81, 145 and 384.
* [Muscle](http://drive5.com/muscle/).
* [Biopython](http://biopython.org/wiki/Main_Page).
* [Weblogo](http://weblogo.berkeley.edu/).

## Keep in mind

If you rerun the script with the same data and in the same directory, you first have to remove the directory _pairwise_alignments_ which was created during your previous run.
If your sequence is spread over several chains within your pdb-entry, only the chain which has the highest sequence identity to the consensus sequence is adjusted. If you would like to adjust all your chains, you will have to give this information in the input.