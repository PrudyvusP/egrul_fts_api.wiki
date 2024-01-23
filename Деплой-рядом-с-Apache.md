Для того, чтобы поднять микросервис в докер-контейнере с nginx на сервере, на котором уже стоит Apache, и отдать его во внеший мир нужно следующее:
1. Настроить DNS. Например, есть зона rofel - `/etc/nsd/zones/rofel.zone`.
2. Добавляем строку и меняем дату на текущую в шапке файла (формат `%yyyy%mm%dd%HH`)
```conf
egrul        IN        A        <IP-address сервера>
```
3. Проверяем зону: `nsd-checkzone rofel /etc/nsd/zones/rofel.zone`
4. Запускаем смену конфигурации: `nsd-control reload`
5. Создаем файл `/etc/apache2/sites-available/00x-egrul.conf`. x-цифра
```conf
<VirtualHost *:80>
        ServerName egrul.rofel
        ProxyPreserverHost On
        ProxyRequests Off
        ProxyVia Full
        ProxyPass / http://127.0.0.1:28962/
        ProxyPassReverse / http://127.0.0.1:28962/
        <Proxy *>
                 Order deny,allow
                 Allow from all
        </Proxy>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
6. `a2ensite 00x-egrul`
7. `service apache2 reload`
8. `docker-compose up --build -d`
9. сервис доступен извне по адресу http://egrul.rofel
