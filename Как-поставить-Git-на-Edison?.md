[Оригинал](https://github.com/w4ilun/edison-guides/wiki/Installing-Git-on-Intel-Edison)

Чтобы поставить git необходимо сделать следующее:
```bash
# vi /etc/opkg/base-feeds.conf
```
Далее жмём `i`, чтобы войти в режим вставки (insert). Вводим следующие строки как в обычном редакторе:
```
src all     http://iotdk.intel.com/repos/1.1/iotdk/all
src x86 http://iotdk.intel.com/repos/1.1/iotdk/x86
src i586    http://iotdk.intel.com/repos/1.1/iotdk/i586
```
Далее `Esc`, чтобы выйти из режима вставки, затем `:wq`, чтобы записать (write) и выйти (quit)
Затем, в консоли набираем:
```bash
# opkg update
# opkg install git
```
Git установлен, можно пользоваться =)