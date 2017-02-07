```
function toDecimal(x) {   
  var f = parseFloat(x);  
  if (isNaN(f)) {  
      return false;  
  }  
  var f = Math.round(x*100)/100;  
  var s = Tostr(f);
  
  var a0 = s-0;
  var a1 = Math.round(a0*10)/10;
  if(a1>a0){
    a1 = Tostr(a1)
    console.log('1',a1);
  }else if(a1<a0){
    a1 += 0.05;
    a1 = Math.round(a1*100)/100; 
    console.log('2',a1);
  }else{
    a1 = Tostr(a1);
    console.log('3',a1);
  }
  return a1;  
}
function Tostr(item){
  var s = item.toString();  
  var rs = s.indexOf('.');  
  if (rs < 0) {  
      rs = s.length;  
      s +=  '.';  
  }  
  while (s.length <= rs + 2) {  
      s += '0';  
  }  
  return s;
}
```
>上面代码太累赘, 可以使用toFixed(), 方法来取代.    

```
// var ss = 23.toFixed(2); 这样写会报错
// var ss = (23.25462).toFixed(2); 这样就正确了
var ss = 23;
var ss1 = ss.toFixed(2); 这样也是正确的
```
```
// 数组去重
var ss = [2,3,4,5,6,7,2,3,2,3,56,7,8,9,9,0,23,3];
var b = [];
for(var i = 0 ;  i < ss.length ; i ++){
    if(b.toString().indexOf(ss[i]) === -1){
    	b.push(ss[i]);
    }
}
console.log(b);*/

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
es6方法: let unique = arr => new Set(arr);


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

function createArray(count) {
    let arr = [];
    if(!isNaN(count)) {
    	for(let i = 0 ; i <= count; i++) {
    	    arr.push(i);
    	}
    }
    return arr;
}
```
```	
var ss = [2,34,5,6,67,7,[2,3,5,5,67,7,88,2]];
var ss1 = ss.toString().split(',');
console.log(ss1);
```