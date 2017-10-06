Welcome to the thinkin5 wiki!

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
