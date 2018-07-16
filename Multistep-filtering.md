Here's a checklist of what I need to do. First, I'll just focus on Tide (then I'll add MSGF+, and possibly MaxQuant):

1. Implement an MGF parser in Python, allowing me to remove identified spectra -- done
2. Design and document a file format that specifies multistep filtering procedures -- done. The file format is just a list of 2-tuples. The first element in each tuple is the NetMHC filter threshold(a float in the range (0, 100]). The second element in each tuple is the Q-value threshold for the search engine. Actually, it would be easier to just specify this on the command line, rather than pointing to a file.
3. Create tables in DB.py for holding the multistep procedures, and runs of the procedures.
4. Create a script to add multistep procedures
5. Create a script to list multistep procedures
6. Create a script for running the multistep procedures. The script should take in: the SearchEngine (either MSGF or Tide), the PeptideIdentifier (either MSGF, percolator or assign-confidence), and a list of tuples, each of which is of the form (mhc_allele, pan). mhc_allele is the MHC allele, while "pan" is whether or not to use NetMHCPan, the MGF file to work with, and where to put the results of the procedure
7. Modify ExportPeptides to work with results of multistep procedure. 