# Templates

Run `moon new yaml` or create the two manifests below. These examples use the
root package `username/yaml`. Change `@yaml` to match the package under test.

## moon.mod

```moonbit
name = "username/yaml"
version = "0.1.0"
```

## moon.pkg

An empty file is sufficient for this package.

## yaml_spec.mbt

Define the public error once. Implement the other declarations in `yaml.mbt`.

```mbt
///|
#derive(Debug, Eq, ToJson)
pub(all) suberror ParseError {
  Invalid(String)
}

///|
declare pub type Yaml

///|
declare pub fn Yaml::to_string(value : Yaml) -> String raise

///|
declare pub fn parse_yaml(input : String) -> Yaml raise ParseError
```

## yaml_easy_test.mbt

```mbt
///|
test "parse a mapping" {
  let value = @yaml.parse_yaml("a: 1")
  assert_eq(value.to_string().trim(), "a: 1")
}
```

## yaml_mid_test.mbt

```mbt
///|
test "parse a block list" {
  let value = @yaml.parse_yaml("items:\n  - one\n  - two\n  - three")
  assert_true(value.to_string().contains("three"))
}
```

## yaml_difficult_test.mbt

```mbt
///|
test "nested mapping has a stable serialization" {
  let value = @yaml.parse_yaml("a:\n  b: [1, 2]")
  let text = value.to_string()
  let reparsed = @yaml.parse_yaml(text)
  assert_eq(reparsed.to_string(), text)
}
```

## yaml_feature_test.mbt

```mbt
///|
test "reject an unterminated flow sequence" {
  try @yaml.parse_yaml("items: [1, 2") catch {
    @yaml.ParseError::Invalid(_) => ()
  } noraise {
    _ => fail("expected an invalid sequence")
  }
}
```
