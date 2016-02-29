# New feature

```sh
git checkout dev
git checkout -b feature-name
```

Работаем над фичей... Создаем PR. Ждем откликов других участников. После этого:

```sh
git checkout dev
git pull -r origin dev
git checkout feature-name
git rebase -i dev
```

Можно сделать `squash` для всех коммитов кроме первого, чтобы все коммиты в ветке собрались в один. Либо просто оставить как есть. Далее заливаем `dev` и удаляем ветку.

```sh
git checkout dev
git merge feature-name
git push origin dev
git branch -d feature-name
```

Если PR не закрылся, то закрываем его и удаляем ветку на гитхабе. 