2018.03.28

```js
var fs = require( 'fs')

fs.readFile( './hello.js' , function (err , data){
if (err){
    console.log(err);
    return ;
    }
console.log ( data.toString());
})
```

Q1 : 如何查詢 fs 的套件有哪些函數 & 參數如何設定 ? 如 fs.readFile()

Q2 : 如何查詢 console.log .................

Q3 : 若檔案名稱指定如 "hello.js" , 會將該程式的執行結果直接 console.log 出來 ("Hello !")