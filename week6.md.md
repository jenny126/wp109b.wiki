1. var 變數
2. console.log("xxx"); (在console區塊顯示出文字)
### for of
```js
var a=[1,6,2,5,3,6,1];
for (var o of a) {console.log("o=", o);}
```
```
o= 1
o= 6
o= 2
o= 5
o= 3
o= 6
o= 1
```
### for each 
```js
var a=[1,6,2,5,3,6,1];
for (var i in a) {console.log("a[%s]=%d", i, a[i]);}
```
i 用%s是因為在這裡i不被視為數值，被視為索引值，且i是從0開始計的
```
a[0]=1
a[1]=6
a[2]=2
a[3]=5
a[4]=3
a[5]=6
a[6]=1
```

[練習與理解](https://l.facebook.com/l.php?u=http%3A%2F%2Fprogrammermedia.org%2Froot%2F%25E9%2599%25B3%25E9%258D%25BE%25E8%25AA%25A0%2F%25E6%259B%25B8%25E7%25B1%258D%2FJavaScript%2F%25E5%259F%25BA%25E7%25A4%258E%2Fstring.md%3Ffbclid%3DIwAR3Gk7fnvVVxv9tOot5b-KzM-dxNcSpQOedxf1XtIaCSGZkjxMYeWwBmqKA&h=AT2pyYWrr6AjEHSDFiSgqvs5stFX6wdr4shHu6GX3UgcPpXp-xWQWGO93C8KyPZTRryM6QgDSjJinUiO1beFQn1wkbTRbpoWMo-vdCV-wQQCGzM5uFBJT9P7vqpUiwzNoBEf&__tn__=R]-R&c[0]=AT1fu4Z_ROhmllfikjCN5gkTIQx6e8uwN6ddBDSaeqMCtOho6EcN_HNN37lQiiEW50RaEWWCFr8qvM_BJHEkbx8cIxdDBBjXimeO6VajelkMrvTlA8fc8AsB_H6IVrk91ahmlUBGZWZEF4rVolvTiM5sNIoaduJg2z0DuiYUNR8fO_puDgkfd7Vuzbl9gc34_bMARsTCnb1BCIrEan1givtc15B7)