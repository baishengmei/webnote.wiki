[参考地址](http://www.jb51.net/article/113954.htm)
参考使用 方法二。
```
 var arr = [1,2,2,3,4,5];
 var len = arr.length-1;

 for(var i=len;i>=0;i--){
    console.log(i+"="+arr[i]);
    if(typeof arr[i] === 'undefined'){
       arr.splice(i,1);
    }
 }

```