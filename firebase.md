# Firebase   
![firebase](https://user-images.githubusercontent.com/51251702/167330125-e8aecbcd-98ec-4e16-847a-bf7d12677ae7.png)  
Firebase is a **platform** developed by **Google** for creating **mobile and web applications**. It was originally an independent company founded in 2011. In 2014, Google acquired the platform and it is now their flagship offering for app development. 
Typical Firebase features include authentication, database, storage, remote configuration, and push alarm.   
   
### **Firebase Advantages**  
* Support authentication system
* A 3rd generation database based on NoSQl
* Support remote configuration
* provide console
* provide analytics   

### **Firbase Disadvantages**
* What users who use Firebase a lot are saying is that the server is often slow to respond.
* Firebase's databases, FireStore (new version database) and RealTimeDatabase (old version database), both have very poor queries.  

# Add firebased to Web project  
### Step 1. Add new project in [Console](https://console.firebase.google.com)
![firebase_new](https://user-images.githubusercontent.com/51251702/167331409-4a7c7978-55e4-41df-aba5-74547a68f972.JPG)

### Step 2. Register Web project
**>  1. Click `</>` icon**   
![register](https://user-images.githubusercontent.com/51251702/167331988-40a5f7b4-67f5-43ed-ae9f-442e613c4b3a.JPG)  
  

**> 2. Set `web name` and click `앱 등록`**  
![webname](https://user-images.githubusercontent.com/51251702/167845373-05896390-cbd9-45fa-a527-022748521702.JPG)  

### Step 3. write code at front-end (SDK)   
```
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";
// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional
const firebaseConfig = {
  apiKey: "yourcode",
  authDomain: "yourcode",
  databaseURL: "yourcode",
  projectId: "yourcode",
  storageBucket: "yourcode",
  messagingSenderId: "yourcode",
  appId: "yourcode",
  measurementId: "yourcode"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```   


# Management user info   
![login](https://user-images.githubusercontent.com/51251702/167861018-f33efbaa-5f67-43c8-a5c1-0c9287731e4e.JPG)   
### Firbase provide email-login function.   

    -> Using **Jquery**, we store the **email**, **password**, and **nickname **values ​​entered    
       by the user and check whether there are **duplicate** emails      
       through the firebase email authentication module.    
    -> After that, if it is possible to join, the **logUser()** function saves    
       the user's information in the **Realtime database** of Firebase separately.    





