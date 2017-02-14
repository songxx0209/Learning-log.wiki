1:检测基本类型数据时typeof很给力, 但是检测引用类型时就捉襟见肘了, 所以可以使用instanceof操作符;

2:什么叫原型链, 原型;
> 涉及到继承这一块，Javascript 只有一种结构，那就是：对象。在 javaScript 中，每个对象都有一个指向它的原型（prototype）对象的内部链接。这个原型对象又有自己的原型，直到某个对象的原型为 null 为止（也就是不再有原型指向），组成这条链的最后一环。这种一级一级的链结构就称为原型链（prototype chain）。

3:函数声明--提升
> 对于函数声明,js引擎在第一遍会声明函数并将它放到源代码树的顶部.

```
console.log(add(10, 12));  // 22
function add(a, b) {
    return a + b;
}
```
函数表达式就会报错.
```
console.log(add(10, 12));  // 22
var add = function(a, b) {
    return a + b;
}
```