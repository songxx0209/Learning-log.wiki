```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>new date</title>
</head>

<body>
	<!-- 
		文本装饰
		text-decoration:  
		1: none  默认。定义标准的文本。
		2: underline 定义文本下的一条线。
		3: overline 定义文本上的一条线。
		4: line-through 定义穿过文本下的一条线。
		5: blink 定义闪烁的文本
		6: inherit 规定应该从父元素继承 text-decoration 属性的值。

		注释：任何的版本的 Internet Explorer （包括 IE8）都不支持属性值 "inherit"。
		注释：IE、Chrome 或 Safari 不支持 "blink" 属性值。
	-->
	<h1><a style="text-decoration:overline;color:red;" href="https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Date">涉及到的知识点Date,关于时间的函数API</a></h1>
	<h2>附带正则表达式的知识点,下一节整理正则表达式</h2>
    <script type="text/javascript">
    /* 
     *	 对Date的扩展，将 Date 转化为指定格式的String * 月(M)、日(d)、12小时(h)、24小时(H)、分(m)、秒(s)、周(E)、季度(q)
     *   可以用 1-2 个占位符 * 年(y)可以用 1-4 个占位符，毫秒(S)只能用 1 个占位符(是 1-3 位的数字) * eg: * (new
     *   Date()).pattern("yyyy-MM-dd hh:mm:ss.S")==> 2006-07-02 08:09:04.423      
     *   (new Date()).pattern("yyyy-MM-dd E HH:mm:ss") ==> 2009-03-10 二 20:09:04      
     *   (new Date()).pattern("yyyy-MM-dd EE hh:mm:ss") ==> 2009-03-10 周二 08:09:04      
     *   (new Date()).pattern("yyyy-MM-dd EEE hh:mm:ss") ==> 2009-03-10 星期二 08:09:04      
     *   (new Date()).pattern("yyyy-M-d h:m:s.S") ==> 2006-7-2 8:9:4.18      
     */
    Date.prototype.pattern = function(fmt) {
        var o = {
            "M+": this.getMonth() + 1, //月份
            "d+": this.getDate(), //日
            "h+": this.getHours() % 12 == 0 ? 12 : this.getHours() % 12, //小时12
            "H+": this.getHours(), //小时24
            "m+": this.getMinutes(), //分
            "s+": this.getSeconds(), //秒
            "q+": Math.floor((this.getMonth() + 3) / 3), //季度
            "S": this.getMilliseconds() //毫秒
        };
        var week = {
            "0": "/u65e5",
            "1": "/u4e00",
            "2": "/u4e8c",
            "3": "/u4e09",
            "4": "/u56db",
            "5": "/u4e94",
            "6": "/u516d"
        };
        if (/(y+)/.test(fmt)) {
            fmt = fmt.replace(RegExp.$1, (this.getFullYear() + "").substr(4 - RegExp.$1.length));
        }
        if (/(E+)/.test(fmt)) {
            fmt = fmt.replace(RegExp.$1, ((RegExp.$1.length > 1) ? (RegExp.$1.length > 2 ? "/u661f/u671f" : "/u5468") : "") + week[this.getDay() + ""]);
        }
        for (var k in o) {
            if (new RegExp("(" + k + ")").test(fmt)) {
                fmt = fmt.replace(RegExp.$1, (RegExp.$1.length == 1) ? (o[k]) : (("00" + o[k]).substr(("" + o[k]).length)));
            }
        }
        return fmt;
    }
    var s = new Date(); // 变量s 保存执行时的时间, 后面只要不改变s的值,s的值就不会变; 
    var s1 = new Date("1981-09-16 00:00:00").pattern("yyyy年MM月dd日 HH时mm:ss");
    // var s1 = new Date(369417600000).pattern("yyyy年MM月dd日 HH时mm:ss");
    // s1.pattern("yyyy-MM-dd HH:mm:ss"); // 1981-09-16 00:00:00
    // s1.pattern("yyyy年MM月dd日 HH时mm:ss"); // 1981年09月16日 00时00:00

    // 将标准时间转换为时间戳
    var s2 = Date.parse("1981-09-16 00:00:00"); // 369417600000
    // 将时间戳转换为 (中国标准时间)
    var s3 = new Date(369417600000); // Wed Sep 16 1981 00:00:00 GMT+0800 (中国标准时间)
    // console.log(s2);
    console.log(s + "\n" + s1 + "\n" + s2 + "\n" + s3);
    </script>
</body>

</html>

```