# Workflow

## Введение

Для удобной и продуктивной работы участников вводится Workflow - способ организации работы.

Он построен на системе *Issues*, *Projects* и *Pull Requests*, используемой GitHub.

**Issue** - задача, требующая решения. *Issues* доступны на вкладке "Issues" репозитория. *Issue* может быть **Open** или **Closed**. *Open* - задача требует решения, *Closed* - задача решена. Для Issue можно назначить *Assignee*.  
**Assignee** - участник, которому назначена данная задача. Он отвечает за ее выполнение, закрытие, ее статус на вкладке *Projects*. При решении *Issue* участник создает *Pull Request*, в котором добавлены коммиты, решающие задачу.

**Pull Request** - запрос на слияние изменений с веткой в репозитории. Так же как и *Issue* может быть *Open* и *Closed* в зависимости от того, были ли изменения merged. Для *Pull Request* также можно назначить *Assignee*.  
Для *Pull Request*, **Assignee** - участник, которому нужно проверить *Pull Request*. Если в качестве *Assignee* указан сам создатель *Pull Request* - значит *Pull Request* требует доработки автора, иначе *Pull Request* требует проверку другим участником.  
*Pull Request* не используется в качестве карточки на вкладке *Projects*.

**Projects** - доска, для организации работы участников.

Содержит списки, соответствующие этапу выполнения задач:
- **Backlog** - задачи требующие решения в ближайшее время.
- **TODO** - задачи, работа над которыми начнется сразу при наличии времени у участника.
- **In Progress** - задачи, работа над которыми ведется в настоящее время.
- **Code Review** - задачи, которые ожидают проверки *Pull Request* другим участником. В качестве *Assignee* указан участник, выполнявший задачу.

**Continuous Integration** сервер осуществляет запуск тестов и уведомляет о результате: были ли тесты пройдены успешно или нет. Тесты запускаются автоматически при добавлении новых коммитов или при создании *Pull Request*-а.

## Выбор задачи

Для просмотра списка своих задач нужно зайти на вкладку *Issues*, выбрать *Filter* > *Everything assigned to you*.

![view-tasks](https://cloud.githubusercontent.com/assets/14141957/21720943/e84bef98-d436-11e6-9098-e8cf2bccf186.jpg)

Среди них в первую очередь стоит уделить внимание *Pull Request*-ам.  
Если *Pull Request*-ов нет - можно выбрать любую задачу:

1. Открыть *Issue*  
   ![read-task](https://cloud.githubusercontent.com/assets/14141957/21720938/e835cdda-d436-11e6-8323-be117f1b5174.jpg)
2. Прочитать подробное описание задачи (при его наличии).
3. Перейти в *Projects* и переместить карточку в *In Progress*.  
   ![move-in-progress](https://cloud.githubusercontent.com/assets/14141957/21720932/e8184436-d436-11e6-9eab-8a6a87ee5c30.jpg)  
   Если карточка ранее не была создана, необходимо создать ее:  
   ![add-card-if-not-exist](https://cloud.githubusercontent.com/assets/14141957/21720942/e84ba466-d436-11e6-9599-3074f657b405.jpg)
   ![add-card](https://cloud.githubusercontent.com/assets/14141957/21720941/e84b28a6-d436-11e6-8acd-49ceb46d771c.jpg)
4. В git клиенте создать ветку с названием `issues/issue-НомерIssue`. Номер Issue можно узнать из карточки на вкладке *Projects* или из *Issue*: он указан после символа `#`.  
   ![create-branch](https://cloud.githubusercontent.com/assets/14141957/21720925/e7fd9d3e-d436-11e6-8d60-707c20d9ca4f.jpg)
5. Запушить изменения.  
   ![commit-changes](https://cloud.githubusercontent.com/assets/14141957/21720924/e7fa4b5c-d436-11e6-9a53-b92d0fe8f8ed.jpg)
   ![push](https://cloud.githubusercontent.com/assets/14141957/21720934/e82dc45a-d436-11e6-9d61-95996ec81c5f.jpg)
6. Создать *Pull Request*.  
   ![new-pr](https://cloud.githubusercontent.com/assets/14141957/21720933/e828cfe0-d436-11e6-9cf4-adf9cbfe194e.jpg)
   ![title-and-desc](https://cloud.githubusercontent.com/assets/14141957/21720940/e8473174-d436-11e6-9ec1-a2b0381dcb06.jpg)
7. Убедиться в том, что тесты на *Continuous Integration* сервере **пройдены без ошибок**.  
   ![tests-pass](https://cloud.githubusercontent.com/assets/14141957/21720939/e84254c4-d436-11e6-9411-325758a8e79d.jpg)
8. Переназначить *Pull Request* на другого участника.  
   ![assign-pr](https://cloud.githubusercontent.com/assets/14141957/21720945/e8603516-d436-11e6-92dd-851d5f84812a.jpg)
9. Переместить карточку на вкладке *Projects* в *Code Review*.  
   ![move-to-code-review](https://cloud.githubusercontent.com/assets/14141957/21720931/e8183c52-d436-11e6-9cb3-6e01e7ac37ed.jpg)

При наличии решенных *Issue* в *Code Review* - удалить их карточки.  
![remove-from-project](https://cloud.githubusercontent.com/assets/14141957/21720935/e830f652-d436-11e6-97ac-17e9c892d065.jpg)

При отсутствии задач можно зайти на вкладку *Projects*, выбрать задачу из списка *Backlog*, назначить ее на себя и перенести в *In Progress* или *TODO*.

## Создание Pull Request-ов

Порядок создания:

1. Нажать кнопку "New Pull Request" на вкладке *Code* или на вкладке *Pull Request*.
2. В качестве ветки *compare* выбрать свою ветку с изменениями.
3. Заполнить название в соответствии с *Issue*, **в описании указать ссылку** на закрытие *Issue*: `closes #НомерIssue`.
4. Выбрать *Assignee*: любого другого участника (не себя).  
Если необходимо доработать *Pull Request* - название начать с `[WIP] `, в качестве *Assignee* - указать себя. Такие *Pull Request*-ы не должны быть приняты до удаления метки `[WIP] `.
5. Нажать "Create Pull Request".

## Проведение Code Review

1. Выбрать *Pull Request* для review.  
   ![click-pr](https://cloud.githubusercontent.com/assets/14141957/21720947/e867b8b8-d436-11e6-982a-3bec925e65d9.jpg)
2. Проверить наличие ссылки `closes #НомерIssue`. Перейти к *Issue* и проверить требования к задаче. При отсутствии ссылки - вернуть *Pull Request* создателю, указав в *Review* требование добавить ссылку.  
   ![goto-issue](https://cloud.githubusercontent.com/assets/14141957/21720927/e80f3760-d436-11e6-9cd1-11ecc8a96902.jpg)
3. Перейти к вкладке *Files changed* и при необходимости прокомментировать изменения. При необходимости изменений после комментария нажать на кнопку *Start a review*, при простом комментарии - нажать на *Add single comment*.  
   ![comment-pr](https://cloud.githubusercontent.com/assets/14141957/21720921/e7f51254-d436-11e6-88b8-f7e189728a10.jpg)
4. После завершения review, нажать *Review changes*. Далее *Comment* - простое комментирование, не влияет на *Pull Request*; *Approve* - одобрение изменений, разрешает merge; *Request changes* - запрос изменений, запрещает merge.  
   ![approve-pr](https://cloud.githubusercontent.com/assets/14141957/21720944/e850dbc0-d436-11e6-962d-e202e6ff6b0c.jpg)
5. Если merge разрешен и тесты на *Continuous Integration* сервере **пройдены без ошибок** - нажать *Merge pull request*, *Confirm merge*, *Delete branch*.  
   ![merge-pr](https://cloud.githubusercontent.com/assets/14141957/21720930/e815abf4-d436-11e6-8626-d6e9d6fecaa6.jpg)
   ![confirm-merge-pr](https://cloud.githubusercontent.com/assets/14141957/21720923/e7fa2140-d436-11e6-9af8-48b53dd79a1c.jpg)
   ![delete-branch](https://cloud.githubusercontent.com/assets/14141957/21720926/e7fe766e-d436-11e6-9a45-36ec14d328cf.jpg)
6. Если merge запрещен - выбрать создателя в качестве *Assignee*.

## Исправление Pull Request-ов

Если *Pull Request* был возвращен или тесты на *Continuous Integration* сервере не пройдены - значит требуется доработка *Pull Request*-а.  
*На скриншоте показаны не прошедшие тесты.*  
![tests-failed](https://cloud.githubusercontent.com/assets/14141957/21720937/e831e544-d436-11e6-8046-c40359f7a018.jpg)

1. Прочитать комментарии к *Pull Request*-у
2. Допушить изменения в существующую ветку. Тесты на *Continuous Integration* сервере запускаются автоматически.  
   ![commit-fix-tests](https://cloud.githubusercontent.com/assets/14141957/21720922/e7f9a0c6-d436-11e6-8c6d-65914495d1d6.jpg)
   ![sync](https://cloud.githubusercontent.com/assets/14141957/21720936/e831e5f8-d436-11e6-8b24-33210c0fd2f4.jpg)
3. Убедиться в том, что тесты на *Continuous Integration* сервере **пройдены без ошибок**.  
   ![tests-pass](https://cloud.githubusercontent.com/assets/14141957/21720939/e84254c4-d436-11e6-9411-325758a8e79d.jpg)
4. Переназначить *Pull Request* на review.  
   ![assign-pr](https://cloud.githubusercontent.com/assets/14141957/21720945/e8603516-d436-11e6-92dd-851d5f84812a.jpg)