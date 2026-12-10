# Книга рецептов переезжает в контейнеры

Выполняли: Габдуллин Илья, Гафуров Кирилл, Воронко Кирилл

В нулевой лабе мы сделали книгу рецептов, в первой поставили перед ней Nginx. Во второй решили упаковать все в Docker, чтобы запуск приложения не превращался в квест «а у тебя точно та версия Python?».

Получилось три контейнера: фронт с Nginx, бэкенд с Flask и база MySQL. Еще специально сделали плохой и хороший образы бэкенда и сравнили их. Хороший оказался меньше, быстрее пересобирался и работал от обычного пользователя. А потом мы удалили контейнер базы и проверили, переживет ли это борщ. Спойлер: пережил.

Код и материалы лежат в [нашем репозитории](https://github.com/pab-dev-team/cloud-labs). Это отчет по обычной второй лабе.

## кто в каком контейнере живет

`frontend` принимает запросы на `http://localhost:8080`. Nginx сам отдает HTML, CSS и JavaScript, а обращения к `/api/` отправляет на `backend:5000`. Бэкенд читает и сохраняет рецепты в `db:3306`.

База — отдельный контейнер с MySQL 8.4. Ее данные вынесены в именованный том `mysql_data`. Таблицу `recipes` при первом заполнении нового тома создает скрипт [db/init.sql](db/init.sql).

Для фронта хватило небольшого Dockerfile:

```dockerfile
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html style.css app.js /usr/share/nginx/html/
EXPOSE 80
```

Настройки раздачи файлов и проксирования лежат в [frontend/nginx.conf](frontend/nginx.conf). Функции книги рецептов остались прежними: посмотреть список, добавить блюдо, изменить его или удалить.

## как это все запустить

Сначала запускаем Docker Desktop и ждем готовности движка. Дальше из корня репозитория переходим именно в `lab2`:

```sh
cd lab2
```

Если `.env` еще нет, создаем его из [примера](.env.example):

```sh
if [ ! -f .env ]; then
  cp .env.example .env
fi
```

В `.env` меняем `replace_with_root_password` и `replace_with_app_password` на свои пароли. Имя базы `recipes` и пользователя `recipes_app` можно оставить. Реальные пароли в отчет не вставляем, нам тут хватает рецептов.

Потом одна команда собирает нужные образы и поднимает три сервиса:

```sh
docker compose up --build -d
docker compose ps
```

Открываем [http://localhost:8080](http://localhost:8080). При первом старте MySQL нужно время на подготовку. Текущий `depends_on` задает порядок запуска контейнеров, но готовности базы не дожидается. Если первый запрос к API получил `503`, ждем окончания подготовки MySQL и повторяем его.

Вот повторный запуск на нашей машине: все три контейнера работают, API отвечает `200 OK`. В этом прогоне список пока пустой, поэтому в ответе `[]`, а не потерянный рецепт.

![Три запущенных контейнера и успешный ответ API](<screenshots/Pasted 2026-12-10 at 4.19.06 PM.png>)

У бэкенда виден статус `healthy`. Тут важно не приписать ему суперспособности: наш `HEALTHCHECK` обращается к `/health`, а тот возвращает `{"status":"ok"}` без запроса к MySQL. То есть Flask отвечает, но база при этом теоретически может быть недоступна. Ее работу отдельно подтверждаем чтением и записью через `/api/recipes`.

После добавления записи страница выглядит вот так. Рецепт «привет», ингредиенты «как дела))» — гастрономия пока экспериментальная, зато сохранение через форму работает.

![Книга рецептов на localhost 8080 с добавленной записью](<screenshots/Pasted 2026-12-10 at 4.19.38 PM.png>)

## сначала сделали образ которому есть куда расти

Вот наш [плохой Dockerfile](backend/Dockerfile.bad):

```dockerfile
FROM python:latest
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "5000"]
```

Он короткий, но коротко не всегда значит хорошо. Здесь взяли `python:latest`, скопировали все до установки зависимостей, оставили кеш pip и запуск от `root`. Сборка в один этап, проверки здоровья приложения тоже нет. Для учебного плохого примера прямо удачный набор.

## теперь собираем нормально

А вот [хороший Dockerfile](backend/Dockerfile):

```dockerfile
FROM python:3.13.3-slim AS builder
WORKDIR /app
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt
FROM python:3.13.3-slim 
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN useradd --create-home appuser
COPY --chown=appuser:appuser app.py .
USER appuser
EXPOSE 5000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health')"
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "5000"]
```

Тут сначала создается окружение `/opt/venv` и устанавливаются зависимости. Во второй этап переносим готовое окружение, создаем пользователя `appuser` и копируем код приложения. Зафиксировали версию `python:3.13.3-slim`, добавили `HEALTHCHECK` и разложили команды так, чтобы изменение рецептурного бэкенда не заставляло заново устанавливать Flask.

| Что было в плохом варианте | Что сделали в хорошем |
| --- | --- |
| Полный образ `python:latest` с меняющимся тегом | Указали конкретную версию `python:3.13.3-slim` |
| `COPY . .` перед установкой зависимостей | Сначала копируем `requirements.txt`, код — после установки пакетов |
| Установка зависимостей с кешем pip в одном этапе | Используем `--no-cache-dir` и переносим окружение из builder во второй этап |
| Приложение работает от `root` | Создали `appuser` и переключились через `USER` |
| Нет проверки ответа приложения | Добавили проверку `/health` |

Еще есть [backend/.dockerignore](backend/.dockerignore):

```dockerignore
__pycache__/
*.py[cod]
.venv/
.env
Dockerfile*
.DS_Store
.git/
```

Он исключает лишние файлы из контекста сборки. Но тут без фокусов: этот файл общий для обоих Dockerfile, потому что обе сборки используют папку `backend`. Поэтому отсутствие `.dockerignore` в недостатки плохого образа не записываем — он применяется и к нему тоже.

## проверяем что хороший образ хороший не только на словах

Для первоначальной сборки обоих вариантов из папки `lab2` переходим в `backend`:

```sh
cd backend
docker build -f Dockerfile.bad -t recipes-backend:bad .
docker build -f Dockerfile -t recipes-backend:good .
docker images recipes-backend
```

Вот размеры из нашего замера:

| Вариант | Disk usage | Content size |
| --- | --- | --- |
| Плохой | 1.68 GB | 422 MB |
| Хороший | 325 MB | 72.3 MB |

По колонке `Disk usage` хороший образ примерно в 5,2 раза меньше, по `Content size` — примерно в 5,8 раза. Сравниваем одинаковые колонки между собой, а не выбираем цифры по настроению.

![Размеры плохого и хорошего образов](<screenshots/Pasted Graphic.png>)

Дальше проверили, кто работает внутри:

```sh
docker run -d --name check-bad recipes-backend:bad
docker run -d --name check-good recipes-backend:good
docker exec check-bad whoami
docker exec check-good whoami
```

Плохой ответил `root`, хороший — `appuser`. Книге рецептов права суперпользователя для приготовления бутерброда не понадобились.

![Пользователь root в плохом образе и appuser в хорошем](<screenshots/Pasted Graphic 1.png>)

## поменяли одну строчку а зависимости опять пошли устанавливаться

После первоначальной сборки добавили строку комментария в `app.py` и повторили сборки с замером времени. Команды все еще выполняются из `lab2/backend`:

```sh
time docker build -f Dockerfile.bad -t recipes-backend:bad .
time docker build -f Dockerfile -t recipes-backend:good .
cd ..
```

Последняя команда возвращает в `lab2`, чтобы дальше запускать Compose из нужного места.

| Вариант | Время повторной сборки |
| --- | --- |
| Плохой | 7.690 с |
| Хороший | 0.589 с |

В этом замере получилось примерно в 13 раз быстрее. Плохой вариант после изменения `app.py` заново выполнил `pip install`, на который ушло 5,2 секунды. В хорошем установка зависимостей взялась из кеша, изменился только слой с кодом. Комментарий новый, Flask старый, зачем его опять скачивать.

![Время пересборки и кешированные слои](<screenshots/Pasted Graphic 2.png>)

Это результат конкретного прогона с уже подготовленным кешем. Первую сборку с нуля за полсекунды мы не обещаем.

## собираем все хозяйство через Compose

Полный файл — [docker-compose.yml](docker-compose.yml):

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend-net
  backend:
    build: ./backend
    environment:
      MYSQL_HOST: db
      MYSQL_PORT: 3306
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    depends_on:
      - db
    networks: 
      - frontend-net 
      - backend-net
  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    depends_on:
      - backend
    networks:
      - frontend-net
networks:
  frontend-net:
  backend-net: 
volumes:
  mysql_data:
```

Фронт подключен к `frontend-net`, база — к `backend-net`. Бэкенд подключен к обеим сетям, потому что ему нужно принимать запросы от фронта и ходить в MySQL. Наружу публикуем только порт фронта `8080`; порты базы и бэкенда отдельно на Mac не пробрасываем.

Здесь же подключены том с данными и SQL-скрипт начального создания таблицы. Поэтому руками запускать `init-db` при первой установке этого стека не требуется.

## удалили контейнер а борщ остался

Проверка данных была такая: добавили «Тестовый борщ», прочитали список, удалили контейнер базы и создали его заново. Все команды из папки `lab2`:

```sh
curl -X POST http://localhost:8080/api/recipes \
  -H "Content-Type: application/json" \
  -d '{"title":"Тестовый борщ","ingredients":"Свекла, капуста","instructions":"Сварить"}'
curl http://localhost:8080/api/recipes
docker rm -f lab2-db-1
docker compose up -d
```

После готовности MySQL снова запросили список:

```sh
curl http://localhost:8080/api/recipes
```

Борщ с `id: 2` остался на месте. Контейнер удалили, а том `mysql_data` сохранился вместе с записями. Именно это и проверяли: данные не должны жить только до первого удаления контейнера.

![Запись сохранилась после удаления и пересоздания контейнера базы](<screenshots/Pasted Graphic 4.png>)

Это скрин отдельного прогона у Кирилла. На нашем браузерном скрине выше другая тестовая запись — «привет». Это разные проверки, а не превращение борща в приветствие.

## фронту в базу нельзя даже если он знает адрес

Сначала проверили доступ по имени сервиса:

```sh
docker compose exec frontend nc -zv -w 3 db 3306
docker compose exec backend python -c "import socket; s = socket.create_connection(('db', 3306), timeout=3); print('OK: backend -> db:3306'); s.close()"
```

Фронт получил `nc: bad address 'db'`, бэкенд успешно подключился.

![Проверка доступа к базе по имени сервиса](<screenshots/Pasted Graphic 5.png>)

Но тут можно возразить: может, фронт просто не знает имя, а по IP спокойно пройдет? Поэтому сделали еще одну проверку, уже напрямую по адресу базы.

Узнали IP контейнера и сохранили его в переменную:

```sh
lab2_db_ip="$(docker inspect "$(docker compose ps -q db)" \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}')"
printf 'IP базы: %s\n' "$lab2_db_ip"
```

В этом запуске адрес получился `172.20.0.2`. При другом запуске он может отличаться, поэтому в командах берем его из Docker.

![Определили IP контейнера MySQL](<screenshots/Pasted 2026-12-10 at 4.19.56 PM.png>)

Из фронта попробовали открыть соединение с этим адресом на порту MySQL:

```sh
docker compose exec frontend nc -zv -w 3 "$lab2_db_ip" 3306
```

Получили `Operation timed out`. То есть дело уже не только в поиске имени: подключиться напрямую тоже не получилось.

![Фронтенд получает тайм-аут при подключении к IP базы](<screenshots/Pasted 2026-12-10 at 4.20.17 PM.png>)

Для сравнения из бэкенда обратились к тому же IP и тому же порту:

```sh
docker compose exec backend python -c \
'import socket, sys; s = socket.create_connection((sys.argv[1], 3306), timeout=3); print("OK: backend подключился к БД по IP"); s.close()' \
"$lab2_db_ip"
```

И получили успешное подключение. База работает, порт доступен бэкенду, а фронт к нему напрямую не проходит. Вот теперь доказательство изоляции гораздо убедительнее, чем просто «имя не найдено».

![Бэкенд успешно подключается к тому же IP и порту базы](<screenshots/Pasted 2026-12-10 at 4.20.32 PM.png>)

## чо получилось

Упаковали книгу рецептов в три контейнера, запуск свели к одной команде Compose. Сравнили два образа: хороший меньше, работает от `appuser` и при правке кода использует кеш зависимостей. Проверили, что удаление контейнера базы не удаляет рецепты, а фронт не может подключиться к MySQL напрямую ни по имени, ни по проверенному IP.

Теперь у нас контейнеры отдельно, рецепты отдельно, борщ после пересоздания базы на месте. Для второй лабы считаем это хорошим кулинарным результатом.

СПАсибо за внимание, контейнеры контейнерами а кушать хочется
