### Sequence Browser (*.sqbr)

This follows the same format as the slicer scene data bundle (see [Saving Data](https://www.slicer.org/wiki/Documentation/Nightly/SlicerApplication/SavingData)). Except, only the sequence browser node, the sequence nodes, and the proxy nodes are saved (all other nodes in the scene are ignored).

### Procedure Workflow Definition (*.xml):
```xml
<WorkflowProcedure>
  <Tool Name="Name_Of_Tracked_Tool_1" >
    <Task Name="Name_Of_Task_1" Instruction="Instruction_Describing_Task_1" Next="Name_Of_Subsequent_Task" Prerequisite="Name_Of_Task_To_Be_Completed_Beforehand" Recovery="Name_Of_Task_To_Do_If_Prerequisite_Not_Completed" />
    ...
  </Tool>
  ...
</WorkflowProcedure>
```

### Workflow Analysis Input (*.xml):
```xml
<WorkflowInput>
  <Tool Name="Name_Of_Tracked_Tool_1" >
    <Parameter Type="Derivative" Value="??" />
    <Parameter Type="FilterWidth" Value="??" />
    <Parameter Type="OrthogonalOrder" Value="??" />
    <Parameter Type="OrthogonalWindow" Value="??" />
    <Parameter Type="NumPrinComps" Value="??" />
    <Parameter Type="NumCentroids" Value="??" />
    <Parameter Type="MarkovPseudoScalePi" Value="??" />
    <Parameter Type="MarkovPseudoScaleA" Value="??" />
    <Parameter Type="MarkovPseudoScaleB" Value="??" />
    <Parameter Type="CompletionTime" Value="??" />
    <Parameter Type="Equalization" Value="??" />
  </Tool>
  ...
</WorkflowInput>
```

### Workflow Analysis Training (*.xml):
```xml
<WorkflowTraining>
  <Tool Name="Name_Of_Tool_1" >
    <Parameter Type="PrinComps" >
      <PrinComps Label="0" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
    <Parameter Type="Mean" >
      <Mean Label="Mean" Size="??" Values="?? ... ??" />
    </Parameter>
    <Parameter Type="Centroids" >
      <Centroids Label="0" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
    <Parameter Type="Markov" >
      <States Size="??" Values="Names_Of_Tasks" />
      <Symbols Size="??" Values="Numbers_Of_Symbols" />
      <MarkovPi Label="Pi" Size="??" Values="?? ... ??" />
      <MarkovA Label="Name_Of_Task_1" Size="??" Values="?? ... ??" />
      ...
      <MarkovB Label="Name_Of_Task_1" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
  </Tool>
  ...
  <Tool Name="Name_Of_Tool_1_Completion" >
    <Parameter Type="PrinComps" >
      <PrinComps Label="0" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
    <Parameter Type="Mean" >
      <Mean Label="Mean" Size="??" Values="?? ... ??" />
    </Parameter>
    <Parameter Type="Centroids" >
      <Centroids Label="0" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
    <Parameter Type="Markov" >
      <States Size="??" Values="Names_Of_Tasks" />
      <Symbols Size="??" Values="Numbers_Of_Symbols" />
      <MarkovPi Label="Pi" Size="??" Values="?? ... ??" />
      <MarkovA Label="Name_Of_Task_1" Size="??" Values="?? ... ??" />
      ...
      <MarkovB Label="Name_Of_Task_1" Size="??" Values="?? ... ??" />
      ...
    </Parameter>
  </Tool>
  ...
</WorkflowTraining>
```

### Transform Recorder Log (*.xml; deprecated):
```xml
<TransformRecorderLog>
  <log DeviceName="Name_Of_Tracked_Tool" TimeStampNSec="??" TimeStampSec="??" transform="?? ... ??" type="transform" />
  ...
  <log TimeStampSec="??" TimeStampNSec="??" type="message" message="Name_Of_Message_1" />
  ...
</TransformRecorderLog>
```