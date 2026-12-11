# lighthouse-role

Роль устанавливает веб-сервер nginx и веб-интерфейс [LightHouse](https://github.com/VKCOM/lighthouse) для ClickHouse на RHEL/AlmaLinux 9.

## Что делает роль

1. Устанавливает пакеты `nginx` и `unzip`.
2. Скачивает архив LightHouse с GitHub.
3. Распаковывает его в `/usr/share/nginx/html`.
4. Кладёт конфиг `/etc/nginx/nginx.conf` из шаблона `templates/nginx.conf.j2` (корень сайта — каталог LightHouse).
5. Запускает nginx и включает автозапуск. При изменении конфига nginx перечитывает его (handler reload).

## Переменные

### defaults/main.yml (можно переопределить)

| Переменная | По умолчанию | Описание |
|---|---|---|
| `lighthouse_url` | `https://github.com/VKCOM/lighthouse/archive/refs/heads/master.zip` | откуда скачать LightHouse |
| `lighthouse_dir` | `/usr/share/nginx/html/lighthouse-master` | каталог LightHouse, корень сайта nginx |
| `lighthouse_packages` | `nginx`, `unzip` | пакеты, которые нужно установить |

### vars/main.yml (системные пути)

| Переменная | Значение | Описание |
|---|---|---|
| `lighthouse_unpack_dir` | `/usr/share/nginx/html` | куда распаковывается архив |
| `lighthouse_archive` | `/tmp/lighthouse.zip` | куда скачивается архив |
| `lighthouse_nginx_conf` | `/etc/nginx/nginx.conf` | конфиг nginx |
| `lighthouse_service_name` | `nginx` | имя сервиса |

## Зависимости

Зависимостей от других ролей нет. LightHouse в браузере обращается к ClickHouse по HTTP (порт 8123), поэтому ClickHouse должен быть доступен с компьютера пользователя.

## Пример использования

```yaml
- hosts: lighthouse
  roles:
    - lighthouse-role
```

Открыть в браузере: `http://<lighthouse_ip>/#http://<clickhouse_ip>:8123/?user=default`

## Автор

Alexkon22
