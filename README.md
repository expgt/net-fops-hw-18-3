# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

## Дополнительные ссылки

При выполнении задания использованы дополнительные ресурсы:

- [поднимаем elk в docker](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-docker.html);
- [поднимаем elk в docker с filebeat и docker-логами](https://www.sarulabs.com/post/5/2019-08-12/sending-docker-logs-to-elasticsearch-and-kibana-with-filebeat.html);
- [конфигурируем logstash](https://www.elastic.co/guide/en/logstash/current/configuration.html);
- [плагины filter для logstash](https://www.elastic.co/guide/en/logstash/current/filter-plugins.html);
- [конфигурируем filebeat](https://www.elastic.co/guide/en/beats/libbeat/5.3/config-file-format.html);
- [привязываем индексы из elastic в kibana](https://www.elastic.co/guide/en/kibana/current/index-patterns.html);
- [как просматривать логи в kibana](https://www.elastic.co/guide/en/kibana/current/discover.html);
- [решение ошибки increase vm.max_map_count elasticsearch](https://stackoverflow.com/questions/42889241/how-to-increase-vm-max-map-count).

## Задание повышенной сложности

При выполнении домашнего задания директорию [help](./help) не использовалась.

## Задание 1

В докере подняты контейнеры и связь между ними:

- elasticsearch (hot и warm ноды);
- logstash;
- kibana;
- filebeat.

Logstash сконфигурирован для приёма по tcp json-сообщений.

Filebeat сконфигурирован для отправки логов docker системы в logstash.

![1_0](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_1_0.png)

Результат выполнения задания:

- скриншот `docker ps` через 5 минут после старта всех контейнеров (их 5);

![1_1](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_1_1.png)

- скриншот интерфейса kibana;

![1_2](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_1_2.png)

- docker-compose манифест;

![docker-compose](https://github.com/expgt/net-fops-hw-18-3/blob/main/elk/docker-compose.yml)

- yml-конфигурации для стека.

![config](https://github.com/expgt/net-fops-hw-18-3/blob/main/elk/filebeat/filebeat.yml)

---

## Задание 2

Созданы несколько index-patterns из имеющихся.

![2_1](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_2_1.png)

В меню просмотра логов в kibana (Discover) изучены возможности отображения логов и поиска по логам.

![2_2](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_2_2.png)

![2_3](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_2_3.png)

![2_4](https://github.com/expgt/net-fops-hw-18-3/blob/main/18_3_2_4.png)
 