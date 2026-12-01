# ytm-bagas
A lightweight Python CLI script to stream and play music from YouTube Music using mpv.
Легковесный Python-скрипт с интерфейсом командной строки (CLI) для потокового воспроизведения музыки из YouTube Music с помощью mpv.

1. Забираем куки youtube у себя с браузера и сохраняем .config/ytm/mpv_cookie.txt  

2. Запускаем ytm start "https://music.youtube.com/watch?v=<example>&list=<example>"  
Запускаю YouTube Music...  
Плеер запущен! Первый трек загружается...  
Команды: pause, play, next, prev, shuffle, stop, status  
Журнал: /home/user/sh/ytm/log/ytm.log  

4. Описания доступных команд:
  - ytm start URL            Запустить трек или плейлист
  - ytm start URL --shuffle  Запустить плейлист вперемешку
  - ytm shuffle              Перемешать оставшиеся треки
  - ytm pause                Пауза / продолжить
  - ytm play                 Продолжить воспроизведение
  - ytm next                 Следующий трек
  - ytm prev                 Предыдущий трек
  - ytm stop                 Остановить плеер
  - ytm status               Что сейчас играет
