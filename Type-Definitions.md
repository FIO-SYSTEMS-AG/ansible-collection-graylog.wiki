# Authorization


## Share

| Field | Description | Allowed values | Sample value |
|---|---|---|---|
| `type` | Entity type | one of `string`: <br/>`user` User<br/>`builtin-team` Builtin team | `user` |
| `id` | Entity id | any `string` | `foobar` |
| `capability` | Capability | one of `string`: <br/>`view` Viewer<br/>`manage` Manager<br/>`own` Owner | `view` |


# Streams

## Stream-Rule

| Field | Description | Allowed values | Sample value |
|---|---|---|---|
| `description` | Description for the rule | any `string` | `foo` |
| `field` | Field name | any `string` | `bar` |
| `value` | Field value | any `string` | `baz` |
| `type` | Matching type | one of `integer`: <br/>`1` match exactly <br/>`2` match regular expression <br/>`3` greater than <br/>`4` smaller than <br/>`5` field presence <br/>`6` contain <br/>`7` always match <br/>`8` match input | 1 |
| `inverted` | Rule inversion | `boolean` | false |