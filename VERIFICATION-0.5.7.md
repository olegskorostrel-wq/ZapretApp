# Zapret 0.5.7 для Windows x64

Сборка от 12 декабря 2026 года. В разделе «Сайты» теперь 20 готовых наборов правил и до 12 собственных доменов.

## Как пользоваться

1. На главной откройте «Сайты». Выберите название слева. Переключатель справа или пробел над списком меняет правила только выбранного сайта. Зелёная точка означает, что правило включено.
2. «Включить все» добавляет весь каталог в профили «Discord и YouTube» и «Все три». Повторное нажатие отключает каталог. Свои домены сохраняются. Для уже работающего общего профиля приложение перезапускает движок с новым набором доменов.
3. «Проверить» загружает страницу и указанный файл для одного сайта, даже если его правило выключено. «Проверить все» проверяет только включённые наборы. Собственные ссылки в эту проверку не входят. При обнаружении VPN и в демо сетевые кнопки недоступны.
4. В «Результатах» видно, какие адреса ответили и для каких нашлась проверенная замена. Просмотрите изменения перед применением. Управление ранее одобренными записями системного hosts остаётся в настройках. Переключатели каталога меняют только правила движка.

Сохранённые в 0.5.6 адреса и выбор Pinterest переносятся. При первом запуске из готовых сайтов включён только Pinterest. Остальные можно включить вместе или по отдельности.

## Что проверяет каталог

| Сайт | Страница | Файл | Домены правила |
| --- | --- | --- | --- |
| Pinterest | ru.pinterest.com и публичный пин на www.pinterest.com | Два размера фото на i.pinimg.com и значок на s.pinimg.com | pinterest.com, pinterest.ru, pin.it, pinimg.com |
| Bandcamp | bandcamp.com | Фото · f4.bcbits.com | bandcamp.com, bcbits.com |
| Dailymotion | www.dailymotion.com | Значок · static.neon-ssr.dailymotion.com | dailymotion.com, dmcdn.net |
| Dropbox | www.dropbox.com | Обложка · cfl.dropboxstatic.com | dropbox.com, dropboxstatic.com, dropboxusercontent.com |
| Figma | www.figma.com | Значок · static.figma.com | figma.com |
| Flickr | www.flickr.com | Обложка · combo.staticflickr.com | flickr.com, staticflickr.com |
| GitHub | github.com | Значок · github.githubassets.com | github.com, githubassets.com, githubusercontent.com |
| Imgur | imgur.com | Логотип · s.imgur.com | imgur.com |
| Notion | www.notion.com | Иконка · app.notion.com | notion.com, notion.so, notion.site |
| Patreon | www.patreon.com | Обложка · c14.patreon.com | patreon.com, patreonusercontent.com |
| Pixiv | www.pixiv.net | Логотип · s.pximg.net | pixiv.net, pximg.net |
| Snapchat | www.snapchat.com | Иллюстрация · static.snapchat.com | snapchat.com, sc-cdn.net, snap.com |
| SoundCloud | soundcloud.com | Значок · a-v2.sndcdn.com | soundcloud.com, sndcdn.com |
| Spotify | open.spotify.com | Обложка чарта · charts-images.scdn.co | spotify.com, spotifycdn.com, scdn.co, spoti.fi |
| Steam | store.steampowered.com | Обложка игры · shared.fastly.steamstatic.com | steampowered.com, steamstatic.com, steamcommunity.com, steamusercontent.com, steamcontent.com |
| Tumblr | www.tumblr.com | Фото · 64.media.tumblr.com | tumblr.com |
| Twitch | www.twitch.tv | Логотип · static-cdn.jtvnw.net | twitch.tv, jtvnw.net, ttvnw.net, twitchcdn.net, twitchsvc.net |
| Vimeo | vimeo.com | Логотип · f.vimeocdn.com | vimeo.com, vimeocdn.com |
| WhatsApp | www.whatsapp.com | Значок · static.whatsapp.net | whatsapp.com, whatsapp.net |
| X / Twitter | x.com | Обложка · abs.twimg.com | x.com, twitter.com, twimg.com, t.co |

## Границы проверки

На текущем подключении получены ожидаемые ответы от всех 42 адресов итогового набора. Запросы выполнялись без авторизации и cookies. Для 19 новых страниц проверены HTTP 200, тип содержимого и заголовок, для изображений проверены тип, начальные и конечные байты. Первоначальная обложка SoundCloud была недоступна, поэтому в сборке проверяется значок. У Steam проверены страница Counter-Strike 2 и обложка игры, у GitHub — страница репозитория torvalds/linux и значок.

Загрузка этих файлов не доказывает доступность остальных доменов правила, входа в аккаунт, личных сообщений, плеера или трансляций. Проверочные файлы со временем могут переехать. Сетевой тест проводился с текущим подключением без отключения VPN. Результат у другого провайдера и действие реального драйвера без VPN не измерялись.

Локальные тесты охватили перенос старых настроек, раздельный и групповой выбор, передачу доменов для TCP и QUIC, сохранение своих адресов, откат при ошибке, защиту записей hosts и паузу при VPN. Для проверки интерфейса использован тестовый движок. Работа с процессами проверена с безопасным процессом-заменителем. Системный hosts и настройки сети на рабочем компьютере не изменялись.

## Сборка

Сводный журнал содержит 514 успешных проверок. Из них 362 относятся к ядру, 9 к процессам, 83 к интерфейсу, 1 к запуску демо, 17 к собранному пакету и 42 к публичным адресам. Для SoundCloud в сводку включён результат итогового значка.

Проверены подписи манифестов обновления и содержимого установщика, хеши 483 файлов и встроенный zapret2 v1.0.8 (caf11b2). В изолированной папке проверены запуск клиента и хоста, восстановление и повторное развёртывание файлов с имитацией диспетчера служб. Установка реальной службы и драйвера на рабочем компьютере не выполнялась.

SHA-256 Zapret-Setup.exe — `1bb0394705c004cf6cebcb53d3e25f7f0f86e1457073bae1927918ab623c1469`.
