### [参考地址](https://www.cnblogs.com/lhm166/articles/6073787.html)

### 预读取：DNS Prefetch 应该尽量的放在网页的前面，推荐放在 <meta charset="UTF-8"> 后面
```
<meta http-equiv="x-dns-prefetch-control" content="on">
<link rel="dns-prefetch" href="//www.zhix.net">
<link rel="dns-prefetch" href="//api.share.zhix.net">
<link rel="dns-prefetch" href="//bdimg.share.zhix.net">
```

### 禁止隐式的DNS Prefetch
```
<meta http-equiv="x-dns-prefetch-control" content="off">
```