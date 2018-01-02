
Dodanie plików nagłówkowych jądra na: apt install linux-headers-$(uname -r) lub apt-get install raspberrypi-kernel-headers-$(uname -r)
Kompilacja overlaya do device-tree: https://www.raspberrypi.org/documentation/configuration/device-tree.md

`dtc -@ -I dts -O dtb -o 1st.dtbo 1st-overlay.dts`

Dodawanie do device-tree skompilowanego pliku .dtbo: pod sciezka /boot/overlays/, wiecej na stronie: https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=99401

Na koniec dodajemy dtoverlay=nazwaoverlaya do pliku /boot/config.txt

Skompilowane moduły jądra znajdują się w ścieżce /lib/modules/4.9.41-v7+/kernel/drivers/

Aby korzystać z funkcji innego modułu w swoim module należy oprócz EXPORT_SYMBOL_GPL przy kompilacji w Makefile'u dodać KBUILD_EXTRA_SYMBOLS := /home/vilhelm/foo/Module.symvers Więcej: https://stackoverflow.com/questions/16360689/invalid-parameters-error-when-trying-to-insert-module-that-accesses-exported-s

Ustawianie strefy czasowej i daty w RPi:
https://atinkerersblog.wordpress.com/2014/01/15/updating-the-system-time-on-a-raspberry-pi/


Tutorial do tworzenia maszyny wirtualnej Raspberry Pi przy pomocy emulatora qemu: https://azeria-labs.com/emulate-raspberry-pi-with-qemu/

Połączenie przez ssh: -przy starcie qemu -redir tcp:2222::22 -przy połączeniu: ssh -p 2222 pi@localhost

Aby zapewnić połączenie RPi z Internetem: https://raspberrypi.stackexchange.com/questions/12578/virtual-raspbian-on-qemu-unable-to-connect-to-the-internet

Aby łączyć się za pomoca ssh bez wpisywania hasła musimy wygenerować klucz przy pomocy `ssh-keygen -t rsa -C user@pi` i skopiować go na rpi. Szczegóły: https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md

Aby łatwo debugować i wyizolować problem błędnie działającego sterownika można zakomentować funkcje modułu w strukturze 
file operations.

Robienie branchy w projekcie nan github'ie:
https://git-scm.com/book/pl/v1/Ga%C5%82%C4%99zie-Gita-Czym-jest-ga%C5%82%C4%85%C5%BA

Gdy nie działa ssh i pokazuje się connectiom reset lub connection closed by 'pi ip adress'
wpisujemy na raspberry:

`sudo rm /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server`
więcej: https://www.raspberrypi.org/forums/viewtopic.php?t=15814

Generowanie klucza ssh:
`ssh-keygen`
więcej: https://wiki.archlinux.org/index.php/SSH_keys
`scp ~/.ssh/id_rsa.pub username@ipadress:~/.ssh/id_rsa.pub`
`ssh-add`

zmniejszanie obrazu karty microSD:
https://github.com/Drewsif/PiShrink
