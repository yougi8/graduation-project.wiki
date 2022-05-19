# pose detetion -p5, ml5 
 
![크기변환 p5](https://user-images.githubusercontent.com/75898031/163509880-dafc6e67-0fbb-4c91-bacd-461d411e46d0.png) 
   ![크기변환 ml5](https://user-images.githubusercontent.com/75898031/163510107-5754b583-8b86-44a7-89e6-64d672773a34.png)

p5: https://p5js.org/  
ml5: https://ml5js.org/
kaggle : https://www.kaggle.com/

## 1. Gathering yoga posture data
  > 1. Go to the kaggle site and search for the yoga posture you want

  > 2. Find and download yoga data sets

  > The yoga data set I used : https://www.kaggle.com/datasets/niharika41298/yoga-poses-dataset


## 2.Collect skeleton data through yoga images or yoga video postures   
>1. If you are learning through images, use the kaggle dataset to learn
 
>2. When learning through video posture, save the video while extracting skeleton through posenet from p5 

> Run when the legs and head are more than a percentage to extract the user's posture  
![evil smile 크기변환 포즈 준비](https://user-images.githubusercontent.com/75898031/163508750-baa18598-aa34-4e4e-b35d-d1aad9221d24.jpg)

> Collect user's skeleton coordinates  
![크기변환 스켈레톤 수집](https://user-images.githubusercontent.com/75898031/163508837-3b9efdf1-f426-45e3-a731-27bdb18dca40.png)

> End Skeleton Extraction Through video 

 
![크기변환 동영상 저장](https://user-images.githubusercontent.com/75898031/163508904-00dd9b6b-6f09-4e29-a183-d2a44da8ff6b.png)

> Save skeleton in that format
![크기변환 크기변환 js 저장](https://user-images.githubusercontent.com/75898031/163510290-bc9b76ac-a534-4fe9-a54e-f76bb074e052.png)


>Create a json file that contains the following skeleton collections:


## 3.Yoga Posture Data ML5

> Learning data using json files 
 
![크기변환 데이터 학습](https://user-images.githubusercontent.com/75898031/163511060-4f73f6a1-e8e7-4cc9-8392-c0982c26e2eb.png)

> Run machine running     
![크기변환 머러를통한 데이터 학습](https://user-images.githubusercontent.com/75898031/163511090-df247f58-40ad-401b-a8a2-270dd1286d58.png)

> Now pose detection is possible


