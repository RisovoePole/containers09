# Лабораторная 9. Оптимизация образов контейнеров

## Выполнил: Виктор Анисимов

## Группа: IA2403

## Дата: 20.04.2026

## Цель

Целью работы является знакомство с методами оптимизации образов.

## Задание

Сравнить различные методы оптимизации образов:

- Удаление неиспользуемых зависимостей и временных файлов
- Уменьшение количества слоев
- Минимальный базовый образ
- Перепаковка образа
- Использование всех методов

## Подготовка

- [x] install Docker

## Выполнение

Переместил файлы сайта в папку `site`:

``` bash
├── README.md
└── site
    ├── images
    └── index.php
```

Создал `Dockerfile.raw`:

``` dockerfile
# create from ubuntu image
FROM ubuntu:latest

# update system
RUN apt-get update && apt-get upgrade -y

# install nginx
RUN apt-get install -y nginx

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Собираю образ из этого `Dockerfile`:

``` bash
docker image build -t mynginx:raw -f Dockerfile.raw .
```

### Удаление неиспользуемых зависимостей и временных файлов

Создаю новый `Dockerfile.clean`:

``` dockerfile
# create from ubuntu image
FROM ubuntu:latest

# update system
RUN apt-get update && apt-get upgrade -y

# install nginx
RUN apt-get install -y nginx

# remove apt cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Разница с `Dockerfile.raw` только в очистке кэша командой:

``` dockerfile
# remove apt cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
```

Собираю образ с именем **mynginx:clean**. Смотрю его размер:

``` bash
docker image build -t mynginx:clean -f Dockerfile.clean .
docker image list

...
mynginx:clean                b82b670467b5        171MB        
mynginx:raw                  f2f6af124951        171MB   
...
```

Разницы в размере нет, т.к. удаление произошло в отдельном слое. Каждый слой кэшируется, следовательно лишние файлы загрузки сохранились, и следующий слой их удаления убирает их лишь из конечного состояния, а не удаляет полностью.

Создаю новый `Dockerfile.few`:

``` dockerfile
# create from ubuntu image
FROM ubuntu:latest

# update system
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y nginx && \
    apt-get clean && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Собираю образ и смотрю его размер:

``` bash
docker image build -t mynginx:few -f Dockerfile.few .
docker image list

...
mynginx:few      7fdcbde0b8cc        108MB
...
```

Теперь лишние файлы удалились, т.к. удаление происходило в том же слое, в котором файлы сохранились. Docker зафиксировал конечное состояние слоя, в котором уже нет лишних файлов.

### Минимальный базовый образ

Создаю новый `Dockerfile.alpine`, в котором базовый образ занимает меньше места, чем `ubuntu`:

``` dockerfile
# create from alpine image
FROM alpine:latest

# update system
RUN apk update && apk upgrade

# install nginx
RUN apk add nginx

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Собираю образ и смотрю его размер:

``` bash
docker image build -t mynginx:alpine -f Dockerfile.alpine .
docker image list

...
mynginx:alpine   53d72bbd93a1       18.9MB
...
```

Размер образа значительно уменьшился за счёт более лёгкой ОС. Однако всё ещё остаются лишние файлы.

### Перепаковка образа

Перепакую образ `mynginx:raw` в `mynginx:repack`:

``` bash
docker container create --name mynginx mynginx:raw
docker container export mynginx | docker image import - mynginx:repack
docker container rm mynginx
```

Разберём вторую команду:

``` bash
docker container export mynginx | docker image import - mynginx:repack
```

Первая часть `docker container export mynginx` создаёт архив файловой системы конечного слоя образа.

Вторая часть `| docker image import - mynginx:repack` создаёт образ из архива, полученного из стандартного потока чтения `stdin`, то есть из результата первой команды.

Размер образа уменьшился на 20 MB:

``` bash
mynginx:repack   f19aa93f7b88        151MB
```

Это произошло за счёт удаления закэшированной истории предыдущих слоёв, оставляя только конечную файловую систему.

### Использование всех методов

Создадим `mynginx:minx`:

``` dockerfile
# create from alpine image
FROM alpine:latest

# update system, install nginx and clean
RUN apk update && apk upgrade && \
    apk add nginx && \
    rm -rf /var/cache/apk/*

# copy site
COPY site /var/www/html

# expose port 80
EXPOSE 80

# run nginx
CMD ["nginx", "-g", "daemon off;"]
```

Используется лёгкий базовый образ с правильным удалением временных файлов.

Размер образа - 16 MB:

``` bash
mynginx:minx     378a9a5d2aba         16MB
```

Перепакуем его:

``` bash
docker image build -t mynginx:minx -f Dockerfile.min .
docker container create --name mynginx mynginx:minx
docker container export mynginx | docker image import - mynginx:min
docker container rm mynginx
```

Посмотрим конечный размер последнего образа:

```bash
docker image list

...
mynginx:min       7d7e25fac963         16MB
...
```

Размер **не изменился**, потому что **образ строится только из нужных файлов**: нет лишних файлов, значит размер после перепаковки не изменился.

Конечная таблица размеров образов:

``` bash
mynginx:min       7d7e25fac963         16MB  
mynginx:alpine   53d72bbd93a1       18.9MB  
mynginx:clean    b82b670467b5        171MB  
mynginx:few      7fdcbde0b8cc        108MB  
mynginx:minx     378a9a5d2aba         16MB  
mynginx:raw      f2f6af124951        171MB  
mynginx:repack   f19aa93f7b88        151MB
```

## Ответы на вопросы

1. Какой метод оптимизации образов вы считаете наиболее эффективным?

    Наиболее эффективный метод оптимизации - перепаковка: она удаляет историю слоёв и оставляет только конечную файловую систему. Однако из-за этого теряются метаданные образа (например, `CMD`, `ENTRYPOINT`, `ENV`, `EXPOSE`).
2. Почему очистка кэша пакетов в отдельном слое не уменьшает размер образа?

    Ответил [здесь](#удаление-неиспользуемых-зависимостей-и-временных-файлов)
    > Разницы в размере нет, т.к. удаление произошло в отдельном слое. Каждый слой кэшируется, поэтому лишние файлы загрузки сохранились, и следующий слой их удаления убирает их только из конечного состояния, а не удаляет полностью.
3. Что такое перепаковка образа?
    Перепаковка образа - это метод оптимизации, при котором все слои образа сливаются в один слой, что уменьшает размер образа. Метод заключается в создании контейнера на основе исходного Docker-образа, после чего файловая система этого контейнера берётся за основу нового образа. Например:

    ``` bash
        # Создание контейнера из образа
        $ docker create --name myphp myphp
        # Создание образа из контейнера
        $ docker export myphp | docker import - myphp:optimized
    ```

## Выводы

В ходе данной лабораторной работы я научился оптимизировать Docker-образы.
