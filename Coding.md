v-bind:href ==  `:href`  
v-on:click == `@click`


如果要使用AJAX讀取資料至少要到生命週期中created階段才使用  
(Created 資料之後，數據觀測就會掛載，此時有新的資料加入時也會更為穩定)  
如果要維持資料狀態，可以使用 `<keep-alive>`   
 (KeepAlive 會維持元件的狀態，所以切換時不會銷毀元件，當然也會維持資料的狀態)  