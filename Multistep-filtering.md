Here's a checklist of what I need to do. First, I'll just focus on Tide (then I'll add MSGF+, and possibly MaxQuant):

1. Implement an MGF parser in Python, allowing me to remove identified spectra -- done
2. Modify the handler for assign-confidence so that we get the PSMs
3. Modify the handler for Percolator so that we get the PSMs
4. Design and document a file format that specifies multistep filtering procedures
5. Write the code to run the multistep filtering procedure 