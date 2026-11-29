# Задание 12. Получение изменений через git pull

**Цель:** выполнить `git pull origin main`, получить чужие изменения и разрешить конфликт.

## 1. Подготовка

Есть удалённый репозиторий с файлом `readme.txt` (текст «Привет»). Коллега изменил строку на «Привет от коллеги» и отправил на сервер. Я изменил ту же строку локально:

```bash
echo "Привет от меня" > readme.txt
git commit -am "Моё изменение"
```

## 2. Получаем изменения

```bash
git pull --no-rebase origin main
```

```text
Auto-merging readme.txt
CONFLICT (content): Merge conflict in readme.txt
Automatic merge failed; fix conflicts and then commit the result.
```

## 3. Смотрим конфликт

```bash
cat readme.txt
```

```text
<<<<<<< HEAD
Привет от меня
=======
Привет от коллеги
>>>>>>> 88b968aa013b6c99208849cda98b61a1470ff35d
```

## 4. Разрешаем конфликт

```bash
echo "Привет от меня и коллеги" > readme.txt
git add readme.txt
git commit -m "Разрешён конфликт"
git log --oneline --graph
```

```text
*   ce54f46 Разрешён конфликт
|\
| * 88b968a Изменение коллеги
* | 0ebb3cc Моё изменение
|/
* 9a58d79 Initial commit
```

## 5. Отправляем результат

```bash
git push origin main
git status
```

```text
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

## Вывод

`git pull` скачивает изменения с сервера и сливает их с локальной веткой. Если изменена одна и та же строка, возникает конфликт: нужно отредактировать файл, выполнить `git add` и `git commit`.
