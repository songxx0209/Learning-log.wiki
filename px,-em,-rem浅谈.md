# px, em, rem浅谈

# 特别注意,浏览器上能显示的最小字体固定值:12px , 浏览器的默认字体大小是16px

## 1 px

> px就不多说了,固定大小.

## 2 em

>“em”是一个[相对](http://www.w3.org/TR/CSS2/fonts.html#value-def-relative-size)的大小，我们可以这样来设置**1em，0.5em，1.5em**等，而且“em”还可以指定到小数点后三位，比如“1.365em”。而其中“相对”的意思是：
>
> 相对的计算必然会一个参考物，那么这里相对所指的是相对于元素父元素的**font-size**。比如说：如果在一个<div>[设置字体大小](http://www.w3.org/TR/CSS2/cascade.html#computed-value)为“16px”，此时这个<div>的后代元素教程了是将[继承](http://www.w3.org/TR/CSS2/cascade.html#inheritance)他的字体大小，除非重新在其后代元素中进行过显示的设置。此时，如果你将其子元素的字体大小设置为“0.75em”，那么其字体大小计算出来后就相当于“0.75 X 16px = 12px”；

### 子元素继承父元素的 font-size:a 的大小;   子元素的任何标签都能使用em, 1em = 1*a , 1.2em = 1.2*a;

## 3 rem

>前面说了“em”是相对于其父元素来设置字体大小的，而[rem](http://www.w3.org/TR/css3-values/#rem-unit)是相对于根元素<html>，这样就意味着，我们只需要在根元素确定一个参考值，，在根元素中设置多大的字体，这完全可以根据自己的需求.    

[自适应rem](https://segmentfault.com/a/1190000007350680)
