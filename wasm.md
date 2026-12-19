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

## Создание минимального проекта для Wasm-компонента

Дальнейшие материалы базируются на статье [WebAssembly изнутри. Часть 1: запускаем Rust в браузере с wasm-bindgen и без него](https://habr.com/ru/companies/dalee_group/articles/1118422/) by arh11msn.

Необходимо добавить toolchain для Wasm:

```shell
rustup target add wasm32-unknown-unknown
```

Создание проекта выглядит следующим образом:

```shell
cargo new hello-bindgen --lib --name hello_wasm
cd hello-bindgen
cargo add wasm-bindgen
```

Далее в "Cargo.toml" необходимо добавить ссылки на необходимые нам библиотеки (крэйты):

```
[lib]
crate-type = ["cdylib", "rlib"]
```

Реализация простого компонента может выглядеть следующим образом (файл "src/lib.rs"):

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);
}

#[wasm_bindgen(start)]
pub fn run() {
    log("hello_wasm module initialized");
}

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("Привет, {name}! Модуль на Rust 🦀")
}

#[wasm_bindgen]
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

Также в конец файла "src/lib.rs" можно добавить короткий модульный тест:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn calls_public_api() {
        assert_eq!(add(2, 3), 5);
        assert!(greet("Wasm").contains("Wasm"));
    }
}
```

Сборка проекта и выполнение модульных тестов осуществляется командой cargo:

```shell
cargo test
```

Результат выполнения на моей домашней машине:

```shell
running 1 test
test tests::calls_public_api ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

## Сборка Wasm-пакета

Далее необходимо установить Wasm-пакет. Статье указывается на необходимость использования версии 0.15.0:

```shell
cargo install wasm-pack --version 0.15.0 --locked
```

Однако я использовал команду без указания версии:

```shell
cargo install wasm-pack --locked
```

В моём случае установилась версия 0.15.2:

```shell
  Installing /home/developer/.cargo/bin/wasm-pack
   Installed package `wasm-pack v0.15.2` (executable `wasm-pack`)
```

Сборка пакета, который может быть загружен браузером осуществляется командой:

```shell
wasm-pack build --target web
```

>Следует заметить, что пакет устанавливается в папку `.cargo` и терминал ОС не видит этот файл - нужно либо включать путь в глобальный путь, либо указывать полный путь для запуска утилиты.

В моём случае, лог сборки выглядит следующим образом:

```
[INFO]: ⬇️  Installing wasm-bindgen...
[INFO]: Optimizing wasm binaries with `wasm-opt`...
[INFO]: Optional fields missing from Cargo.toml: 'description', 'repository', and 'license'. These are not necessary, but recommended
[INFO]: ✨   Done in 52.79s
[INFO]: 📦   Your wasm pkg is ready to publish at /home/developer/projects/hello-bindgen/pkg.
```

Результы сборки находятся в папке `pkg/`:

- pkg/hello_wasm_bg.wasm — исполняемый Core-модуль WebAssembly
- pkg/hello_wasm.js — ESM-модуль со связующим кодом для загрузки, инициализации и адаптации вызовов
- pkg/hello_wasm.d.ts — объявления типов TypeScript для публичного JavaScript API

Суффикс bg означает внутренний бинарник пакета. JavaScript-код приложения будет импортировать hellowasm.js, и уже связующий код загрузит `.wasm`.
