tutorial app outline
--------------------
* questions (given questions text)
  -> multiple choise answers
  -> evaluation of votes per multiple choise answers



tutorial 1
----------

* creating a project and app
* details on path()
  * route, view, name


tutorial 2
----------

* migration without models
* migration with models
  * makemigration
  * migrate


Models:
* Question-model
* Choise-model
* Choise
* Charfield
* DateTimeField
* Integerfield
* ```__str__``` - to tell which quesiton
* recent  - just to show how to assign functions to the model



Queries and value settings:
* Question.objects.all()
* p.question_text = "something"
* q.save()
* q.delete()

* Question.objects.get(pk=1)    -> Object
* Question.objects.filter(id=1) -> QuerySet
* Question.objects.get(pub_date__year=current_year)


tutorial steps
--------------

1. creating the models in models.py
1. acctivating poll app in somesite/settings.py
1. makemigrations & migrate
1. filling data via shell
   1. ```Question.objects.all()```
   1. ```create a Question object manually```
      1. ```from django.utils import timezone```
      1. ```q = Question(question_text="What's new?", pub_date=timezone.now())```
   1. ```q.save()```
   1. ```q.id```
   1. ```q.question_text```
   1. ```q.pub_date```
   1. ```q.question_text = "What's up?"```
   1. ```q.save()```
   1. ```Question.objects.all()```

1. adding ```__str__``` function for models
1. open:
* adding was_published_recently
* make more queries in the shell


tutorial 3
----------

urls
<int:varibale name>


tutorial 2 - leftovers
----------------------

''different database''
''manage.py sqlmigrate''
''Django admin''



usefull things
--------------
* django-extensions - runscript

