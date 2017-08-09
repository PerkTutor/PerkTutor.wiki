To improve the flexibility of assessment using Perk Tutor, users may define their own metrics, without needing to modify any source code. The Perk Evaluator module can calculate these user-defined metrics automatically and in real-time. A collection of common user-defined metrics is available: [Download metrics](https://github.com/PerkTutor/PythonMetrics/archive/master.zip) (unzip the folder prior to use).

### Python Metric Script Interface
Each user-configurable metric must be defined in a single python script and follow the template below. Use-configurable metrcis should derive from the [PerkEvaluatorMetric](https://github.com/PerkTutor/PerkTutor/blob/master/PythonMetricsCalculator/PythonMetricsCalculator.py#L825) class. See http://www.github.com/PerkTutor/PythonMetrics for examples.

```python
from PythonMetricsCalculator import PerkEvaluatorMetric

# Preferably the class name should be the same as the file name.
# The class should subclass PerkEvaluatorMetric
class MetricName( PerkEvaluatorMetric ):

  @staticmethod
  def GetMetricName():
    # Return the name of the metric (string)
    
  @staticmethod
  def GetMetricUnit():
    # Return the unit of the metric (string)

  @staticmethod
  def IsPervasive():
    # Return whether an instance of the metric should be created for each transform in the scene (bool)
    # Optional (default is False)
    
  @staticmethod
  def IsShared():
    # Return whether instances of the metric should be automatically shared with each PerkEvaluator node (bool)
    # Optional (default is False)

  @staticmethod
  def IsHidden():
    # Return whether the metric should be displayed in the metrics table widget (bool)
    # Optional (default is False)

  @staticmethod
  def GetTransformRoles():
    # Return a list of strings indicating the transform roles required by the metric
    # Metric will only be computed if all transform roles are fulfilled
    
  @staticmethod
  def GetAnatomyRoles():
    # Return a dictionary of strings indicating the anatomy roles required by the metric
    # Metric will only be computed if all anatomy roles are fulfilled

  def __init__( self ):
    # Constructor
    # Any anatomy-independent initialization should be done here

  def SetAnatomy( self, role, node ):
    # This function is used to add anatomy nodes to the metric for computation
    # Note that the type of node is already checked by the base class and not necessary here
    # role is a string indicating the role the anatomy node fulfills
    # node is a vtkMRMLNode which plays the role of an anatomy
    
  def AddTimestamp( self, time, matrix, point, role ):
    # What to do every time a new time and matrix is added
    # time is the timestamp associated with the matrix
    # matrix is a vtkMatrix4x4 that is the current tool transform
    # point is a four element vector containing the tool position in first three elements (for convenience)
    # role is a string indicating the role the transform fulfills
    
  def GetMetric( self ):
    # Return the metric value (double or string)
```


### Initial Discussion
@ungi, @mholden8 on Sep 30, 2013
* Could use a plugin mechanism where the user creates a python script to compute metric: get transform buffer from the Perk Evaluator logic, calculate metric, return result to Perk Evaluator logic (which can output to the metrics table)
* This mechanism is possibly slower than current metric calculation
* Using the Matlab Bridge extension, these scripts could also be written in Matlab
* Short-term: Copy and paste script in python interactor, and produce result there
* Medium-term: Let user select a folder from which scripts for metric calculation can be read
* Long-term: Move "core" metrics to python scripts and include them with the Perk Tutor by default

### Pre-Commit Discussion
@ungi, @mholden8 on Dec 10, 2013
* User configurable metrics written in python scripts can now be added (user must select folder storing python script files)
* Default metrics are calculated on their own
* Python metric scripts are not distributed with the PerkTutor - users are responsible for creating/copying scripts on their own (see http://www.github.com/PerkTutor/PythonMetrics for example python metric scripts)