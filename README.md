# Test framework for Picodata plugins

[![CI](https://github.com/picodata/picotest/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/picodata/picotest/actions/workflows/build-and-test.yml)

- [Test framework for Picodata plugins](#test-framework-for-picodata-plugins)
  - [Описание](#описание)
  - [Совместимость с Picodata](#совместимость-с-picodata)
  - [Совместимость с Pike](#совместимость-с-pike)
  - [Интеграционное тестирование](#интеграционное-тестирование)
    - [Использование `#[picotest]`](#использование-picotest)
    - [Переменные окружения](#переменные-окружения)
      - [`WAIT_VSHARD_DISCOVERY`](#wait_vshard_discovery)
      - [`PICODATA_PATH`](#picodata_path)
      - [`TOPOLOGY_PATH`](#topology_path)
      - [`PLUGIN_PATH`](#plugin_path)
    - [Логирование](#логирование)
    - [Файлы логов кластера](#файлы-логов-кластера)
    - [Совместимость с `rstest`](#совместимость-с-rstest)
    - [Несколько кластеров с разными топологиями](#несколько-кластеров-с-разными-топологиями)
    - [Применение конфигурации плагина к запущенному кластеру Picodata](#применение-конфигурации-плагина-к-запущенному-кластеру-picodata)
  - [Модульное тестирование](#модульное-тестирование)
    - [Требования к конфигурации](#требования-к-конфигурации)
    - [Примеры использования](#примеры-использования)
    - [Запуск тестов](#запуск-тестов)
    - [Ограничения](#ограничения)
  - [Тестирование крейтов, использующих рантайм Пикодаты](#тестирование-крейтов-использующих-рантайм-пикодаты)
    - [Пример](#пример)
  - [Управление кластером в Picotest](#управление-кластером-в-picotest)
    - [Структура файлов плагина](#структура-файлов-плагина)
    - [Создание кластера вручную](#создание-кластера-вручную)
  - [Покрытие кода](#покрытие-кода)
  - [Подключение по Postrges протоколу](#подключение-по-postrges-протоколу)
  - [Тестирование RPC ручек плагина](#тестирование-rpc-ручек-плагина)
  - [Покдлючение к admin консоли и выполнение sql/lua](#покдлючение-к-admin-консоли-и-выполнение-sqllua)
  - [Управление инстансами кластера](#управление-инстансами-кластера)
    - [Пример использования](#пример-использования)

## Описание

**Picotest** - это фреймворк для тестирования плагинов, созданных в окружении [`pike`](https://github.com/picodata/pike).

Для использования **Picotest** требуется выполнить следующие действия:

- Установить [pike](https://crates.io/crates/picodata-pike):

```bash
cargo install picodata-pike
```

- Добавить зависимости в `Cargo.toml` плагина:

```bash
cargo add --dev picotest
cargo add --dev rstest
```

- Для [юнит-тестов](#модульное-тестирование) дополнительно добавить макрос в обычные зависимости:

```bash
cargo add picotest_macros
```

## Совместимость с Picodata

|     Picotest    |    Picodata     |
|-----------------|-----------------|
| >= 1.4.0        | 25.2.1          |
| >= 1.4.0        | 25.1.2          |
| < 1.4.0         | 25.1.1          |
| < 1.4.0         | 25.1.1          |
| >= 2.0.0        | 26.1.2          |
| >= 3.0.0        | 26.1.2          |

## Совместимость с Pike

Таблица внизу отражает совместимость **Picotest**'a с плагинами, в которых установлена конкретная версия **Pike**'a.

Например, **Picotest**, начиная с релиза **3.0.0** работает с **Pike**'ом старше **5.0.0**.

|     Picotest    |      Pike       |
|-----------------|-----------------|
|  < 3.0.0        | 1.0.0 - 4.0.2   |
| >= 3.0.0        | 5.0.0           |


## Интеграционное тестирование

Интеграционные тесты предназначены для тестирования публичного интерфейса компонентов кластера.
Для написания интеграционных тестов необходимо добавить [#[picotest]](#использование-picotest) к функции или модулю как показано [здесь](#использование-picotest).

Каждый интеграционный тест исполняется в отдельном процессе и никак не зависит от запущенного кластера. Пользователю предлагается использовать
эти группы тестов как **сценарии взаимодействия с удаленным кластером** через доступные порты, эндпоинты и любые другие публичные точки доступа.

Например, тест может отправлять HTTP запрос напрямую на конкретный URL, который "слушает" инстанс кластера.

```mermaid
graph TD;
    A[picotest process] -->|sends HTTP request| C[Cluster];

    subgraph Picodata Cluster
        direction TB
        C[Instance 1]
        D[Instance 2]
        E[Instance 3]
    end
```

```rust
#[picotest]
fn test_hello_http_request() {
    // Допустим, что на инстансе кластера развернут HTTP сервер, который
    // имеет обработчик URLа, в который мы стучимся ниже.
    // Адрес инстанса нужно брать из кластера: у каждого кластера он свой.
    let url = format!("http://{}/api/v1/hello", cluster.main().http_addr());
    let client = reqwest::blocking::Client::builder()
        .build()
        .unwrap();

    let res = client.post(&url).send().unwrap();
    assert_eq!(res.status(), 200);
}
```

**Важно понимать**, что в коде таких тестов _любое использование примитивов из окружения Пикодаты не представляется возможным_, поскольку такие тесты
компилируются в обычный исполняемый файл средствами компилятора Rust без каких-либо специфичных для Tarantool рантайма зависимостей.

Если необходимо протестировать конкретный функционал "внутри" кластера, который требует Tarantool runtime, то можно воспользоваться окружением [юнит-тестов](#модульное-тестирование).

### Использование `#[picotest]`

Макрос `#[picotest]` используется для написания интеграционных тестов и может применяться как к функциям, так и к модулям.
При использовании макроса на модуле, Picotest автоматически пометит все функции модуля, названия которых начинаются с `test_`, как [`rstest`](https://github.com/la10736/rstest)-функции.

```rust
use picotest::*;

#[picotest]
mod test_mod {

    fn test_foo() {
        assert_eq!("foo", "foo");
    }

    fn test_bar() {
        assert_eq!("bar", "bar");
    }
}
```

### Переменные окружения

#### `WAIT_VSHARD_DISCOVERY`

- **Описание**: управляет ожиданием инициализация vshard'a и завершением решардинга. Если включено, то после старта инстансов в кластере пикотест будет ждать завершения решардинга и синхронизации состояний инстансов с vshard'ом
- **Допустимые значения**: `true` / `false`
- **Значение по умолчанию**: `true`

#### 'PICODATA_PATH'

- **Описание**: путь к исполняемому файлу picodata, который будет использоваться для запуска тестового кластера.
- **Допустимые значения**: абсолютный или относительный путь к бинарному файлу picodata
- **Значение по умолчанию**: picodata из PATH

#### 'TOPOLOGY_PATH'

- **Описание**: путь к файлу топологии, который будет использоваться вместо стандартного topology.toml в корне плагина
- **Допустимые значения**: абсолютный или относительный путь к файлу топологии
- **Значение по умолчанию**: topology.toml в корне плагина

#### 'PLUGIN_PATH'

- **Описание**: путь к корню плагина (директория с `Cargo.toml` / `topology.toml`). Если задан, используется вместо автопоиска вверх от `CARGO_MANIFEST_DIR`. Нужен в основном когда тесты запускаются не из workspace плагина.
- **Допустимые значения**: абсолютный или относительный путь к директории плагина
- **Значение по умолчанию**: автопоиск `topology.toml` от `CARGO_MANIFEST_DIR`

### Логирование

При старте кластера инициализируется [`env_logger`](https://docs.rs/env_logger), который читает переменную `RUST_LOG`.

Примеры запуска:

```bash
RUST_LOG=debug,pike=debug,picotest_helpers=debug cargo test -- --nocapture

RUST_LOG=pike=debug cargo test -- --nocapture
```

### Файлы логов кластера

Pike дублирует вывод инстансов в файлы на диске (независимо от `RUST_LOG`):

```text
{корень_плагина}/{data_dir}/cluster/{имя_инстанса}/picodata.log
```


### Совместимость с `rstest`

Макрос `#[picotest]` является оберткой над [`rstest`](https://github.com/la10736/rstest), поэтому поддерживает использование:
[`fixture`](https://docs.rs/rstest/latest/rstest/attr.fixture.html).
[`once`](https://docs.rs/rstest/latest/rstest/attr.fixture.html#once-fixture)
[`case`](https://docs.rs/rstest/latest/rstest/attr.rstest.html#test-parametrized-cases)

```rust
use picotest::picotest;

#[picotest]
mod test_mod {
    #[fixture]
    fn foo() -> String {
        "foo".to_string()
    }

    #[fixture]
    #[once]
    fn bar() -> String {
        "bar".to_string()
    }

    fn test_foo(foo: String) {
        assert_eq!(foo, "foo".to_string());
    }

    fn test_bar(bar: String) {
        assert_eq!(bar, "bar".to_string());
    }

    fn test_foo_bar(foo: String, bar: String) {
        assert_ne!(foo, bar);
    }

    #[case(0, 0)]
    #[case(1, 1)]
    #[case(2, 1)]
    #[case(3, 2)]
    #[case(4, 3)]
    fn test_fibonacci(#[case] input: u32, #[case] expected: u32) {
        assert_eq!(expected, fibonacci(input))
    }
```

### Несколько кластеров с разными топологиями

По умолчанию все тесты запускаются на одном кластере `cluster` с топологией из `topology.toml`.
С помощью фикстуры `cluster`, принимающей `TopologyPath`, можно
поднять кластер с альтернативной топологией. Путь указывается относительно
корневой директории плагина; значение по умолчанию, `TopologyPath::default()`, соответствует
`topology.toml` в корне плагина.

```rust
use picotest::*;

#[fixture]
fn single_node() -> &'static Cluster {
    cluster("topologies/single_node.toml".into())
}

#[picotest]
mod single_node_tests {
    fn test_instances(single_node: &Cluster) {
        assert_eq!(single_node.instances().len(), 1);
    }
}
```

Кластер создаётся при первом обращении и переиспользуется всеми тестами с такой же топологией
(`cluster` с одинаковой топологией возвращает один и тот же кластер).
Кластеры с разными топологиями работают одновременно, поэтому тесты на них выполняются параллельно.

Чтобы кластеры не мешали друг другу, каждый получает собственный адрес из подсети `127.0.0.0/8`
(`127.0.0.1`, `127.0.0.2` и так далее) со стандартными портами. Адреса не пересекаются и между
процессами, поэтому тесты можно запускать параллельно в нескольких процессах, например через `cargo nextest`.

Адрес инстанса не следует задавать в тесте вручную, его нужно получать из кластера:

```rust
#[picotest]
fn test_http_request(single_node: &Cluster) {
    let instance = single_node.main();

    instance.http_addr();            // адрес HTTP сервера, например 127.0.0.2:8001
    instance.pg_addr();              // адрес для подключения по Postgres протоколу
    instance.pg_connection_string(); // строка подключения по Postgres протоколу
    instance.bin_addr();             // адрес для подключения по iproto
    single_node.host();              // адрес, на котором работают все инстансы кластера
}
```

Если на машине доступен только адрес `127.0.0.1`, следующие кластеры
запускаются на нём же со сдвигом портов на 100, 200 и так далее.

Если в разделе `enviroment` топологии заданы `PICODATA_IPROTO_LISTEN`, `PICODATA_HTTP_LISTEN`
или `PICODATA_PG_LISTEN`, Picodata слушает на адресах из топологии. Кластер с такой топологией
всегда занимает `127.0.0.1` со стандартными портами. Если порты на этом адресе заняты,
запуск завершается ошибкой, а при создании кластера в любом случае пишется предупреждение.

### Применение конфигурации плагина к запущенному кластеру Picodata

Picotest позволяет менять конфигурацию сервисов плагина во время исполнения интеграционного теста.

Изменение конфигурации происходит с помощью метода [Cluster::apply_config](https://docs.rs/picotest/latest/picotest/struct.Cluster.html#method.apply_config),
который доступен при использовании макроса [#[picotest]](#использование-picotest).

Формат конфигурации должен соответствовать маппингу YAML, заданному в [plugin_config.yaml](https://github.com/picodata/pike?tab=readme-ov-file#config-apply).

**Пример:**

Допустим конфигурация плагина с одним сервисом "router" задана следующим образом:

```yaml
router:
    rpc_endpoint: "/hello"
    max_rpc_message_size_bytes: 1024
    max_rpc_message_queue_size: 2048
```

Тогда интеграционный тест, изменяющий данную конфигурацию, может выглядеть следующим образом:

```rust
#[picotest]
fn test_apply_plugin() {
    // 1. Assemble YAML string.

    let plugin_config_yaml = r#"
        router:
            rpc_endpoint: "/test"
            max_rpc_message_size_bytes: 128
            max_rpc_message_queue_size: 32
        "#;

    let plugin_config: PluginConfigMap = 
        serde_norway::from_str(plugin_config_yaml).unwrap();

    // 2. Apply config to the running cluster instance.

    cluster // implicitly created variable by picotest magic
        .apply_config(plugin_config)
        .expect("Failed to apply config");

    // Callback Serivce::on_config_change should've been already
    // called at this point.
}
```

Подробнее в описании метода [Cluster::apply_config](https://docs.rs/picotest/latest/picotest/struct.Cluster.html#method.apply_config).

## Модульное тестирование

Юнит-тестирование (или модульное тестирование) предназначено для проверки отдельных, изолированных частей кода **внутри кластера**.
Такие тесты необходимы, когда верифицируется код, использующий зависимости рантайма Пикодаты.

Picotest исполняет код юнит-тестов в окружении одного из инстансов Пикодаты.

```mermaid
graph TD;
    subgraph Picodata Instance
        direction TB
        C[Tarantool runtime]
        D[picotest unit]
    end
```

Для написания юнит-тестов необходимо добавить атрибут `#[picotest_unit]` как показано в [примерах использования](#примеры-использования).

### Требования к конфигурации

Для работы юнит-тестов крейт должен быть объявлен как библиотека с поддержкой динамической линковки.

В `Cargo.toml` пакета необходимо указать:

```toml
[lib]
crate-type = ["cdylib"]
```

### Подключение зависимостей

Юнит-тесты объявляются в коде библиотеки (`src/`), который собирается и без `cargo test`. Поэтому макрос `#[picotest_unit]` должен быть доступен в обычной сборке, а сам Picotest нужен только тестам:

```toml
[dependencies]
picotest_macros = "4"

[dev-dependencies]
picotest = "4"
```

В коде библиотеки макрос импортируется из `picotest_macros`:

```rust
use picotest_macros::picotest_unit;
```

`picotest_macros` — процедурный макрос: он работает только во время компиляции и в библиотеку плагина не попадает. Весь рантайм Picotest (pike, клиент кластера и их зависимости) остаётся в тестовой сборке. Версии `picotest_macros` и `picotest` должны совпадать.

### Примеры использования

```rust
use picotest_macros::picotest_unit;

#[picotest_unit]
fn test_my_http_query() {
    let http_client = fibreq::ClientBuilder::new().build();

    let http_request = http_client.get("http://example.com").unwrap();
    let http_response = http_request.send().unwrap();

    assert!(http_response.status() == http_types::StatusCode::Ok);
}
```

### Запуск тестов

Тесты запускаются через интерфейс cargo test:

```sh
cargo test
```

Профиль сборки плагина наследуется от профиля, в котором собраны тесты. Чтобы запустить тесты на релизной сборке плагина:

```sh
cargo test --release
```

Юнит-тесты выполняются только в debug-сборке (при включённых `debug_assertions`). В release-сборку тела тестов не попадают, поэтому `cargo build --release` и `cargo pike plugin pack` собирают библиотеку без них. При запуске `cargo test --release` юнит-тесты отсутствуют в списке тестов, интеграционные тесты `#[picotest]` при этом выполняются как обычно.

Тесты одного тестового бинаря выполняются параллельно в одном инстансе и делят его глобальное состояние. Если тесты меняют глобальное состояние инстанса (например, настройки логгера) и уступают управление другим файберам, их нужно выполнять последовательно. Например, с помощью атрибута `#[serial]` из крейта [`serial_test`](https://crates.io/crates/serial_test):

```rust
use serial_test::serial;

#[picotest_unit]
#[serial]
fn test_changes_logger_format() {}
```

### Ограничения

1. `#[picotest_unit]` не может использоваться в модуле под `#[cfg(test)]`.

Пример **неверного** использования макроса:

```rust
#[cfg(test)]
mod tests {
    #[picotest_unit]
    fn test_declared_under_test_cfg() {}
}
```

Пример верного использования макроса:

```rust
mod tests {

    #[picotest_unit]
    fn test_is_NOT_declared_under_test_cfg() {}
}
```

По скольку каждый юнит-тест компилируется и линкуется в динамическую библиотеку плагина (см. [Структура плагина](https://docs.picodata.io/picodata/latest/architecture/plugins/#structure)), он не должен быть задан в конфигурации, отличной от debug. В противном случае при сборке тестов они будут проигнорированы компилятором.

2. `#[picotest_unit]` не может использоваться совместно с другими [атрибутами](https://doc.rust-lang.org/rustc/tests/index.html#test-attributes).

Все атрибуты используемые совместно с макросом `#[picotest_unit]` будут отброшены.

В примере ниже `#[should_panic]` будет отброшен в процессе компиляции.

```rust
#[should_panic]
#[picotest_unit]
fn test_will_ignore_should_panic_attribute() {}
```

3. `#[picotest_unit]` не может использоваться в каталоге `tests/`.

Тесты размещаются в библиотеке крейта (`src/`): тестовая функция должна попасть в динамическую библиотеку.

## Тестирование крейтов, использующих рантайм Пикодаты

Помимо плагинов, Picotest позволяет тестировать крейты, которым требуется рантайм Пикодаты. В этом случае
доступно только [модульное тестирование](#модульное-тестирование) с помощью `#[picotest_unit]`.
Если `topology.toml` не найден ни в каталоге крейта, ни в его родительских каталогах, а также не задана переменная [`PLUGIN_PATH`](#plugin_path), Picotest автоматически переключается в режим тестирования крейта. В этом режиме Picotest сам собирает библиотеку крейта (`cargo build --lib`) в профиле тестов и запускает кластер из одного инстанса Пикодаты без плагинов.

В целом юнит-тесты для крейтов пишутся и запускаются так же, как и для плагинов (см. [Требования к конфигурации](#требования-к-конфигурации), [Запуск тестов](#запуск-тестов) и [Ограничения](#ограничения)).

### Пример

```rust
// src/lib.rs

mod tests {
    use picotest::picotest_unit;

    #[picotest_unit]
    fn test_runs_inside_picodata() {
        // Код теста выполняется в инстансе Пикодаты
        // и имеет доступ к её рантайму.
    }
}
```

```sh
cargo test
```

## Управление кластером в Picotest

Picotest обеспечивает полную изоляцию тестовых окружений за счет автоматического управления жизненным циклом кластера.

При написании тестов предлагается придерживаться следующей структуры файлов в проекте плагина.

### Структура файлов плагина

```bash
single_crate_plugin/
├── Cargo.toml
├── picodata.yaml
├── topology.toml    # <--- Файл топологии плагина.
│
├── src/             # <--- Директория с кодом плагина и юнит-тестами.
│   └── lib.rs
│
└── tests/           # <--- Отдельный крейт с интеграционными тестами.
    ├── common/      # <--- Вспомогательные функции и модули.
    │   └── mod.rs
    ├── tests1.rs    # <-- Отдельный файл для интеграционных тестов.
    ├── tests2.rs
    ├── ....
    └── testsN.rs
```

Важно учитывать, что Picotest создает отдельный кластер для каждого исполняемого файла:

- При написании **юнит-тестов** будет развёрнут один кластер в пределах одного крейта;
- При написании **интеграционных тестов** кластер будет изолирован в пределах одного файла, поскольку
    каждый `.rs` файл в `tests/` компилируется как самостоятельный исполняемый модуль.

Таким образом, в вышеописанной структуре файлов каждый файл test1.rs - testN.rs получит свой кластер, а
все юнит-тесты из `src/` будут бежать на одном и том же single-node кластере.

### Создание кластера вручную

Picotest позволяет создавать и удалять кластер без использования макроса [#[picotest]](#использование-picotest).

```rust
use rstest::rstest;

#[rstest]
fn test_without_picotest_macro() {
    let cluster = picotest::cluster(".", 0);
    assert!(cluster.path == ".");
}
```

## Покрытие кода

Picotest позволяет измерить покрытие кода плагина тестами (как `#[picotest]`, так и `#[picotest_unit]`).

Для сбора и отчёта используется [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov):

```bash
cargo install cargo-llvm-cov
rustup component add llvm-tools
```

### Запуск

```bash
cargo llvm-cov test --no-report

cargo llvm-cov report
cargo llvm-cov report --html
```

Для чистоты отчёта можно скрыть код зависимостей и самого Picotest, отфильтровав их с помощью флага
`--ignore-filename-regex` при генерации отчёта.

### Запуск без `cargo-llvm-cov`

Можно вручную использовать `llvm-profdata` и `llvm-cov`:

```bash
export RUSTFLAGS="-C instrument-coverage"
export LLVM_PROFILE_FILE="$PWD/tmp/cov/p-%p-%m.profraw"
cargo test

LLVM_BIN=$(rustc --print sysroot)/lib/rustlib/$(rustc -vV | sed -n 's/host: //p')/bin
$LLVM_BIN/llvm-profdata merge -sparse tmp/cov/*.profraw -o tmp/cov/all.profdata
$LLVM_BIN/llvm-cov report target/debug/lib<имя_плагина>.so -instr-profile=tmp/cov/all.profdata
```

Примечание: если инстанс выйдет за таймаут после `SIGTERM`, он будет убит `SIGKILL`, и его покрытие потеряется.

## Подключение по Postrges протоколу

Picotest при запуске создаст дополнительного пользователя и назначит права на создание таблиц

```
User: Picotest
Password: Pic0test
```

Пример использования pgproto

```rust
use picotest::*;
use postgres::{Client, NoTls};

#[derive(Debug, PartialEq, Eq)]
struct User {
    id: i64,
    name: String,
    last_name: String,
}

#[picotest]
fn test_pg_connection() {
    let mut client = Client::connect(&cluster.main().pg_connection_string(), NoTls).unwrap();
    client
        .execute(
            "
            CREATE TABLE IF NOT EXISTS users (
            Id INT PRIMARY KEY,
            Name VARCHAR(50) NOT NULL,
            LastName VARCHAR(50) NOT NULL
        )",
            &[],
        )
        .unwrap();

    let user = User {
        id: 1,
        name: "Picotest".into(),
        last_name: "Picotest".into(),
    };

    client
        .execute(
            &format!(
                "INSERT INTO users (Id, Name, LastName) VALUES ({}, '{}', '{}')",
                user.id, user.name, user.last_name
            ),
            &[],
        )
        .unwrap();

    let users = client
        .query("SELECT Id, Name, LastName FROM users", &[])
        .unwrap()
        .iter()
        .map(|row| User {
            id: row.get("id"),
            name: row.get("Name"),
            last_name: row.get("LastName"),
        })
        .collect::<Vec<_>>();

    assert_eq!(users.len(), 1);

    let pg_user = users.first().unwrap();
    assert_eq!(&user, pg_user);
}
```

## Тестирование RPC ручек плагина

Для тестирования RPC ручек плагинов, предлагается использовать функцию `PicotestInstance::execute_rpc`, вызванную на конкретном инстансе, на котором задан RPC endpoint.

Аргументы функции:

- plugin_name - имя плагина
- path - имя эндпоинта, например ```/test```
- service_name - имя сервиса, например ```main```
- plugin_version - версия плагина, например ```0.1.0```
- input - тело запроса, например структура ```User { ... }```

Тип тела запроса и возвращаемого значения определяется через шаблонные параметры.

Для тестов необходим асинхронный рантайм, поэтому необходимо указать макрос ```#[tokio::test]``` и добавить к самому тесту модификатор ```async```.

Пример теста:

```rust
#[derive(Serialize, Deserialize, Debug)]
pub struct User {
    name: String,
}

#[derive(Serialize, Deserialize, Debug)]
pub struct ExampleResponse {
    rpc_hello_response: String,
}

#[tokio::test]
#[picotest]
async fn test_rpc_handle() {
    let user_to_send = User {
        name: "Dodo".to_string(),
    };

    let tnt_response = cluster
        .main()
        .execute_rpc::<User, ExampleResponse>(
            "test_plugin",
            "/greetings_rpc",
            "main",
            "0.1.0",
            &user_to_send,
        )
        .await
        .unwrap();

    assert_eq!(
        tnt_response.rpc_hello_response,
        "Hello Dodo, long time no see."
    );
}
```

## Покдлючение к admin консоли и выполнение sql/lua

Для выполнения кода из консоли администратора на первом инстансе воспользуйтесь:

```rust
#[picotest]
fn test_query() {
    cluster.run_sql("SELECT * FROM users"); // Выполнение SQL запроса
    cluster.run_lua("box.space.users:select()"); // Выполнение LUA кода
}
```

Если существует необходимость выполнить скрипт на любом другом инстансе:

```rust
#[picotest]
fn test_run_query_on_instance() {
    cluster.instances[1].run_sql("SELECT * FROM users");
    cluster.instances[2].run_lua("box.space.users:select()");
}
```

## Управление экземплярами кластера

Экземпляр из кластера можно остановить, запустить, перезапустить или исключить
с помощью методов `stop_instance`, `start_instance`, `restart_instance`
и `expel_instance` соответственно. Проверить, запущен ли инстанс,
можно методом `is_running`.

### Пример использования

```rust
#[picotest]
fn test_instance_lifecycle() {
    let instances = cluster.instances();

    cluster.stop_instance(&instances[1]).unwrap();
    assert!(!instances[1].is_running());

    cluster.start_instance(&instances[1]).unwrap();
    cluster.restart_instance(&instances[1]).unwrap();
    assert!(instances[1].is_running());

    // force = true: исключаем работающий инстанс
    cluster.expel_instance(&instances[2], true).unwrap();
}
```
