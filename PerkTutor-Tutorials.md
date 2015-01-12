## PerkTutor Complete Setup

### First Time Perk Tutor Setup

#### Tracking Computer

1. Go to the [PLUS Page](https://www.assembla.com/spaces/plus/wiki) and install a copy of the PlusApp software package.
1. Prepare a configuration file for the PlusServer associated with your hardware setup. Ensure there is an OpenIGTLinkServer XML element for PlusServer.
  * Note: PLUS configuration files are not necessarily backwards compatible; examples are available on the PLUS page.
1. If you have a tracked stylus, use fCal to compute the StylusToStylusTip transform.
1. If you have a tracked ultrasound probe, use fCal to compute the PhantomToReference and ImageToProbe transforms.
1. If desired, create a batch file to start the PlusServer with your PLUS configuration file.

#### Laptop Computer

1. Download and install a recent version of [3D Slicer](http://www.slicer.org).
1. Install the [PerkTutor](http://perktutor.org) and [SlicerIGT](http://slicerigt.org) extensions from the Slicer Extension Manager.
1. Connect to the PlusServer using the [OpenIGTLinkIF module](http://www.slicer.org/slicerWiki/index.php/Documentation/4.3/Modules/OpenIGTLinkIF).
1. If you have a phantom model, perform phantom registration using the Fiducial Registration Wizard module.
1. Save the Slicer scene, so you don't have to do these steps again.

### Every Time Perk Tutor Setup

#### Tracking Computer

1. Connect the tracking equipment to the tracking computer.
1. Plug in the sensors in the order specified in your PLUS configuration file.
1. Start the PlusServer with your PLUS configuration file (or run the batch file if you created one).

#### Laptop Computer

1. Start 3D Slicer.
1. Open your saved Slicer scene file.


### Network Connection between Computers

1. Connect an ethernet cable between the two computers.
1. Set the IP address of the tracking computer to 192.168.0.101.
1. Set the IP address of the Slicer computer to e.g. 192.168.0.102.

### Optional Steps

* Use a wireless keyboard and mouse for both computers.
* Install [IrfanView](http://www.irfanview.com/) on both computers to save screenshots for research and/or bug reports.


## PerkTutor for Needle Performance Evaluation and Automatic Instruction

Note: This tutorial assumes you have finished the PerkTutor complete setup.

### Expert Phase

1. Record one or more expert procedures using the Transform Recorder module (see [Transform Recorder tutorials](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials)).
1. Evaluate expert performance metrics using the Perk Evaluator module (see [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials)).
1. Manually add messages to the recorded expert procedure(s) indicating when tasks in the surgical workflow begin using the PerkEvaluator (see [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials)).
1. Train a workflow segmentation algorithm using the Workflow Segmentation module (see [Workflow Segmentation tutorials](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials)).

### Novice Phase

1. Provide real-time automatic instruction using the Workflow Segmentation module with the workflow segmentation algorithm trained with expert data (see [Workflow Segmentation tutorials](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials)).
1. Evaluate novice performance metrics using the Perk Evaluator module and compare with expert performance metrics (see [Perk Evaluator tutorials](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials)).


## Module Tutorials

* [Perk Evaluator](https://github.com/PerkTutor/PerkEvaluator/wiki/Tutorials)
* [Transform Recorder](https://github.com/PerkTutor/TransformRecorder/wiki/Tutorials)
* [Tissue Model Creator](https://github.com/PerkTutor/TissueModelCreator/wiki/Tutorials)
* [Workflow Segmentation](https://github.com/PerkTutor/WorkflowSegmentation/wiki/Tutorials)
