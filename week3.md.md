# 
* [important](https://www.w3schools.com/css/css_selectors.asp)
## #>>id(只套一次)
```html
<style>
#para1 {
  text-align: center;
  color: red;
}
</style>
...
<p id="para1">Hello World!</p>
<p>This paragraph is not affected by the style.</p>
```
**[view](https://www.w3schools.com/css/tryit.asp?filename=trycss_syntax_id)**

## .>>class
```html
<style>
.center {
  text-align: center;
  color: red;
}
</style>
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