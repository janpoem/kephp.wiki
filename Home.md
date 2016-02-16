# Kephp 使用手册

[Kephp API 手册](http://kephp.herokuapp.com/doc/)

**手册目录**

* [项目配置](App_Config)
* [Web部分](Web_Index)
	* [全新的Router分发机制](Web_Router)
	* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
	* [彻底重构的Web输出和WebContext](Web_Render)
	* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)
* [Cli部分](Cli)
* [Adm部分](Adm)
* [全局常量说明](Base_Constant)

---------------------------------------------------------

因为已经内建了DocMen自动API生成工具，所以本文档着重描述非API范畴的东西。

## 基本约定

1. 代码缩进使用**tab**（`\t`），不使用**空格**（`\s`），原因如下：
	* tab只有一个`\t`，而空格，则是多个`\s`。
	* 在编辑器层面，可以手动设定`\t`的长度，喜欢的可以是4个空格长度或者2个空格长度，都可以。而空格则是强制性的。
	* 在代码编排上，`\t`更易于精确的点中目标，而`\s`。
2. 命名部分
	* **类命名 - Class Name**，首字母大写驼峰命名，允许使用`_`（下划线），如：Hello_World、Post、User_Log等。
	* **命名空间命名 - Namespace Name**，不做严格的限制，kephp的命名会采用类命名的习惯。
	* **类方法命名 - Class Method Name**，首字母小写驼峰命名，不允许加入`_`（下划线）。
		* 这里特指非控制器动作（Controller::action）的类方法命名，控制器动作会在下面单独制定规范。
		* 这种命名不包括无类函数（Function）命名，
	* **无类函数命名 - Function Name**，统一小写字母，下划线分隔（保持和php基础函数相似的命名风格），如：purge_path、compare_path、parse_class等。
	* **控制器命名 - Controller Name**，与**类命名 - Class Name**的风格一致，注意，`Controller`作为命名空间，而不是后缀，如：`MyApp\Controller\Index`，`MyApp\Controller\Admin\Auth`。
	* **控制器动作命名 - Controller Action Name**，与**无类函数命名 - Function Name**风格一致，全小写+下划线。特别注意，动作有一种特定命名：post_login，特指针对post请求的login的动作。 
	* **视图、组件、布局 - view, component, layout**，与**无类函数命名 - Function Name**风格一致，全小写+下划线。包括目录、文件名。如：layout/default.phtml、user/login.phtml等。
3. 文件名后缀
	* **视图、组件、布局 - view, component, layout**使用`.phtml`后缀名
	* 其他所有文件使用`.php`后缀名。
4. 其他说明
	* View的目录，目前仍然是使用大写目录名，View的存放目录可能会放入到项目的Component目录中，所以暂时该目录取名为View。

## 如何开始

获取到本项目的源代码：

```bash
git clone https://git.oschina.net/kephp/kephp.git
```

将本项目的目录添加进系统目录中（暂时只添加了windows的批处理命令）。

执行：

```bash
kephp new_app myapp
```

默认添加的项目，命名空间是基于项目名称的，如上述的`myapp`，生成的命名空间为：`Myapp`。

你可通过以下方式指定命名空间：

```bash
kephp new_app myapp -n=MyApp
```

进入这个目录。

```bash
cd myapp
```

## 项目结构说明

至此，日常开发就可以开始了。

项目的根目录，结构如下：

* config/ - 项目的配置文件目录
* public/ - 网站访问的公共目录，也是网站的根目录
* src/ - 源代码目录
* .gitignore - git的忽略文件，如果你不是使用git，请删除他。
* .htaccess - apache目录配置文件
* bootstrap.php - 项目的引导文件
* ke.php - 此项目的脚本执行的入口文件

**手册目录**

* [项目配置](App_Config)
* [Web部分](Web_Index)
	* [全新的Router分发机制](Web_Router)
	* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
	* [彻底重构的Web输出和WebContext](Web_Render)
	* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)
* [Cli部分](Cli)
* [Adm部分](Adm)
* [全局常量说明](Base_Constant)

---------------------------------------------------------