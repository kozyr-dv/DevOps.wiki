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
touch file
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
README.md
file

$ git ls-files -s
100644 c21da6c4d299c40c8d22b58e4937088390a58b10 0       README.md
100644 83baae61804e65cc73a7201a7252750c76066a30 0       file

$ git fsck
Checking object directories: 100% (256/256), done.
dangling blob 8ab686eafeb1f44702738c8b0f24f2567c36da6d
dangling blob 1f7a7a472abf3dd9643fd615f6da379c4acb3e3a
```
Як бачимо команда перевірки статусу файлів в системі вже повернула два файли, котрі не були додані до індексу.

7. І на решті команда видалення файлу з індексу 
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
Що цікаво команда не повертає файл в попередній статус, він позначається літерою `A`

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
# Команда надана автором в мене не спрацювала, роблю коміт наступним чином:
$ git commit -m "commit init" $t1


```