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

Selects the id and pagetitle of all modResources under the parent _3_ and saves it to placeholder "json"
```
[[migxLoopCollection? 
    &classname=`modResource`
    &selectfields=`id,pagetitle`
    &where=`{"parent":"3"}`
    &toJsonPlaceholder=`json` 
]]
[[+json]]
```