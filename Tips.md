### Django使用方法

1. 使用前确保能正确连接本机数据库 (在mysite/settings.py设置DATABASES字典，将NAME、USER、PASSWORD字段设为本机数据库对应值)

2. 在manage.py根目录下执行python manage.py runserver 0.0.0.0:8000，以启动服务框架

3. 浏览器中输入127.0.0.1:8000/...  (←具体URL)  即可访问对应页面

4. fdu_card_app/views.py  存放该应用所有有关视图的函数，处理GET和POST请求

5. fdu_card_app/methods.py  存放可供views.py调用的函数

6. mysite/urls.py中的urlpatterns列表规定了访问不同url调用的函数(这里views.xx既是fdu_card_app/views.py中的函数)

