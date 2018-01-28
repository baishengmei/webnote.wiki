#### 作用一：
```
var functionX = function() {
  var self = this;
  var functionY = function(y) {
    // If we call "this" in here, we get a reference to functionY,
    // but if we call "self" (defined earlier), we get a reference to function X.
  }
}
```

#### 作用二：压缩时，self为自定义参数，可以压缩成更短的变量名。但是this不能压缩。