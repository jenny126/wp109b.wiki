# Combinators
## space 
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div p {
                color: cornflowerblue;
            }
        </style>
        <p>156166</p>
        <div>
            <p>00000</p>
            <section><p>123123</p></section>
        </div>
        <p>null</p>
    </head>
</html>
```
![0401](https://github.com/jenny126/wp109b/blob/main/pic/0401.jpg)
## > (section中的文字不套用格式)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div >p {
                color: cornflowerblue;
            }
        </style>
        <p>156166</p>
        <div>
            <p>00000</p>
            <section><p>123123</p></section>
            <p>21221211212121</p>
        </div>
        <p>null</p>
        <P>kfpokvvpfodkkvpod</P>
    </head>
</html>
```
![0402](https://github.com/jenny126/wp109b/blob/main/pic/0402.jpg)
## + (div下一行套用格式)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div +p {
                color: cornflowerblue;
            }
        </style>
        <p>156166</p>
        <div>
            <p>00000</p>
            <section><p>123123</p></section>
            <p>21221211212121</p>
        </div>
        <p>null</p>
        <P>kfpokvvpfodkkvpod</P>
    </head>
</html>
```
![0403](https://github.com/jenny126/wp109b/blob/main/pic/0403.jpg)
## ~ (div後都套用格式)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div ~p {
                color: cornflowerblue;
            }
        </style>
        <p>156166</p>
        <div>
            <p>00000</p>
            <section><p>123123</p></section>
            <p>21221211212121</p>
        </div>
        <p>null</p>
        <P>kfpokvvpfodkkvpod</P>
    </head>
</html>
```
![0404](https://github.com/jenny126/wp109b/blob/main/pic/0404.jpg)
# overflow
## overflow: visible
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div
            {
                background-color: cornflowerblue;
                width: 100px;
                height: 200px;
            border: 15px dotted blueviolet;
            overflow: visible;
            }
        </style>
        <div>
        <p>
            this is my code</p>
        </div>
    </head>
</html>
```
![0405](https://github.com/jenny126/wp109b/blob/main/pic/0405.jpg)
## overflow: hidden
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div
            {
                background-color: cornflowerblue;
                width: 100px;
                height: 200px;
            border: 15px dotted blueviolet;
            overflow: hidden;
            }
        </style>
        <div>
        <p>
            this is my code</p>
        </div>
    </head>
</html>
```
![0406](https://github.com/jenny126/wp109b/blob/main/pic/0406.jpg)
## overflow: scroll
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div
            {
                background-color: cornflowerblue;
                width: 100px;
                height: 200px;
            border: 15px dotted blueviolet;
            overflow: scroll;
            }
        </style>
        <div>
        <p>
            this is my code</p>
        </div>
    </head>
</html>
```
![0407](https://github.com/jenny126/wp109b/blob/main/pic/0407.jpg)
## overflow: auto
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            div
            {
                background-color: cornflowerblue;
                width: 100px;
                height: 200px;
            border: 15px dotted blueviolet;
            overflow: auto;
            }
        </style>
        <div>
        <p>
            this is my code</p>
        </div>
    </head>
</html>
```
![0408](https://github.com/jenny126/wp109b/blob/main/pic/0408.jpg)
# float
### float: right 圖片在右邊(跟文字一起)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            img{
                float: right;
            }
        </style>
        <p>
            this is my code
            <img src="https://github.com/jenny126/wp109b/blob/main/pic/egpic.jpg?raw=true"width:auto;height:auto;>
            this is my code
            </p>
    </head>
</html>
```
![0409](https://github.com/jenny126/wp109b/blob/main/pic/0409.jpg)
### float: left 圖片在左邊 (跟文字一起)
```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            img{
                float: left;
            }
        </style>
        <p>
            this is my code
            <img src="https://github.com/jenny126/wp109b/blob/main/pic/egpic.jpg?raw=true"width:auto;height:auto;>
            this is my code
            </p>
    </head>
</html>
```
![0410](https://github.com/jenny126/wp109b/blob/main/pic/0410.jpg)

### No float 圖片不跟文字混在一起
```
<!DOCTYPE html>
<html>
    <head>
        <style>
            img{
                float: none;
            }
        </style>
        <p>
            this is my code
            <img src="https://github.com/jenny126/wp109b/blob/main/pic/egpic.jpg?raw=true"width:auto;height:auto;>
            this is my code
            </p>
    </head>
</html>
```
![0411](https://github.com/jenny126/wp109b/blob/main/pic/0411.jpg)
## clear
* clear: left; 左邊必須淨空
* clear: right; 右邊必須淨空
### The clearfix Hack
```html
  overflow: auto;
```
添加overflow使物件不會溢出範圍
# inline-block
## block
## inline
## inline-block
# Pseudo-classes(兩個冒號)
# Pseudo-elements(一個冒號)
# Opacity / Transparency