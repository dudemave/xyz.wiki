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

Migration
* without models
* with models
  * makemigration
  * migrate


Models:
* Question-model
* Choise-model
  * Charfield
  * DateTimeField
  * Integerfield
* ```__str__``` - to tell which quesiton
* ```recent()```  - just to show how to assign functions to the model



Queries and value settings:

* Question.objects.all() -> QuerySet
  * .
* Question.objects.get(pk=1)    -> Object
* Question.objects.filter(id=1) -> QuerySet
* Question.objects.filter(pk=1) -> QuerySet
  * .
* Question.objects.get(pub_date__year=current_year) -> Object - raises error if not unique 
* Question.objects.filter(question_text__startswith='What')
  * .
* p.question_text = "something" -> change attribute, save need
* q.was_published_recently()  -> run method 
  * .
* q.choice_set.all()
* q.choice_set.count()
* Choice.objects.filter(question__pub_date__year=current_year)
  * .
* q.choice_set.create(choice_text='Not much', votes=0)
  * .
* q.save()
* q.delete()



tutorial steps
--------------

1. creating the models in models.py
1. acctivating poll app in somesite/settings.py
1. makemigrations & migrate
1. filling data via shell
   1. ```Question.objects.all()```
   1. create a Question object manually:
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
1. *adding was_published_recently* 
1. ToDo: *make more queries in the shell* 

```
Question.objects.all()
Question.objects.filter(id=1)
Question.objects.filter(pk=1) # the same
Question.objects.filter(question_text__startswith='What')

Question.objects.get(pub_date__year=current_year)
Question.objects.get(pub_date__year__gt=current_year)

Question.objects.get(pk=1)
q.was_published_recently()

q.choice_set.all()
q.choice_set.create(choice_text='Not much', votes=0)
q.choice_set.create(choice_text='The sky', votes=0)
c = q.choice_set.create(choice_text='Just hacking again', votes=0)
c.question
q.choice_set.all()
q.choice_set.count()
Choice.objects.filter(question__pub_date__year=current_year)
c = q.choice_set.filter(choice_text__startswith='Just hacking')
c.delete()
```

Possible Improvements:
* rename: Choice -> Answers
* rename: question_text -> q_text
* rename: choise_text|anser_text -> a_text
* Question text: "Do you like to eat fish"
* Answer text: "yes"|"no"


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

