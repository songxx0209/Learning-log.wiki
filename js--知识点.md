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

            function normalize(arr) {
	        if (arr && Array.isArray(arr)) {
	            var i, len, map = {};
	            for (i = arr.length; i >= 0; --i) {
	                if (arr[i] in map) {
	                    arr.splice(i, 1);
	                } else {
	                    map[arr[i]] = true;
	                }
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