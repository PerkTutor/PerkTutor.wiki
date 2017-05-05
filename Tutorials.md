## Navigation System Setup

Please see the [SlicerIGT user tutorials](http://www.slicerigt.org/wp/user-tutorial/) for instructions on how to set up an image-guided navigation system using [3D Slicer](https://www.slicer.org/) and [PLUS](http://www.plustoolkit.org).

To use the Perk Tutor, the most pertinent tutorials are:

* [Software installation tutorial](https://onedrive.live.com/view.aspx?resid=7230D4DEC6058018!3101&ithint=file%2cpptx&app=PowerPoint&authkey=!AAUo9vahA2-tB7g)
(be sure to also install the Perk Tutor extension)
* [Hardware connections tutorial](https://onedrive.live.com/view.aspx?resid=7230D4DEC6058018!20346&ithint=file%2cpptx&app=PowerPoint&authkey=!AGQkSCZOwjVYXw8)
* [Pivot calibration tutorial](https://onedrive.live.com/view.aspx?resid=7230D4DEC6058018!3128&ithint=file%2cpptx&app=PowerPoint&authkey=!AMy-wgNHStEKsPU)
(if you use a tracked needle)
* [Landmark registration tutorial](https://onedrive.live.com/view.aspx?resid=7230D4DEC6058018!24624&ithint=file%2cpptx&app=PowerPoint&authkey=!AJlO_xg84-IhsVo)
& [Tracked object visualization tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3406&authkey=!AJXY-QTTsvAvQHo&ithint=file%2cpptx)
(if you use a tracked phantom or model)
* [Ultrasound calibration tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3712&authkey=!ACNGX3PqH0BLg74&ithint=file%2cpptx)
& [Tracked ultrasound visualization tutorial](https://onedrive.live.com/view.aspx?resid=7230D4DEC6058018!13505&ithint=file%2cpptx&app=PowerPoint&authkey=!ABVRs-qX_7k-rgY)
(if you use a tracked ultrasound probe)

For most Perk Tutor setups, it is recommended to track all of the tools, phantoms/patients, and operator's hands involved in the intervention. Tools should be calibrated and phantoms/patients should be registered using the above tutorials.

Note: All of the following tutorials assume you have finished the Navigation System Setup tutorial.


## Perk Tutor for Performance Evaluation

This tutorial is for evaluating operator performance relative to a benchmark using the Perk Tutor. It involves an expert phase, where an expert performs the procedure and sets benchmark values for several performance metrics, and a novice phase, where the novice is evaluated relative to the expert benchmark.

### Expert Phase

1. Set up the desired navigation system, following the Navigation System Setup tutorial.
1. Identify the transforms you need to record, based on the performance metrics you want to evaluate.
1. Record the desired transforms for several expert procedures using the Transform Recorder module. See: [Transform Recorder tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Transform-Recorder).
1. Evaluate the recorded expert procedures using the desired performance metrics with the Perk Evaluator module. See: [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Perk-Evaluator).

### Novice Phase

1. Record the desired transforms for several novice procedures using the Transform Recorder module, using the same method as during the expert recording phase. See: [Transform Recorder tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Transform-Recorder).
1. Evaluate the recorded novice procedures using the desired performance metrics with the Perk Evaluator module, using the same method as during the expert recording phase. See: [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Perk-Evaluator).
1. Compare the novice performance metric results to the expert benchmark.


## Perk Tutor for Automatic Instruction

This tutorial is for providing automatic instruction to an operator using the Perk Tutor. It involves an expert phase, where an expert performs the procedure and the steps of the procedure are manually identified, and a novice phase, where the novice is provided automatic instruction based on the steps identified in the expert phase.

### Expert Phase

1. Set up the desired navigation system, following the Navigation System Setup tutorial.
1. Create an XML file describing the workflow of the procedure. See: [Procedure Workflow Definition](https://github.com/PerkTutor/PerkTutor/wiki/File-Formats). Examples are already available for many image-guided needle interventions.
1. Record the desired transforms identified in the procedure definition file for several expert procedures using the Transform Recorder module. See: [Transform Recorder tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Transform-Recorder).
1. Manually add messages to the recorded expert procedures indicating when tasks in the surgical workflow begin, using the Perk Evaluator module. See: [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Perk-Evaluator).
1. Using the procedure definition and annotated expert procedures, train a workflow segmentation algorithm for automatic instruction using the Workflow Segmentation module. See: [Workflow Segmentation tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Workflow-Segmentation).

### Novice Phase

1. Using the procedure definition and the trained workflow segmentation algorithm, provide real-time, automatic instruction with the Workflow Segmentation module. See: [Workflow Segmentation tutorials](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Workflow-Segmentation).


## Module Tutorials

The following pages provide module-specific tutorials.

* [Perk Evaluator](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Perk-Evaluator)
* [Transform Recorder](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Transform-Recorder)
* [Workflow Segmentation](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Workflow-Segmentation)
* [Tissue Model Creator](https://github.com/PerkTutor/PerkTutor/wiki/Tutorials:-Tissue-Model-Creator)