
## 10. Ansible

Управляющий узел — Ubuntu в WSL. Управляемый узел — учебная
Ubuntu 26.04 amd64 в VirtualBox, Host-only IP `192.168.101.4`.
Проект Ansible находится в каталоге `ansible/`.

- `inventory/bootstrap.ini` используется для первого подключения под `kilula2`.
- `inventory/prod.ini` используется для повторных запусков под `devops` по SSH-ключу.
- `base` устанавливает базовые пакеты и Docker Engine.
- `ssh` создаёт пользователя `devops`, устанавливает его открытый ключ и настраивает SSH и UFW.
- `nginx` устанавливает обратный прокси на порту 80.
- `app` скачивает образ по SHA, запускает контейнер и проверяет его HTTP-ответ.

Образ: `ghcr.io/kilula2/devops-ci-app:2ab916b2476210ee835f4b9cb59deaaf501d47bc`.
Порт приложения опубликован на `127.0.0.1:5000` ВМ. Внешняя проверка через Nginx:
`http://192.168.101.4/health`.

Первый запуск на этом стенде выполнен по SSH-ключу с временным правилом
sudo для `kilula2`. После проверки входа под `devops` временное правило
для `kilula2` удаляется.

Команды выполняются из каталога `ansible/` в WSL:

```bash
# Первый запуск на подготовленной ВМ
ansible-playbook -i inventory/bootstrap.ini site.yml --private-key ~/.ssh/devops_vm

# Повторный запуск через prod.ini
ansible-playbook site.yml

# Аудит без изменения конфигурации
ansible-playbook verify.yml
```
