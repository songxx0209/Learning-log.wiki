```
function funcA(x=0, y=0) {
    this.x = x;
    this.y = y;
}
var p = new funcA();
p;  // {x:0, y=0}
```    
ok