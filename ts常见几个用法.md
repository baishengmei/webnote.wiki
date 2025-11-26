

1、使用 ! 告诉TS放心，一定不会是null

// HTMLFormElement
const form = document.querySelector('form')!;



2、DOM元素相关类型

// HTMLFormElement | null
const form = document.querySelector('form');

// HTMLElement | null
const otherForm = document.getElementById('myFancyForm');

// HTMLSelectElement
const select = document.createElement('select');

const otherForm = document.getElementById('myFancyForm') as HTMLFormElement;



3、react组件的返回类型

可以使用内置的类型：

React.ReactElement

React.ReactNode

JSX.Element：JSX.Element是继承React.Element. 并且函数式组件一般返回JSX.Element

export default function Favorites(): JSX.Element {
  // ...
}

扩展：React.ReactNode | React.ReactElement | JSX.Element区别



props.children是ReactNode类型

点击展开内容



type ReactText = string | number;

更多参考：https://juejin.cn/post/6980637721169985573

4、React.FC 或者 React.FunctionComponent

使用的弊端包括：

必须使用函数表达式而不是函数声明，虽然这是一个很小的点，但是我的编码习惯是使用函数声明。

不可以使用泛型。关于泛型场景可参考https://www.cnblogs.com/Wayou/p/react_typescript_generic_components.html

在过去，这样会导致 props 非直接地接受children属性，即便该组件并不使用这个属性。直到 React18 之后，这个问题才改善。

5、集合模板字面量 以及 exclude组合用法

type VPosition = 'top' | 'bottom';
type HPositon = 'left' | 'right';

export type PositionValues = `${VPosition}-${HPositon}`;

// 使用 exclude 删除middle-center之后再添加center。
type PositionValues =
  | Exclude<`${VPosition}-${HPositon}`, 'middle-center'>
  | 'center';



6、unknown

unknown 表示未知类型，是一个类型安全的 any

unknown 类型的变量，不能直接赋值给其他变量

【类型断言】当我们需要将 unknown 类型的变量赋值给其他类型的变量的时候，我们可以给他指定类型

let f: unknown
f = 'hello'
f = 1
f = true
// 第一种写法
c = f as boolean
// 第二种写法
c = <boolean>f



7、never、void

表示永远不会返回值；可以用于描述函数返回类型

void表示空，表示没有返回值



8、object中如果需要设置任意成员可选

可以采用 ？ 来处理某个成员的可选属性

设置任意都可以 可以用如下代码块

let b: { name: string, [propName: string]: any } // 一定要有 name 成员



9、数组

let e: string[]
e = ['a', 'b']
let f: Array<number>





10、元组

数组中元素的数据类型都一般是相同的（any[] 类型的数组可以不同

存储的元素数据类型不同，则需要使用元组

let h: [string, string]
h = ['hello', 'asd']
h = [123, 'saf'] // 错误



11、enum

enum Gender {
    Male,
    Female
}
// 指定枚举类型
let i: { sex: Gender }
// 设定值
i = {
    sex: Gender.Male
}



12、& （且）、|（或）

let j: { name: string } & { age: number }
j = { name: 'nan', age: 20 }



13、泛型

什么时候用？

在定义函数或类时，如果遇到类型不明确时就可以使用泛型

如何用？

首先我们需要在函数名后面，添加一个 <k> ，用来定义一个泛型 ，这里的 k 是自己随意取的，可以理解为是一个 k 类型，只有函数执行的时候，我们才知道它具体是什么类型

function fn<k>(a: k): k {
    return a
}

更多用法---断言

自动断言，如 fn(10)

自定义类型断言，如 fn<string>('hello')

更多用法---指定多个泛型，建议用大写字母

function fn<k, t>(a: k, b: t): k {
    return a
}
fn<string, number>('hello', 1)

更多用法---指定泛型为某一个类

interface Inter {
    length: number
}
function fn<T extends Inter > (a:T):number {
    return a.length
}

更多用法---在类中使用泛型

class MyClass<T> {
    name: T
    constructor(name: T) {
        this.name = name
    }
}



14、联合类型

type xNumber = string | number
let myNumber: xNumber
let yourNumber: xNumber



15、Utility Types：TS内置的实用类型

15.1 Partial

当我们需要使用一种类型时，但又想里面的参数都是可选时：

type Person = {
    name: string,
    age: number
}
const myName: Partial<Person> = {age: 20}

Partial理解

type Partial<T> = {
    [P in keyof T]?: T[P];
}

首先 T 会接收到一个对象，也就是上面我们传入的 Person ，从此 T 表示 Person 对象，keyin T 的作用是，将 T 中的 key 值取出来，因此这里得到的是 name 和 age 的一个联合类型。

再采用 P in XXX 遍历 对象中的所有键，因此左边就是键值了，右边的 T[P] 得到的就是对应 P 对应的 value 值了，?: 符表示可选类型



15.2 Omit（Utility Types：TS内置的实用类型）

删除指定类型中的某个类型，这些操作不影响原类型：

type Person = {
    name: string,
    age: number
}
在某些场景，需要age必传，但是name可选。可以采用Omit，第二个参数表示要删除的类型
const myName: Omit<Person,'name'> = {age: 20}

Omit原理

keyof T 键名的联合类型，K 要删除的类型，通过 Exclude 来排除 K ，再通过 Pick 取出剩下的类型

Pick<T, Exclude<keyof T, K>>



15.3 Pick（Utility Types：TS内置的实用类型）

从联合类型中挑选几个类型

type Person = {
    name: string,
    age: number
}
const myName: Pick<Person, 'age'> = { age: 20 }

Pick原理

使用泛型参数和联合类型

type Pick<T, K extends keyof T> = {
  [P in K]: T[P]
}

15.4 Exclude（Utility Types：TS内置的实用类型）

从联合类型中删除几个类型，不影响原类型：

type Person = {
    name: string,
    age: number
}
const myName: Exclude<Person, 'age'> = { age: 20 } // 报错



[与Omit的区别是什么呢？](https://iamshadmirza.com/difference-between-omit-and-exclude-in-typescript)

回答

细观 Omit的源码实现：

Pick<T, Exclude<keyof T, K>>

得到，Omit用于接口（interface）或者对象（object）类型；而 Exclude用于排除 联合类型（union type）

type something = 'abc' | 'bcd' | 'cde' | 'def';
type somethingWithExclude = Omit<something, "def"> // 不生效
type somethingWithExclude = Exlude<something, "def"> // 正确

15.5 Required（Utility Types：TS内置的实用类型）

让所有属性都变成必填

type Person = {
    name?: string,
    age: number
}
const myName: Required<Person> = { name: 'LiLei', age: 20 } // 报错



Required原理

type Required<T> = {
  [P in keyof T]-?: T[P]
}
其中 -? 的写法会去除可选属性这一属性修饰符 ；同理，+? 的写法是表示新增可选这一属性修饰符

type MutableRequired<T> = { -readonly [P in keyof T]-?: T[P] }; // Remove readonly and ?
type ReadonlyPartial<T> = { +readonly [P in keyof T]+?: T[P] }; // Add readonly and ?

15.6 Readonly（Utility Types：TS内置的实用类型）

将所有属性变为只读

Readonly原理

type Readonly<T> = {
  readonly [P in keyof T]: T[P]
}
readonly 修饰符会让被修饰的属性变为只读的（不能重写 re-written），但不能作用于该属性的子属性

15.7 Record（Utility Types：TS内置的实用类型）

基于一个联合类型，构建一个新类型

interface Dogs {
  dogName: string
  dogAge: number
  dogKind: string
}

// 基于该联合类型
type KeyofDogs = keyof Dogs // "dogName" | "dogAge" | "dogKind" 

//构建一个新类型
type StringDogs = Record<KeyofDogs, string>

// StringDogs 与下面的类型相同
type StringDogs = {
  dogName: string
  dogAge: string
  dogKind: string
}

Record原理

将 K 中的每个属性，都转为 T 类型

/**
 * Construct a type with a set of properties K of type T
 */
type Record<K extends keyof any, T> = {
  [P in K]: T
}

15.8 更多Utility Types

详见：https://juejin.cn/post/6970083128345903135#heading-8



16、keyof

keyof T是获取任意类型T上所有共有属性key的联合属性

interface Eg1 {
  name: string,
  readonly age: number,
}
// T1的类型实则是name | age
type T1 = keyof Eg1

class Eg2 {
  private name: string;
  public readonly age: number;
  protected home: string;
}
// T2实则被约束为 age
// 而name和home不是公有属性，所以不能被keyof获取到
type T2 = keyof Eg2

17、extends

用于接口，表示继承，支持多重继承，逗号分隔

interface T1 {
  name: string,
}

interface T2 {
  sex: number,
}

/**
 * @example
 * T3 = {name: string, sex: number, age: number}
 */
interface T3 extends T1, T2 {
  age: number,
}



如果是type实现继承，如何做呢？

回答

可以使用交叉类型type A = B & C & D。

18、类型兼容性

子类型比父类型更加具体,父类型比子类型更宽泛。【子 ≠父，但是 父 ＝ 子】

interface Animal {
  name: string;
}

interface Dog extends Animal {
  break(): void;
}

let Eg1: Animal;
let Eg2: Dog;
// 兼容，可以赋值
Eg1 = Eg2;

let Eg3: Array<Animal>
let Eg4: Array<Dog>
// 兼容，可以赋值
Eg3 = Eg4



19、Event事件类型

React提供了MouseEvent、ChangeEvent类型，它们为泛型，需指定提供什么样的DOM元素正在被使用。比如：(event: ChangeEvent<HTMLInputElement>)

https://juejin.cn/post/7115326110967005198

https://www.51cto.com/article/706875.html

扩展问题：target与currentTarget的区别

target表示的是当前触发事件的DOM元素(事件触发的目标)。

currentTarget表示事件绑定的元素。或者描述为：引用事件侦听器正在侦听的DOM元素(事件的真实注册者)。典型的例子是：事件委托

以上二者，如果无冒泡行为则取值一样

<ul class="todo-list">
  <li class="item">Walk your dog</li>
</ul>

const list = document.querySelector(".todo-list");

list.addEventListener("click", e => {
  console.log(e.target);
  // Output: <li class="item">Walk your dog</li>
  console.log(e.currentTarget);
  // Output: <ul class="todo-list"></ul>
});



20、元素隐式具有 "any" 类型，因为索引表达式的类型不为 "number"

TypeScript 的类型验证错误。具体来说，你在读取对象属性时，可能使用了错解引用的键值类型。

在 TypeScript 中，对象属性的键值类型必须要和对象中对应属性的实际类型一致。如果在读取对象属性时使用的键值类型和实际类型不一致，那么 TypeScript 就会抛出类型验证错误。

// Type Assertion（类型断言）：你可以使用类型断言来告诉 TypeScript，使用的键值类型是正确的，不必进行检查。具体语法如下所示：

const obj = { name: '小明', age: 18 };
const key = 'name';
const value = (obj as any)[key];

// Access by Index Signature（通过索引签名进行访问）：在 TypeScript 中，你可以通过索引签名声明对象属性的键值类型，从而避免类型错误。具体语法如下所示：

interface Person {
  name: string;
  age: number;
  [key: string]: string | number;
}

const obj: Person = { name: '小明', age: 18 };
const key = 'name';
const value = obj[key]; // 这里不会有类型错误