Todo on July 1st, 2018:
1. Implement the get_peptides function for MaxQuant in DB.py -- done at 7:08 AM on July 1st
2. Modify the MaxQuant parameter file to adjust the identifier regex -- done (I'm just changing the identifierParseRule in the class CustomizableMQParamParser in Parsers.py to ">(.*)"
3. Make MaxQuantSearch equivalent to FilteredSearchResult? (I'm not sure of the best way to write this. The goal here is that we should be able to export the peptides from a MaxQuant run) -- already did this for export peptides, but I changed list_filtered_search_results in PostProcessing.py to also include MaxQuant searches.
3. Post on the MaxQuant Google Group about Q-values.