Here's the class diagram for now:

![Class Diagram](https://github.com/mrForce/tidePipeline/raw/msgf_plus/PipelineClassDiagram.png)

The PlantUML for this is:

>@startuml
class AbstractEngine{
  {abstract} +Table rows list_search(String mgf_name = None, String index_name = None)
  {abstract} +void run_search(String mgf_name, String index_name, Object search_runner, String search_name, dict options)
  {abstract} +list of dict list_indices()
  {abstract} +void create_index(String set_type, String set_name, Object index_runner, String index_name)
}
class TideEngine{
  +Table rows list_search(String mgf_name = None, String index_name = None)
  +void run_search(String mgf_name, String index_name, Object search_runner, String search_name, dict options)
  +list of dict list_indices()
  +void create_index(String set_type, String set_name, Object index_runner, String index_name)
}
class MSGFPlusEngine{
  +Table rows list_search(String mgf_name = None, String index_name = None)
  +void run_search(String mgf_name, String index_name, Object search_runner, String search_name, dict options)
  +list of dict list_indices()
  +void create_index(String set_type, String set_name, Object index_runner, String index_name)
}
Base <|-- AbstractEngine 
AbstractEngine <|-- TideEngine
AbstractEngine <|-- MSGFPlusEngine 
Base <|-- PostProcessing
@enduml


Additionally, it would be a good idea to have a uniform interface that Post Processing utilities could use to get input suitable for Percolator or Assign-Confidence. That is: the user would pass the search name, and a parameter indicating if the search was a tide search, or an MS-GF+ search. Here is a class diagram:

![class diagram](https://github.com/mrForce/tidePipeline/raw/msgf_plus/SearchInterfaceClassDiagram.png)

To be clear, **this has not been implemented yet**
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