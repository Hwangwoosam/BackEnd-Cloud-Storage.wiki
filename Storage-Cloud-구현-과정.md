# Step1  
## [2024.01.22]
간단한 프로젝트를 진행하면서 웹 관련 프로젝트를 처음이므로 설계부터 간단하게 진행해보았다.  

MVC 패턴은 소프트웨어 디자인 패턴 중에 가장 흔하게 사용되어 나 또한 첫 프로젝트를 해당 패턴을 사용하여 진행했다.
### 1. MVC 모델  
MVC 패턴은 Model-view-controller로 구성되어 사용자 인터페이스, 데이터 및 논리 제어를 구현하는데 사용하는데   
이는 비즈니스 로직과 UI로직을 분리하여 서로 영향없이 개발 및 관리하기가 용이하기 때문이다.  
 
![image](https://github.com/Hwangwoosam/Back-EndProject/assets/61729954/6ba02284-28cc-4443-9d69-948db49634a9)  

위의 그림이 프로젝트를 진행하면서 가장 맞다는 생각이 들어서 가져왔다.  
* Model: 정보나 또는 데이터를 가진 객체로, Controller에서 온 요청을 통해 데이터를 조작 및 가공하는 역할을 수행한다.  
  * 규칙1. 사용자가 편집하기를 원하는 모든 데이터를 가지고 있어야 한다.
  * 규칙2. View나 Controller에 대해서 어떤 정보도 알지 말아야 한다.
  * 규칙3. 변경이 일어나면,변경 통지에 대한 처리 방법을 구현해야만 한다.
* View: 사용자 인터페이스 요소를 나타내며 요청을 통해 Controller에게 받은 Model의 데이터를 사용자들에게 시각적으로 보여주는 역할을 수행한다.  
  * 규칙1. Model이 가지고 있는 정보를 따로 저장해서는 안된다.
  * 규칙2. Model이나 Controller를 알고 있을 필요가 없다.
  * 규칙3. 변경이 일어나면 변경 통지에 대한 처리 방법을 구현해야만 한다.
* Controller: Model과 View사이의 데이터 흐름을 제어하는 역할을 수행한다.
  * 규칙1. Model이나 View에 대해서 알고 있어야 한다.
  * 규칙2. Model이나 View의 변경을 모니터링 해야 한다. 
## [2024.01.23]  
![image](https://github.com/Hwangwoosam/Back-EndProject/assets/61729954/f05272b6-c732-496e-9a74-b10b9339326e)  

## [20224.01.24]
Metadata 속성 변경  
![image](https://github.com/Hwangwoosam/Back-EndProject/assets/61729954/40fe5e84-e9ad-455f-88ce-35b25f700319)

1. 기존에는 filePath, originalPath로 두 속성 모두 경로 + 파일명으로 저장되어있는데 이 경우 경로가 중복되어 저장되므로 filePath = 경로, fileName = 기존 파일명, originalPath -> originalName = 저장될 파일명으로 수정  
