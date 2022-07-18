**База:**
1) Создаем ключ командой - ssh-keygen -t ed25519 -C "your_email@example.com", после нажатия enter можно указать имя ключа и путь
2) Добавляем ключ на сайте

    2.1 Пробуем клонить репу, если не работает, идем дальше

3) Связывам нужный ключ с url:

    3.1) In ~/.ssh/config, add:

     * Host github.com
     * HostName github.com
     * IdentityFile ~/.ssh/id_rsa_github

    3.2) If the config file is new, you might need to do chmod 600 ~/.ssh/config

    3.3) Пробуем клонить репу, если не работает, идем дальше

4) Добавить ключ в ssh агент - ssh-add -K ~/.ssh/id_ed25519 или ssh-add --apple-use-keychain ~/.ssh/[your-private-key]

**Дополнительные варианты:**

5) Пробуем использовать сам токен вместо пароля во время коммит/пуша

6) Если надо указать ключ точечно для конкретного репозитория, заходим в склонированную папку(репу) и добавляем ключ командой - git config --add --local core.sshCommand 'ssh -i /Users/username/.ssh/key.pub'
Далее можно проверить, что ключ добавился командой - cat .git/config , там должен быть url репы и ssh ключ

**Удачи, чепушила!**
