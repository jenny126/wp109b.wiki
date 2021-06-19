# JS Browser BOM
## window
window 是物件  
```js
window.innerHeight  /*獲得視窗高度*/
window.innerWidth  /*獲得視窗寬度*/
window.open() /*開啟新頁籤*/
window.close()  /*關閉頁籤*/
window.moveTo() /*移到某視窗*/
window.resizeTo() /*重新設定視窗大小*/
```
## Screen
```js
screen.width /*取得螢幕寬度*/
screen.height /*取得螢幕高度*/ 
```
## Location
```js
window.location.href /*取得超連結*/
window.location.hostname /*取得hostname(主葉面網址)*/
window.location.pathname /*取得pathname(主頁面之後的網址)*/
window.location.protocol /*取得protocol(如:http: or https:)*/
window.location.assign() /*跳轉道括弧內的網址*/
window.location.replace(window.location.href)/*刷新當前頁*/
window.location.replace()/*跳轉到括號內的網址*/
```
[可參考此網址](https://ithelp.ithome.com.tw/articles/10190062)  
## History
```js
history.back() /*回上一頁*/
history.forward() /*到下一頁*/
```
## Navigator(瀏覽器)
可以取得版本名稱等等，處理器的型號或語言抑或是瀏覽器的開發商都可以顯示  
目前我應該是用不到。如需使用時請看[這裡](https://www.w3schools.com/js/js_window_navigator.asp)  
## Popup Boxes
```js
alert('') /*警告視窗，顯示在''內的文字*/
confirm('') /*有確定或取消的警告視窗*/
prompt('') /*有輸入框的警告視窗*/
/*也是利用/n換行*/
```
使用方式的詳細可參考[這裡](https://www.w3schools.com/js/js_popup.asp)