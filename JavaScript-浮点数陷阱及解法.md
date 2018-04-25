[参考地址](https://github.com/camsong/blog/issues/9)
```
从中引用的解决办法：
const strip = (num, precision = 12) => {
  return +parseFloat(num.toPrecision(precision));
}
strip(100*2.01)
```

#### 目前也存在一些github上的解决方案，比如安装某些库等。
#### 例如[https://github.com/nefe/number-precision](https://github.com/nefe/number-precision)

