# swift-p3-onban
iOS 세번째 프로젝트, 온라인 반찬 주문 앱 레포지토리 입니다. :) 

## 주간 계획서 Week 5

Feat 1 : 회원 가입 화면.     
    - 로그인 화면.   
        - UI 구성.  
        - 로직 구현.  
            - 로그인 (api).   
            - 로그인 불가 시 alert
    - 회원가입 화면.        
        - UI 구성.  
        - 로직 구현.  
            - 회원가입 (api).   
            - 회원가입 불가 시 alert     
    - 화면 이동 구현.     
    
                 
Feat 2 : 상품 목록 화면.     
    - 화면 UI 구성.   
    - 네임 스페이스 관리.   
        + Font.   
        + Color.   
        + api 등등.   
    - 로컬 파일 저장.  
    - 다크 모드 지원.  
     
| 주차 | 일차 | 내용 | 예상시간 | 여부 |
|---|---|:---:|---:|---:|
| `Week5` | `Day1` | 로그인 화면 UI 구성 | 2.0h | ✅ |
|  |  | 로그인 (api) | 1.0h | ✅ |
|  |  | 로그인 불가 시 alert | 0.5h | ✅ |
|  |  | 회원가입 화면 UI 구성 | 1.0h | ✅ |
|  |  | 회원가입 (api) | 1.0h | ✅ |
|  |  | 회원가입 불가 시 alert  | 0.5h | ✅ |
|  |  | 화면 이동 구현.  | 0.5h | ✅ |
|  | `Day2` | 상품 목록 화면 | 4.0h | ✅ |
|  |  | 네임 스페이스 관리 | 1.0h | ✅ |
|  |  | 로컬 파일 저장 | 1.0h | ✅ |
|  | `Day3` | 다크모드 지원 | 1.0h | ✅ |
|  | `Day4` | 구현 못한 사항 구현하기 | 4.0h | ✅ |
|  |  | 리팩토링 및 코드 컨벤션 준수 확인 | 1.0h | ✅ |

#Week 5
## Day 1 
<details>

- 로그인 화면 UI 구성 (2.0h) 10/4 (화) 18:00.               
 
  <img width="257" alt="스크린샷 2022-09-05 오후 5 09 14" src="https://user-images.githubusercontent.com/65703011/193779659-74580468-3f78-45bd-b916-2301485b5334.png">.    
  
- 회원가입 화면 UI 구성 (2.0h) 10/4 (화) 19:54.   

![Simulator Screen Recording - iPhone 14 Pro - 2022-10-04 at 19 51 19](https://user-images.githubusercontent.com/65703011/193801738-bf36ac9b-a794-4568-a0f4-81aa6e2b1f1c.gif)

- 데이터 바인딩 및 뷰 개선 (1.0h) 10/4 (화) 22:30.    

![Simulator Screen Recording - iPhone 14 Pro - 2022-10-04 at 22 28 49](https://user-images.githubusercontent.com/65703011/193831986-89acbbd0-443e-4982-82be-889345b1c144.gif)

</details>

## Day 2  
<details> 

- 아이디, 비밀번호, 비밀번호 확인, 이름, 회원가입 버튼 활성화 기능 추가.  
    
![Simulator Screen Recording - iPhone 14 Pro - 2022-10-05 at 16 29 47](https://user-images.githubusercontent.com/65703011/194004954-3cb592c5-25ea-4f41-914f-cfc8bdd66785.gif)

- 비밀번호 정규표현식 세분화.     

- 회원가입 POST 보내기.         
    - Status code 200, 홈 화면 이동.   
    - Status code 400, 사용 중인 아이디라고 알리기.     
    
- 로그인 GET 보내기.    
    - 돌아오는게 있으면 로그인 판정.    
    - 돌아오는게 없으면 로그인 실패 판정.    
    
![Simulator Screen Recording - iPhone 14 Pro - 2022-10-05 at 20 53 38](https://user-images.githubusercontent.com/65703011/194054389-a92be86a-3bc8-41ff-aaa7-024925297bff.gif)

</details>

## Day 3  
<details>

- 사용자 id, pw UserDefault 저장.
- 처음에만 회원가입 화면 띄우고 다음부터는 홈 화면 바로 이동.

- 홈 화면 navigationBar UI 구성         

<img width="257" alt="스크린샷 2022-09-05 오후 5 09 14" src="https://user-images.githubusercontent.com/65703011/194278641-d8edbcf8-304b-4408-8ad4-fe6cb237bd57.png"> 

- cell 구현.  


</details>

## Day 4  
<details>

- 메인 화면 상품 목록 리스트 구현.     
    - RXDataResource 사용해서 구현.      
  
    ![Simulator Screen Recording - iPhone 14 Pro - 2022-10-07 at 13 47. 13](https://user-images.githubusercontent.com/65703011/194469818-1b9ab6df-c6fb-4e80-afa5-aa579cb4a31e.gif)
  
- 이미지 데이터 받아오기 구현.
  
![Simulator Screen Recording - iPhone 14 Pro - 2022-10-07 at 15 39 18](https://user-images.githubusercontent.com/65703011/194483827-3ee5efe4-9626-4ad5-beee-f866a73844e3.gif)
    
- headerSection 구현.   
 
![Simulator Screen Recording - iPhone 14 Pro - 2022-10-07 at 17 07 21](https://user-images.githubusercontent.com/65703011/194504813-23b0bee3-1ea0-4034-ae39-e16f8b1aa4f7.gif)

</details>
    
## Day 5   
<details>

- 디자인 요구 사항 준수.   
    - 디자인 컬러 준수.   
    - 폰트 준수.   
    - 오토레이아웃 준수.   
    
- 다크모드 지원.    
    
![Simulator Screen Recording - iPhone 14 Pro - 2022-10-08 at 18 53 31](https://user-images.githubusercontent.com/65703011/194701591-914173da-c9f5-48bb-b98d-f9ce64a5f630.gif) 

- 코드 리뷰 받은점 개선하기.  

- toast

- 코드 컨벤션 준수.
    
</details>    

## Week 6

Feat 1 : 네트워크 관리 프레임워크.      
    - 앱 시작 시, JSON Data 받아오기. ✅        
    - Decode 헤서 StoreItem 객체로 변환. ✅           
    - 모델 객체는 응답이 도착하면, 섹션별로 데이터를 바꾸고 각각 비동기적으로 해당 섹션 업데이트. ✅      
    - 타깃 추가.   ✅    

Feat 2 : 이미지 처리.    
    - 위에서 JSON 다 받으면, 이미지 파일들을 모두 다운로드 받는다.  ✅    
    - 병렬처리로, 한꺼번에 여러 이미지 파일 다운로드.   ✅     
    - 다운로드가 완료되면, Cache 디렉토리에 이미지 파일 저장. ✅       
    
Feat 3 : 연결성.   
    - 인터넷 연결 여부 판단.  ✅ 
    - 앱 시작이 인터넷 연결이 안되어 있으면, 로컬 json File 로 첫 화면 로드.  ✅
    - 추후에, 연결되면 화면 리로드.   
       
Feat 4 : 상세화면.
    - 섹션 헤더 탭하면, 해당 섹션 아이템 갯수 toast.✅    
    - 메인화면에서 아이템 셀 선택 시, 아이템의 해쉬 값 전달하면서, 디테일 뷰 push. ✅ 
    - 아이템의 해시값을 사용한 url request를 디코드 할 모델 구현. ✅   
    - 위 네트워크를 관리한 객체 구현. ✅    
    - UI 구현. ✅   
    - 장바구니 담기 버튼 탭하면, 장바구니 담기 메소드 호출. ✅  

Feat 5 : 장바구니.    
    - 장바구니 모델 구현. ✅            
    - 주문하기 버튼 탭하면, 주문완료 메소드 호출.  ✅  
    - 주문 완료 구현. ✅  




## 주간 계획서 Week 6

| 주차 | 일차 | 내용 | 예상시간 | 여부 |
|---|---|:---:|---:|---:|
| `Week6` | `Day1` | 네트워크 관리 프레임워크 | 4.0h | ✅ |
|  |  | 이미지 처리 | 3.0h | ✅ |
|  | `Day2` | 연결성. | 3.0h | ✅ |
|  | `Day3` | 장바구니 | 5.0h | ✅ |
|  | `Day4` | 상세화면 | 4.0h | ✅ |
|  | `Day5` | 리팩토링 및 코드 컨벤션 준수 확인 | 1.0h | ✅ |


## Day1
<details>

- rename SignIn to SingUp         
- rename Login to LogIn    

- NetworkManger Target 추가.  
- 바뀐 api 수정.  
- 처음엔 로컬에 있는 JSONData를 사용해 컬렉션뷰를 구성하고,
    네트워크로 받아온 JSONData를 나중에 동기화 해준다.

</details>

## Day2
<details>

- Reachability를 통해 네트워크 환경 변화 감지.   
    - network available 이면 빨간 테두리.    
    - 아니면 정상화면.   
    
    https://user-images.githubusercontent.com/65703011/195529666-4f5e6e3a-72d7-4c59-bb1b-14589e6381e6.mov
    
- LogIn 기능.   

![Simulator Screen Recording - iPhone 14 Pro - 2022-10-13 at 17 01 01](https://user-images.githubusercontent.com/65703011/195537627-e2bdfa8d-d17c-45df-b0d3-8786885a29a7.gif)

</details>

## Day3
<details>

- 아이템 상세 화면.   

![Simulator Screen Recording - iPhone 14 Pro - 2022-10-16 at 19 49 37](https://user-images.githubusercontent.com/65703011/196031189-f5e7ddbe-101c-49e9-96af-7ed1ebafd18e.gif)

</details>

## Day4
<details> 

- 장바구니 화면         

![Simulator Screen Recording - iPhone 14 Pro - 2022-10-18 at 11 10 01](https://user-images.githubusercontent.com/65703011/196318999-7bc8443d-6269-428d-86e2-df232c2bab10.gif)
    
- 주문 API      

 
</details>

## Day5
<details>

- 코드 컨벤션 준수.   

- 리뷰 받은 코드 개선.

</details>