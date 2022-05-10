Цілі
Навчитися створювати git репозиторій з нуля.
01Створіть сторінку «Hello, World»
Почніть роботу в порожньому робочому каталозі (наприклад, Work, якщо ви завантажили архів з попереднього кроку) зі створення порожнього каталогу з ім'ям «hello», потім перейдіть до нього і створіть в ньому файл з ім'ям hello.html з наступним змістом.

ВИКОНАЙТЕ:
mkdir hello
cd hello
touch hello.html
ФАЙЛ: HELLO.HTML
Hello, World

02Створіть репозиторій
Зараз у вас є каталог з одним файлом. Щоб створити git репозиторій з цього каталогу, виконайте команду git init.

ВИКОНАЙТЕ:
git init
РЕЗУЛЬТАТ:
$ git init
Initialized empty Git repository in /Users/alex/Documents/Presentations/githowto/auto/hello/.git/


03Додайте сторінку у репозиторій
Зараз давайте додамо в репозитарій сторінку «Hello, World».

ВИКОНАЙТЕ:
git add hello.html
git commit -m "First Commit"
Ви побачите…

РЕЗУЛЬТАТ:
$ git add hello.html
$ git commit -m "First Commit"
[master (root-commit) 911e8c9] First Commit
 1 files changed, 1 insertions(+), 0 deletions(-)
 create mode 100644 hello.html


Цілі
Навчитися перевіряти стан репозиторію
01Перевірте стан репозиторію
Використовуйте команду git status, щоб дізнатися поточний стан репозиторію.

ВИКОНАЙТЕ:
git status
Ви побачите

РЕЗУЛЬТАТ:
$ git status
# On branch master
nothing to commit (working directory clean)
Команда перевірки стану повідомить, що комітити немає що. Це означає, що у репозиторію зберігається поточний стан робочого каталогу, та не існує жодних змін, очікуючих на запис.

Ми будемо використовувати команду git status, щоб продовжувати відстежувати стан репозиторію та робочого каталогу.