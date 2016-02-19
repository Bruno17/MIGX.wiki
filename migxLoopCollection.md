# migxLoopCollection

## Parameters

`$prefix`
`$usecustomprefix`
`$packageName`

### prepareQuery - properties:

`$limit`
`$offset`
`$totalVar`
`$where`
`$queries`
`$sortConfig`
`$groupby`
`$joins`
`$selectfields`
`$classname`
`$debug`

### renderOutput - properties:

`$tpl`
`$wrapperTpl`
`$toSeparatePlaceholders`
`$toPlaceholder`
`$outputSeparator`
`$placeholdersKeyField`
`$toJsonPlaceholder`
`$jsonVarKey`
`$addfields`

## Examples

### Basic usage 
(prints out the raw object)

```
[[migxLoopCollection?
    &packageName=`list-of-something`
    &classname=`list-of-something`
]]
```