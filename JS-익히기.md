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
  
