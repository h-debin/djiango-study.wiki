Welcome to the djiango-study wiki!
####1.搭建环境
```
安装bpython
sudo apt-get install bpython
安装django
sudo apt-get install python-django -y
```
####2.创建项目
```
django-admin startproject mysite
python manage.py startapp learn # learn 是一个app的名称
修改 mysite/mysite/settings.py
INSTALLED_APPS = (
     ......
    'learn',
)
修改learn/views.py
url(r'^$', 'learn.views.index', name='home'),# Notice this line
```