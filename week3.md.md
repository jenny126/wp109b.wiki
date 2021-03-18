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
# 註解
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

# 顏色
## 邊框顏色
[第二周](https://github.com/jenny126/wp109b/wiki/week2.md#%E5%A4%96%E6%A1%86%E9%A1%8F%E8%89%B2 )
## color 字體顏色
## backgroundcolor 背景顏色
border:大小 solid(實線) tomato(番茄色)
### opacity: 不透明度
* **[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_background_opacity2)**
* **[border](https://www.w3schools.com/css/css_boxmodel.asp)**