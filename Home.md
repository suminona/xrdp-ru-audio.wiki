
Готовые .deb пакеты для установки терминального сервера с фронтендом XRDP v0.9.2 

и бакендом XORG 0.2.0

В пакет интегрированы библиотеки для передачи звука через pulseaudio v8.0 

и исправленный xrdp_keyboard.ini для поддержки переключения ru/en.

Данные пакеты протестированы на ubuntu 16.04LTS

Порядок установки:

`sudo apt-get -y install pulseaudio`

`sudo dpkg -i xrdp-v0.9.2-rus-audio.deb`

`sudo dpkg -i xorgxrdp-0.2.0.deb`

`sudo reboot`
