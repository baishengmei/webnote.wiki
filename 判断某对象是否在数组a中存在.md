```
var a =[{id:1},{id:2},{name:'cc'}];
var b = {id:1};

console.log(JSON.stringify(a).indexOf(JSON.stringify(b))!=-1);
```

##### 或者，
```
利用a.toString()的方法
```