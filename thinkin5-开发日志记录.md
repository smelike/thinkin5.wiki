Welcome to the thinkin5 wiki!

学习 thinkphp5 框架的主要目的：

thinkphp 5 框架

1、主要目的是把 thinkphp 5 框架用起来，使用到项目中。遇到其他相类似的 php mvc 框架，能够做到马上上手，如：codeigniter，yii，cakephp 等。

2、有余力者，可以去了解 thinkphp 5 框架的执行流程，如：url 规则处理，数据过滤，model，安全处理，mysql 操作封装等等 

***

2017-10-05


使用 git 方式安装 thinkphp5：1、先 clone 应用目录；2、切换到应用目录中，clone thinkphp 框架；
（我创建的应用目录为 thinkin5）

***

2017-10-06

修改文件 thinkin5/application/config.php

1、开启应用调试模式，将 app_debug 的值 false 修改为 true;

2、取消支持多模块模式，将 app_multi_module 的值 true 修改为 false;

3、创建目录 controller 到 application 目录中，并且创建 Index 控制器文件 Index.php. 文件内容如下：

`namespace app\controller;`

`class Index {`
   `pulic function index() {`
       `echo __CLASS__ . __FUNCTION__;`
   `}`
`}`

4、配置文件 application/database.php，填写对应的 MySQL 服务器地址，以及 account&password；

5、通过 use think\Db，使用 Db::query($sql) 执行 sql 语句； 

***

2017-10-07 

1、修改配置文件 config.php, 设置 template_path = 'view/';

（注意：不支持多模板的设置下，视图的目录都是放在目录 public 中，而不是目录 application 中）

2、控制器中，查询所有数据(Db::table()->select())，赋值给模板($this->assign())，渲染模板并输出(return $this->fetch())

（要使用 $this->assign(), $this->fetch() 必须 extends \think\controller）

3、模板循环输出数据({volist name="" id=""}  ... {/volist})，模板中生成跳转的 controller & action 链接({:url('controller/action', ['var_field' => $var_name])})

***
2017-10-08
null
***

2017-10-09
null

***
2017-10-11
null
***

