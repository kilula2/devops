# Мониторинг devops-vm

Docker Compose запускает Prometheus, Grafana, Node Exporter, cAdvisor и учебный контейнер.

## Запуск

На VM из каталога с этими файлами:

```bash
sudo docker compose config -q
sudo docker compose up -d
sudo docker compose ps
```

Для доступа с управляющего компьютера откройте SSH-туннель:

```bash
ssh -N -i ~/.ssh/devops_vm \
  -L 127.0.0.1:3000:127.0.0.1:3000 \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  devops@192.168.101.4
```

Grafana доступна на http://127.0.0.1:3000, Prometheus — на http://127.0.0.1:9090.
Импортируйте `dashboard.json` в Grafana и выберите источник Prometheus.

Для остановки выполните `sudo docker compose down`. Именованные тома сохранят данные.
