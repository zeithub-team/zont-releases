# zeithub.zont

VPN для Windows: готовые списки серверов, свои серверы и профили WireGuard в одном окне.

- Протоколы: VLESS (и Reality), Trojan, VMess, Hysteria2, Shadowsocks через ядро sing-box, WireGuard через официальную программу
- Подписки и ссылки на свои серверы, список по регионам с поиском, проверка каждого сервера настоящим запросом
- Сам берёт быстрый сервер и меняет его, если связь оборвалась
- Через VPN идут только игры, всё кроме игр или весь трафик, для PUBG можно выбрать регион
- Пинг, джиттер, потери и скорость на графиках, проверка связи
- 7 языков, 6 цветовых профилей, карточка у часов

При запуске Windows спросит права администратора: без них туннель не включить. Ядро sing-box (около 30 МБ) скачивается с его официальной страницы при первом подключении, и его контрольная сумма проверяется перед каждым запуском. Для профилей `.conf` нужен [WireGuard для Windows](https://www.wireguard.com/install/).

Настройки, ссылки и профили лежат в `%APPDATA%\zeithub-zont-client`. Там же ключи, поэтому никому не отправляй эту папку. Профили версии 0.1.0 остаются на месте.

VPN раньше был частью [grunner](https://github.com/zeithub-team/grunner-releases): при первом запуске zont берёт оттуда подписки, свои серверы, режим, регион PUBG и список игр. Файл grunner при этом не меняется.

Скачать: [последняя версия](https://github.com/zeithub-team/zont-releases/releases/latest)

---

A VPN program for Windows: ready server lists, your own servers and WireGuard profiles in one window. VLESS, Trojan, VMess, Hysteria2 and Shadowsocks through sing-box. Send only games, everything except games, or all traffic. [Download](https://github.com/zeithub-team/zont-releases/releases/latest)
