Here's the class diagram for now:

![Class Diagram](https://github.com/mrForce/tidePipeline/raw/msgf_plus/PipelineClassDiagram.png)

The PlantUML for this is:

> @startuml
BaseProject <|-- AbstractSearchProject
AbstractSearchProject <|-- TideSearchProject
AbstractSearchProject <|-- MSGFPlusSearchProject
BaseProject <|-- PostProcessingProject
@enduml

Additionally, it would be a good idea to have a uniform interface that Post Processing utilities could use to get input suitable for Percolator or Assign-Confidence. That is: the user would pass the search name, and a parameter indicating if the search was a tide search, or an MS-GF+ search. Here is a class diagram:

![class diagram](https://github.com/mrForce/tidePipeline/raw/msgf_plus/SearchInterfaceClassDiagram.png)

The plantuml for this is:

> @startuml
interface SearchInterface{
+SearchInterface(String search_name)
+String get_search_results_for_percolator()
+String get_search_results_for_assign_confidence()
}

SearchInterface <|--  "implements" TideSearch 
SearchInterface <|-- MSGFPlusSearch : implements
@enduml