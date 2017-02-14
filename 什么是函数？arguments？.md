## 什么是函数？arguments？

> js中函数是什么？
>
> 1：函数实际上是对象；
>
> 2：每个函数都是Function类型的实例，而且都与其他引用类型一样具有属性和方法；
>
> 3：由于函数是对象，所以函数名实际上是一个指向函数对象的指针，不会与某个函数绑定；

·`函数内部属性`

> 函数内部有两个特殊的对象:arguments和this.
>
> 1 : arguments的主要用途是保存函数参数 , arguments对象只是与数组类似（它并不是Array的实例），可以使用arguments[0]来访问参数。
>
> 但这个对象还有一个名叫callee的属性,该属性是一个指针,指向拥有这个arguments对象的函数. 请看下面经典的阶乘函数:
>
> ```
> function funcA(num) {
>   	if(num <= 1){
>   		return 1;
>   	} else {
>   		return num * funcA(num-1);
>   	}
> }
> console.log(funcA(5));
> ```
>
> 可以使用arguments.callee改写
>
> ```
> function funcA(num) {
>   	if(num <= 1){
>   		return 1;
>   	} else {
>   		return num * arguments.callee(num-1);
>   	}
> }
> console.log(funcA(5));
> ```
>
> 这样写的好处是:funcA()函数体内,没有再引用函数名funcA. 这样,无论引用函数时使用的是什么名字,都可以保证正常完成递归调用.
>
> ```
> var funcB = funcA;
> funcA = function() {
>     return 0;
> }
> console.log(funcB(5)); // 120
> console.log(funcA(5)); // 0
> ```
>
> 开始funcA保存的是递归函数地址的指针并将其赋值给funcB，后面funcA的值变成了指向返回0函数的地址；

####arguments只能按值传递
```
var oo = {a:1};
var ss = 23;
function add(it, is) {
    it.a += 10;
    is += 2;
}
add(oo, ss);
console.log(oo, ss);  // {a:11} 23  引用类型改变了,基本类型没有变
// 即使函数的参数是按值传递的,但是如果参数是对象,参数也会按引用来访问同一个内存中的对象
// add(oo, ss) 中: 参数it 和外部变量 oo是不同的,只是引用地址相同; 而is 与 ss 则可以理解为完全无关的两个东西
```