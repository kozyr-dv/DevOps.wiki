## GIT: контроль змін
Система контролю версій GIT -  це `розподілена` система керування версіями, яка дозволяє кільком розробникам працювати над одним проєктом одночасно. Була розроблена Лінусом Торвальдсом у 2005 році.

Після встановлення Git SCM (Source code manager) тоб-то локального термінального клієнта GITa існують два обов'язкові кроки його налаштування:    
```bash
git config --global user.name "Vitalii Umanets"
git config --global user.email "vit@i.ua"
```
В уже налаштованому гіті перевірити значення ключа можна командами
```bash
git config --global user.email 
git config --global -l
```
Файл конфігурації буде зберігатись в вашій домашній директорії, тому за потреби щось змінити можемо це зробити прямим редагуванням цього файлу.
Тека гіта на локальному сховищі має наступну структуру:  
![git_str](.img/git_str.png)  
Щоб редагувати файли конфігурації гід відразу в VSCode потрібно в налаштуваннях `Ctr + Shift + P` прибрати виключення для відображення файлів git, ось так:
![git_unhide](.img/git_unhide.png)
- Гіт надає запуску скриптів при виконанні певних подій, такі дії називається Хуками. 
Приклади вже робочих скриптів знаходяться в теці `.git/hooks`  Якщо потрібно буде скористатись одним з таких скрипів, то достатньо буде його перейменувати, прибравши суфікс `sample`  
Git - це контентно-адресована система: сховище - ключ - значення

![git](.img/git.png)

Три основні складові:
- Сам об'єкт коміта, або blob  (binary Large Object), 
- дерево, 
- сам commit

## Практичне завдання до лекції  

```bash
mkdir new-project  
cd new-project  
git init  
cat "init" > README.md  
git add README.md  
git commit -m "init"
# наступна команда використовується для перейменування поточної гілки в Git.
git branch -M main 
# Створюємо нову гілку та переходимо до неї:
git checkout -b development
nano README.md
git add .
git commit -m "Add instruction to README.md"
# Повертаємось на основну гілку 
git checkout main
# Об'єднуємо зміни з гілки "development" у гілку "main" в репозиторії Git
git merge development
# Підключаємо віддалений репозиторій: 
git remote add origin https://github.com/vit-um/new-project.git
# Заливаємо в нього дані
git push
```

## Git зсередини

1. Команда hash-object
Ця команда створює новий blob об'єкт з вмістом "Hello, World!" та повертає його хеш-ідентифікатор  
```bash
 echo "Hello, World!" | git hash-object -w --stdin 
 8ab686eafeb1f44702738c8b0f24f2567c36da6d
```
[Алгоритм хешування](https://emn178.github.io/online-tools/sha1.html) генерує 160 бітове значення, або дайжест повідомлення, яке зазвичай відображається як шістнадцяткове число в 40 символів.

Опція -w каже команді не просто повернути хеш, але й зробити запис в базі гіт. Відкриємо каталог object та знайдемо об'єкт що ми щойно створили:  
![hex-obj](.img/hex-obj.png)  
Перші два символи хешу означають каталог де буде зберігатись об'єкт, а решта 38 його ім'я.

2. Існує зворотня команда `git cat-file`, що поверне контент збереженого в базі об'єкту:  
```bash
git cat-file -p 8ab686eafeb1f44702738c8b0f24f2567c36da6d
Hello, World!

# Збережемо значення хеш створеного об'єкту в змінну `h0`

h0=8ab686eafeb1f44702738c8b0f24f2567c36da6d

echo $h0
8ab686eafeb1f44702738c8b0f24f2567c36da6d
```

Так само ми можемо створити файл та внести його до бази даних гіт:
```bash
touch file
echo "version 1" > file

git hash-object -w file
83baae61804e65cc73a7201a7252750c76066a30

git cat-file -p 83baae61804e65cc73a7201a7252750c76066a30
version 1

h1=83baae61804e65cc73a7201a7252750c76066a30
```

А тепер змінимо вміст файлу та збережемо відразу в змінну `h2` значення хешу: 
```bash
echo "version 2" > file

h2=$(git hash-object -w file)

echo $h2
1f7a7a472abf3dd9643fd615f6da379c4acb3e3a
```
Тепер обидві версії файлів знаходяться в нашій базі і ми можемо звертатись до кожного з них окремо. 

3. Перевірка статусу файлів в системі. Команда `git fsck`  
```bash
$ git fsck
Checking object directories: 100% (256/256), done.
dangling blob 83baae61804e65cc73a7201a7252750c76066a30
dangling blob 8ab686eafeb1f44702738c8b0f24f2567c36da6d
dangling blob 1f7a7a472abf3dd9643fd615f6da379c4acb3e3a

$ git cat-file -p $h0
Hello, World!

$ git cat-file -p $h1
version 1
$ git cat-file -p $h2
version 2

$ git status
On branch main
Your branch is up to date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        file
nothing added to commit but untracked files present (use "git add" to track)

```
От же ми бачимо 3 блоби, тоб-то три великих бінарні об'єкти, а назву файлу взагалі втратили. Для зберігання імен файлів в гіт існують *дерева*, вони зберігають як імена так і групи файлів. За командою `git status` система знаходить файл та визначає його як той, що не відслідковується. Символ `U` 

4. Щоб почати відслідковувати файл його потрібно додати до індексу наступною командою:  
```bash
git update-index --add --cacheinfo 100644 $h1 file

# 100644 - режим дозволу
# $h1 - об'єкт 
# file - назва файлу 

# наступна команда додасть всі зміни щи ми робили у файлі до індексу: 
git update-index --add file


```
Індекс Git - це структура даних, що містить інформацію про файли в робочій директорії та їх стан
Зверніть увагу як змінився статус файлу, символ `M` - модифікований 

5. Команда для відслідковування змін `git diff`:  

```bash
$ git diff
diff --git a/file b/file
index 83baae6..1f7a7a4 100644
--- a/file
+++ b/file
@@ -1 +1 @@
-version 1
+version 2
```

6. Переглянемо список файлів, що знаходяться в індексі командою `ls-files`  

```bash
$ git ls-files
file

$ git ls-files -s
100644 83baae61804e65cc73a7201a7252750c76066a30 0       file

$ git cat-file -p 83baae61804e65cc73a7201a7252750c76066a30
version 1

$ git fsck
Checking object directories: 100% (256/256), done.
dangling blob 8ab686eafeb1f44702738c8b0f24f2567c36da6d
dangling blob 1f7a7a472abf3dd9643fd615f6da379c4acb3e3a
```
Як бачимо команда перевірки статусу файлів в системі вже повернула два файли, котрі не були додані до індексу.

7. Команда видалення файлу з індексу (пропускаємо цей крок для досягнення мети послідовності інших команд)
```bash
$ git update-index --remove file
$ git fsck
Checking object directories: 100% (256/256), done.
dangling blob 83baae61804e65cc73a7201a7252750c76066a30
dangling blob 8ab686eafeb1f44702738c8b0f24f2567c36da6d

$ git status
On branch main
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   file
```
Що цікаво команда не повертає файл в попередній статус, він позначається літерою `A`, тоб-то added (додано до індексу)

8. Команда `write-tree` створює новий об'єкт зі списком файлів та директорій що знаходяться в індексі гіт та повертає його хеш ідентифікатор:  
```bash
$ git write-tree
9ed102af7f5da20bd741ade156b15d4f3d958ea9

$ git cat-file -p 9ed102af7f5da20bd741ade156b15d4f3d958ea9
100644 blob 83baae61804e65cc73a7201a7252750c76066a30    file

$ git cat-file -p 83baae61804e65cc73a7201a7252750c76066a30
version 1

$ git cat-file -t 9ed102af7f5da20bd741ade156b15d4f3d958ea9
tree

$ t1=9ed102af7f5da20bd741ade156b15d4f3d958ea9

# додамо всі зміни до індексу
$ git update-index --add file
# збережемо хеш нового дерева
$ t2=$(git write-tree)
$ git status
On branch main
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   file
$ git cat-file -p $t2
100644 blob 1f7a7a472abf3dd9643fd615f6da379c4acb3e3a    file

$ git cat-file -p 1f7a7a472abf3dd9643fd615f6da379c4acb3e3a
version 2

$ mkdir dir
$ cd dir
$ touch file &&  echo "version 3" > file
$ cd ..
$ h3=$(git hash-object -w dir/file)
# додамо до індексу створений файл та теку
$ git update-index --add dir/file
$ git status
On branch main
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   dir/file
        new file:   file

# створимо третє дерево з вмістом цього індексу
$ t3=$(git write-tree)
$ echo $t3
89e3af87d252bc035416091fdebca3d885752bec
```
Дерева дуже схожі на спрощену файлову систему UNIX. Дерево зберігає структуру файлів та вирішує проблему з їх іменами.

9. Скористаємось командою `git show` аналогом команди `git cat-file`  
```bash
$ git show $t3
tree 89e3af87d252bc035416091fdebca3d885752bec

dir/
file
```
10. Зберігаємо зміни командою `commit`:  
```bash
$ echo -n 'init commit'|git commit-tree $t1
c52754ee946a625d7f14d0d702db1ca299c717ef
# Поглянемо як виглядає щойно створений об'єкт коміту
$ git show c52754ee946a625d7f14d0d702db1ca299c717ef
commit c52754ee946a625d7f14d0d702db1ca299c717ef
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:36:24 2023 +0200

    init commit

diff --git a/file b/file
new file mode 100644
index 0000000..83baae6
--- /dev/null
+++ b/file
@@ -0,0 +1 @@
+version 1
# Збережемо хеш коміту в змінній c1
$ c1=c52754ee946a625d7f14d0d702db1ca299c717ef
# Зробимо наступні в змінні наступні коміти, зміни файлу та додавання директорії послідовно  
c2=$(echo -n 'update file to v2'|git commit-tree $t2 -p $c1)
c3=$(echo -n 'add file and dir'|git commit-tree $t3 -p $c2)
 
```
11. От же на попередньому кроці ми зв'язали послідовно всі коміти та отримали історію комітів, яка доступна для перегляду командою `git log`  
```bash
$ echo $c3
75eac3b85d65319af02f595a5c3ce1bc23149b49
$ echo $c2
30e1dcc0fc7312160648bd66416ddf9c30876360
$ echo $c1
c52754ee946a625d7f14d0d702db1ca299c717ef

$ git log --stat $c3
commit 75eac3b85d65319af02f595a5c3ce1bc23149b49
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:55:42 2023 +0200

    add file and dir

 dir/file | 1 +
 1 file changed, 1 insertion(+)

commit 30e1dcc0fc7312160648bd66416ddf9c30876360
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:54:54 2023 +0200

    update file to v2

 file | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

commit c52754ee946a625d7f14d0d702db1ca299c717ef
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:36:24 2023 +0200

    init commit

 file | 1 +
 1 file changed, 1 insertion(+)

```

12. Розгалуження та теги
- Додамо значення першого коміту до файлу `.git/refs/heads/main`, або створимо першу й основну гілку розгалуження git, яка вказує на дерево першого коміту    

```bash
$ echo $c1 > .git/refs/heads/main
$ git show c52754ee946a625d7f14d0d702db1ca299c717ef
commit c52754ee946a625d7f14d0d702db1ca299c717ef (HEAD -> main)
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:36:24 2023 +0200

    init commit

diff --git a/file b/file
new file mode 100644
index 0000000..83baae6
--- /dev/null
+++ b/file
@@ -0,0 +1 @@
+version 1
```
13. Звісно редагувати та додавати файли не потрібно, для цього є системна команда додавання коміту в гілку. Додамо послідовно історію комітів та подивимось як міняється вивід логів:  
```bash
$ git update-ref refs/heads/main $c1
$ git log
$ git update-ref refs/heads/main $c2
$ git log
$ git update-ref refs/heads/main $c3
$ git log
# Додамо розгалуження на інші гілки
$ echo $c2 > .git/refs/heads/fix
$ echo $c3 > .git/refs/heads/feature
# Зробимо тег для першого коміта
$ git update-ref refs/tags/v1.0.0 $c1
$ git show c52754ee946a625d7f14d0d702db1ca299c717ef
commit c52754ee946a625d7f14d0d702db1ca299c717ef (tag: v1.0.0)
Author: Vitalii <vit@i.ua>
Date:   Fri Nov 10 22:36:24 2023 +0200
# Альтернативною командою для створення тегів 
$ git tag v2.0.0 $c2
# До тегу можна додавати анотацію для детального пояснення його призначення. 
$ git tag v3.0.0 -m "add dir and file" $c3 
# Попрацюємо з гілками:
$ git switch 'feature'
$ git commit -am 'update version to 3'
$ git switch 'main'
$ git merge 'feature'


```
Візуально в VSCode історію комітів можна відслідковувати за допомогою додатка `git-graph` 
Тегі використовуються для знімків поточного стану системи для історії. 

### Контрольні запитання:
- У чому різниця між `Git pull` і `Git fetch`?  
Оби дві команди використовуються для оновлення локальної копії репозиторію з віддаленого репозиторію.   
`git pull:`   
Використовується для отримання змін з віддаленого репозиторію та об'єднання їх з поточним робочим каталогом.
Автоматично виконує команду `git fetch`, а потім об'єднує зміни з поточним гілковим станом (`git merge` або `git rebase`, в залежності від конфігурації).  
`git fetch:`  
Отримує дані з віддаленого репозиторію, але не зливає їх із поточним робочим каталогом або гілкою.
Завантажені зміни можна переглянути, а потім вручну вирішити, як їх об'єднати.  
- Що таке `Git submodule`?   
Git Submodule дозволяє включати та управляти іншими репозиторіями в структурі вашого основного проекту, що може бути корисним, наприклад, коли вам потрібно використовувати зовнішню бібліотеку чи компонент.
- Для чого потрібен `Git cherry-pick`?  
`git cherry-pick` - це команда в Git, яка дозволяє застосовувати коміти з одного гілкового стовпчика до іншого. В основному, ця команда використовується для витягування конкретних комітів із однієї гілки та застосування їх до іншої гілки. Це може бути корисно в різних сценаріях розробки.  
- Що таке `Git stash`?  
`git stash` - команда дозволяє тимчасово приховати зміни в робочому каталозі, щоб ви могли переключитися на іншу гілку або виконати інші операції без необхідності фіксації змін.  
- У чому різниця між `Git reset` і `Git revert`?  
`git reset` використовується для скасування комітів і перенесення гілки на певний коміт або на коміт перед ним. При цьому вся історія комітів після вказаного коміту буде втрачена.  
`git revert` використовується для створення нового коміту, який відміняє ефекти попередніх комітів. Замість того, щоб видалити коміти з історії, вона створює новий коміт, який вносить зміни, які скасовують зміни в попередніх комітах.  
- Для чого використовується `Git reflog`?  
Використовується для перегляду історії руху по гілках та посиланнях (refs) у вашому репозиторії. Назва "reflog" є скороченням від "reference log" або "ref log".  
- У чому різниця між Git merge та Git rebase?  
Різниця між ними полягає в тому, як вони модифікують історію комітів. git merge створює додатковий коміт злиття, в той час як git rebase переносить існуючі коміти на новий кріплений гілковий стовпчик. Git merge об'єднує зміни з однієї гілки в іншу, в той час як Git rebase переписує історію комітів Git, щоб застосувати зміни до іншої бази    

### Завдання на увагу до деталей:  

```bash
$ mkdir new && cd new
$ git init
Initialized empty Git repository in /home/vit/new/.git/
$ touch challenge.txt
$ echo "This is my Git challenge file" > challenge.txt
$ git hash-object -w challenge.txt > hash.txt
$ git cat-file -p $(cat hash.txt) >> hash.txt
$ git update-index --add challenge.txt
$ git ls-files -s >> hash.txt
$ cat hash.txt
```

## Git для DevOps
● git init - ініціалізує Git-репозиторій в каталозі проекту.  
● git add - додає змінені або нові файли до Git-індексу.  
● git commit - зберігає зміни в репозиторії з коментарем, що пояснює зміни.  
● git push - завантажує локальні зміни до віддаленого репозиторію.  
● git pull - отримує зміни з віддаленого репозиторію та зливає їх з локальними змінами.  
● git branch - показує список гілок репозиторію та дозволяє створювати нові гілки.  
● git merge - зливає зміни з однієї гілки в іншу.  
● git checkout - переключається між гілками або комітами.  
● git clone - копіює віддалений репозиторій на локальний комп'ютер.  
● git stash - зберігає незакомічені зміни на час виконання інших операцій.  

## GitHub: репозиторії
Існує два варіанти початку роботи з репозиторієм:
- `git init` на локальному комп'ютері
- через інтерфейс `GitHub` і це вже буде віддалений репозиторій, який можна буде клонувати на локальній комп'ютер
