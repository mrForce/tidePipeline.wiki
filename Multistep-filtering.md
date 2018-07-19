Here's a checklist of what I need to do. First, I'll just focus on Tide (then I'll add MSGF+, and possibly MaxQuant) with just Percolator:

1. Implement an MGF parser in Python, allowing me to remove identified spectra -- done
2. Implement the multistep_search function in TideEngine.py -- done
3. Create utility for calling multistep search, but don't allow for search options (we'll modify it later so we can use a param file) -- done
4. Create utility for listing multistep searches -- done
5. Modify ExportPeptides so it can export results from multistep searches -- done
4. Test multistep searching 
5. Modify the AssignConfidenceRunner so it can work with param files -- done
9. Modify multistep_search so it works with assign-confidence -- done
10. Modify the multistep search utility so it works with assign-confidence -- done
6. Modify tide searching so it can work with param files -- done. Actually, now you must use a param file. 
7. Create a utility for importing percolator, assign-confidence and tide-search param files 
8. Modify the RunAssignConfidence utility so it can (optionally) work with param files
As of July 18th, it seems to work with Percolator, so I'm going to run it on murphy.