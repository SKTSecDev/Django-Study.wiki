Welcome to the Django-Study wiki!


# 목차 
[1. Django 개요](#장고-개요)  
[2. 장고로 웹애플리케이션 개발하기](#장고로-웹애플리케이션-개발하기)

[파이썬 웹개발 활용 툴](https://github.com/SKTSecDev/Django-Study/wiki/%ED%8C%8C%EC%9D%B4%EC%8D%AC-%EC%9B%B9-%EA%B0%9C%EB%B0%9C-%ED%99%9C%EC%9A%A9-%ED%88%B4)
___
# Journal 개요
 - 개발 역량 확보의 시행착오를 기록함으로써 참여자들에게 노하우 정보와 경험을 제공하고자 합니다. 
 - 페이지 제목의 약어 : DevCa Journal(Development Capability Journal) Django
 - 작성 툴 : Github Wiki(markdown)
 - 자료 참조법 : 최신 업데이트가 상단에 위치함, 주요 내용은 목차 참조 
___
# 부트스트랩     
- 주요 내용     
   - 설치, navbar, container, grid, spacing, 블로그 리스트 만들기     
   - card, catalog, pagination, footer, modal, icon(fontawesome)        
- [참조링크 부트스트랩 익히기](https://github.com/SKTSecDev/Django-Study/wiki/03-Bootstrap-%EC%9D%B5%ED%9E%88%EA%B8%B0)    
___
# 자바 스크립트 예시 
  - HTML 화면에서 특정 영역을 지정하고 계산기를 구현   
     - 특정 영역 지정 태그 : \<span\> 
     - 특정 엘리먼트ID의 값을 동적으로 변경 : document.getElementById("valueA").innerHTML = a;     
        ```html
        <label for="inputA">a</label>
        <input id="inputA" value=1 onkeyup="doSomething()"> 

        <label for="inputB">b</label>
        <input id="inputB" value=1 onkeyup="doSomething()"> 

        <p> 
            <span id="valueA"> 1</span> + <span id="valueB">2</span> = <span id="valueC">3</span>
        </p>
        ```
  - JS CODE 예시          
   
 ``` java script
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
# 브라우저 개발자 도구 활용을 통한 쉬운 JS 디버그 
  - F12버튼을 통해서 개발자 도구를 기동후에 작업하면 편리 

___
# 사용자 요구사항 변경에 능동적 대처, CSS
  - 사용자의 웹페이지 스타일에 대한 빈번한 요구에 쉽게 대응 가능   
  - HTML의 <head> 태그 내에 CSS파일을 링크 걸어서 사용(ㅇㅇㅇ.css파일은 별도 생성)    
  ```html
    <head>   
        <title> About me | 브로콜리 웹사이트</title>           
    <!-- <style>   
        nav {background-color: darkgreen; font-size: 150%; text-align: center;}      
        nav a {color: white;}      
    </style> -->   
    <link href="./site.css" rel="stylesheet" type="text/css">   
    </head> 
```        
  - CSS파일 예제    
     ```html
      nav {background-color: darkgreen; font-size: 150%; text-align: center;}
      nav a {color: yellow;}
     ```
___

# 개발 : 프론트엔드와 백엔드  
  - 프론트 엔드 : 사용자가 보게 되는 화면을 만드는 개발 영역 
     - 제작 도구 : HTML, CSS, JS 
  - 백엔드 : 기능적인 동작 처리를 만드는 개발 영역 

___
# 장고 개발자 로드맵
참조 : https://philosopher-chan.tistory.com/919   
 ![image](https://user-images.githubusercontent.com/61168313/123358009-9faa7280-d5a5-11eb-8c42-093223c833f2.png)

___
# 장고 튜토리얼 
 - https://docs.djangoproject.com/ko/3.2/intro/tutorial01/
   
### 개요    
 - 장고를 활용해서 설문조사(polls) 앱을 만드는 과정으로 구성
### 핵심 키워드 : 프로젝트, 앱, 뷰, DB테이블, 모델, 

   
1. 프로젝트 생성 : 장고 인스턴스를 구성하는 수많은 설정들을 생성    
            `$ django-admin startproject mysite`  // 여기서는 mysite 라는 프로젝트

2. 개발서버 바로 기동 
             `$ python manage.py runserver`   
               - 기동 결과 서버 주소 : http://127.0.0.1:8000/ㅡ
               - 다른 포트인 8080 포트로 기동 하려면 : `$ python manage.py runserver 8080`   
               - 특징 : 기동된 서버는 파이선 코드 변경을 자동으로 인식(예외 : 파일 추가 사항 등)   
3. 앱 만들기(여기서는 polls 앱)    
              `$ python manage.py startapp polls`
                 - polls 디렉토리가 생성 됩니다.    
                 - 앱 디렉토리 내의 주요 파일 : admin.py, apps.py, models.py, views.py, tests.py   
4. 뷰 작성 (polls/views.py)
           - 뷰는 http request를 받아서 http response로 응답합니다.    
5. 뷰 호출을 위해 뷰와 연관된 URL 작성 필요 : urls.py 
           - urlpatterns 내에 작성    
6. 데이터베이스 설치 
           - 장고는 기본적으로 SQLite를 사용하도록 구성됨(설치 없이 사용 가능)   
           - 실제 프로젝트에서는 PostgreSQL 등 확장성 있는 DB 사용 권장   
           - 다른 DB 사용 시 : DB바인딩 설치, DATABASES'default' 항목의 값 변경    
              - 변경 필요 항목 : ENGINE, NAME    
7. mysite/settings.py 
           - DB사용자 권한 : create database   
           - TIME_ZONE   
           - INSTALLED_APPS : 기본 제공    
                - 관리용 : django.contrib.admin    
                - 인증 : django.contrib.auth   
                - 컨텐츠 타입용 프레임워크 : django.contrib.contenttypes   
                - 세션 프레임워크: django.contrib.sessions   
                - 메시징 프레임워크: django.contrib.messages    
                - 정적파일 관리 프레임워크 : django.contrib.staticfiles   
8. 애플리케이션에 필요한 DB테이블 생성    
            `$ python manage.py migrate`    
             - migrate시 참조 : INSTALLED_APPS   
9. 모델 생성 : polls/models.py   
             - 모델의 정의 : 부가적인 메타데이터를 가진 DB의 구조(layout)   
             - 장고의 DRY원칙 : 데이터 모델을 한 곳에서 정의(반복 않기)   
             - polls/models.py 
                `class Question:`
                `class Choice: `      
10. 모델의 활성화 : makemigrations   
             - 모델 생성/변경을 장고에게 알림   
             - 앱을 위한 DB스키마 생성
             - 파이썬 DB접근 API를 생성 : Question/Choice 객체에 접근
             `$ python manage.py makemigrations polls`  
   
11. 테이블 생성 
             - 모델과 관련한 테이블 데이터베이스에 생성   
             `$ python manage.py migrate`
12. API 가지고 놀기    
             - 파이썬 쉘 진입 명령어 : ` $ python manage.py shell `
    >>> from polls.models import Choice, Question      
        # Import the model classes we just wrote.           
    >>> Question.objects.all()      
    <QuerySet []>    
     \# No questions are in the system yet.  
13. 관리자 생성 
              `$ python manage.py createsuperuser`
14. 관리 사이트에서 app 변경가능하도록 만들기    
    polls/admin.py     
        ` from django.contrib import admin`   
         `from .models import Question`   
         `admin.site.register(Question)`     
___
# 마크다운 유틸리티
- WYSIWYG 에디터 \: https://stackedit.io/app#
- 다이어그램 작성 에디터 \: [mermaid](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoic3RhdGVEaWFncmFtLXYyXG4gICAgWypdIC0tPiBTdGlsbFxuICAgIFN0aWxsIC0tPiBbKl1cbiAgICBTdGlsbCAtLT4gTW92aW5nXG4gICAgTW92aW5nIC0tPiBTdGlsbFxuICAgIE1vdmluZyAtLT4gQ3Jhc2hcbiAgICBDcmFzaCAtLT4gWypdXG4gICAgICAgICAgICAiLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjp0cnVlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6dHJ1ZX0)
___
# 장고로 웹애플리케이션 개발하기
  ## M(모델)    V(기능)    T(화면) 순서 + URL(접속URL)  
PyCharm을 활용하여 진행 
1. PyCharm에서 Project 생성 
2. 장고 설치 : 명령어 예시) `$ pip install "django~=3.0.0" `
3. 장고 프로젝트 생성  : 명령어 예시) `$ django-admin startproject web_study`
4. 설정하기(모델이 데이터 스키마와 일치하는 지 확인) `$ python manage.py makemigrations`    
5. DB 초기화 : 명령어 예시) `$ python manage.py migrate`
6. 관리자 계정 만들기 
7. 앱 만들기(서비스별로 생성(blog, cafe, mail 등))
8. 모델 설계(데이터)
9. 뷰 만들기(기능)
10. 템플릿 만들기(화면)
11. URL 만들기 : 대표적인 화면은 CRUD
<details markdown="1">
<summary>간단한 기동 과정</summary>
<!--summary 아래 빈칸 공백 두고 내용을 적는공간-->
  `D:\GitHub\DjangoStudy>python -m pip install --upgrade pip`
`Collecting pip`
  `Downloading https://files.pythonhosted.org/packages/cd/82/04e9aaf603fdbaecb4323b9e723f13c92c245f6ab2902195c53987848c78/pip-21.1.2-py3-none-any.whl (1.5MB)`
     `|████████████████████████████████| 1.6MB 1.1MB/s`
`Installing collected packages: pip`
  `Found existing installation: pip 19.2.3`
    `Uninstalling pip-19.2.3:`
      `Successfully uninstalled pip-19.2.3`
`Successfully installed pip-21.1.2`

`D:\GitHub\DjangoStudy>pip install virtualenv`
`Requirement already satisfied: virtualenv in c:\python37-64\lib\site-packages (20.4.7)`
`Requirement already satisfied: six<2,>=1.9.0 in c:\python37-64\lib\site-packages (from virtualenv) (1.16.0)`
`Requirement already satisfied: distlib<1,>=0.3.1 in c:\python37-64\lib\site-packages (from virtualenv) (0.3.2)`
`Requirement already satisfied: importlib-metadata>=0.12 in c:\python37-64\lib\site-packages (from virtualenv) (4.5.0)`
`Requirement already satisfied: filelock<4,>=3.0.0 in c:\python37-64\lib\site-packages (from virtualenv) (3.0.12)`
`Requirement already satisfied: appdirs<2,>=1.4.3 in c:\python37-64\lib\site-packages (from virtualenv) (1.4.4)`
`Requirement already satisfied: zipp>=0.5 in c:\python37-64\lib\site-packages (from importlib-metadata>=0.12->virtualenv) (3.4.1)`
`Requirement already satisfied: typing-extensions>=3.6.4 in c:\python37-64\lib\site-packages (from importlib-metadata>=0.12->virtualenv) (3.10.0.0)`

`D:\GitHub\DjangoStudy>cd board`

`D:\GitHub\DjangoStudy\board>cd Scripts`

`D:\GitHub\DjangoStudy\board\Scripts>activate`

`(board) D:\GitHub\DjangoStudy\board\Scripts>`


`(board) D:\GitHub\DjangoStudy\board\Scripts>pip list`
`Package    Version`
`---------- -------`
`pip        21.1.2`
`setuptools 57.0.0`
`wheel      0.36.2`

`(board) D:\GitHub\DjangoStudy\board\Scripts>pip install "django~=3.0.0"`
`Collecting django~=3.0.0`
  `Using cached Django-3.0.14-py3-none-any.whl (7.5 MB)`
`Collecting pytz`
  `Using cached pytz-2021.1-py2.py3-none-any.whl (510 kB)`
`Collecting asgiref~=3.2`
  `Using cached asgiref-3.3.4-py3-none-any.whl (22 kB)`
`Collecting sqlparse>=0.2.2`
  `Using cached sqlparse-0.4.1-py3-none-any.whl (42 kB)`
`Collecting typing-extensions`
  `Using cached typing_extensions-3.10.0.0-py3-none-any.whl (26 kB)`
`Installing collected packages: typing-extensions, sqlparse, pytz, asgiref, django`
`Successfully installed asgiref-3.3.4 django-3.0.14 pytz-2021.1 sqlparse-0.4.1 typing-extensions-3.10.0.0`


`(board) D:\GitHub\DjangoStudy\board>django-admin startproject web_study`

`D:\GitHub\DjangoStudy\board\web_study\web_study 디렉터리`

`2021-06-17  오후 07:27    <DIR>          .`
`2021-06-17  오후 07:27    <DIR>          ..`
`2021-06-17  오후 07:27                 0 __init__.py`
`2021-06-17  오후 07:27               411 asgi.py`
`2021-06-17  오후 07:27             3,218 settings.py`
`2021-06-17  오후 07:27               772 urls.py`
`2021-06-17  오후 07:27               411 wsgi.py`
               `5개 파일               4,812 바이트`
               `2개 디렉터리  89,704,103,936 바이트 남음`
			   
			   
`(board) D:\GitHub\DjangoStudy\board\web_study>python manage.py migrate`
`Operations to perform:`
  `Apply all migrations: admin, auth, contenttypes, sessions`
`Running migrations:`
  `Applying contenttypes.0001_initial... OK`
  `Applying auth.0001_initial... OK`
  `Applying admin.0001_initial... OK`
  `Applying admin.0002_logentry_remove_auto_add... OK`
  `Applying admin.0003_logentry_add_action_flag_choices... OK`
  `Applying contenttypes.0002_remove_content_type_name... OK`
  `Applying auth.0002_alter_permission_name_max_length... OK`
  `Applying auth.0003_alter_user_email_max_length... OK`
  `Applying auth.0004_alter_user_username_opts... OK`
  `Applying auth.0005_alter_user_last_login_null... OK`
  `Applying auth.0006_require_contenttypes_0002... OK`
  `Applying auth.0007_alter_validators_add_error_messages... OK`
  `Applying auth.0008_alter_user_username_max_length... OK`
  `Applying auth.0009_alter_user_last_name_max_length... OK`
  `Applying auth.0010_alter_group_name_max_length... OK`
  `Applying auth.0011_update_proxy_permissions... OK`
  `Applying sessions.0001_initial... OK`

`(board) D:\GitHub\DjangoStudy\board\web_study>python manage.py runserver`
`Watching for file changes with StatReloader`
`Performing system checks...`

`System check identified no issues (0 silenced).`
`June 17, 2021 - 19:32:21`
`Django version 3.0.14, using settings 'web_study.settings'`
`Starting development server at http://127.0.0.1:8000/`
`Quit the server with CTRL-BREAK.`
   


</details>


___
# MVC 디자인패턴과 장고의 MVT패턴
  |디자인패턴| MVC 패턴   | MVT 패턴|
  |:----------------:|:-------------------:|:-------------------:|
  |M         | Model     | Model   |
  |V         | View      | Template|
  |C         | Controller| **View**|

# 장고 개요
 - 정의    
   \- 파이썬으로 웹애플리케이션 개발에 필요한 라이브러리와 클래스를 포함하여 제공하는 오픈소스 웹 프레임워크 
 - 특징  
   |특징             | 설명     |
   |:----------------|:-------------------|
   | **MVT** 패턴 | Model(데이터), View(처리, 전달), Template(UI)|   
   |강력한 ORM 기능 |객체와 관계형DB를 매핑(개발자가 SQL작성 없이 파이썬 코드로 DB조작 가능)|
   |자체 템플릿 제공|동적인 페이지 구현에 도움 |
   |자동 반영       |서버 재기동 빈도 감소 |  
   
 - 장점
   |장점             | 설명     |
   |:----------------|:-------------------| 
   |진입성| 파이썬 기반으로 진입장벽 낮음     |
   |비용효과성| 생산성이 높아 개발 비용이 낮음     |
   |디자인성|URL디자인 편리,함수-URL의 1:1 매칭 기능(DB테이블과 클래스를 1:1매핑), 정규표현식 사용 가능     |
   |융합성|파이썬 기반의 머신러닝, 데이터 분석 라이브러리와 융합하여 사용하기 편리   |
   |안정성|출시된 지 오래이고, 인스타그램과 같은 성공 도입 사례로 안정성과 기능이 충분히 검증|   
 - 대표 사이트 : 인스타그램, 핀터레스트 

