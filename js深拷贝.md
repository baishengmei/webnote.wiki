#### 一. [参考地址](https://juejin.im/post/5abd8ee1518825558a06b827?utm_source=gold_browser_extension)
#### 二. 方法：
```
var obj = {
	name: '隔壁老王',
	age: 60,
	sex: 'male',
	card: ['信用卡', '借记卡', '理发卡'],
	wife: {
		name: '小刘',
		son: {
			name1: '王小宝',
			name2: '王二宝'
		}
	},
	divorce: function () { }
};

var obj1 = {

	father: "老王"

};

function deepClone(origin, target) {
	var target = target || {},
		toStr = Object.prototype.toString,
		arrStr = '[object Array]';
	for (var prop in origin) {
		if (origin.hasOwnProperty(prop)) {
			if (typeof (origin[prop]) == 'object' && origin[prop] !== null) {
				target[prop] = (toStr.call(origin[prop]) == arrStr) ? [] : {};
				deepClone(origin[prop], target[prop]);
			} else {
				target[prop] = origin[prop];
			}
		}
	}
	return target;
}

deepClone(obj, obj1);
```
#### 需要注意的点：
1. for in遍历，包括原型中的属性，所以使用hasOwnProperty进行过滤；
2. js有六大数据类型（不讨论ES6新增的Symbol类型）：number，string，boolean，undefined，null，object。其中，object属于引用值，具体包括狭义的object，array，function；其他为基础类型；
3. 判断对象还是数组有多种方法，举出常见的三种：分别是constructor、instanceof和toString()方法。这里最好用toString()方法，因为在有父子域之间拷贝的情况，constructor和instanceof这两种是不好用的。
4. 注意到origin[prop] !== null这句了么？为啥要加上它，因为typeof(null)也是'object'。
5. 深拷贝的结果是，保留obj1本身具有的属性，且复制obj的属性后，与obj相互独立。

#### 三. 考虑正则等的深拷贝
[参考地址](https://juejin.im/post/5abb55ee6fb9a028e33b7e0a?utm_source=gold_browser_extension)