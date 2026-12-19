# Разработка Wasm-компонентов на Rust

Установка Rust начинается в Linux с обновления компонентов операционной системы:

```shell
sudo apt update && sudo apt upgrade -y
```

Установка **rustup** - утилиты обновления Rust:

```shell
sudo apt install rustup
```

Проверка версии утилиты обновления:

```shell
rustup --version
```

Установка компилятора и указание его в качестве default-ного:

```shell
rustup install stable
rustup default stable
```

Проверка установленный версий cargo и компилятора:

```shell
rustc --version
cargo --version
```

Также может потребоваться установика инструментов C++:

```shell
sudo apt install build-essential
```

Обновление инстументов для канала **stable**:

```shell
rustup update stable
```

Посмотреть, какие toolchain-ы установлены и какие есть обновления:

```shell
rustup show
```
