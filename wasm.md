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

## Создание web-приложения, которое будет вызывать Rust-компонент

Web-приложение будет использовать Vite, что потребует установки Node.js:

```shell
sudo apt install nodejs
```

Далее в папке `pkg/` создаём подпапку web-сайта:

```shell
mkdir site
```

>ВНИМАНИЕ! На самом деле, нужно было создавать папки pkg и site на одном уровне. В статье на это указывается, но после инструкций о создании файлов

В папке site необходимо добавить четыре файла web-приложения:

```shell
cd site
touch package.json
touch index.html
touch main.js
touch vite.config.js
```

Файл "site/package.json" указывает наличие зависимости Vite:

```json
{
  "private": true,
  "type": "module",
  "scripts": { "dev": "vite", "build": "vite build" },
  "devDependencies": { "vite": "8.3.5" }
}
```

Минимальный HTML - находится в "site/index.html":

```html
<!doctype html>
<html lang="ru">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>hello, wasm-bindgen</title>
  </head>
  <body>
    <h1>hello, wasm-bindgen</h1>

    <label>
      Имя:
      <input id="name" value="World" />
    </label>
    <button id="go">greet()</button>

    <pre id="out">Ожидаем инициализацию...</pre>

    <script type="module" src="./main.js"></script>
  </body>
</html>
```

Привязка wasm-кода осуществляется в "site/main.js":

```js
import init, { greet, add } from "../pkg/hello_wasm.js";

const out = document.getElementById("out");
const nameInput = document.getElementById("name");
const go = document.getElementById("go");

await init();
out.textContent = `wasm initialized: ${add(2, 3)}`;

go.addEventListener("click", () => {
  out.textContent += `\n${greet(nameInput.value || "World")}`;
});
```

Дополнительные настройки в файле "site/vite.config.js":

```js
import { fileURLToPath } from "node:url";

export default {
  base: "./",
  server: { fs: { allow: [fileURLToPath(new URL("..", import.meta.url))] } },
};
```

Сборка приложения осуществляется с помощью **npm**, поставить который можно командой:

```shell
sudo apt install npm
```

Установка зависимостей и сборка проекта осуществляется из папки `pkg/`:

```shell
npm --prefix site install
npm --prefix site run build
npm --prefix site run dev
```

При сборке проекта возникла ошибка в файле `/pkg/site/main.js`. Причина ошибки - в разных структурах файлов. В конце статьи указывается, что site и pkg находятся на одном уровне, а я сделал site дочерним подкаталогов pkg.

Было в оригинальной статье:

```js
import init, { greet, add } from "../pkg/hello_wasm.js";
```

Корректировка с моей структурой:

```js
import init, { greet, add } from "../hello_wasm.js";
```

Выполнил сборку из папки `pkg/`:

```shell
npm --prefix site run build
```

Запускается приложение в отладочном режиме:

```shell
npm --prefix site run dev
```

Далее приложение можно окрыть в браузере и проверить взаимодействие.

## Зачем нужно запускать Wasm-модули в браузере

Стартовая точка приложения - всегда JavaScript, который может загрузить Wasm-модуль, передать ему доступные функции (callback), вызывать функции модуля.

Wasm-модуль содержит код и данные, а доступ к внешнему миру получает только через интерфейс, который даёт среда исполнения (host).

На практике Wasm чаще всего решает одну из нескольких задач:

- Переносит в веб существующую библиотеку или приложение, написанные не на JavaScript
- Выполняет интенсивные вычисления: обработку изображений, звука и видео, сжатие, визуализацию, симуляцию или криптографические операции
- На примере Blazor - реализует привычную конкретным программистам среду исполнения (.NET Core) и язык программирования (C#) для разработки Web-приложений
