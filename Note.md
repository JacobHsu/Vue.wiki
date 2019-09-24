cli components `<template>` 記得用 `<div>`包裹

初學vue常見一些錯誤  
> ERROR in ./node_modules/vue-loader/lib/template-compiler?{"id":"data-v-

**vue模板只能有一個根對象，另外要用div或別的元素包裹全部的元素**

```js
<template>
  <div>
    <h1>{{ msg }}</h1>
  </div>
</template>
```