## Navigation System Setup

Please see the [SlicerIGT user tutorials](http://www.slicerigt.org/wp/user-tutorial/) for instructions on how to set up an image-guided navigation system using [3D Slicer](https://www.slicer.org/) and [PLUS](http://www.plustoolkit.org).

To use the Perk Tutor, the most pertinent tutorials are:

* [Software installation tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3101&authkey=!AAUo9vahA2-tB7g&ithint=file%2cpptx) (be sure to also install the Perk Tutor extension)
* [Hardware connections tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3110&authkey=!ABKoXhTQrIlY2D4&ithint=file%2cpptx)
* [Pivot calibration tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3128&authkey=!AMy-wgNHStEKsPU&ithint=file%2cpptx) (if you use a tracked needle)
* [Tracked object visualization tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3406&authkey=!AJXY-QTTsvAvQHo&ithint=file%2cpptx) (if you use a tracked phantom or model)
* [Tracked ultrasound calibration tutorial](https://onedrive.live.com/redir?resid=7230D4DEC6058018!3712&authkey=!ACNGX3PqH0BLg74&ithint=file%2cpptx) (if you use a tracked ultrasound probe)

For most Perk Tutor setups, it is recommended to track all of the tools, phantoms/patients, and operator's hands involved in the intervention. Tools should be calibrated and phantoms/patients should be registered using the above tutorials.

Note: All of the following tutorials assume you have finished the Navigation System Setup tutorial.


## Perk Tutor for Performance Evaluation

This tutorial is for evaluating operator performance relative to a benchmark using the Perk Tutor. It involves an expert phase, where an expert performs the procedure and sets benchmark values for several performance metrics, and a novice phase, where the novice is evaluated relative to the expert benchmark.

### Expert Phase

1. Set up the desired navigation system, following the Navigation System Setup tutorial.
1. Identify the transforms you need to record, based on the performance metrics you want to evaluate.
1. Record the desired transforms for several expert procedures using the Transform Recorder module, as described on the [Transform Recorder tutorials page](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials).
1. Evaluate the recorded expert procedures using the desired performance metrics with the Perk Evaluator module, as described on the [Perk Evaluator tutorials page](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials).

### Novice Phase

1. Record the desired transforms for several novice procedures using the Transform Recorder module, as described on the [Transform Recorder tutorials page](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials), using the same method as during the expert recording phase.
1. Evaluate the recorded novice procedures using the desired performance metrics with the Perk Evaluator module, as described on the [Perk Evaluator tutorials page](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials), using the same method as during the expert recording phase.
1. Compare the novice performance metric results to the expert benchmark.


## Perk Tutor for Automatic Instruction

This tutorial is for providing automatic instruction to an operator using the Perk Tutor. It involves an expert phase, where an expert performs the procedure and the steps of the procedure are manually identified, and a novice phase, where the novice is provided automatic instruction based on the steps identified in the expert phase.

### Expert Phase

1. Set up the desired navigation system, following the Navigation System Setup tutorial.
1. Create an XML file describing the workflow of the procedure (see: [Procedure definition file format](https://github.com/PerkTutor/WorkflowSegmentation/wiki/File-Formats)). Examples are already available for many image-guided needle interventions.
1. Record the desired transforms identified in the procedure definition file for several expert procedures using the Transform Recorder module, as described on the [Transform Recorder tutorials page](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials).
1. Manually add messages to the recorded expert procedures indicating when tasks in the surgical workflow begin, using the Perk Evaluator module, as described on the [Perk Evaluator tutorials page](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials).
1. Using the procedure definition and annotated expert procedures, train a workflow segmentation algorithm for automatic instruction using the Workflow Segmentation module, as described on the [Workflow Segmentation tutorials page](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials).

### Novice Phase

1. Using the procedure definition and the trained workflow segmentation algorithm, provide real-time, automatic instruction with the Workflow Segmentation module, as described on the [Workflow Segmentation tutorials page](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials).


## Module Tutorials

The following pages provide module-specific tutorials.

* [Perk Evaluator](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials)
* [Transform Recorder](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials)
* [Tissue Model Creator](https://github.com/PerkTutor/TissueModelCreator/wiki/Tutorials)
* [Workflow Segmentation](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials)