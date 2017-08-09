### **Quick Xcode overview (creating storyboard, adding button/outlets, etc)**
***

### **Handling dependencies & permissions**
***

**1. Cocoapods**

Cocoapods is a dependency manager for Xcode. The dependencies for a project are specified in a textfile called a Podfile.

To install cocoapods:   `$ sudo gem install cocoapods`

Using cocoapods in a ResearchSuite project:<br>
_(ResearchSuite demo app already has a Podfile so skip steps 1 & 2 if building off the demo.)_
1. `$ cd` into project directory and create a Podfile with `$ pod init`
2. Open the Podfile with your text editor and add the dependencies needed.The required ResearchSuite dependencies are: <br> 
     `pod "OhmageOMHSDK"`<br>
     `pod "OhmageOMHSDK/RKSupport"`<br>
     `pod "OhmageOMHSDK/RSRPSupport"`<br>
     `pod "OhmageOMHSDK/RSTBSupport"`<br>
     `pod "sdlrkx"`<br>
     `pod "ResearchKit", '~> 1.3'`<br>
     `pod "ResearchSuiteTaskBuilder"`<br>
     `pod "ResearchSuiteResultsProcessor"`<br>
     `pod "ResearchSuiteAppFramework"`<br>
3. `$ cd` into project directory and `$ pod install`
4. From now on open **AppName.xcworkspace** instead of **AppName.xcodeproj**

**2. Info.plist**


**3. App Delegate**
### **Adding team signing**
***

