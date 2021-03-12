# 
* [important](https://www.w3schools.com/css/css_selectors.asp)
## #>>id(只套一次)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            #try{
                text-align: center;
                color: deeppink;
                font-size:25px;
            }
        </style>
    </head>
    <p id="try">teruiosadjkfhsdkljfhsdlka</p>
    <p>nomal</p>
</html>
```
效果
![0301](https://github.com/jenny126/wp109b/blob/main/pic/0301.jpg)
-------
## .>>class
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            .try{
                text-align: left;
                font-size: 90px;
                color: fuchsia;
            }
        </style>
    </head>
    <p class="try">gruiogheruighileru</p>
    <h1 class="try">keropwikrpweoi</h1>
    <p>huiuihuihuuihuhu</p>
    <h1>ijioiojigyuhj</h1>
</html>
...
<h1 class="center">Red and center-aligned heading</h1>
<p class="center">Red and center-aligned paragraph.</p> 
```
**[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_class)**
### 可一次套用多個class
```html
<p class="center large">This paragraph refers to two classes.</p>
```
**[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_element_class2)**
### 全格式套用
使用*則可全格式套用
```html
* {
  text-align: center;
  color: blue;
}
```
**[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_universal)**
### 一次多套用在多種字
```html
h1, h2, p {
  text-align: center;
  color: red;
}
```
# 顏色
## color 字體顏色
## backgroundcolor 背景顏色
## 邊框顏色 
```html
<h1 style="border:2px solid Tomato;">Hello World</h1>
```
border:大小 solid(實線) tomato(番茄色)
### opacity: 不透明度
* **[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_background_opacity2)**
* **[border](https://www.w3schools.com/css/css_boxmodel.asp)**