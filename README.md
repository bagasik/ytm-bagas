# ytm-bagas
A lightweight Python CLI script to stream and play music from YouTube Music using mpv.  
Легковесный Python-скрипт с интерфейсом командной строки (CLI) для потокового воспроизведения музыки из YouTube Music с помощью mpv.

    
<pre>  
YouTube Music CLI без пауз между треками.  
  
Ссылки на аудио заранее получает фоновый процесс (один экземпляр  
yt_dlp, куки читаются один раз) и кладёт в плейлист mpv уже готовые  
прямые адреса. Пока играет текущий трек, следующие уже разрешены,  
а mpv (--prefetch-playlist) заранее открывает следующий поток.  
  
При старте сначала запускается трек из ссылки (v=...), а список  
плейлиста загружается уже во время воспроизведения.  
</pre> 

  
1. Забираем куки youtube у себя с браузера и сохраняем .config/ytm/mpv_cookie.txt  

2. Запускаем ytm start "https://music.youtube.com/watch?v=11111&list=11111"  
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
