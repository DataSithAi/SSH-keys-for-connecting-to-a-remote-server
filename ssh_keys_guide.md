# Создание SSH-ключей для подключения к удаленному серверу

## 1. Создание SSH-ключей на локальном компьютере

### Создание ED25519 ключа (рекомендуется)

```bash
ssh-keygen -t ed25519 -C "ваш_email@example.com"
```

### Создание RSA ключа (альтернативный вариант)

```bash
ssh-keygen -t rsa -b 4096 -C "ваш_email@example.com"
```

### Процесс создания ключа

При выполнении команды система запросит:

1. **Расположение файла** (нажмите Enter для значения по умолчанию):
```
Enter file in which to save the key (/home/username/.ssh/id_ed25519):
```

2. **Пароль для ключа** (можно оставить пустым для удобства):
```
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

## 2. Проверка созданных ключей

### Просмотр содержимого SSH-директории

```bash
ls -la ~/.ssh/
```

Должны появиться файлы:
- `id_ed25519` (приватный ключ)
- `id_ed25519.pub` (публичный ключ)

### Просмотр публичного ключа

```bash
cat ~/.ssh/id_ed25519.pub
```

### Просмотр отпечатка ключа

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

## 3. Копирование публичного ключа на сервер

### Способ 1: Использование ssh-copy-id (рекомендуется)

```bash
ssh-copy-id username@server_ip
```

Пример:
```bash
ssh-copy-id user@243.130.1.100
```

### Способ 2: Ручное копирование

#### Скопировать содержимое публичного ключа

```bash
cat ~/.ssh/id_ed25519.pub
```

#### Подключиться к серверу по паролю

```bash
ssh username@server_ip
```

#### Создать директорию .ssh на сервере (если не существует)

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

#### Добавить публичный ключ в authorized_keys

```bash
nano ~/.ssh/authorized_keys
```

Вставьте содержимое вашего публичного ключа в файл.

#### Установить правильные права

```bash
chmod 600 ~/.ssh/authorized_keys
```

### Способ 3: Одной командой через SSH

```bash
cat ~/.ssh/id_ed25519.pub | ssh username@server_ip "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

## 4. Проверка подключения

### Тестовое подключение

```bash
ssh username@server_ip
```

Если всё настроено правильно, подключение произойдёт без запроса пароля.

### Подключение в verbose режиме (для диагностики)

```bash
ssh -v username@server_ip
```

## 5. Настройка SSH-клиента (опционально)

### Создание конфигурационного файла

```bash
nano ~/.ssh/config
```

### Пример конфигурации

```
Host myserver
    HostName 243.130.1.100
    User username
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    
Host production
    HostName prod.example.com
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

### Установка прав на конфигурационный файл

```bash
chmod 600 ~/.ssh/config
```

### Использование алиасов

После настройки config можно подключаться так:

```bash
ssh myserver
ssh production
```

## 6. Управление SSH-агентом

### Запуск SSH-агента

```bash
eval "$(ssh-agent -s)"
```

### Добавление ключа в агент

```bash
ssh-add ~/.ssh/id_ed25519
```

### Просмотр загруженных ключей

```bash
ssh-add -l
```

### Удаление ключей из агента

```bash
ssh-add -D
```

## 7. Дополнительные команды

### Изменение комментария к ключу

```bash
ssh-keygen -c -f ~/.ssh/id_ed25519
```

### Изменение пароля ключа

```bash
ssh-keygen -p -f ~/.ssh/id_ed25519
```

### Создание ключа с нестандартным именем

```bash
ssh-keygen -t ed25519 -f ~/.ssh/myserver_key -C "ключ для myserver"
```

### Указание конкретного ключа при подключении

```bash
ssh -i ~/.ssh/myserver_key username@server_ip
```

## 8. Проверка настроек на сервере

### Просмотр authorized_keys на сервере

```bash
cat ~/.ssh/authorized_keys
```

### Проверка прав доступа

```bash
ls -la ~/.ssh/
ls -la ~/.ssh/authorized_keys
```

Правильные права:
- `~/.ssh/` должна иметь права `700` (drwx------)
- `~/.ssh/authorized_keys` должен иметь права `600` (-rw-------)

### Исправление прав доступа

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## 9. Устранение проблем

### Если подключение не работает

1. **Проверьте права доступа:**
```bash
ls -la ~/.ssh/
```

2. **Проверьте содержимое authorized_keys:**
```bash
cat ~/.ssh/authorized_keys
```

3. **Подключитесь в verbose режиме:**
```bash
ssh -v username@server_ip
```

4. **Проверьте логи SSH на сервере:**
```bash
sudo tail -f /var/log/auth.log    # Ubuntu/Debian
sudo tail -f /var/log/secure      # CentOS/RHEL
```

### Очистка known_hosts при смене сервера

```bash
ssh-keygen -R server_ip
ssh-keygen -R hostname
```

## 10. Безопасность

### Создание резервной копии ключей

```bash
cp -r ~/.ssh ~/.ssh_backup
```

### Защита приватного ключа

- Никогда не передавайте приватный ключ по сети
- Используйте пароль для приватного ключа в критичных системах
- Регулярно обновляйте ключи

### Ограничение доступа по SSH на сервере

Отредактируйте `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

Добавьте настройки:
```
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers ваш_пользователь
```

Перезапустите SSH:
```bash
sudo systemctl restart ssh
```