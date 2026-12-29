# blood-jsonschema

[English](README.md) · **Русский**

Валидатор [JSON Schema](https://json-schema.org/) draft 2020-12 для [Blood](https://github.com/anomalyco/blood). Схема компилируется один раз. Документы `std.json.Value` проверяются по ней, и о каждом нарушении сообщается, где оно в данных и какое ключевое слово его отвергло. Чистый Blood: без FFI, без `unsafe`, без возможностей (`caps: []`).

Библиотека закрывает пробел в пакетах самого Blood. `pkg/mcp` проверяет у схемы только `"type": "object"`. `pkg/http` пишет документы OpenAPI 3.1 со схемами draft 2020-12, но ничего по ним не проверяет.

> **Статус: 0.1.** Проходит официальный [JSON-Schema-Test-Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite) для draft 2020-12: 2425 тестов проходят, 0 падает. Три необязательных теста — известные пробелы (см. [Соответствие стандарту](#соответствие-стандарту)).

## Установка

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "jsonschema", source: .Git { url: "https://github.com/Miskoto/blood-jsonschema.git", tag: "v0.1.0", path: "jsonschema" }, caps: [] }
    ]
}
```

Затем выполните `blood pkg lock`. Единственная зависимость — пакет `regex` из самого Blood.

## Проверка

```blood
namespace app

pub fn main() fails { jsonschema.Error } {
    provide { std.sys.Host } {
        let schema = jsonschema.compile_text(r#"{
            "type": "object",
            "properties": {
                "name": { "type": "string", "minLength": 1 },
                "age":  { "type": "integer", "minimum": 0 }
            },
            "required": ["name"],
            "additionalProperties": false
        }"#)?

        let report = schema.validate_text(r#"{ "age": -1, "admin": true }"#)?
        if !report.valid {
            for v in report.errors { std.sys.Stdio.eprintln("${v}") }
        }
    }
}
```

выведет

```
(root): missing property `name` [#/required]
/age: -1 is less than the minimum [#/properties/age/minimum]
/admin: property `admin` is not allowed [#/additionalProperties]
```

У каждого `Violation` есть три поля. `instance` — JSON Pointer на место в данных. `keyword` — место в схеме того ключевого слова, которое отвергло значение. `message` — причина.

## API

| | |
|---|---|
| `compile(schema: std.json.Value) -> Schema` | Компиляция с `Options` по умолчанию. Все `$ref` разрешаются сразу, поэтому скомпилированная схема уже не упадёт из-за отсутствующей ссылки. |
| `compile_text(schema: str) -> Schema` | То же из JSON-текста. |
| `compile_with(schema, documents: Vec<(str, std.json.Value)>, options: Options) -> Schema` | `documents` — другие схемы, на которые может указывать `$ref`, каждая под своим абсолютным URI, будто скачана оттуда. Документ компилируется, только когда на него кто-то ссылается. |
| `Schema.validate(v) -> Report` | `valid`, не больше `max_errors` нарушений, и `truncated`, если нашлось больше. |
| `Schema.is_valid(v) -> bool` | Останавливается на первой ошибке. |
| `Schema.validate_text(text: str) -> Report` | Разбирает JSON и проверяет. |
| `parse_json(text: str) -> std.json.Value` | JSON-текст; отвергает объект, где где-либо повторяется ключ (см. ниже). |
| `json_equal(a, b) -> bool` | Равенство в смысле JSON Schema: `1` равно `1.0`, порядок полей не важен. |

Компиляция падает с `jsonschema.Error { kind, at, detail }`, где `kind` — одно из:

- `InvalidSchema`: не годится для 2020-12, например `"type": "strin"`, `"minimum": "1"` или `"required": ["a", "a"]`.
- `UnresolvedRef`: ссылка в никуда — ни в схеме, ни в `documents`.
- `UnsupportedPattern`: регулярное выражение, которое не может выполнить движок с линейным временем (lookaround, обратные ссылки).
- `Unsupported`: неизвестная `$schema` или метасхема, требующая словаря, которого здесь нет.
- `TooLarge`: превышен лимит.
- `InvalidJson`: не JSON-текст или повтор ключа.

### Options

| Поле | По умолчанию | |
|---|---|---|
| `max_depth` | `128` | Наибольшая вложенность подсхем, вычисляемых одновременно. Каждый переход по `$ref` тоже считается. |
| `max_steps` | `1000000` | Наибольшее число вычислений подсхем на один документ. |
| `max_errors` | `32` | Сколько нарушений хранить в отчёте. |
| `assert_formats` | `false` | Проверять `format`. В draft 2020-12 это аннотация, пока проверку не попросили. |

## Безопасно по умолчанию

Валидатор рассчитан на проверку данных от людей и программ, которым вы не доверяете:

- **Ничего не скачивается.** `$ref` разрешается только внутри схемы или в переданном вами документе. Неразрешённая ссылка — ошибка компиляции, а не сетевой запрос.
- **Каждая проверка ограничена.** Если достигнут `max_depth` или `max_steps`, документ считается *невалидным*, и нарушение говорит, какой лимит сработал. Это закрывает и схемы, рекурсивно ссылающиеся на себя, и схемы с экспоненциальным ветвлением. Сравнения для `enum`, `const` и `uniqueItems` останавливаются на глубине вложенности 256 и тоже дают «невалидно».
- **Шаблоны работают за линейное время.** `pattern` и `patternProperties` идут через DFA/Pike-движок regex из Blood. Шаблон, которому нужен перебор с возвратами, отвергается при компиляции схемы, поэтому никакой ввод не сделает сопоставление медленным.
- **Повторные ключи отвергаются.** В `{"role": "user", "role": "admin"}` один парсер оставит первый ключ, другой — последний, и валидатор с приложением увидят разные объекты. `parse_json` такой текст не принимает, а проверка `Value` с повтором ключа даёт нарушение.
- **Числа точные.** Числа сравниваются как десятичные из их JSON-текста, никогда как `f64`. `0.0075` кратно `0.0001`, `1e400` — число, `1.0` — целое. `multipleOf` для чисел, порядки которых расходятся больше чем на 20 000 цифр, даёт «невалидно», а не считает вечно.

## Что поддерживается

- **Весь draft 2020-12:**
  - ядро: `$id`, `$anchor`, `$ref`, `$dynamicRef`/`$dynamicAnchor`, `$defs`, `$schema`, `$vocabulary`;
  - все аппликаторы, включая `unevaluatedItems` и `unevaluatedProperties`;
  - все ключевые слова проверки.
- **Свои метасхемы.** `$schema` может называть метасхему, переданную в `documents`. Её `$vocabulary` включает и выключает группы ключевых слов: без словаря `validation` игнорируются `type`, `minimum` и остальные, а с `format-assertion` проверяется `format`. Старые драфты отвергаются (`Unsupported`).
- **`pattern` в смысле ECMA-262.** `\d`, `\w` и `\s` — ASCII-наборы и наборы ECMA-262, `.` не совпадает ни с одним переводом строки, понимаются `\cX`, `\uXXXX`, суррогатные пары и `\u{...}`. Сопоставление — поиск, а не совпадение целиком.
- **Форматы, если проверка включена:**
  - даты и время: `date`, `time`, `date-time`, `duration`;
  - адреса: `email`, `idn-email`, `hostname`, `idn-hostname`, `ipv4`, `ipv6`, `uuid`;
  - URI и IRI: `uri`, `uri-reference`, `iri`, `iri-reference`, `uri-template`;
  - указатели и шаблоны: `json-pointer`, `relative-json-pointer`, `regex`.

  Неизвестные форматы проходят. Имена хостов проверяются через UTS #46 из Blood (`std.url.domain_to_ascii_with`) плюс правила IDNA2008, которых в нём нет: допустимые символы, CONTEXTJ, CONTEXTO и правило Bidi из RFC 5893. Части этих правил нужны данные Unicode, которых нет в движке regex, поэтому они приближённые: классы Bidi берутся по письменностям, «вирама» — фиксированный список, типы соединения — по письменностям. Все случаи из набора тестов они проходят, но это не полная реализация IDNA2008.
- **Ключевое слово `dependencies`** из драфтов до 2019 читается как `dependentRequired` / `dependentSchemas`.

## Соответствие стандарту

В `jsonschema/testdata` лежат случаи draft 2020-12 из официального JSON-Schema-Test-Suite (коммит `5010d028`, лицензия MIT, см. [`jsonschema/testdata/suite/LICENSE`](jsonschema/testdata/suite/LICENSE)). Запуск:

```
blood run jsonschema.suite.main                 # всё
blood run jsonschema.suite.main -- unevaluated  # файлы, в имени которых есть фильтр
```

Тесты с меткой `format-assertion` идут с `assert_formats: true`. Итог: `passed 2425, failed 0, known gaps 3`. Пробелы с причинами перечислены в [`jsonschema/testdata/KNOWN`](jsonschema/testdata/KNOWN):

- два случая cross-draft, которым нужны драфты 7 и 2019-09;
- lookbehind переменной ширины в `format: "regex"`.

Если пробел из списка начнёт проходить, запуск упадёт, так что список не устареет незаметно.

## Тесты

```
blood test jsonschema                 # модульные тесты (нативно; нужен LLVM в PATH)
blood test --engine vm jsonschema     # то же на VM (одному тесту нужен нативный запуск: глубокие значения)
blood test 'jsonschema.any schema, any instance: compiles or is refused, validates without trapping' --fuzz 60s
```

Фаззинг-тесты порождают случайные схемы и документы и проверяют три вещи:

- проверка никогда не падает;
- `is_valid` согласуется с `validate`, а отчёт объясняет каждую ошибку;
- каноническое равенство совпадает со структурным.

Каждое защитное свойство проверено мутациями: если его отключить, падает тест или набор тестов.

## Лицензия

MIT, см. [LICENSE](LICENSE).
