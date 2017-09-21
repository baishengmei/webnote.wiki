#### 问题描述：
`Object.values(obj).map((item) => { if (item.length !== 0) { return this.setDefault(item) } })会提示题目中的错误;`
#### 解决办法：
1. 方法一：当item.length === 0时，return item；
2. 方法二：将map改为forEach，并且将return this.setDefault(item)改为 this.setDefault(item)
