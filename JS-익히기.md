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
# 작성 형식
  ```javascript
   <script type="text/javascript">
    ...
   </script>
  ```             

___
# 작성 위치
| html tag   |                 |
|------------|-----------------|
| head tag   |                 |
| script tag | JS Write        |
| body tag   |                 |
___
# 형 변환
  - 숫자로 변환 : Number(a)
    - 예시) Number(a) + Number(b);


