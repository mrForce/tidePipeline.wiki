Here's the class diagram for now:

![Class Diagram](https://github.com/mrForce/tidePipeline/raw/msgf_plus/PipelineClassDiagram.png)

The PlantUML for this is:

`@startuml
BaseProject <|-- AbstractSearchProject
AbstractSearchProject <|-- TideSearchProject
AbstractSearchProject <|-- MSGFPlusSearchProject
BaseProject <|-- PostProcessingProject
@enduml`