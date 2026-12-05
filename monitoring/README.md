# Мониторинг VM

Стек Prometheus, Grafana, Node Exporter и cAdvisor для учебной VM. Службы слушают только `127.0.0.1`. С управляющего узла их открывают SSH-туннелем, порты в UFW не публикуются.

## Запуск

На VM, из каталога с этими файлами:

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps -T --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
```

Туннель с управляющего узла:

```bash
ssh -N \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 \
  devops@<host-only-адрес-vm>
```

Grafana: `http://127.0.0.1:3000`, источник Prometheus с UID `prometheus-lab`. Пароль администратора в Git не хранится. Дашборд `DevOps VM — Краснопольский` лежит в `dashboard.json` и в томе `grafana-data`.

Остановка без удаления истории: `sudo docker compose down`. Флаг `-v` удалил бы тома `prometheus-data` и `grafana-data`.
