## 1.helloworld.html
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="build/react.js"></script>
    <script src="build/JSXTransformer.js"></script>
  </head>
  <body>
    <div id="example"></div>
    <script type="text/jsx">
      React.render(
        <h1>Hello, world!</h1>,
        document.getElementById('example')
      );
    </script>
  </body>
</html>
```
## 2.在根目录下创建src,添加helloworld.js
```javascript
React.render(
  <h1>Hello, world!</h1>,
  document.getElementById('example')
);
```
## 3.安装离线转换工具
```shell
npm install -g react-tools
```
## 4.在build文件夹下自动生成 helloworld.js文件
```
React.render(
  React.createElement("h1", null, "Hello, world!"),
  document.getElementById('example')
);
```
## 5.将helloworld.html内容改为:
```
<!DOCTYPE html>
<html>
  <head>
    <title>Hello React!</title>
    <script src="build/react.js"></script>
  </head>
  <body>
    <div id="example"></div>
     <script src="build/helloworld.js"></script>
    </script>
  </body>
</html>
```

## 完成