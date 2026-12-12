Сборка OpenWRT для Antminer S9
Инструкция по сборке прошивки OpenWRT для майнера Antminer S9. Тестировалось на Ubuntu 24.04.1 LTS.

для WSL создайте отдельного пользователя не root

```
sudo adduser user
usermod -aG sudo user
su - user
```

Или, как альтернатива, установите переменную окружения:

```
export FORCE_UNSAFE_CONFIGURE=1
```

Для корректной работы в WSL выполните:

```
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Установка зависимостей

1. Обновление системы:

```
sudo apt update
```

Ошибка с репозиториями Docker (если возникает)
Если при sudo apt update появляются ошибки, связанные с Docker:

```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$UBUNTU_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Затем повторите sudo apt update.

```
sudo apt dist-upgrade
```

2. Установка зависимостей для сборки:

```
sudo apt install build-essential clang flex bison g++ gawk \
gcc-multilib g++-multilib gettext git libncurses5-dev libssl-dev \
python3-setuptools rsync swig unzip zlib1g-dev file wget \
dosfstools mtools
```

Сборка OpenWRT

1.Клонирование репозитория OpenWRT (выполнять не под root):

```
git clone https://github.com/openwrt/openwrt.git -b v23.05.6
cd openwrt
```

2.Очистка исходников:

```
make distclean
```

3.Обновление и установка пакетов:

```
./scripts/feeds update -a
./scripts/feeds install -a
```

4.Загрузка конфигурации для Antminer S9:

```
# 1. Скачиваем репозиторий во временную папку
git clone git@github.com:alexsys87/Antminer_S9_OpenWRT_23.05.git /tmp/s9_files

# 2. Копируем все файлы с заменой в вашу папку OpenWRT
cp -r /tmp/s9_files/* ~/Openwrt_23.05/

# 3. Удаляем временную папку
rm -rf /tmp/s9_files
```

5.Конфигурация сборки:

```
make menuconfig
```

В меню конфигурации выберите нужные опции для вашего устройства. Если Antminer S9 не появился выполните rm -rf tmp/ потом еще раз make menuconfig

6.Сборка тулчейна:

```
make toolchain/install -j$(nproc) V=s
```

7.Сборка прошивки:

```
make -j$(nproc) V=s
```

MAC-адрес

У платы нет заводского MAC-адреса: без сохранённого `ethaddr` U-Boot при каждой загрузке выдумывает случайный. При первой загрузке OpenWrt вычисляет MAC по CID SD-карты (без карты берёт адрес, выбранный U-Boot) и записывает его как `ethaddr` в окружение U-Boot: в `uboot_env.bin` на FAT-разделе карты и в раздел NAND `uboot_env`, если там есть корректное окружение без `ethaddr`. Уже сохранённый `ethaddr` не перезаписывается. Дальше U-Boot при каждой загрузке передаёт этот адрес ядру. Скрипт: `target/linux/zynq/base-files/etc/uci-defaults/15_antminer_s9_macaddr`.

Битстрим

Битстрим PL загружает U-Boot до старта ядра командой `fpga loadb`, которая сама разбирает заголовок файла `.bit` из Vivado; преобразовывать его в `.bin` не нужно. Сжатый gzip файл U-Boot распаковывает командой `unzip`.

- С SD-карты (`uenvcmd` в `uEnv.txt`): если на FAT-разделе есть `system.bit`, загружается он, иначе `system.bit.gz`. Если нет ни того, ни другого, U-Boot пишет `uEnv.txt: no system.bit or system.bit.gz, the PL stays unconfigured`, и ядро грузится без битстрима. Образ содержит `system.bit.gz` из `package/boot/uboot-antminer-s9-verified/files/`. Чтобы заменить битстрим без пересборки, положите на FAT-раздел свой `system.bit` (он приоритетнее) или замените `system.bit.gz`.
- Из NAND (`nandboot` в окружении U-Boot): раздел `fpga` (4 МиБ) читается целиком, формат определяется по первым байтам: `.bit` (`00 09 0f f0`) загружается сразу, gzip (`1f 8b`) распаковывается и загружается так же. Если раздел стёрт, U-Boot пишет `nandboot: no bitstream in fpga, the PL stays unconfigured`. Записать битстрим в NAND можно как есть, любой из двух файлов:

```
mkdir -p /tmp/sd && mount -t vfat /dev/mmcblk0p1 /tmp/sd
mtd write /tmp/sd/system.bit fpga
```

`nandboot` берётся из окружения U-Boot в разделе NAND `uboot_env`. Если там окружение прежней сборки (только gzip, без проверок), обновите в нём `nandboot` из нового `uboot_env.bin`, который ставится вместе с прошивкой:

```
echo "/usr/lib/uboot-antminer-s9-verified/uboot_env.bin 0x0 0x80000" > /tmp/new.config
echo "/dev/mtd$(grep '"uboot_env"' /proc/mtd | cut -d: -f1 | tr -d mtd) 0x0 0x80000 0x20000 4" > /tmp/nand.config
v=$(fw_printenv -n -c /tmp/new.config nandboot)
fw_setenv -c /tmp/nand.config nandboot "$v"
```

Сборка в GitHub Actions

Прошивку можно собрать без своей машины: workflow `.github/workflows/build.yml` собирает OpenWRT v23.05.6 с этим таргетом. Набор пакетов задаётся в `config/antminer_s9.diffconfig` (кроме таргета там включён веб-интерфейс LuCI). Чтобы сохранить свою конфигурацию из `make menuconfig`, выполните в каталоге openwrt `./scripts/diffconfig.sh > antminer_s9.diffconfig`, положите файл в каталог `config/` этого репозитория и закоммитьте.

- Ручной запуск: вкладка Actions → «Build OpenWRT 23.05 for Antminer S9» → Run workflow. Образ появится в артефактах запуска.
- Проверка в pull request: сборка запускается автоматически, если изменены `package/`, `target/`, `config/` или сам workflow.
- Релиз: отправьте тег, начинающийся с `v`, и образ будет выложен в GitHub Releases:

```
git tag v23.05.6-1
git push origin v23.05.6-1
```
