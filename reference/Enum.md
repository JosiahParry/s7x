# Create an Enum(eration)

An enum is a single value among a set list of variants. Use
[`new_enum()`](https://s7x.josiah.rs/reference/new_enum.md) to create
concrete subclasses.

## Usage

``` r
Enum(value = NA_character_, variants = character(0), allow_na = NA)
```

## Arguments

- value:

  String. The enum's current value.

- variants:

  Character vector. Allowed values.

- allow_na:

  Bool. Whether `NA_character_` is a valid value.

## Value

an S7 object with the `Enum` subclass.

## Examples

``` r
GridShape <- new_enum("GridShape", c("Square", "Hexagon"))
S7::S7_inherits(GridShape("Square"), Enum)
#> [1] TRUE
```
