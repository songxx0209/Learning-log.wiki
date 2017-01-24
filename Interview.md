### 面试题1

```
function add() {}
add(2, 5);  // 7
add(2)(5);  // 7
```

> 拿到这个题开始其实不知道要考察什么知识点，就想先把它实现出来再说；

```
function add(x, y) {
  if(y !== undefined) {
  	return x + y;
  } else {
    return function(z) {
      return x + z;
    }
  }
}
console.log(add(2, 4));  // 6
console.log(add(2)(4));    // 6
```

> 表面上看题目中想要的结果是出来了,但是存在各种问题 : 
>
> 扩展性--add函数只有接受2个参数才正确, 如果参数变成3个,4个,......就不行了,
>
> `写代码切记不能写死,平时编码时也要考虑可扩展性`
>
> 出题人想考察什么?

#### 知乎回答一

链接：https://www.zhihu.com/question/54822257/answer/142121441 

看到这个题我第一个想到的就是curry[柯里化](https://llh911001.gitbooks.io/mostly-adequate-guide-chinese/content/ch4.html),我想出题人是想考察curry的知识但 curry(真正的curry)在js里面并没有普及所以就出个这样的题。 什么是curry呢？ curry就是把多个参数的函数归于为一个参数的函数

以楼主的题为例子

```
function mul(a,b,c){ return a * b * c}
```

调用的时候 mul(1,2,3) ；

经过curry后

```
var cmul = curry(mul)

```

此时的cmul只有一个参数 调用 cmul(1)(2)(3) 等同于mul(1,2,3) curry的用途是大大减轻了函数组合的复杂度，具体的细节这里不细说 可以去看看相关资料

接下来我们只需要实现curry函数就可以了

第一种是手工curry

```
let mul = a => b => c => a * b * c

```

第二种自动curry

```
function partial(fn,args){
  return function(){
    var nargs = [].slice.call(arguments)
    return fn.apply(null,args.concat(nargs))
  }
}

function curryN(fn,n){
  return function(){
    var args = [].slice.call(arguments)
    if(n <= args.length ) return fn.apply(null,args)
    return curryN(partial(fn,args),n-args.length)
  }
}

function curry(fn){
	return curryN(fn,fn.length)
}

var mul = curry(function (a,b,c){
	return a * b * c
})

console.log(mul(3)(1)(4))
console.log(mul(3,1,4))
// 12
```

----------------------------一些常见问题-----------------------------------------------

curry可以的函数参数可以有默认参数 可选参数吗？

不可以  curry的定义是 将多元函数（多个参数的函数）转换为一元函数(一个参数的函数) 多元函数的参数必须固定才能被curry

curry有哪些用途

  至少有以下两点

1. 降低认知函数的难度 参数固定且唯一 对函数产生确定性
2. 天然的和其它curry函数组合(pointfree）

例如有以下函数

```
var filter = curry(function(fn,xs){
  var r = []
  for(var i = 0;i<xs.length;i++){
    if(fn(xs[i])){
      r.push(xs[i])
    }
  }
  return r;
})

var lt = curry(function(a,b){
  return a < b
})

```

现在求出[1,10,30,80] 中大于10的数字  就可以这样写

```
filter(lt(10),[1,10,30,80])
```

#### 知乎回答二

```
function mul(x) {
	const result = (y) => mul(x * y); 
	result.valueOf = () => x;
	return result;
}
```

```
console.log(mul(3))
-> 3
console.log(mul(3)(2))
-> 6
console.log(mul(3)(2)(4))
-> 24
console.log(mul(3)(2)(4)(5))
-> 120
```

个人认为这个答案精妙简洁，知识点相当丰富
涉及到的知识点大概有：
**1.const**
**2.function类型**
**3.lambda表达式**
**4.valueOf**
**5.递归**

>1.const是es6的新语法，用法基本和var一样（这里换成var或者let也可以运行）。在本答案中有一个精妙的点是result本身由于是const，不能被重复赋值，但是result作为一个object(Function Object)，他的每一个key是不受保护的，所以result的valueOf是可以被重写的。[const](//link.zhihu.com/?target=https%3A//developer.mozilla.org/en/docs/Web/JavaScript/Reference/Statements/const)

>2.当使用typeof查看一个function的类型的时候，结果是"function" 然而所有的function其实都是Object（Function Object）, 这也是为什么它会调用到Object.prototype.valueOf()的原因
>
>[Every Object is a function and every function is Object - Which is Correct?](//link.zhihu.com/?target=http%3A//stackoverflow.com/questions/3449596/every-object-is-a-function-and-every-function-is-object-which-is-correct)

>3.lambda表达式（Lambda Expression or Arrow Function），是es6提供的新语法，
>
>() => x 可以看做是 function(){ return x; }
>
>(y) => mul(x * y) 可以看做是 function(y){ return mul(x * y) }
>
>[Arrow functions](//link.zhihu.com/?target=https%3A//developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

>4.valueOf在这里是Object的一个方法，这个方法没有参数并返回了一个基本类型。在所有对object的取值过程都会被调用。前面说了function其实也是一个Object,所以在对这个function进行取值（比如做乘法）的时候，就会调用这个valueOf，如果是正常使用，他返回的其实是mul()这个function本身。
>
>[Object.prototype.valueOf()](//link.zhihu.com/?target=https%3A//developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf)

>5.递归比较难说明，我试着举例说明，当运行mul(3)的时候，3作为参数被传入，这个函数的返回值其实是
>
>`function(y){ return mul(3 * y);}`
>
>然而！！这个函数被取值的时候，调用了的是valueOf方法，而这个函数的valueOf方法是
>
>function(){ return 3；}， 所以你尝试输出他的时候，得到的值是3.
>
>当运行mul(3)(2)的时候，由于前面说过函数的返回值是一个匿名函数
>
>`function(y){return mul(3 * y)}`
>
>在这里就是(mul(3))(2), 也就是function(2){ return mul(3 * 2);}，
>
>所以当在最后被取值的时候，运行的其实是mul(3*2)的valueOf方法，也就是
>
>`function() { return 3 * 2; }`
>
>所以得到的结果是6.

