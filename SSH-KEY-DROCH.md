1. Создаем ключ командой - ssh-keygen -t ed25519 -C "your_email@example.com", после нажатия enter можно указать имя ключа и путь
2. Добавляем ключ на сайте
2. Пробуем использовать сам токен вместо пароля во время коммит/пуша
3. Если есть проблемы, первым делом заходим в склонированную папку(репу) и добавляем ключ в настройки репы командой - git config --add --local core.sshCommand 'ssh -i /Users/aledavydov/.ssh/chepush.pub'
4. Далее можно проверить, что ключ добавился командой - cat .git/config , там должен быть url репы и ssh ключ
5. Добавить ключ в ssh агент - ssh-add -K ~/.ssh/id_ed25519 или ssh-add --apple-use-keychain ~/.ssh/[your-private-key]
