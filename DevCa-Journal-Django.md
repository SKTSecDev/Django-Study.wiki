Welcome to the Django-Study wiki!


# 목차 
[1. Django 개요](#장고-개요)  
[2. 장고로 웹애플리케이션 개발하기](#장고로-웹애플리케이션-개발하기)


___
# Journal 개요
 - 개발 역량 확보의 시행착오를 기록함으로써 참여자들에게 노하우 정보와 경험을 제공하고자 합니다. 
 - 페이지 제목의 약어 : DevCa Journal(Development Capability Journal) Django
 - 작성 툴 : Github Wiki(markdown)
 - 자료 참조법 : 최신 업데이트가 상단에 위치함, 주요 내용은 목차 참조 

___
# 장고 튜토리얼 
 - https://docs.djangoproject.com/ko/3.2/intro/tutorial01/
___
# 마크다운 유틸리티
- WYSIWYG 에디터 \: https://stackedit.io/app#
- 다이어그램 작성 에디터 \: [mermaid](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoic3RhdGVEaWFncmFtLXYyXG4gICAgWypdIC0tPiBTdGlsbFxuICAgIFN0aWxsIC0tPiBbKl1cbiAgICBTdGlsbCAtLT4gTW92aW5nXG4gICAgTW92aW5nIC0tPiBTdGlsbFxuICAgIE1vdmluZyAtLT4gQ3Jhc2hcbiAgICBDcmFzaCAtLT4gWypdXG4gICAgICAgICAgICAiLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjp0cnVlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6dHJ1ZX0)
___
# 장고로 웹애플리케이션 개발하기
- M(모델)    V(기능)    T(화면) 순서 + URL(접속URL)  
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

