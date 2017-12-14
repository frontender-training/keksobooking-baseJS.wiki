Прежде чем приступать к заданию, не забудьте обновить ветку master

1. В вашей локальной копии переключитесь в ветку master <br>
`git checkout master`
2. Заберите изменения из репозитория<br>
`git pull frontender master`
3. Отправьте изменения ветки master в ваш форк на Гитхабе (или origin)<br>
`git push origin master`
4. Когда вы обновили master, создайте ветку для выполнения задания<br>
 `git checkout -b module3-task1`

 ***

`git remote add frontender git@github.com:frontender-training/code-and-magick.git`

**Подготовка**

В форке учебного проекта создайте ветку `module3-task1` и в этой ветке выполните следующие шаги:

Создайте файл `js/map.js` в вашем учебном проекте. Это файл, в котором вы будете вести работу с похожими объявлениями на карте.

В файле `index.html` подключите ваш файл при помощи тега `script`.