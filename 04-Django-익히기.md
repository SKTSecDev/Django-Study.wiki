___
# 장고의 디자인 패턴

![image](https://user-images.githubusercontent.com/61168313/124524553-7eb01000-de36-11eb-9f06-4af646966a00.png)

___
# PyCharm에서 장고용 가상 환경 설정 
- File > Settings > Project > Python interpreter 
![image](https://user-images.githubusercontent.com/61168313/124668834-639fd780-deec-11eb-9ef2-fb6112acadd7.png)
- 시간 경과 후 환경 설정되고 패키지가 보이면 Apply 그리고 OK 
![image](https://user-images.githubusercontent.com/61168313/124669412-4b7c8800-deed-11eb-9cc3-84b76da5e8e6.png)

___
# 장고 설치   
- pip install django 
![image](https://user-images.githubusercontent.com/61168313/124670486-048f9200-deef-11eb-8cbb-15107d6349cc.png)
- 설치 확인 가능     
![image](https://user-images.githubusercontent.com/61168313/124672644-5b4a9b00-def2-11eb-9b2e-9919bbd549bf.png)

___
# 장고 설치 후 startproject로 프로젝트를 시작하고, runserver로 웹서버 바로 기동 가능      
- django-admin startproject do_it_django_prj .  // 프로젝트 시작      
- **python manage.py runserver **               // 웹서버 기동     
![image](https://user-images.githubusercontent.com/61168313/124673023-14a97080-def3-11eb-8930-f55188418530.png)
- 웹브라우저에서 접속 가능     
![image](https://user-images.githubusercontent.com/61168313/124673136-48849600-def3-11eb-987f-06981c8c0b84.png)
___
# migrate 의미      
- runserver 시에 migrate 필요 안내 제시     
![image](https://user-images.githubusercontent.com/61168313/124673426-c6e13800-def3-11eb-96fb-2d26ef7938a2.png)

- 의미 : DB를 만들고, 테이블 적용 ->  초기 DB는 파일 기반DB인 db.sqlite3    
- migrate 실행 : python manage.py migrate -> 다수의 파일 생성      
![image](https://user-images.githubusercontent.com/61168313/124673775-71595b00-def4-11eb-9036-0bb08b76364c.png)
- db.sqlite3 생성 확인 가능      
![image](https://user-images.githubusercontent.com/61168313/124673937-c4331280-def4-11eb-9ab9-18d9c074a9fc.png)
___

