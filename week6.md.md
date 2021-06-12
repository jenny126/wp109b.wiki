1. var 變數
2. console.log("xxx"); (在console區塊顯示出文字)
### for of
```js
var a=[1,6,2,5,3,6,1];
for (var o of a) {
  console.log("o=", o);
}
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
for (var i in a) {
  console.log("a[%s]=%d", i, a[i]);
}
```
```
a[0]=1
a[1]=6
a[2]=2
a[3]=5
a[4]=3
a[5]=6
a[6]=1
```