### **Adding JSON survey**
***

1. Right click on project name -> Create a **New Group** named `config`
2. Right click on `config` -> Create a **New Group** named `json`
3. Drag and drop your .json survey files under `json`

### **Displaying a survey**
***

Surveys can be set to displayed from a ViewController. Navigate to the ViewController you wish to display the survey from. The following are also demonstrated in the [ResearchSuite simple demo](https://github.com/christinatsan/ResearchSuite-simple-demo)

1. Import:
```
import ResearchKit
import ResearchSuiteTaskBuilder
import Gloss
import ResearchSuiteAppFramework
```
2. Add the following variable declarations under the class implementation:
```
var store: RSStore!
let delegate = UIApplication.shared.delegate as! AppDelegate
var sampleSurvey: RSAFScheduleItem!
```
3. In `viewDidLoad()` initialize the ResearchSuite Store:
`self.store = RSStore()`

4. Add the following to override `viewDidAppear()` and launch a survey:
```
self.sampleSurvey = AppDelegate.loadScheduleItem(filename: "sampleSurvey") //The filename here is the filename of the json corresponding to your survey
self.launchActivity(forItem: (self.sampleSurvey)!)
```

5. Add the following function:
```
func launchActivity(forItem item: RSAFScheduleItem) {
        
        
        guard let appDelegate = UIApplication.shared.delegate as? AppDelegate,
            let steps = appDelegate.taskBuilder.steps(forElement: item.activity as JsonElement) else {
                return
        }
        
        let task = ORKOrderedTask(identifier: item.identifier, steps: steps)
        
        let taskFinishedHandler: ((ORKTaskViewController, ORKTaskViewControllerFinishReason, Error?) -> ()) = { [weak self] (taskViewController, reason, error) in
            
            //when finised, if task was successful (e.g., wasn't canceled)
            //process results
            if reason == ORKTaskViewControllerFinishReason.completed {
                let taskResult = taskViewController.result
                appDelegate.resultsProcessor.processResult(taskResult: taskResult, resultTransforms: item.resultTransforms)
                
            }
            
            self?.dismiss(animated: true,completion: {     
            })
            
        }
        
        let tvc = RSAFTaskViewController(
            activityUUID: UUID(),
            task: task,
            taskFinishedHandler: taskFinishedHandler
        )
        
        self.present(tvc, animated: true, completion: nil)
    }
```


### **Handling results**
***

**Handling survey results for posting to Ohmage**

1. Creating a custom Ohmage datapoint

    * Create a new `swift` file, subclassing `RSRPIntermediateResult` and `RSRPFrontEndTransformer`. _For example, in this case name it `DailySurveyResult.swift`._. You can find a full implementation of this in the ResearchSuite simple demo [here](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/DailySurveyResult.swift).
    * In **line 18** of `DailySurveyResult.swift` you specify the name of the supported result transform, which should match the the value of the key `transform` in the corresponding survey json file. (In our case it corresponds to **line 29** in the [SampleDailySurvey.json](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/sampleDailySurvey.json) file.
    * In the `transform` function of `DailySurveyResult.swift` (in our case in **line 26**), define each intermediate step result and then return an `RSRPIntermediateResult` consisting of the **uuid**, **taskIdentifier**, **taskRunUUID**, and each of the previously initialized intermediate step results.
       * In our case, we define the intermediate step result `question_1` which corresponds to the multiple choice survey step with identifier **question_1** (in `SampleDailySurvey.json`, lines 11-23).  
       * We then define and return the intermediate result `daily`, consisting of the **uuid**, **taskIdentifier**, **taskRunUUID**, and each of the previously initialized intermediate step results (in this case the step result **question_1**)

    * Create a new swift file extending `DailySurveyResult`, subclassing `OMHDataPointBuilder`. For example, in this case name it `DailySurveyResult+OMHDataPoint.swift`. You can get a full implementation of this in the ResearchSuite simple demo [here](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/DailySurveyResult%2BOMHDatapoint.swift)
    * In the `body` var of `DailySurveyResult+OMHDataPoint.swift` (in our case in **line 40**, set the dictionary values to be posted to Ohmage.
 

2. Result processing and posting to Ohmage server

    * The `resultsProcessor` defined for you in the App Delegate takes care of posting the transformed results to the Ohmage server. 

    * Make sure to always call `appDelegate.resultsProcessor.processResult(taskResult: taskResult, resultTransforms: item.resultTransforms)` when you receive a task result from the completed survey (as seen in **line 63** [MainViewController.swift](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/MainViewController.swift), and in **line 39** [OnboardingViewController.swift](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/OnboardingViewController.swift)).

**Handling survey results for use in application**
 

<br>

### **Handling completion of a task**
***

When a task is finished and the RSATaskViewController dismissed (as in line 68 [OnboardingViewController.swift](https://github.com/christinatsan/ResearchSuite-simple-demo/blob/master/ResearchSuite-simple-demo/OnboardingViewController.swift)), you do either of the following:

1. Launch another task (consisting of a survey). You can launch the next survey using:
```
   self.nextSurvey = AppDelegate.loadScheduleItem(filename: "nextSurveyName")
   self.launchActivity(forItem: (self.nextSurveyName)!)
```
where **nextSurveyName** in the above code snippet is the filename of the json file corresponding to the desired survey.

2. Leave blank in order to dismiss the survey task and return to the ViewController that launched this task

3. Navigate to another View Controller. To do so:

   * First create a new storyboard file. 
   * Navigate to the new storyboard and add a View Controller from the Object Library
   * Make sure **Is Initial View Controller** is checked under the Attributes Inspector

```
 let storyboard = UIStoryboard(name: "nextStoryboardViewController", bundle: Bundle.main)
 let vc = storyboard.instantiateInitialViewController()
 appDelegate.transition(toRootViewController: vc!, animated: true)
```
where **nextStoryboardViewController** in the above code snippet is the name of the storyboard file you created.
***