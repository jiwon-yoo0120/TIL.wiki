솔직히 뭐만하면 manage.py blah blah하는데 manage.py가 정확히 무슨 일을 하는 파일인지 잘 모르겠다.. 구글링을 더 해보도록 하자

* django-admin startproject 프로젝트명: 새로운 프로젝트 생성 (나의 경우 config가 되겠지)
* python manage.py startapp 앱이름(mysite) : 새로운 장고앱 생성 (프로젝트 안에 존재하는 앱!)
* python manage.py runserver : 개발 서버 실행
* python manage.py makemigrations : migration 파일 생성(실제 db 아직 아님)
* python manage.py migrate : 까지 해줘야 migration 적용