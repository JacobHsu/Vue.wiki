1.為什麼要有XXX？  
2.沒有XXX跟有XXX的區別是什麼？   
3.所以XXX是什麼？  

[為什麼使用v-for時必須添加唯一的key?](https://juejin.im/post/5aae19aa6fb9a028d4445d1a)
> key的作用主要是為了高效的更新虛擬DOM。只要新渲染變化了的一條數據



Vue.js 是否有“控制器”的概念？答案是，没有。组件的自定义逻辑可以分布在这些钩子中。  
如 `created`、`mounted`、 `updated` 、`destroyed`  

任何复杂逻辑，你都应当使用计算属性。
> 计算属性只有在它的相关依赖发生改变时才会重新取值

一般来说， `v-if` 有更高的切换消耗而 `v-show` 有更高的初始渲染消耗。  
因此，如果需要频繁切换使用 `v-show` 较好，如果在运行时条件不大可能改变则使用 `v-if` 较好。  


使用 `v-on` 有几个好处：  
1.扫一眼 HTML 模板便能轻松定位在 JavaScript 代码里对应的方法。  
2.因为你无须在 JavaScript 里手动绑定事件，你的 ViewModel 代码可以是非常纯粹的逻辑，和 DOM 完全解耦，更易于测试。  
3.当一个 ViewModel 被销毁时，所有的事件处理器都会自动被删除。你无须担心如何自己清理它们。  

每个 Vue 实例都实现了`事件接口(Events interface)`，即：  
使用 `$on(eventName)` 监听事件  
使用 `$emit(eventName)` 触发事件  

`v-model` 本质上不过是语法糖，它负责监听用户的输入事件以更新数据  

组件: 

在 Vue.js 中，父子组件的关系可以总结为 `props` down, `events` up 。  
父组件通过 `props` 向下传递数据给子组件，子组件通过 `events` 给父组件发送消息  

<img src="https://cn.vuejs.org/images/props-events.png" width="40%">

`data` 对象就像组件状态的概要，提前声明所有的响应式属性  

