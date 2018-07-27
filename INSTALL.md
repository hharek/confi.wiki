# Установка
Библиотека не использует сторонние библиотеки достаточно компилятора Си.

## Сборка через CMake 
Необходима версия CMake ***3.7*** и выше.
```
$ git clone https://github.com/hharek/confi.git .
$ cmake .
$ make
```
## Сборка через GCC
```
$ git clone https://github.com/hharek/confi.git .
$ gcc -c -Wall -Werror -fpic confi.c
$ gcc -shared -o libconfi.so confi.o
```
После сборки получим so-библиотеку ***libconfi.so***.

## Установка
Далее можно просто скопировать заголовочный файл (***confi.h***) и саму библиотеку (***libconfi.so***) в папку с вашей программой.
```
$ cp confi.h libconfi.so /opt/my_app
```
Или же можно установить напрямую в систему (если устанавливали через cmake). Файлы ***confi.h*** и ***libconfi.so*** переместятся в ***include*** и ***lib*** папку системы.
```
# make install
```
# Использование
Необходимо подключить файл ***confi.h*** в своей программе и далее произвести сборку.
```
$ gcc -Wall -o main main.c -lconfi
```