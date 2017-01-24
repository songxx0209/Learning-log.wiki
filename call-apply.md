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

