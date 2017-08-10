### **Adding JSON survey**

1. Right click on project name -> Create a **New Group** named `config`
2. Right click on `config` -> Create a **New Group** named `json`
3. Drag and drop your .json survey files under `json`

### **Displaying a survey**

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
            /* 1.If you want to launch another survey you can do so from here:
                  self.nextSurvey = AppDelegate.loadScheduleItem(filename: "nextSurvey")
                  self.launchActivity(forItem: (self.nextSurvey)!)
               2. Leave blank here to dismiss survey and stay in home page
               3. Otherwise navigate to next view controller from here */

                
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

1. Creating a custom Ohmage datapoint
2. Result processing and posting to Ohmage server
3. 

### **Handling navigation**