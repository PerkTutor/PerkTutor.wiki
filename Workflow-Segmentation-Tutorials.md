### Train a workflow segmentation algorithm:
1. Create a new "Workflow Segmentation" node, using the selector.
1. Create and select a new Worklow Tool in the "Tool Editor" box.
1. Select the relevant "tool transform" which will be used for workflow analysis.
1. Select the "Procedure definition" for that represents the procedure's workflow for that tool. See: [Procedure Workflow Definition](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats).
1. Select the "Input paramters" for that will be used during analysis for that tool. See: [Workflow Analysis Input](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats).
1. Create a new set of "Training parameters".
1. Select the newly created tool in the "Tool Summary" selector.
1. In the "Training" box, select a set of previously recorded procedures, with messages indicating the task transitions in the procedural workflow.
1. Press the "Train" button.
1. The trained parameters may be saved with the Slicer scene. See: [Workflow Analysis Training](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats).

### Provide real-time instructions for a tracked procedure:
1. Select a "Workflow Segmentation" node, using the selector.
1. Ensure that the relevant tools are populated in the "Tool Summary" widget. If not, select the relevant tools. Tools which can be used for workflow analysis are indicated in the "Tool Summary" box (status messages will indicate if they are fully specified).
1. Create a new Sequence Browser to analyze to using the "Recording" selector.
1. Select the transforms and images to analyze using the "Transform selection(s)" and "Image selection(s)" selectors.
1. To begin the real-time instruction, press the "Start" button. For each tool, the workflow will be automatically displayed. The instructions will also be recorded as messages in the recording.
1. To stop the real-time instruction, press the "Stop" button.
1. To save the recording with the instructions, press the "Save" button. The procedure may be saved in the [(*.sqbr) or (*.xml) format](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats).