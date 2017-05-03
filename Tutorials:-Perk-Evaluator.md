### Replay a saved procedure:
1. Select the tracked procedure in the "Recording" selector to replay.
1. Use the VCR-style controls or the slider to play the procedure. 
1. To visualize the transforms, apply the relevant transforms to models of the tools.
   * For example, the Create Models and PLUS Model Catalog Browser modules from the SlicerIGT extension can be used to import simple tool models.
1. To visualize the images, display them in the slice viewers.

### Compute motion efficiency metrics for a saved procedure:
1. Select the tracked procedure in the "Recording" selector.
1. Select the tissue model in the "Tissue model node" selector (optional).
1. Select the needle transform in the "Needle transform node" selector (optional).
1. Change the "Mark Begin" and "Mark End" spin boxes to encompass the relevant portions of the procedure.
1. Press the "Analyze" button.

### Add user-configurable metrics:
1. Create each user-configurable metric in a single python script. See [User-Configurable Metrics](https://github.com/PerkTutor/PerkTutor/wiki/User-Configurable-Metrics) for details.
1. Import the scripts into the Slicer scene.
1. Select the metric script in the Metric Editor (selector at the top), and create a new associated metric instance (selector second from the top).
1. Set the transform roles for the metric by selecting nodes fulfilling each role.
1. Set the anatomy roles for the metric by selecting nodes fulfilling each role.
1. Ensure that the metric is selected in the list of "Metrics".

Note: A set of common metrics can be readily imported by clicking the "Download Additional Metrics" button.

### Modify messages associated with a saved procedure:
1. Select the tracked procedure in the "Recording" selector to modify messages.
1. To add a message, use the VCR-style controls to navigate to the desired time. Press the "Add Message" button, and enter the name of the message.
1. To remove a message, select the desired message. Press the "Remove Message" button.
1. To clear all messages, press the "Clear" Messages button.
1. To save the messages with the recording, press the "Save" button. The procedure may be saved in the [(*.sqbr) or (*.xml) format](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats).