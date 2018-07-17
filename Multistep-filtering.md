Here's a checklist of what I need to do. First, I'll just focus on Tide (then I'll add MSGF+, and possibly MaxQuant) with just Percolator:

1. Implement an MGF parser in Python, allowing me to remove identified spectra -- done
2. Implement the multistep_search function in TideEngine.py
3. Create utility for calling multistep search
4. Create utility for listing multistep searches
5. Modify ExportPeptides so it can export results from multistep searches
6. Create a utility for importing percolator and assign-confidence param files 
7. Modify the RunAssignConfidence utility so it can (optionally) work with param file-
8. Modify multistep_search so it works with assign-confidence
9. Modify the multistep search utility so it works with assign-confidence