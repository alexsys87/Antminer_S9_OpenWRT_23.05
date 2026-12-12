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

Сборка в GitHub Actions

Прошивку можно собрать без своей машины: workflow `.github/workflows/build.yml` собирает OpenWRT v23.05.6 с этим таргетом. Набор пакетов задаётся в `config/antminer_s9.diffconfig` (кроме таргета там включён веб-интерфейс LuCI). Чтобы сохранить свою конфигурацию из `make menuconfig`, выполните в каталоге openwrt `./scripts/diffconfig.sh > antminer_s9.diffconfig`, положите файл в каталог `config/` этого репозитория и закоммитьте.

- Ручной запуск: вкладка Actions → «Build OpenWRT 23.05 for Antminer S9» → Run workflow. Образ появится в артефактах запуска.
- Проверка в pull request: сборка запускается автоматически, если изменены `package/`, `target/`, `config/` или сам workflow.
- Релиз: отправьте тег, начинающийся с `v`, и образ будет выложен в GitHub Releases:

```
git tag v23.05.6-1
git push origin v23.05.6-1
```
