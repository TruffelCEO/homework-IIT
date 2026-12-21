# Практическая работа 7
## Системы контроля версий. Git и GitHub

### Ход работы
4. Создана ветка отчета report.
5. В ветке report добавлены описания шагов.

# Практическая работа №7
## Системы контроля версий. Git и GitHub

### Цель
Изучить систему контроля версий Git, создать локальный репозиторий, освоить ветвление и публикацию проектов на GitHub.

### Ход работы

1. Установка Git. Проверка: git --version → git version 2.56.1.windows.2.
2. Создан локальный репозиторий: git init.
3. Создан файл report.md, выполнен первый коммит.
4. Создана ветка report: git checkout -b report. В ней добавлены описания шагов и выполнен коммит.
5. Ветка report слита в master: git checkout master → git merge report.
6. Создан репозиторий homework-IIT на GitHub (Public).
7. Локальный репозиторий привязан к GitHub и запушен:
   - git remote add origin https://github.com/TruffelCEO/homework-IIT.git
   - git push -u origin master
8. (Опционально) Статический сайт размещён на GitHub Pages.

### Вывод
Изучены основные команды Git: init, add, commit, branch, checkout, merge, remote, push. Освоена работа с GitHub.
