# Yoga Pose estimation

## Presentation Video
> **Presentation 1 :**  https://youtu.be/4IcUK1IZtOo  
> **Presentation 2 :**  https://youtu.be/JG3jbg7adsY  
> **Presentation 3 :**  

## Overview

![overview1](https://github.com/yougi8/graduation-project/blob/main/images/overview1.JPG)  
![overview2](https://github.com/yougi8/graduation-project/blob/main/images/overview2.JPG)  
![overview3](https://github.com/yougi8/graduation-project/blob/main/images/overeview3.JPG)  
![overview4](https://github.com/yougi8/graduation-project/blob/main/images/overview4.JPG)  
![overview5](https://github.com/yougi8/graduation-project/blob/main/images/overview5.JPG)   


## Brief Description

- If you access our website, you can use the service by signing up and logging in.
- After logging in, look at the yoga action description on the Exercise tab, select the action you want, and press the Start button.
- It detects the operation using the webcam of the user's computer and informs the accuracy of the operation by voice.
- You can record your workout history on the calendar.
- We will provide you with how to use the website through the chatbots.

## Motivation

- **a decrease in the amount of going out**

  As the number of people's body aches increased due to COVID-19, and as more people felt that their health had deteriorated, they did a lot of home training and interest increased.

- **It's hard to follow yoga.**

  Yoga is gaining a lot of popularity, but it is difficult to follow alone, so we wanted to help.

## Process

1. Run the program.
2. Watch the example video and follow the posture.
3. It determines the user's posture using a webcam, checks the angle, and informs the part to be modified.
4. Check the part to be corrected in the upper left, and correct the posture.
5. Hold your posture for 10 seconds.
6. Repeat as many times as you want.

## Problem statement

1. At first, we tried to tell the wrong part of the posture by voice, but when there were many wrong parts, it was not delivered, so the voice came out only when the motion was successful.
2. Teachable is not compatible with JavaScript. It was judged that it was difficult to use because the accuracy of each posture was low. Therefore, a pose net compatible with js was used.
3. We tried to use a thermal imaging camera, but we couldn't because we couldn't get the temperature information right away through the camera.

## Technology

> ### Pose Detection

- PoseNet
  - PoseNet was largely implemented using ResNet and MobileNet models.
  - ResNet has a larger CNN model size than mobileNet, so you can get more accurate pose estimation results. The Page load time/inference time may be long and may not be suitable for real-time operation.
  - MobileNet is implemented for real-time pose estimation in a mobile environment. This detects the shape, skeleton information, and posture of a person in a video webcam.
  - Find the keypoint for 17 joints in Posenet. use coordinates to determine the posture
- Reduce loss by training data collected through the Kaggle yoga pose dataset.
- Pose Detection
  - First, detect people.
    We made detection when the detection rate of the nose and ankle exceeded 50%.
  - Next, in the case of pose detection, count when the user's posture should work and the accuracy of more than 80 percent.
    The count is reduced by 1 every 10 seconds.
  - In the case of angle comparison, we learned the best pose angles of trainers through machine learning and saved them as trainer angles.
  - And compared to the angle of the user and the angle of the trainer,
    If there is a difference of more than 30 degrees, show the angle correction comment.
  - In the case of keypoints that differ by more than 30 degrees, we put them in the mistake array and marked them with red lines to help users correct the wrong posture, allowing users to intuitively know which angle is wrong.

- Chatbot
  - Produced using Google's dialog flow.
  - Register the user's expected questions and set the answer accordingly.
  - This will guide you on how to use our program and what you have asked.
  