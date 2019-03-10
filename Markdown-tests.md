## Mardown Plus
https://mdp.tylingsoft.com/
## Graph Mermaid
```mermaid
graph TD
    CPhy[fa:fa-apple api ]
    CPhy-->|parent| PomParent
    PomParent(fa:fa-apple api-parent)-->|execution phase=package| ApiPhaseAssembly
    ApiPhaseAssembly[api-assembly]-.->|execution configuration=api-assembly| ApiAssembly
    PomParent-->|parent| PomSocleParent
    PomSocleParent(fa:fa-apple socle-api-parent)-->|parent| PomMaifParent(fa:fa-apple maif-parent)
    ApiAssembly(fa:fa-archive api-assembly)-->|parent| PomMaifParent
    ApiAssembly-->|item| ApiXmlAssembly[fa:fa-item api-assembly.xml]
```
ce qui donne  
![](https://github.com/bdelion/CodeAcademie-website/blob/master/images/Mermaid%20graph.png)