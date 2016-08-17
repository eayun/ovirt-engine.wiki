#

用jquery.localize.js完成语言国际化
##总结：
通过jquery.localize.js库可以对你已经编写好的页面进行其他语言的国际化
##使用步骤
####通过案例说明
下载[jquery.localize.js](https://github.com/coderifous/jquery-localize) 存放在目录结构下的/disk下面

简单的html

```
<!DOCTYPE html>
<html >
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
      <script src="http://libs.baidu.com/jquery/2.1.4/jquery.min.js" type="text/javascript" charset="utf-8"></script>
      <script src="js/jquery.localize.min.js" type="text/javascript" charset="utf-8"></script>
    <title>Localize Test</title>
  </head>
  <body>
    <p data-localize="monday">周一</p>
    <p data-localize="tuesday">周二</p>
    <p data-localize="wednesday">周三</p>
    <p data-localize="week.thursday">周四</p>
    <p data-localize="week.firday">周五</p>
    <p data-localize="week.saturday">周六</p>
    <p data-localize="week.sunday">周日</p>
    <p data-localize="everyday.day">每天</p>
    <button onclick="load()">load</button>
    <script type="text/javascript" charset="utf-8">
        function load(){
            $("[data-localize]").localize("application", { language: "en" })
           }
    </script>
  </body>

</html>
```

对应的application-en.json 文件

```
{
    "monday": "Monday",
    "tuesday": "Tuesday",
    "wednesday": "Wednesday",
  "week": {
    "thursday": "Thursday",
    "friday": "Friday",
    "saturday": "Saturday",
    "sunday": "Sunday"
  },
  "everyday": {
    "day": "Day"
  }
}
```

* 首先要加载jquery.localize.min.js。
* 编写好json文件。预先设计好想要国际化的文档/单词。例如上面html将属性名为**"monday"**标签内容**"周一"**翻译成**"Monday"**。需要在json中定义**"monday": "Monday"**。
* 在你需要国际化的文档或是单词的标签中添加data-localize属性。假如文档没有标签可以自己定一个<p data-localize="">文档/单词</p>或者其他标签
* 在js中引用json文件。关于json文件的命名规范XX-XX.json
```
$("[data-localize]").localize("application", { language: "en" })
```
* 当点击按钮，会自动加载相应格式名的json。
* 根据json中的**key**寻找html中相应标签属性名。将文档/词语翻译成相应的**value**
