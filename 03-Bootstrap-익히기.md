___    
# 아이콘 적용하기 
- 활용 가능한 사이트 : https://fontawesome.com/
- 사용법 : 사이트에 가입하여 kit code 생성해서 사용 
- 아래의 kit code 생성 후 head 태그내에 붙여넣기 해서 사용 
![image](https://user-images.githubusercontent.com/61168313/124387449-b2494800-dd19-11eb-81fc-b803407cfaf5.png)
- 필요 아이콘을 검색해서 HTML코드를 얻어내어 자신의 사이트에 적용 가능 
![image](https://user-images.githubusercontent.com/61168313/124387683-76fb4900-dd1a-11eb-8299-543f2a90ce05.png)
- 코드 예시 
```html   
<h5 class="modal-title" id="loginModalLabel"><i class="fas fa-sign-in-alt"></i> Log In</h5>
``` 
- 결과 화면 
![image](https://user-images.githubusercontent.com/61168313/124387780-c9d50080-dd1a-11eb-9b03-551234cd056c.png)

___    
# 취소 버튼   
- 형태 
![image](https://user-images.githubusercontent.com/61168313/124386879-63021800-dd17-11eb-83b4-412a9cf8e5ef.png)

- 코드 
```html   
<button type="button" class="close" data-dismiss="modal" aria-label="Close">
    <span aria-hidden="true">&times;</span>
</button>

```
___   
# Outline buttons    
  - https://getbootstrap.com/docs/5.0/components/buttons/#outline-buttons    
- 형태    
![image](https://user-images.githubusercontent.com/61168313/124385213-cd16bf00-dd0f-11eb-8679-3b0cdf1c22c0.png)
- 적용한 결과    
![image](https://user-images.githubusercontent.com/61168313/124385570-36e39880-dd11-11eb-8d76-125140116812.png)

- 코드 
```html    
 <div class="modal-body">
   <!-- Outline buttons : modal body 내에 버튼 배치 -->
   <button type="button" class="btn btn-outline-dark">Dark</button>
 </div>
```
___   
# Modal    
 
- 목적     
   - 내비게이션 인터페이스와는 달리 정보의 흐름을 가지고 화면을 이동한다기 보다는 꼭 이목을 끌어야하는 화면에서 사용   
   - 이목을 집중해야 하는 화면을 다른 화면 위로 띄워(Presenting) 표현하는 방식으로 모달로 보이는 화면을 사라지게 하려면 반드시 특정 선택을 해야한다는 특징이 있다. 예를 들어 얼럿을 통해 확인/취소 중 하나를 선택해야 한다거나 액션시트에서 무엇인가 선택을 해야하거나 또는 이메일이나 문자를 작성하는 화면에서는 전송완료 또는 취소 버튼을 통해서만 모달로 보이는 화면을 사라지게 만들 수 있다.      
- 형태 : 3번 형태로 표시 , https://getbootstrap.com/docs/5.0/components/modal/#live-demo       
![image](https://user-images.githubusercontent.com/61168313/124384804-f8001380-dd0d-11eb-9357-815e21cc6867.png)

- 상위 코드 : navbar
```html
              <!-- ul태그로 '로그인' 스타일 하나 만들기  -->
                <ul class="navbar-nav ml-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#" data-toggle="modal" data-target="#loginModal">Login</a>
                    </li>
                </ul>

```   
- 하위 코드 : modal 
```html    
  <!-- Modal -->
    <div class="modal fade" id="loginModal" tabindex="-1" aria-labelledby="loginModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="loginModalLabel">Log In</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    ...
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                    <button type="button" class="btn btn-primary">Save changes</button>
                </div>
            </div>
        </div>
    </div>
    <!-- modal end --> 

```   

___   
# footer 
 - 형태
![image](https://user-images.githubusercontent.com/61168313/124381078-88812880-dcfb-11eb-8a15-8b72edbf615c.png)
 - 코드
```html   
    <!-- Footer-->
    <footer class="py-5 bg-dark">
        <div class="container">
            <p class="m-0 text-center text-white">Copyright &copy; Do It Django 2021</p>
        </div>
    </footer>
```   
___   
# pagination
 - 형태
![image](https://user-images.githubusercontent.com/61168313/124381109-aea6c880-dcfb-11eb-8f7f-fbe20abc4016.png)
 - 코드
```html   
<!-- Pagination-->
                    <nav aria-label="Pagination">
                        <hr class="my-0" />
                        <ul class="pagination justify-content-center my-4">
                            <li class="page-item disabled"><a class="page-link" href="#" tabindex="-1" aria-disabled="true">Newer</a></li>
                            <li class="page-item active" aria-current="page"><a class="page-link" href="#!">1</a></li>
                            <li class="page-item"><a class="page-link" href="#!">2</a></li>
                            <li class="page-item"><a class="page-link" href="#!">3</a></li>
                            <li class="page-item disabled"><a class="page-link" href="#!">...</a></li>
                            <li class="page-item"><a class="page-link" href="#!">15</a></li>
                            <li class="page-item"><a class="page-link" href="#!">Older</a></li>
                        </ul>
                    </nav>
```   
___   
# search 
 - 형태 
![image](https://user-images.githubusercontent.com/61168313/124381296-b31fb100-dcfc-11eb-822a-0cb2ba1b196e.png)
 - 코드 
```   
<!-- Search widget-->
                <div class="card mb-4">
                    <div class="card-header">Search</div>
                    <div class="card-body">
                        <div class="input-group">
                            <input class="form-control" type="text" placeholder="Enter search term..."
                                aria-label="Enter search term..." aria-describedby="button-search" />
                            <button class="btn btn-primary" id="button-search" type="button">Go!</button>
                        </div>
                    </div>
                </div>

```   

___   
# category 
 - 형태
![image](https://user-images.githubusercontent.com/61168313/124381260-8370a900-dcfc-11eb-9eca-7a075cd29fad.png)
 - 코드
```html   
<!-- Categories widget-->
                    <div class="card mb-4">
                        <div class="card-header">Categories</div>
                        <div class="card-body">
                            <div class="row">
                                <div class="col-sm-6">
                                    <ul class="list-unstyled mb-0">
                                        <li><a href="#!">Web Design</a></li>
                                        <li><a href="#!">HTML</a></li>
                                        <li><a href="#!">Freebies</a></li>
                                    </ul>
                                </div>
                                <div class="col-sm-6">
                                    <ul class="list-unstyled mb-0">
                                        <li><a href="#!">JavaScript</a></li>
                                        <li><a href="#!">CSS</a></li>
                                        <li><a href="#!">Tutorials</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
```   

___   
# card : blog post 
 - 형태
![image](https://user-images.githubusercontent.com/61168313/124381239-4f958380-dcfc-11eb-9f97-2905a18ffa85.png)
 - 코드 
```html   
 <!-- Blog post-->
                            <div class="card mb-4">
                                <a href="#!"><img class="card-img-top" src="https://dummyimage.com/700x350/dee2e6/6c757d.jpg" alt="..." /></a>
                                <div class="card-body">
                                    <div class="small text-muted">January 1, 2021</div>
                                    <h2 class="card-title h4">Post Title</h2>
                                    <p class="card-text">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Reiciendis aliquid atque, nulla.</p>
                                    <a class="btn btn-primary" href="#!">Read more →</a>
                                </div>
                            </div>
```   

___   
# ul과 li를 이용해서 Login 스타일을 하나 추가로 생성 
```html   
   <ul class="navbar-nav ml-auto">
       <li class="nav-item">
           <a class="nav-link" href="#">Login</a>
       </li>
   </ul>
```  
   -  \<a class="nav-link" href="#">Login\</a>  : nav-link로 nav-bar에 Login 생성 
   -  \<ul class="navbar-nav ml-auto"> : ml의 의미는 margin left임, ml-auto로 설정되면 Login이 맨 오른쪽에 붙게 됨   
___
# Bootstrap Spacing   
 ## - 마진 : 영역 외부 공간
 ## - 패딩 : 영역 내부 공간 
   - 마진 설정 : div class="row my-5"  // 위쪽으로 마진 5만큼 설정    
```html   
<div class="container">
        <div class="row my-5">
            <div class="col-9">
                <h1>About me</h1>
                <h2>IT엔지니어</h2>
                <p> 개발을 좋아합니다. </p>
                <a href="./index.html"> 홈 화면으로 가기</a>
                <br/><br/>
                <button onclick="whatTimeIsIt()">현재 시각</button>
                <br/><br/>
            </div>
            <div class="col-3">
                <!-- <img src="./images/snowroad.jpg" width="600px"> 고정크기 그림사이즈-->
                <img src="./images/snowroad.jpg" class="img-fluid">

            </div>
        </div>
    </div>
```   

___
# Background color 지정
 - 코드 작성 형식
   ```html   
      <div class="p-3 mb-2 bg-primary text-white">.bg-primary</div>
      <div class="p-3 mb-2 bg-secondary text-white">.bg-secondary</div>
      <div class="p-3 mb-2 bg-success text-white">.bg-success</div>
      <div class="p-3 mb-2 bg-danger text-white">.bg-danger</div>
      <div class="p-3 mb-2 bg-warning text-dark">.bg-warning</div>
      <div class="p-3 mb-2 bg-info text-white">.bg-info</div>
      <div class="p-3 mb-2 bg-light text-dark">.bg-light</div>
      <div class="p-3 mb-2 bg-dark text-white">.bg-dark</div>
      <div class="p-3 mb-2 bg-white text-dark">.bg-white</div>
      <div class="p-3 mb-2 bg-transparent text-dark">.bg-transparent</div>
   ``` 
![image](https://user-images.githubusercontent.com/61168313/124354096-38478f00-dc45-11eb-9574-c890c1f33935.png)
      
  - 코드 적용 사례 
    - bg-info, bg-secondary, bg-warning 등       
```html   
    <div class="container">
        <div class="row">
            <div class="col-sm col-lg-6 bg-info">
                One of three columns
            </div>
            <div class="col-sm col-lg-3 bg-secondary">
                One of three columns
            </div>
            <div class="col-sm col-lg-3 bg-warning">
                One of three columns
            </div>
        </div>
    </div>
```   
___
# Grid 기능 
![image](https://user-images.githubusercontent.com/61168313/124347030-03bfdd00-dc1d-11eb-857f-0351879a935a.png)
- 해당 코드 
  ```html
    <!-- Grid system 표시 : container와 같은 레벨에 작성 -->
    <div class="container">
        <div class="row">
            <div class="col-sm">
                One of three columns
            </div>
            <div class="col-sm">
                One of three columns
            </div>
            <div class="col-sm">
                One of three columns
            </div>
        </div>
    </div>      
  ```
  - Grid 옵션 
     ![image](https://user-images.githubusercontent.com/61168313/124347783-4daac200-dc21-11eb-9350-9c9fb6926107.png)       
___   
# 화면 축소 시 그림도 비율적으로 축소하기 
```html   
   <img src="./images/snowroad.jpg" class="img-fluid">
 <!-- <img src="./images/snowroad.jpg" width="600px"> 고정크기 그림사이즈-->            

```

___   
# 화면을 구성하는 방식, Grid
  - 부트스트랩에서는 화면을 12칸으로 나누어서 관리 
___   
# 화면 구역을 분할하여 배치하기 
 ### 아래의 예시는 9:3 으로 분할하는 예제   
```html   
<div class="container">
            <div class="row">
                <div class="col-9">
                    <h1>About me</h1>
                    <h2>IT엔지니어</h2>
                    <p> 개발을 좋아합니다. </p>
                    <a href="./index.html"> 홈 화면으로 가기</a>
                    <br>
                    <button onclick="whatTimeIsIt()">현재 시각</button>
                    <hr/>
                </div>
            <div class="col-3">
                <img src="./images/snowroad.jpg" width="600px">
            </div>                 
            </div>            
        </div>
```   
![image](https://user-images.githubusercontent.com/61168313/124344788-7e81fb80-dc0f-11eb-9f11-dc01afdf10dc.png)

___   
# 구역을 구분(div)하여 container클래스 적용으로 공백 확보    
  - class="container"
```html
        <div class="container">
            <h1>About me</h1>
            <h2>IT엔지니어</h2>
            <p> 개발을 좋아합니다. </p>
            <a href="./index.html"> 홈 화면으로 가기</a>
            <br>
            <button onclick="whatTimeIsIt()">현재 시각</button>
            <hr/>

            <img src="./images/snowroad.jpg" width="600px">
        </div>
```    
![image](https://user-images.githubusercontent.com/61168313/124344109-83dd4700-dc0b-11eb-8abc-225a12b62d98.png)






___   
# 부트스트랩 컴포넌트 사용하기 
  - 부트스트랩 웹 사이트에서 컴포넌트 찾기 : https://getbootstrap.com/docs/4.6/components/
  - 마음에 드는 스타일로 결정    
![image](https://user-images.githubusercontent.com/61168313/124295038-55bc2080-db93-11eb-86a1-d27a80d96ddd.png)   
  - html의 body 태그내에 붙여 넣기      

___   
# Bootstrap 사용하기 위한 기본 환경 설정 : css와 javascript 
## 1) css : head 태그 안에 적용
- 헤당 페이지 링크 : https://getbootstrap.com/docs/4.6/getting-started/introduction/#css
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.0/dist/css/bootstrap.min.css" integrity="sha384-B0vP5xmATw1+K9KRQjQERJvTumQW0nPEzvF6L/Z6nronJ3oUOFUFpCjEUQouq2+l" crossorigin="anonymous">
   
```   
## 2) javascript : body 태그 안에 적용
- 해당 페이지 링크 : https://getbootstrap.com/docs/4.6/getting-started/introduction/#js   
       
``` html
<script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-Piv4xVNRyMGpqkS2by6br4gNJ7DXjqk09RmUpJ8jgGtD7zP9yug3goQfGII0yAns" crossorigin="anonymous"></script>   
      
```   
![image](https://user-images.githubusercontent.com/61168313/124263855-c3098a80-db6e-11eb-8cba-4c65079e0d3e.png)

___   
# 다운로드 받은 bootstrap으로 css적용       
  ### bootstrap제공의 css를 정의하는 파일 : bootstrap-grid.min.css     
   ```html
        <link href="./bootstrap4/css/bootstrap-grid.min.css" rel="stylesheet" type="text/css">   
   ```         
   
___
# 트위터가 배포 
  - 트위터에서 웹 개발 편의성을 위해 제작 
# 정의: 부트스트랩 사이트에서 표현하고 있는  정의 
  - 반응형이며 모바일 우선인 웹 프로젝트 개발을 위한 가장 인기 있는 HTML, CSS, JS 프레임워크
___
# 다운로드 
  - 버전에 주의 : 여기서는 4.6버전 사용 
![image](https://user-images.githubusercontent.com/61168313/124259380-68216480-db69-11eb-8365-7efed66b0bb3.png)
  - 다운로드 페이지 : https://getbootstrap.com/docs/4.6/getting-started/download/
___
# 다운로드한 부트스트랩 활용 
  - 다운로드를 풀고 해당 폴더를 프로젝트에 bootstrap 폴더를 생성하여 배치   
![image](https://user-images.githubusercontent.com/61168313/124261154-6e184500-db6b-11eb-88c3-7d2fd8ebd778.png)


