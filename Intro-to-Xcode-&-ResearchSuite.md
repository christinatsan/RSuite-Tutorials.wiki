### **Quick Xcode overview ([skip if you are familiar with Xcode & iOS development](https://github.com/christinatsan/RSuite-Tutorials/wiki/Intro-to-Xcode-%26-ResearchSuite/#handling-dependencies--permissions))**
***
Please go over [this](https://learn.co/lessons/reading-ios-xcode-overview) basic overview of the Xcode workspace environment first.
 
1. Open Xcode & select **Create a new Xcode project**
![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%2012.29.56%20PM.png?raw=true)

2. Then select **Single View Application** and click _next_
![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%2012.30.09%20PM.png?raw=true)

3. Fill in the options for your project
![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%2012.37.00%20PM.png?raw=true)

Click on the run button in the toolbar to run your app in the simulator and confirm that everything works! (_you should be seeing a white screen since we haven't designed the interface yet_)

To get started with building the interface:

1. Select **Main.storyboard** from the navigator on the left.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.01.26%20PM.png?raw=true)

2. Select a **Button** object from the Object Library in the utilities pane on the right.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.03.01%20PM.png?raw=true)

3. Drag the `button` to the View Controller in the storyboard.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.06.36%20PM.png?raw=true)

4. You can edit the `button` properties (name, color, etc) from the attributes inspector in the utilities pane on the right.

     ![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.06.58%20PM.png?raw=true)

5. Click on `Show the Assistant editor` button in the toolbar in the top right corner. The bottom pane in the center should now show the **ViewController.swift** file.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.09.02%20PM.png?raw=true)

6. Select the `button` object in the storyboard while simultaneously holding down `control` on your keyboard. Drag the blue arrow formed to the **ViewController.swift** file, right under the `class ViewController: UIViewController {`, to create an outlet. Name your button outlet and select `connect`.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.26.45%20PM.png?raw=true)

7. Select the `button` object in the storyboard **again** while simultaneously holding down `control` on your keyboard. Drag the blue arrow formed to the *ViewController.swift** file, right under the `viewDidLoad` function's closing brace. This time choose the `Action` option instead of `Outlet`, name your button action, and select `connect`.

![](https://github.com/christinatsan/RSuite-Tutorials/blob/master/assets/Screen%20Shot%202017-08-11%20at%201.16.53%20PM.png?raw=true)

That's it! Run again on the simulator to see your new interface.

### **Handling dependencies & permissions**
***

**1. Cocoapods**

Cocoapods is a dependency manager for Xcode. The dependencies for a project are specified in a textfile called a Podfile.

Before you install the following dependencies, do the following:

1. Download the ResearchSuiteResultsProcessor(https://github.com/ResearchSuite/ResearchSuiteResultsProcessor-ios)
2. Download the sdlrkx(https://github.com/ResearchSuite/sdl-rkx)

To install cocoapods:   `$ sudo gem install cocoapods`

Using cocoapods in a ResearchSuite project:<br>
_(If you are running the ResearchSuite demo app skip steps 1 & 2, since it includes a Podfile. If you are running one of the AVA demo apps (BackPain, MEDL, PAM) a Podfile is also included but please edit the local paths to the ResearchSuiteResultsProcessor, ResearchSuiteResultsProcessor/CSVBackend, and sdlrkx dependencies to the directories they were downloaded in your system. See below for example. )_
1. `$ cd` into project directory and create a Podfile with `$ pod init`
2. Open the Podfile with your text editor and add the dependencies needed.The required ResearchSuite dependencies are: <br>
```  
     pod "ResearchSuiteResultsProcessor", :path => 'path to ResearchSuiteResultsProcessor-ios'
     pod "ResearchSuiteResultsProcessor/CSVBackend", :path => 'path to ResearchSuiteResultsProcessor-ios'
     pod "SwiftyMarkdown", :git => 'https://github.com/avalla/SwiftyMarkdown', :branch => 'swift3'
     pod "OhmageOMHSDK"
     pod "OhmageOMHSDK/RKSupport"
     pod "OhmageOMHSDK/RSRPSupport"
     pod "OhmageOMHSDK/RSTBSupport"
     pod "sdlrkx", :path => 'path to sdl-rkx'
     pod "ResearchKit"
     pod "ResearchSuiteTaskBuilder"
     pod "ResearchSuiteAppFramework"
```
Here is an example of what my Podfile looks like. (https://github.com/ResearchSuite/YADL-Reference-App/blob/master/Podfile)



3. `$ cd` into project directory and `$ pod install`
4. From now on open **AppName.xcworkspace** instead of **AppName.xcodeproj**
<br>

**2. Info.plist**

The [ResearchSuite simple demo](https://github.com/christinatsan/ResearchSuite-simple-demo) takes care of the following, but if you are starting a new project:

Add the following keys as type `String` in the `Info.plist` file. In the value field for each key add a short description why each permission is needed. (_Note: ResearchSuite dependencies require all these permissions_)

1. `Privacy - Motion Usage Description`
2. `Privacy - Microphone Usage Description`
3. `Privacy - Health Update Usage Description`
4. `Privacy - Camera Usage Description`
<br>

**3. App Delegate**

The [ResearchSuite simple demo](https://github.com/christinatsan/ResearchSuite-simple-demo) takes care of the following, but if you are starting a new project follow these instructions to set up your own ResearchSuite project:

**In the `AppDelegate.swift` file:**
 
1. Import:
```
import OhmageOMHSDK
import ResearchSuiteTaskBuilder
import ResearchSuiteResultsProcessor
import ResearchSuiteAppFramework
import Gloss
import sdlrkx
```
2. Add the following variable declarations under the class implementation:
```
var store: RSStore!
var ohmageManager: OhmageOMHManager!
var taskBuilder: RSTBTaskBuilder!
var resultsProcessor: RSRPResultsProcessor!
```
3. Implement the initialize Ohmage function:
```
func initializeOhmage(credentialsStore: OhmageOMHSDKCredentialStore) -> OhmageOMHManager {
        
        //Initializa OMH client by loading credentials from OMHClient.plist
        guard let file = Bundle.main.path(forResource: "OMHClient", ofType: "plist") else {
            fatalError("Could not initialze OhmageManager")
        }
        
        
        let omhClientDetails = NSDictionary(contentsOfFile: file)
        
        guard let baseURL = omhClientDetails?["OMHBaseURL"] as? String,
            let clientID = omhClientDetails?["OMHClientID"] as? String,
            let clientSecret = omhClientDetails?["OMHClientSecret"] as? String else {
                fatalError("Could not initialze OhmageManager")
        }
        
        if let ohmageManager = OhmageOMHManager(baseURL: baseURL,
                                                clientID: clientID,
                                                clientSecret: clientSecret,
                                                queueStorageDirectory: "ohmageSDK",
                                                store: credentialsStore) {
            return ohmageManager
        }
        else {
            fatalError("Could not initialize OhmageManager")
        }
        
    }
```
4. Add the following to the existing application launch function:
```
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        self.store = RSStore()
        self.ohmageManager = self.initializeOhmage(credentialsStore: self.store)
        
        self.taskBuilder = RSTBTaskBuilder(
            stateHelper: self.store,
            elementGeneratorServices: AppDelegate.elementGeneratorServices,
            stepGeneratorServices: AppDelegate.stepGeneratorServices,
            answerFormatGeneratorServices: AppDelegate.answerFormatGeneratorServices
        )
        
        self.resultsProcessor = RSRPResultsProcessor(
            frontEndTransformers: AppDelegate.resultsTransformers,
            backEnd: ORBEManager(ohmageManager: self.ohmageManager)
        )
      
        return true
    }
```
5. Implement a sign out function:
```
    open func signOut() {
        
        self.ohmageManager.signOut { (error) in
            
            self.store.reset()
            
            DispatchQueue.main.async {
                self.showViewController(animated: true)
            }
            
        }
    }
```
6. Initialize step generators:
```
    // Make sure to include all step generators needed for your survey steps here
    open class var stepGeneratorServices: [RSTBStepGenerator] {
        return [
            RSTBLocationStepGenerator(),
            CTFOhmageLoginStepGenerator(),
            RSTBInstructionStepGenerator(),
            RSTBTextFieldStepGenerator(),
            RSTBIntegerStepGenerator(),
            RSTBDecimalStepGenerator(),
            RSTBTimePickerStepGenerator(),
            RSTBFormStepGenerator(),
            RSTBDatePickerStepGenerator(),
            RSTBSingleChoiceStepGenerator(),
            RSTBMultipleChoiceStepGenerator(),
            RSTBBooleanStepGenerator(),
            RSTBPasscodeStepGenerator(),
            RSTBScaleStepGenerator()
        ]
    }
    
    // Make sure to include all step generators needed for your survey steps here also
    open class var answerFormatGeneratorServices:  [RSTBAnswerFormatGenerator] {
        return [
            RSTBLocationStepGenerator(),
            RSTBTextFieldStepGenerator(),
            RSTBSingleChoiceStepGenerator(),
            RSTBIntegerStepGenerator(),
            RSTBDecimalStepGenerator(),
            RSTBTimePickerStepGenerator(),
            RSTBDatePickerStepGenerator(),
            RSTBScaleStepGenerator()
        ]
    }
    
    open class var elementGeneratorServices: [RSTBElementGenerator] {
        return [
            RSTBElementListGenerator(),
            RSTBElementFileGenerator(),
            RSTBElementSelectorGenerator()
        ]
    }
```
7. Initialize result transformer:
```
   // Make sure to include any result transforms for custom steps here
    open class var resultsTransformers: [RSRPFrontEndTransformer.Type] {
        return [
            YADLFullRaw.self,
            YADLSpotRaw.self,
            CTFBARTSummaryResultsTransformer.self,
            CTFDelayDiscountingRawResultsTransformer.self
        ]
    }
```
8. Add the following functions for managing the activities to be loaded:
```
    
    //utilities
    static func loadSchedule(filename: String) -> RSAFSchedule? {
        guard let json = AppDelegate.getJson(forFilename: filename) as? JSON else {
            return nil
        }
        
        return RSAFSchedule(json: json)
    }
    
    static func loadScheduleItem(filename: String) -> RSAFScheduleItem? {
        guard let json = AppDelegate.getJson(forFilename: filename) as? JSON else {
            return nil
        }
        
        return RSAFScheduleItem(json: json)
    }
    
    static func loadActivity(filename: String) -> JSON? {
        return AppDelegate.getJson(forFilename: filename) as? JSON
    }
    
    static func getJson(forFilename filename: String, inBundle bundle: Bundle = Bundle.main) -> JsonElement? {
        
        guard let filePath = bundle.path(forResource: filename, ofType: "json")
            else {
                assertionFailure("unable to locate file \(filename)")
                return nil
        }
        
        guard let fileContent = try? Data(contentsOf: URL(fileURLWithPath: filePath))
            else {
                assertionFailure("Unable to create NSData with content of file \(filePath)")
                return nil
        }
        
        let json = try! JSONSerialization.jsonObject(with: fileContent, options: JSONSerialization.ReadingOptions.mutableContainers)
        
        return json as JsonElement?
    }
```



