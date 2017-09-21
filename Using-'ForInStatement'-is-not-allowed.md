#### 解决办法：
```
let count = 0;
const selected = this.state.selected;
for (const wanted in selected) {
  if (selected.hasOwnProperty(wanted)) {
    if (selected[wanted] === true) {
      count++;
    }
  }
}

* 改为：
const count = Object.values(this.state.selected).filter(Boolean).length;
/* or, if you really need to only check for literal true */
const count = Object.values(this.state.selected).filter(x => x === true).length;

注意：
1. 根据需要选择Object.values/Object.keys；
2. 根据需要选择filter/forEach/map等；
```