# LAB — день 5

> Скопируйте этот файл в `LAB.md` в корне вашего репозитория `git-bootcamp-day-5` и заполните по ходу работы.

## Базовая задача — `01-history-detective`

### Часть 1 — pickaxe и blame

**Коммит с паролем БД (`wp_s3cr3t`):**

- Хеш: `ddaed7a`
- Что изменилось (1–2 предложения): `Добавлен деплой WordPress с конфигом wp-config.php. В открытом доступе оказался пароль от DB в 
vars/main.ym `

Используем git log -S для поиска коммита, в котором был добавлен пароль ('wp_s3cr3t') в vars/main.yml:

```bash
$ git log -S 'wp_s3cr3t' --oneline
ddaed7a feat(wordpress): add WordPress download and configuration

$ git show ddaed7a
commit ddaed7aff3e433beaa648b8544a0d9f7a15e287e
Author: Git Bootcamp Starter <bootcamp@example.com>
Date:   Thu May 28 08:49:38 2026 +0200

***
diff --git a/vars/main.yml b/vars/main.yml
index 9d8fcb3..96e92b8 100644
--- a/vars/main.yml
+++ b/vars/main.yml
@@ -6,3 +6,5 @@ wp_db_user: wp_user
 php_version: "8.2"
 nginx_client_max_body_size: "10m"
 nginx_keepalive_timeout: 30
+db_password: "wp_s3cr3t"
+wordpress_download_url: "https://wordpress.org/latest.tar.gz"
```


**Строка `client_max_body_size` (blame):**

- Автор из `git blame`: ` Git Bootcamp Starter <bootcamp@example.com>`
- Хеш коммита: `c93c5315`
- Кратко, что сделал этот коммит: `Жестко заданы параметры client_max_body_size(64m) и keepalive_timeout(65)`

```bash
grep -n "client_max_body_size" templates/nginx.conf.j2

$ git blame -L 5,8  templates/nginx.conf.j2
c93c5315 (Git Bootcamp Starter 2026-05-28 08:49:38 +0200 5)     client_max_body_size 64m;
```

```bash
$ git show c93c5315
commit c93c5315e5803ca6f36f6871b2efd6a1f7fffb55
Author: Git Bootcamp Starter <bootcamp@example.com>
Date:   Thu May 28 08:49:38 2026 +0200

    fix(nginx): update nginx template defaults and keepalive_timeout

diff --git a/templates/nginx.conf.j2 b/templates/nginx.conf.j2
index 7bed87f..5696679 100644
--- a/templates/nginx.conf.j2
+++ b/templates/nginx.conf.j2
@@ -2,8 +2,8 @@ server {
     listen 80;
     server_name {{ site_name }};
 
-    client_max_body_size {{ nginx_client_max_body_size }};
-    keepalive_timeout {{ nginx_keepalive_timeout }};
+    client_max_body_size 64m;
+    keepalive_timeout 65;
```

### Часть 2 — reset --hard и reflog

- Хеш HEAD **до** `reset --hard HEAD~2`: `8bf4ed7`
- Хеш из `reflog`, на который откатывались при восстановлении: `8bf4ed7`
- Полная команда восстановления: `git reset --hard 8bf4ed7`

```bash
Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --oneline
8bf4ed7 (HEAD -> main) feat(php-fpm): tune pm.max_children and request timeout
c93c531 fix(nginx): update nginx template defaults and keepalive_timeout
ddaed7a feat(wordpress): add WordPress download and configuration
3324c76 feat(nginx): add nginx and php-fpm installation and config
cc2454a feat(mysql): add MySQL installation and database setup
6163069 init: scaffold wordpress-deploy structure

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --oneline -1
8bf4ed7 (HEAD -> main) feat(php-fpm): tune pm.max_children and request timeout
```

```bash
Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git reset --hard HEAD@{2}
HEAD is now at 8bf4ed7 feat(php-fpm): tune pm.max_children and request timeout

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --oneline
8bf4ed7 (HEAD -> main) feat(php-fpm): tune pm.max_children and request timeout
c93c531 fix(nginx): update nginx template defaults and keepalive_timeout
ddaed7a feat(wordpress): add WordPress download and configuration
3324c76 feat(nginx): add nginx and php-fpm installation and config
cc2454a feat(mysql): add MySQL installation and database setup
6163069 init: scaffold wordpress-deploy structure

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git reset --hard HEAD~2
HEAD is now at ddaed7a feat(wordpress): add WordPress download and configuration

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --online
fatal: unrecognized argument: --online

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --oneline
ddaed7a (HEAD -> main) feat(wordpress): add WordPress download and configuration
3324c76 feat(nginx): add nginx and php-fpm installation and config
cc2454a feat(mysql): add MySQL installation and database setup
6163069 init: scaffold wordpress-deploy structure

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git reflog
ddaed7a (HEAD -> main) HEAD@{0}: reset: moving to HEAD~2
8bf4ed7 HEAD@{1}: reset: moving to HEAD@{2}
ddaed7a (HEAD -> main) HEAD@{2}: reset: moving to ddaed7a
ddaed7a (HEAD -> main) HEAD@{3}: reset: moving to HEAD~2
8bf4ed7 HEAD@{4}: clone: from C:/04_EDU/01_SLURM/Git/git-bootcamp/hometasks/day5/starter/wordpress-deploy.bundle

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git reset --hard 8bf4ed7
HEAD is now at 8bf4ed7 feat(php-fpm): tune pm.max_children and request timeout

Maksim@asus-tuf MINGW64 /c/04_EDU/01_SLURM/Git/git-bootcamp-day-5/wordpress-deploy (main)
$ git log --oneline
8bf4ed7 (HEAD -> main) feat(php-fpm): tune pm.max_children and request timeout
c93c531 fix(nginx): update nginx template defaults and keepalive_timeout
ddaed7a feat(wordpress): add WordPress download and configuration
3324c76 feat(nginx): add nginx and php-fpm installation and config
cc2454a feat(mysql): add MySQL installation and database setup
6163069 init: scaffold wordpress-deploy structure
```

### Часть 3 — revert

- Хеш отменённого коммита (`fix(nginx): update nginx template defaults and keepalive_timeout`): `c93c531`
- Заголовок revert-коммита (как в `git log --oneline -1` после revert): `[main 99c4f9a] Revert "fix(nginx): update nginx template defaults and keepalive_timeout"`
- Хеш security-коммита после ротации пароля: `[FIXME]`
- Первая строка body этого security-коммита: `[FIXME]`
- Как теперь выглядит строка в `vars/main.yml` вместо открытого пароля: `[FIXME]`

**Revert vs reset --hard (2–3 предложения, своими словами):**

 **git revert** 

* Что делает: создаёт новый коммит, который отменяет изменения указанного коммита. Как будто вы вручную переписали всё обратно.

* История сохраняется полностью: видны и исходный коммит, и коммит-отмена.

* Безопасно для общего репозитория: не переписывает историю, поэтому можно смело пушить в общие ветки.

* Можно отменить любой коммит в прошлом: хоть самый первый, хоть предпоследний.

**git reset --hard**
* Что делает: физически перемещает указатель ветки и стирает всё, что было после указанного коммита: и из индекса, и из рабочего каталога.

* Переписывает историю: «как будто этих коммитов никогда не было».

* Небезопасно для общих веток: если вы уже запушили эти коммиты, а теперь их «стёрли», у коллег начнутся конфликты.

* Безвозвратно удаляет незакоммиченные изменения в рабочем каталоге.

```text 
 При активном использовании совместного удаленного репозитория необходимо использовать git revert для исключения конфликтов истории у других пользователей.
 Для личной ветки, которая еще не опубликована, для сохранения чистоты истории уместно пользовать git reset --hard
```

#### Удаляем утекший пароль.

```text
db_password: ""
```
```bash
git add vars/main.yml
git commit -m "$(cat <<'EOF'
chore(security): rotate leaked db password and clear default

Database password has been rotated.
Value present in repository history is no longer valid.
EOF
)"
```
```bash
git log --oneline -3
git show --stat -1


grep -n 'db_password' vars/main.yml
9:db_password: ""
```

---

## ⭐1 — удалённая ветка

[FIXME: какую строку из `git reflog` использовали (скопируйте целиком) и почему именно её, а не соседнюю запись.]

```bash
# git reflog | grep security-hardening
```

---

## ⭐2 — pickaxe с regexp (`-G`)

**Команда с `-G`, находящая тот же коммит, что и `-S 'wp_s3cr3t'`:**

```bash
# [FIXME: подберите и запишите команду]
```

```text
[FIXME: вставьте вывод команды]
```

**Команда с `-G`, находящая коммит `feat(php-fpm)` через regex на обе директивы:**

```bash
# [FIXME: подберите и запишите команду]
```

```text
[FIXME: вставьте вывод команды]
```

**Разница `-S` и `-G` на примере из вашей истории (2–3 предложения):**

[FIXME]
