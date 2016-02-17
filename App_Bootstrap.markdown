# 启动引导流程（Bootstrap）

**App**部分索引

* [启动引导流程（Bootstrap）](App_Bootstrap)
* [应用程序配置（Config）](App_Config)
* [全局常量说明（Constants）](Base_Constant)

---------------------------------------------------------

## 初始项目的基本结构

```
config/        // 项目的配置文件目录
public/        // 网站访问的公共目录，也是网站的根目录
src/           // 源代码目录
.gitignore     // git的忽略文件，如果你使用的不是git，该文件可以删除
.htaccess      // Apache的目录配置文件，如果你使用nginx，可以忽略该文件
bootstrap.php  // 项目启动的引导文件，public/index.php和ke.php都引用这个文件。
ke.php         // 脚本命令的启动文件
```

假定你需要使用composer，则目录的结构会变为如下：

```
config/
public/
src/
vendor/       // composer类库目录
.gitignore
.htaccess
bootstrap.php
composer.json // composer配置文件
composer.lock // composer执行后的状态锁
ke.php
```

## kephp的全局脚本

假定你已经获取到kephp的源代码在`D:\htdocs\kephp`，并已经将这个路径添加到系统环境变量中。

在你执行`kephp`的脚本时，他会优先扫描你执行脚本的目录，搜寻是否存在`ke.php`的文件。假如存在则优先引用这个`ke.php`，否则则引用`D:\htdocs\kephp\ke.php`文件，作为脚本的启动文件。

所以，我们会自动识别出哪个是在项目环境内执行`kephp`，你完全不用担心应用程序（App）的专属设定会被全局的`ke.php`所覆盖。

## kephp如何与应用程序关联

在执行了`kephp new_app myapp`以后，会创建出一个初始的项目。

**bootstrap.php**文件：是衔接应用程序（当前App）、composer、kephp之间的连接点，也是一个初始的配置文件。

当然，这是专属于你的应用程序的引导和配置文件，你要如何去配置和修改这个文件，完全是你的自由。

打开bootstrap.php文件，会包含如下的内容：

```php
<?php
/**
 * kephp bootstrap file.
 */

require __DIR__ . '/../kephp/src/Ke/App.php';
require 'src/MyApp/App.php';

/** @var \Ke\App $APP */
global $app;

try {
	$app = new \MyApp\App(__DIR__);
}
catch (Throwable $throw) {
	print $throw->getMessage();
}
```

### Ke\App

`require __DIR__ . '/../kephp/src/Ke/App.php'`，这个文件引用了kephp所需要的初始引导的文件。引用进了这个`App.php`文件，你已经可以开始执行由`kephp`带给你的很多有趣而实用的函数（全局函数）。

同时，在执行创建一个`new_app`这个命令时，他会计算出全局的kephp类库所在目录，和你的应用程序之间的相对路径，并基于你当前应用的根目录，无副作用关联加载这条相对路径。

加载了Ke/App.php以后，会顺带的加载了以下的文件：

1. Ke\Base.php - 这里定义了必须的全局函数和常量
2. Ke\DirectoryRegistor.php - 这是一个目录注册和管理的类
3. Ke\Loader.php - 这是一个Loader，他包括了加载Class，和无Class关联的function文件，Loader继承自DirectoryRegistor。

加载了Ke/App.php以后，你可以基于`Ke\App`来创建一个应用程序的实例，但是这并不是我们推荐的方式。

### src/MyApp/App

大多数的PHP开源项目，都有一个不太好的重用方式：当你费尽千辛万苦完成了一个项目，当需要创建一个同类型的项目时，你需要复制当前已经完成的项目。当你又费尽千辛万苦的完成了新的项目时，并发现有些内容可以反推到旧的项目上时，你会发现，两者虽然基于同一个源，但很多东西已经不是同一回事。

这里具体的涉及到如下的内容：

1. HTML的标签结构，这是最难重用的部分。
2. 前端资源（js、css）的彼此依赖。
3. 数据库结构的细微变化 —— 引发的数据模型变化。
4. 类的属性变化。
5. 类的方法和函数具体到行级别的改变。

好，当然，这里并不是讨论如何去改变这种现状。只是对这种现象进行一种描述，也用此带入`src/MyApp/App`，属于你应用程序的App类。

首先，你可以将`MyApp\App`视作当前应用程序的一个基础的配置文件，事实上，当你打开这个文件，会发现一堆`protected`级别的属性，供你配置当前的应用程序。

其次，这个`MyApp\App`，也是应用程序级别（App）的关联的事件回调对象，他包含如下的几个关键事件接口：

```php
// 实例化一个应用程序时的回调事件，并且会将全局的Loader实例附带传回
protected function onConstruct(Loader $loader)
{
}

// 匹配到开发环境时的回调事件
protected function onDevelopment()
{
}

// 匹配到测试环境时的回调事件
protected function onTest()
{
}

// 匹配到正式上线环境时的回调事件
protected function onProduction()
{
}

// 这个函数是注册在PHP退出事件的回调事件
protected function onExiting()
{
}

```

初始创建的`MyApp\App`，这几个接口都被注释起来了，而kephp本身在声明这些接口时，也没有通过他们去内定的执行任何操作。你可以完全100%的安心去编写这里面的代码，而不用担心是不是要先`parent::onConstruct`，或者费尽思量的去猜测执行的顺序问题。

最后，一个`MyApp\App`的实例（`new MyApp\App`）象征性的代表了你的整个应用程序的基本目录结构。

```php
$app = new \MyApp\App(__DIR__);
```

在创建`MyApp\App`实例的第一个参数，就是整个应用程序的根目录。

如果指定的这个目录不存在，实例化过程会抛出一个错误。

对应的，我们也会将这个根目录绑定到**KE_APP_ROOT**这个全局常量上。但我们并不推荐你直接使用这个常量，除非在你无法获取到当前全局的应用程序时。

下面是我们推荐的取得应用程序的路径的方法。

### 获取路径

```php
$app->path('root'); // 取得应用程序的根目录
$app->path('log', 'development', 'log');
```

通过`path`方法，你可以获取到对应到应用程序根目录下相关联的路径。`path`方法接收三个参数：

第一个参数，你可以理解为目录，但更准确的含义是目录的alias名称。
第二个参数，可选，是基于第一个参数下的相对路径
第三个参数，可选，是这个路径名对应的后缀文件名称

```php
$app->path('config', 'common', 'php');
$app->path('config', 'common.php', 'php');
```

显然的，上述两个执行结果都只会返回`app\config\common.php`这个文件。

### 目录别名（Alias） x 实体目录（Dir）

在App层面，有两种类型的目录，目录别名（Alias）和实体路径（Dir）

**目录别名（Alias）**，是基于应用程序的根目录，设定目录别名，不需要指定一个真实路径。

**实体路径（Dir）**，是必须真实存在的目录，必须指定一个完整的绝对路径，并必须为一个目录。

通过`serDirs`的方法，你可以去定义具体的路径。

```php
$app->setDirs([
	'log' => 'logs', // log，是一个目录别名（Alias），log: /app/logs
	'mySrc' => 'D:\htdocs\mySrc', // mySrc，是一个绝对路径，mySrc: D:\htdocs\mySrc
]);

$app->getDirs(); // 取回当前已经实体化的目录+alias的目录。
```

如果可以的，我们更多的推荐使用目录别名（Alias），因为实体目录（Dir）具有更高的优先级，如果存在同名的目录别名和实体目录，`path`方法返回的结果，会优先取用实例目录的值。

kephp内定注册了一个别名`'web' => 'public'`，你可以通过以下的方式去改变这个值：

```php
// 1. 实例化的时候就指定
$app = new \MyApp\App(__DIR__, [
	'web' => 'other_path',
]);

// 2. 实例化以后再指定
$app->setDirs('web', 'other_path');

```

其次，`''`（空字符）、`'kephp'`、`'root'`，这三个关键字，已经被内定屏蔽掉了。

* `''` 等价于`'root'`；
* `'root'` 指定的是当前应用程序的根目录
* `'kephp'` 指定的是kephp的类库根目录

### 动态方法取得路径

App允许你通过动态的方法去获取得相关的路径：

```php
$app->root(); // 更友好、实用的方式取得应用程序的根目录，你还可以传具体的参数

// 这是上面setDirs指定的
$app->log('development.log'); // /app/log/development.log
$app->mySrc('MyApp', 'php');  // D:\htdocs\mySrc\MyApp.php
```

## Ke\Loader::start()

在创建了一个`App`实例以后，就会创建一个`Ke\Loader`的实例，并使其启动。

`Ke\Loader`是整个应用程序运行时的类（Class）和函数（function）的注册和管理器。

PHP提供了`spl_autoload_*`系列的函数来进行类（Class）自动加载管理，这是一个非常棒的设计。`Ke\Loader`的类加载机制方面，使用的就是PHP这部分的接口。

但PHP缺少了对无类函数的统一管理和注册，这方面[CI（CodeIgniter Web Framework）框架](https://www.codeigniter.com/)提供一个很好的模式，他将所有无类函数统一放在`helper`的目录下（包括核心类库和应用程序目录），并按照功能分文件存放。

在有了auloload以后，这些无类函数就像似有似无的游魂野鬼一般的存在。但其实无类函数有时候会更加简单、实用。面向对象，就存在对象的状态，而无类函数就是辅助工具，简单、精确的去解决一些实际问题，并且不依赖于任何状态。

所以kephp在这方面完全保留了无类函数的使用，加载的模式基本参照CI框架的模式，并进行了相应的扩充。

### 目录注册

kephp的loader创建时，默认注册了三个目录：

```php
$this->loader = new Loader([
	'dirs'    => [
		'appSrc'    => [$appSrc, 100, Loader::CLS],
		'appHelper' => ["{$appNsPath}/Helper", 100, Loader::HELPER],
		'keHelper'  => ["{$this->dirs['kephp']}/Ke/Helper", 1000, Loader::HELPER],
	],
]);
```

* `appSrc`，对应应用程序根目录下的src目录，优先级100，注册给`CLS`这个范围。
* `appHelper`，这是无类函数的存放目录，对应的是`src\MyApp\Helper`这个目录，优先级100，注册给`HELPER`这个范围。
* `keHelper`，这是kephp自带的无类函数的存放目录，对应的是`kephp\Ke\Helper`这个目录，优先级1000，注册给`HELPER`这个范围。

优先级，决定了在搜索一个类、函数文件时，遍历目录的优先顺序。

注册范围，决定了在搜索不同范围的文件时，关联的目录空间。`CLS`对应的就是类（Class），`Helper`对应的，就是无类函数。

我们将应用程序和kephp的目录的优先级都降低，目的是允许开发者注册和添加更多内定目录。

```php
$loader->setDirs([
	'mySrc'    => ['/anyPath/src', 10, Loader::CLS],
	'myHelper' => ['/anyPath/src/functions', 10, Loader::HELPER],
]);
```

这里注册的优先级为10

假定在搜寻某个Class时，他会按照：mySrc -> appSrc

假定在搜寻某个Helper时候，则会按照：myHelper -> appHelper -> keHelper

### 类注册

目录搜寻某种程度上消耗了一定的I/O性能，尤其当注册的目录比较多的时候。

所以我们提供了一种更直接的方式，即直接对类全名进行注册，kephp的核心类也使用这种方式。

```php
$loader->setClassPaths([
	'Hello\\World' => 'anyPath/Hello/World.php',
]);
```

这里，允许你将多个类注册在同一个文件上，并不会有冲突。

```php
$loader->setClassPaths([
	'Hello\\World'         => 'anyPath/Hello/World.php',
	'Hello\\World_Rebuild' => 'anyPath/Hello/World.php',
]);
```

我们也提供了一个直接加载文件的方式去注册类：

```php
$loader->importClassPaths('myClasses.php'); // 单个文件
$loader->importClassPaths('myClasses.php', 'myClasses2.php'); // 多个文件
```

类注册，同名的类后来者不可覆盖前者。如上述的两个类文件中：

```php
// myClasses.php

return [
	'Hello\\World' => 'anyPath/Hello/World.php',
];

// myClasses2.php

return [
	'Hello\\World' => 'anyPath/Hello/World2.php',
];

```

myClasses2.php中的`Hello\\World`将不会被注册。

Loader只遵循最基本的规则，不关心如何调控多个类文件声明之间关系。但是对于开发者来说，kephp提供了可选的方案：

```php
$vars = ['dir' => 'myPath'];
// 这里就是后来者可覆盖前者的方式
// 其实Ke\Loader本身也是使用这个函数，只是第三个参数的模式是：KE_IMPORT_ARRAY
$classes = import(['myClasses.php', 'myClasses2.php'], $vars, KE_IMPORT_MERGE);

$loader->setClassPaths($classes);
```

注册的类，将不再参与类目录的迭代搜寻，或者说他具有绝对的优先级，并且，如果你注册类在指定的路径中并不存在，`Ke\Loader`也不会再退而求其次的进入目录模式去搜寻，也即类注册，具有明确性，如果你注册了类，但类又不在指定的路径上，这后果需要你自己去承担。

### 类加载 x 无类函数加载 机制

类加载机制，使用的是取多个目录中第一个匹配到的结果。

无类函数加载的机制，使用的取多个目录中同时匹配的结果。

虽然无类函数会同时加载，但是因为无类函数的声明，使用的是如下的模式：

```php

if (!function_exists('hello_world')) {
	function hello_world() {
		echo 'hello world!';
	}
}

```

所以，同名的函数，依照其声明目录的优先级不同，加载顺序也会有不同。显然如果有先加载的无类函数已经声明了这个函数，后来就无法再声明了。

这个机制，也让开发者得以重载kephp内定的无类函数。

虽然有很大一部分的公共函数是注册在Base.php文件上，但这些函数的声明仍然使用的是上述的机制，所以你完全可以在加载`Ke/App.php`之前，去加载你自己的公共函数文件，来取代kephp所提供的公共函数（当然这在某种程度上会带来一些不确定性）。

kephp的**设计原则**就是：

1. 尽可能提供更多的自由扩展空间，并且极其容易的去扩展（Keep easy!）。
2. 专业性掩藏在易用性之后（Keep easy!）。

## App初始化

在App的实例身上，还有一个很关键的操作步骤，即初始化`$app->init()`。

初始化流程主要是加载相应环境的配置文件，彻底完善整个应用程序所需要的配置数据。

然而我们将这个初始化的操作步骤推后进行了。

1. 用户可以显式的去执行这个初始化。
2. 如果用户未执行，则在具体的上下文环境（`Web` or `Cli`）实例化时，才会去执行这个初始化步骤。

当然，这个细节其实用户不必关心到，他会悄悄的井然有序的进行。

## 获取全局的App实例

在`bootstrap.php`文件中，我们声明了`global $app`，实际上这并不是必须的。

```php
Ke\App::getApp();
MyApp\App::getApp();
```

上述两个方法，都会返回全局唯一的`App`实例。

相应的，如果你多次执行`new App`，是会报错的。

### 取得Web和Cli实例

Web和Cli全局实例获取，与App的获取方法类似，但是Web和Cli则没有限制重复创建实例的问题。

```php
Ke\Web\Web::getWeb();
Ke\Cli\Console::getConsole();
```

## 重用性

回到本篇章最开始的问题，也是引子，即重用性的问题。

当然，这里不是讨论如何解决重用性的问题，但是通过整篇的介绍，`Ke\App`提供了一种重用性的可能实施的入口。我不能不负责的说：使用kephp吧，使用他将彻底解决你的php代码重用性的问题。

重用性，是一种架构设计，也是一种开发的规范，不可能说通过使用某种产品就能得到彻底的解决。。

但是通过使用某种产品，他提供了一种机制，提供给你一种解决重用性问题的可能性，然而如何去实施，仍旧取决于开发者自身。

而具体的，kephp的`Ke\App`是如何提供解决重用性的问题，至此，因为`Web\Html`部分还未完全达到我心目中的100%，所以我不能拍着胸口去写一个空泛的方案。

但是在我设计整个kephp的过程中，我是朝着以下的架构去设计的：

1. kephp本身的代码，是可以和任意的PHP项目代码混合使用的（我的构思中，不存在用了kephp，从此不需要使用别的类库的思想）。
2. src的目录，同时允许存放多个实际项目的源代码。
3. 多个基于kephp创建的源代码都可以存在于src目录中，引用哪个App类，并创建全局的App实例，是通过`bootstrap.php`文件去实现的，全局的App是实例是唯一的。但是Class、Function、Component却是同时存在，而且是可以彼此加载引用的（只要你是在同一个机制底下）
	1. 类重用，建基于严格遵守面向对象编程的方式。
	2. 函数重用，则必须遵守上述提到的无类函数加载的机制。
	3. Component的重用，则建基于使用`Web\Html`的方式去构建标签，彻底的摆脱对html代码的依赖。（但我并不鼓励那种软件行业的使用类的方式去构建软件界面的模式）。
	4. Component自身，也是可重用的，这里仍有些需要解决一个关键性的问题。
4. 项目的配置是唯一。
5. 插件化，这个其实目前已经可以实现，而且我并不打算使用如ROR那种脚手架、插件的机制，而是确确实实的类（比如DocMen就是一个例子）。

---------------------------------------------------------