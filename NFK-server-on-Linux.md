# Установка Wine (Debian)

```
dpkg --add-architecture i386
apt-get update
apt-get install wine32 xorg
dpkg-reconfigure xserver-xorg-legacy

```

# Настройка сервисов 

`nano /etc/systemd/system/xserver.service`
```
[Unit]
Description=X server

[Service]
User=root
WorkingDirectory=/usr/bin/
ExecStart=/usr/bin/X :0
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Запускаем Wine отдельно, т.к. иначе он завершается при остановке одного из NFK серверов (если их запущено много). При запущенном notepad.exe Wine будет запущен постоянно.
`nano /etc/systemd/system/wine.service`
```
[Unit]
Description=Wine service
After=xserver.service

[Service]
User=root
Environment=DISPLAY=:0
ExecStart=/usr/bin/taskset --cpu-list 2 /usr/bin/wine notepad.exe
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Для каждого запускаемого NFK сервера установить разные порты (29995, 29996 и т.д.)

`nano /etc/systemd/system/nfk_29995.service`
```
[Unit]
Description=NFK server
After=wine.service

[Service]
User=root
Environment=DISPLAY=:0
WorkingDirectory=/usr/local/nfk/29995/
ExecStart=/usr/bin/wine /usr/local/nfk/29995/SERVER.exe +gowindow +nosound +nfkplanet +game server +exec server +dontsavecfg
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
Включаем службы
```
systemctl enable /etc/systemd/system/xserver.service
systemctl enable /etc/systemd/system/wine.service
systemctl enable /etc/systemd/system/nfk_29995.service
systemctl start /etc/systemd/system/xserver.service
systemctl start /etc/systemd/system/wine.service
systemctl start /etc/systemd/system/nfk_29995.service

```


# Установка nginx + PHP

```
apt-get install nginx php7.0-fpm
```

`nano /etc/nginx/nginx.conf`
```
...
http {
    ...
    
    server { 
	listen 80; 
	server_name saitnah.com; 

	# Путь к папке с кодом
	root /var/www/saitnah/;

	index index.php; 

	# Обработка php файлов с помощью fpm
	location ~ \.php$ { 
		try_files $uri =404; 
		include /etc/nginx/fastcgi.conf;
		fastcgi_pass unix:/run/php/php7.0-fpm.sock; 
	}
    }
}
```

`nano /etc/php/7.0/fpm/pool.d/www.conf`
```
...
listen = /run/php/php7.0-fpm.sock
```
Перезапустить nginx и php-fpm
```
nginx -s reload
service php7.0-fpm restart
```