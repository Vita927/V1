### Лабораторная работа1

### Tutorial
### 1.Настройка переменных и рабочей директории

```bash
export GITHUB_USERNAME=Vita927
export GIST_TOKEN=<сохраненный_токен>
alias edit=nano
```
### 2.Создаем структуру папок
```
mkdir -p ${GITHUB_USERNAME}/workspace
cd ${GITHUB_USERNAME}/workspace
pwd
cd ..
pwd

mkdir -p workspace/tasks/
mkdir -p workspace/projects/
mkdir -p workspace/reports/
cd workspace
```
Результат:
созданы струкуры:
Vita927/workspace/tasks/
Vita927/workspace/projects/
Vita927/workspace/reports/

### 3.Установка Node.js(debian)
```
wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
tar -xf node-v6.11.5-linux-x64.tar.xz
rm -rf node-v6.11.5-linux-x64.tar.xz
mv node-v6.11.5-linux-x64 node
```
### 4.Добавляем Node.js в PATH
```
ls node/bin
echo ${PATH}
export PATH=${PATH}:`pwd`/node/bin
echo ${PATH}
```
### 5.Создаем активационный скрипт
```
mkdir scripts
cat > scripts/activate<<EOF
export PATH=\${PATH}:`pwd`/node/bin
EOF
source scripts/activate
```
### 6.Установка утилиты gist
```
gem install gist
```
### 7.Сохраниение токена для gist
```
(umask 0077 && echo ${GIST_TOKEN} > ~/.gist)
```
### Homework
### 1. Скачиваем библиотеку boost c помощью wget

```shell
wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz
```
Результат: файл успешно скачан в директорию

### 2. Разархивированиие в директорию ~/boost_1_69_0
Выполнение команды:
```shell
tar -xf boost_1_69_0.tar.gz -C ~/
```
Результат:создана директория с нужным содержимым(можем перепроверить ls -la ~/boost_1_69_0)

### 3.Подсчет количества файлов(без учета вложенных директорий)
```shell 
find ~/boost_1_69_0 -maxdepth 1 -type f | wc -l
```
Результат: 12
В корневой директории boost находится 12 файлов без учета вложенных папок

### 4.Подсчет количества файлов(с учетом вложенных директорий)
```shell
find ~/boost_1_69_0 -type f | wc -l
```
Результат: 61192

### 5.Подсчет .hpp .cpp и остальных файлов 
```shell
find ~/boost_1_69_0 -name '*.hpp' -type f | wc -l
find ~/boost_1_69_0 -name '*.cpp' -type f | wc -l
find ~/boost_1_69_0 -type f ! -name '*.hpp' ! -name '*.cpp' | wc -l
```
Результат:
HPP: 14912
CPP: 13774
Other: 32505

### 6.Поиск пустого файла any.hpp
```shell
find ~/boost_1_69_0 -name 'any.hpp'
```
Результат:путь файла
/home/vita/boost_1_69_0/boost/hana/fwd/any.hpp

### 7.Поиск файлова с упоминанием boost::asio

```shell 
grep -rl 'boost::asio' ~/boost_1_69_0
```
файлов получилось много,поэтому подсчитаем их количество
```shell
grep -rl 'boost::asio' ~/boost_1_69_0 | wc -l
```
Результат:1763

### 8.Компиляция Boost
Для более быстрой компиляции используем команды 
```shell
cd ~/boost_1_69_0
./bootstrap.sh
./b2
```
Результат:
появвилаась папка  bin.v2/ со скомпелированными файлами

### 9.Перенос статистических библиотек в ~/boost-libs

```shell
mkdir -p ~/boost-libs
find ~/boost_1_69_0 -name '*.a' -exec cp {} ~/boost-libs/ \;
```
Результат:вывод всех статистических библиотек формата .a

### 10.Подстчет дискового пространства каждого файла

```shell
du -sh ~/boost-libs/*
```
Результат:вывод множества пространств, в сумме 19М

### 11.Вывод топ 10 тяжелых библиотек
```shell
du -sh ~/boost-libs/* | sort -hr | head -10
```
Результат:
libbost_wave.a
libbost_regex.a
libbost_unit_test_framework.a
libbost_exec_monitor.a
и другие 