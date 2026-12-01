# GITES_TRANSFER
# GITES_TRANSFER

Программа для передачи файлов между компьютерами по локальной сети Wi-Fi.

## Требования
- Kali Linux или другой Linux
- CMake
- C++ компилятор
- Qt6 (Widgets и Network)

## Установка зависимостей

```bash
sudo apt update
sudo apt install build-essential cmake qt6-base-dev git -y
```

## Сборка и запуск

```bash
git clone https://github.com/USERNAME/GITES_TRANSFER.git
cd GITES_TRANSFER
cmake -S . -B build
cmake --build build
./build/GITES_TRANSFER
```
