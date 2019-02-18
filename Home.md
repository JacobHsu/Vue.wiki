
[Vue.js](http://cn.vuejs.org/guide/) 結合了`React（組件化思路）`以及`Angular（html模板增強語法）`的精華  


![lifecycle](https://cn.vuejs.org/images/lifecycle.png)


Hello World
---

```html
<!DOCTYPE html>
<html lang="en-US">
<head>
  <title>My Vue.js App</title>
  <script src="https://cdn.jsdelivr.net/vue/latest/vue.js"></script>
</head>
<body>

<div id="app">
    {{ message }}
</div>

<script type="text/javascript">
    new Vue({
      el: '#app',
      data: {
        message: 'Hello Vue.js!'
      }
    });
</script>

</body>
</html>
```

Examples
---
[5 Practical Examples For Learning Vue.js](http://tutorialzine.com/2016/03/5-practical-examples-for-learning-vue-js/)

# Source 

Material Desigin [Muse-UI](https://museui.github.io/#/index) 基于 Vue 2.0 和 Material Desigin 的 UI 组件库  