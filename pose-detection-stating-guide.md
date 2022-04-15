# pose detetion -p5, ml5 
 
![크기변환 p5](https://user-images.githubusercontent.com/75898031/163509880-dafc6e67-0fbb-4c91-bacd-461d411e46d0.png) 
   ![크기변환 ml5](https://user-images.githubusercontent.com/75898031/163510107-5754b583-8b86-44a7-89e6-64d672773a34.png)

p5: https://p5js.org/  
ml5: https://ml5js.org/
kaggle : https://www.kaggle.com/

## 1. Gathering yoga posture data
  > 1. kaggle 사이트에 들어가서 원하는 요가 자세 검색하기

  > 2. 요가 데이터 셋을 찾아서 다운로드 하기 

  > 내가 사용한 요가 데이터 셋 : https://www.kaggle.com/datasets/niharika41298/yoga-poses-dataset


## 2.요가 이미지 또는 요가 동영상 자세를 통해서 스켈레톤 데이터 수집   
>1. 이미지를 통해 학습할 경우는 kaggle 데이터 셋을 이용해서 학습 
 
>2. 동영상 자세를 통해 학습할 경우는 p5에서 posenet을 통해서 스켈레톤 추출하면서 영상 저장하기 

> 사용자의 자세 추출을 위해서 다리와 머리가 일정 퍼센트 이상 나오면 실행  
![evil smile 크기변환 포즈 준비](https://user-images.githubusercontent.com/75898031/163508750-baa18598-aa34-4e4e-b35d-d1aad9221d24.jpg)

> 사용자의 스켈레톤 수집  
![크기변환 스켈레톤 수집](https://user-images.githubusercontent.com/75898031/163508837-3b9efdf1-f426-45e3-a731-27bdb18dca40.png)

> 동영상을 통한 스켈레톤 추출 종료 

 
![크기변환 동영상 저장](https://user-images.githubusercontent.com/75898031/163508904-00dd9b6b-6f09-4e29-a183-d2a44da8ff6b.png)

> 해당 형식으로 스켈레론 저장  
![크기변환 크기변환 js 저장](https://user-images.githubusercontent.com/75898031/163510290-bc9b76ac-a534-4fe9-a54e-f76bb074e052.png)


> 다음과 같은 스켈레톤이 모아져있는 json 파일을 생성 


## 3.요가 자세 데이터 ML5

> json 파일을 이용해서 데이터 학습 
 
![크기변환 데이터 학습](https://user-images.githubusercontent.com/75898031/163511060-4f73f6a1-e8e7-4cc9-8392-c0982c26e2eb.png)

> 머신러닝 돌리기  
![크기변환 머러를통한 데이터 학습](https://user-images.githubusercontent.com/75898031/163511090-df247f58-40ad-401b-a8a2-270dd1286d58.png)

> 이제 포즈 detection 가능 


