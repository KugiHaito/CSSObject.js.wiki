
## CSSObject
Main class/Interface

### `new CSSObject(options: object)`
on instance, you can set the parameter **options**

### `options(options: object)`
set options
`options`: a object _(dict style)_ to define: `only_files`, `ignore_files` and/or `load_min`, see default options:
```js
{
  only_files: [],
  ignore_files: [],
  load_min: true,
}
```

### `local(callback: Function, all: boolean)`
`callback`: fn(sheet: **[Stylesheet](#Stylesheet)**, index: number)

`all`: if **true** callback param **sheet** is array of **[Stylesheet](#Stylesheet)**

### `external(callback: Function)`
`callback`: fn(sheet: **[Stylesheet](##Stylesheet)**)


## Stylesheet
return of callbacks in CSSObject.js