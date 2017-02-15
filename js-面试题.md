###[js对象方法讲解](https://www.denpe.com/jsbook/javascript-array-foreach.html)

###foreach方法讲解

```
function calls() {
    this.food = function (){
        console.log('hello world!');
    }
}
function aa(arr) {
    console.log(arguments);
    arr.forEach(function (value, i){
        console.log(value);
        this.food();
    }, calls());
}
aa([1,3,45,6,7,8]);
```


### 排序-冒泡算法
```
// 将数组从小到大的排序,实现sort()方法
function mySort() { 
    var ss = new Array();
    var flag = false;  // 定义一个变量为false，未交换位置
    ss = arguments;
    for(let i = 0 ; i < ss.length-1; i++) {  //ss.length-1  : 最后一个数移动到第一个去只需要那么多步就可以了
    
        for(let j = 1 ; j < ss.length; j++) {  // 冒泡相邻两个比较,满足条件就互换位置
            if(ss[j-1] > ss[j]){
                var temp = ss[j-1];
                ss[j-1] = ss[j];
                ss[j] = temp;
                flag = true; 
            }
        }
        if(flag){
            flag = false; //如果交换了位置，将flag重新设为false
        }else{
            break;       //如果未交换，则跳出循环
        }
    }
    return ss;
}
```
```
// var ss = 23.toFixed(2); 这样写会报错
// var ss = (23.25462).toFixed(2); 这样就正确了
var ss = 23;
var ss1 = ss.toFixed(2); 这样也是正确的
```
### 去重详解
```
// 数组去重
// 方法一
var ss = [2,3,4,5,6,7,2,3,2,3,56,7,8,9,9,0,23,3];
var b = [];
for(var i = 0 ;  i < ss.length ; i ++){
    if(b.toString().indexOf(ss[i]) === -1){
    	b.push(ss[i]);
    }
}
console.log(b);
// 方法二
function unique(arr){
    if (arr && Array.isArray(arr)) {
        var obj = {};
        var shu = [].concat(arr);
        for(let i = shu.length; i >= 0; --i){
	    if(shu[i] in obj) {
	        shu.splice(i, 1);
	    } else {
	        obj[shu[i]] = shu[i];
	    }
        }
    }
    return shu;
}
// 方法三
es6方法: let unique = arr => new Set(arr);

// 字符串去重
// 方法一
var ss = 'helloworldHOel';
function unquie(str) {
    let obj = {};
    let zi = '';
    for(let i = 0; i < str.length; i++) {
	if(obj.hasOwnProperty(str[i]) === false) {
	    obj[str[i]] = str[i];
		zi += str[i];
	    }
    }
    return zi;
}
console.log(unquie(ss));
// 方法二
function unquie(str) {
    let zi = '';
    for(let i = 0; i < str.length; i++) {
	if(zi.indexOf(str[i]) === -1) {
	    zi += str[i];
	}
    }
    return zi;
}
总结去重思想：原去重对象A，新建一个空的容器B，遍历A-判断B中是否有这个元素，如果没有就放入B中，有就跳过，最终的B就是去重后的数据；
```
```	
var ss = [2,34,5,6,67,7,[2,3,5,5,67,7,88,2]];
var ss1 = ss.toString().split(',');

// 洗牌算法
function randomize(arr) {
    		if(arr && Array.isArray(arr)) {
    			var data = [].concat(arr);
    			for(let i = data.length - 1; i >= 0; i--) {
	    			let randomIndex = Math.floor(Math.random() * (i + 1));
	    			let itemAtIndex = data[randomIndex];
	    			data[randomIndex] = data[i];
            		data[i] = itemAtIndex;
	    		}
    		}
    		return data;
    	}
```