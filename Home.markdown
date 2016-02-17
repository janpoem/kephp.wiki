# Kephp 使用手册

**手册目录**

* [API 手册](http://kephp.herokuapp.com/)
* **App** - 应用程序
	* [启动引导流程（Bootstrap）](App_Bootstrap)
	* [应用程序配置（Config）](App_Config)
	* [全局常量说明（Constants）](Base_Constant)
* **Web** - 网站应用程序
	* [Web分发机制（Router）](Web_Router)
	* [可定制的控制器（Controller/Action）](Web_Controller_Action)
	* [Renderer和Context（Render）](Web_Render)
	* [Html构造器（Html）](Web_Html)
* **Cli** - 脚本命令行应用
* **Adm** - 动态数据模型
* **Utils** - 辅助工具库

---------------------------------------------------------

因为已经内建了DocMen自动API生成工具，所以本文档着重描述非API范畴的东西。

## 代码源说明

中国，使用`https://git.oschina.net/kephp/kephp.git`

国外，使用`https://github.com/janpoem/kephp.git`

我们的代码会优先发布在[git@oschina](http://git.oschina.net/kephp/kephp)，而后会mirror到github。

我们会实时的同步两边的Wiki的文档：

https://git.oschina.net/kephp/kephp/wikis

https://github.com/janpoem/kephp/wiki

开发者需要fork的，最好基于oschina的源进行fork，避免pull request时的版本冲突。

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

将kephp目录添加进系统环境变量中。

* Windows用户，请参考：[How to set the path and environment variables in Windows](http://www.computerhope.com/issues/ch000549.htm)
* Mac用户，请参考：[Environment variables in Mac OS X](http://stackoverflow.com/questions/603785/environment-variables-in-mac-os-x)
* Ubuntu，请参考：[Setting global environment variable for everyone](http://askubuntu.com/questions/261760/setting-global-environment-variable-for-everyone)
* CentOS，请参考：[Environment Variables](http://centoshowtos.org/environment-variables/)

而后，执行：

```bash
kephp new_app myapp
```

新创建的项目，项目的命名空间会根据你的项目名称生成，如上述的`myapp`，生成的命名空间为：`Myapp`。

你可通过以下方式指定具体的命名空间：

```bash
kephp new_app myapp -n=MyApp
```

## 初始项目的基本结构

进入这个目录。

```bash
cd myapp
ls
```

初始项目的基本结构，如下：

```
config/        // 项目的配置文件目录
public/        // 网站访问的公共目录，也是网站的根目录
src/           // 源代码目录
.gitignore     // git的忽略文件，如果你使用的不是git，该文件可以删除
.htaccess      // Apache的目录配置文件，如果你使用nginx，可以忽略该文件
bootstrap.php  // 项目启动的引导文件，public/index.php和ke.php都引用这个文件。
ke.php         // 脚本命令的启动文件
```

至此，已可以开始编程的工作，但在此之前我们仍推荐你继续阅读：

* **App** - 应用程序
	* [启动引导流程（Bootstrap）](App_Bootstrap)
	* [应用程序配置（Config）](App_Config)

---------------------------------------------------------

