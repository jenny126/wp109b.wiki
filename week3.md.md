# CSS Introduction
CSS = Cascading Style Sheets(階層式樣式表)
# Selectors 選擇器
## id(只套一次)
* 先用#來命名，再用id來召喚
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
***
## class
*用.來命名，用class來召喚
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
```
![0302](https://github.com/jenny126/wp109b/blob/main/pic/0302.jpg)
### 可一次套用多個class
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            .try
            {
                text-align: center;
                font-size: 25px;
            }
            .trry
            {
                color: crimson;
            }
        </style>
        <p class="try">12312312313</p>
        <p class="trry">000000</p>
        <p class="try trry">01230123..</p>
    </head>
</html>
```
![0303](https://github.com/jenny126/wp109b/blob/main/pic/0303.jpg)
### 全格式套用
使用*則可全格式套用
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            * {
                text-align: center;
                color: cyan;
                font-size: 35px;
            }
        </style>
        <p>12314865</p>
        <h2>222222222</h2>
    </head>
</html>
```
![0304](https://github.com/jenny126/wp109b/blob/main/pic/0304.jpg)
### 一次多套用在多種字
```html
<!DOCTYPE html>>
<html>
    <head>
        <style>
            h1,h2,h3{
                text-align: center;
                color:deeppink;
                font-size:40px;
            }
            p,h4,h5,h6{
                color: dodgerblue;
                font-size: 20px;
            }
        </style>
        <h1>h1</h1>
        <h2>h2</h2>
        <h3>h3</h3>
        <h4>h4</h5>
        <h5>h5</h5>
        <h6>h6</h6>
        <p>p</p>
    </head>
</html>
```
![0305](https://github.com/jenny126/wp109b/blob/main/pic/0305.jpg)
# 註解 Comment(0306)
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
    <p id="try">teruiosadjkfhsdkljfhsdlka</p> <!--這個字是粉紅色的--> 
    <p>nomal</p>
    <h3>css的註解"/*  */"</h3>
</html>
```
# How to put css in your web
## 外部樣式表(0307)
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
</body>
</html>
```
link的屬性rel="stylesheet"告訴瀏覽器引入的資源是一個CSS樣式檔；href="style.css"告訴瀏覽器資源位址在同個檔案目錄的style.css。

### Internal CSS 內部樣式表
* 內部樣式在HTML頁面的<head>部分內的<style>元素內定義

### Inline CSS
ex 

```html
<h1 style="color:red;text-align:center;">This is a heading</h1>
<p style="color:blue;">This is a paragraph</p>
```

# 顏色 color
## Background Color
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
        </style>
    </head>
    <body>
        <h1 style="background-color:rgba(30, 143, 255, 0.726);">Hello World</h1>
        <p style="background-color:rgb(160, 255, 71);">Hello World...</p>
    </body>
</html>
```
0308
## Text Color
```
<!DOCTYPE html>
<html>
    <head>
        <style>
        </style>
    </head>
    <body>
        <h1 style="color:rgba(30, 143, 255, 0.863);">Hello World</h1>
        <p style="color:rgb(71, 255, 209);">Hello World...</p>
    </body>
</html>
```
0309
## Border Color
## 邊框顏色
[第二周中提到的邊框顏色](https://github.com/jenny126/wp109b/wiki/week2.md#%E5%A4%96%E6%A1%86%E9%A1%8F%E8%89%B2)
大小 solid(實線) tomato(番茄色)
## color 字體顏色
## backgroundcolor 背景顏色

### opacity: 不透明度
在rgb和hsl後面加a，就能增加調整透明度的選項
1.01.49