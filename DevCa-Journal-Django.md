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
# 마크다운 유틸리티
- WYSIWIG 에디터 \: https://stackedit.io/app#
- 다이어그램 작성 에디터 \: [mermaid](https://mermaid-js.github.io/mermaid-live-editor/edit/#eyJjb2RlIjoic3RhdGVEaWFncmFtLXYyXG4gICAgWypdIC0tPiBTdGlsbFxuICAgIFN0aWxsIC0tPiBbKl1cbiAgICBTdGlsbCAtLT4gTW92aW5nXG4gICAgTW92aW5nIC0tPiBTdGlsbFxuICAgIE1vdmluZyAtLT4gQ3Jhc2hcbiAgICBDcmFzaCAtLT4gWypdXG4gICAgICAgICAgICAiLCJtZXJtYWlkIjoie1xuICBcInRoZW1lXCI6IFwiZGVmYXVsdFwiXG59IiwidXBkYXRlRWRpdG9yIjp0cnVlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6dHJ1ZX0)
___
# 장고로 웹애플리케이션 개발하기
- M    V    T 순서 + URL(접속URL)  
PyCharm을 활용하여 진행 
1. PyCharm에서 Project 생성 
2. 장고 설치 
3. 장고 프로젝트 생성
4. 설정하기 
5. DB 초기화 
6. 관리자 계정 만들기 
7. 앱 만들기 
8. 모델 설계
9. 뷰 만들기 
10. 템플릿 만들기 
11. URL 만들기 : 대표적인 화면은 CRUD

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
   |디자인성|URL디자인 편리,함수-URL의 1:1 매칭 기능과 정규표현식 사용 가능     |
   |융합성|파이썬 기반의 머신러닝, 데이터 분석 라이브러리와 융합하여 사용하기 편리   |
   |안정성|출시된 지 오래이고, 인스타그램과 같은 성공 도입 사례로 안정성과 기능이 충분히 검증|   
 - 대표 사이트 : 인스타그램, 핀터레스트 

