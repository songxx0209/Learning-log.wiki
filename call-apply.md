# call

> fun.call(thisArg[, arg1[, arg2[, ...]]]);
>
> 参数:
>
> thisArg ; 改变函数fun的this的指向;

```
var value = "global var";
// 构造函数
function mFunc() {  
	this.value = "member var";
}
// 普通函数
function gFunc() {  
	console.log(this.value);
}
window.gFunc(); // global var  
gFunc.call(window); // global var (gFunc中的this===window的this)
gFunc.call(new mFunc()); // member var (gFunc中的this===new mFunc()中的this,改变了this的指向)
gFunc.call(document.getElementById('idTxt')); // input text (gFunc中的this指向id为idTxt的input)
```

```
function baseA() {  
  this.memberA = "baseA member";  
  this.showSelfA = function()  
  {  
  	console.log(this.memberA);  
  }  
}  

function baseB() {  
  this.memberB = "baseB member";  
  this.showSelfB = function()  
  {  
  	console.log(this.memberB);  
  }  
}  

function extendAB() {  
  console.log(this);  //this 指向extendAB的上级
  baseA.call(this);   
  baseB.call(this);    
}  
// extendAB();
window.onload = function() {  
  var extend = new extendAB();  
  /* this指向extendAB函数, 执行baseA.call(this); 给this.memberA赋值为"baseA member", 依次赋值this.showSelfA, this.memberB, this.showSelfB */
  console.log(extend);  
  extend.showSelfA();      
  extend.showSelfB();     
}
```    
`知乎上相关回答`    
```
function cat(){
}
cat.prototype={
    food:"fish",
    say: function(){
        alert("I love "+this.food);
    }
}
var blackCat = new cat;
blackCat.say();
```    
但是如果我们有一个对象whiteDog = {food:"bone"},我们不想对它重新定义say方法，那么我们可以通过call或apply用blackCat的say方法：blackCat.say.call(whiteDog);

所以，可以看出call和apply是为了动态改变this而出现的，当一个object没有某个方法，但是其他的有，我们可以借助call或apply用其它对象的方法来操作。

用的比较多的，通过document.getElementsByTagName选择的dom 节点是一种类似array的array。它不能应用Array下的push,pop等方法。我们可以通过：
var domNodes = Array.prototype.slice.call(document.getElementsByTagName("*"));
这样domNodes就可以应用Array下的所有方法了
## apply
> apply(a1, a2), 接收两个参数, a1是其运行函数的作用域, a2是一个数组,可以使Array实例,也可以是arguments对象
```
window.color = 'red';
var o = {color:'blue'};
function add() {
    console.log(this.color);
}
add();
add.apply(this);
add.apply(window);
add.apply(o);
```

## bind
```
window.color = 'red';
var o = {color:'blue'};

function add() {
	console.log(this.color);
}

var bindFun = add.bind(o);
bindFun();
```
> `bindFun()函数的this值 等于 对象o；`


##callee  --
是arguments对象的一个属性,arguments.callee是一个指针, 指向拥有这个arguments对象的函数.
##caller  --函数的对象
> 这个属性中保存着调用这个函数的函数的引用.


