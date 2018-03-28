2018.03.28

https://github.com/ccckmit/node_classroom/wiki

上述網址為 github 參考內容


2018.03.28 練習題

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

A2: 搜尋 " console.log  mozilla "


另外測試修改 function()
```js
var fs = require( 'fs')

function test (err , data){
    if (err){
        console.log(err);
        return ;
        }
    console.log ( data.toString());
    }

fs.readFile( './hello.js' , test )

```
最後一行 因 fs.readFile() 為回呼函數 , 所以 test 函數不須加 () "test()" 
fs.readFile( './hello.js' , test )
