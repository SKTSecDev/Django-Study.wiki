___
# 자바스크립트 디버그 F12
## 크롬에서 F12 개발자 도구 기능을 통해서 자바스크립트 동작 오류 디버그 가능
![image](https://user-images.githubusercontent.com/61168313/124253845-66ed3900-db63-11eb-9004-a79098dd78d3.png)
    - 그림에서 '현재 시각' 버튼 클릭 시 에러 확인 가능 : 에러 원인은 not defined (즉, 버튼 클릭 시 JS를 미정의함)

___
# 자바스크립트를 html에서 분리해서 파일로 관리

```
<script type="text/javascript" src="./add_two_numbers.js"></script>
<script type="text/javascript" src="./what_time_is_it.js"></script>
```
- 자바스크립트 파일 내용 : what_time_is_it.js
```javascript
   function whatTimeIsIt(){
    alert(new Date());
   }
```

- 자바스크립트 파일 내용 : add_two_numbers.js
```javascript
function doSomething(){
    let a = document.getElementById("inputA").value; 
    let b = document.getElementById("inputB").value; 
    document.getElementById("valueA").innerHTML = a; 
    document.getElementById("valueB").innerHTML = b; 
    document.getElementById("valueC").innerHTML = Number(a) + Number(b);           
}
```

___
# 날짜 표시 : new Data()
```javascript
 function whatTimeIsIt(){
                alert(new Date());
            }
```
___
# 버튼 클릭 시 함수 동작
```html
<button onclick="whatTimeIsIt()">현재 시각</button>  
```
___
# 간단 예제
```javascript
      <script type="text/javascript">
            function doSomething(){
                // alert("Hello, world!");
                let a = document.getElementById("inputA").value; 
                let b = document.getElementById("inputB").value; 
                document.getElementById("valueA").innerHTML = a; 
                document.getElementById("valueB").innerHTML = b; 
                document.getElementById("valueC").innerHTML = Number(a) + Number(b);                 
            }
        </script>

```
___
# 작성 형식   <script type="text/javascript">
  ```javascript
   <script type="text/javascript">
    ...
   </script>
  ```             

___
# 작성 위치 :  head 태그 안에  script 태그 작성 
| html tag   |                 |
|------------|-----------------|
| head tag   |                 |
| script tag | JS Write        |
| body tag   |                 |
___
# 형 변환
  - 숫자로 변환 : Number(a)
    - 예시) Number(a) + Number(b);
___
# 자바스크립트 동작 
## # head태크내에 정의한 JS동작을 통해 ---> body태크내의 내용이 변경  
  - body 태크에서 표현하는 정보의 내용을 head 태그내에서 작성한 자바스크립트에 의해 동적으로 표현 
  
