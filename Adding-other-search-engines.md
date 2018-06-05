I'd like to make my pipeline work with MS-GF+, Andromeda (from MaxQuant), and X!Tandem. 

Before I start adding these search engines, I need to clean up and organize my codebase. tPipeProject.py is massive, and the utility names (all beginning with tPipe) give the impression that this pipeline is only for use with Tide. 

There are three categories of utilities. The first are utilities that have no dependence on the search engine used. We'll call these "base utilities" These are:

* AddHLA
* AddMGF
* AddFASTA
* RunNetMHC
* KChop
* ShowCommandHistory
* CreateTargetSet
* Intersect
* Initialize
* ListFASTA
* ListHLA
* ListMGF
* ListPeptideLists

The following utilities should also be in this category, but have not been created yet as of June 5th, 2018:

* ListNetMHCRuns
* ListTargetSets
* SaveTargetSet

Each of these utilities relies on functions found in tPipeProject.py. We should have a file called PipelineBase.py that these functions can be moved to. Any function that does not depend on the search engine being used should be moved to this file (and create a class called PipelineBase). 

The second category of utilities interface directly with the search engine. Call these "engine utilities" Each should have an argument specifying which search engine to use (tide, andromeda, msgf+ or x!tandem):

* CreateIndex
* RunSearch
* ListIndices (currently called "ListTideIndex")
* ListSearches (currently called "ListTideSearch")

The third category of utilities 