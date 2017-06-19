# Подготовка
Необходимо на HTML-странице определеить место плеера, обозвав каким-либо образом `div` в нужном месте (например `PlayerPlace`).
# Запуск
1. Необходимо загрузить плеер с помощью `var <name> = require('GGPlayer')`
2. Вызвать конструктор плеера `var player = new <name>.GGPlayer(document.querySelector('.место плеера'))`
3. Инициализировать видео форматов  `mp4`, `smil`, `m3u8` с помощью метода `player.initVideo(videoUrl)`
4. ???
5. PROFIT!
