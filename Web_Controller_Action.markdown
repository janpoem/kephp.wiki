# 超超超超高级可定制化的控制器 —— 动作

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]

---------------------------------------------------------

控制器我已经实现得麻木了。实现了无数多个版本，无数多种模式。所以这次我提供了一个可完全由开发者自行高阶定制的控制器，当然kephp有一套默认的行为模式，但完全推荐开发者进行重构。

## 命名

重要的事情，说第二次。

控制器（Controller）的命名，采用**类命名 - Class Name**规则，即首字母大写驼峰，允许下划线`_`。

动作（Action）的命名，采用**无类函数命名 - Function**规则，全小写，允许下划线。

### 控制器的存放

一般的控制器，存放在`app/src/AppNamespace/Controller`目录下。

特定的控制器，则完全无任何限制，你可以随意的放在你喜欢的地方——只要loader能加载到，当然App::loader也是可定制的。

### 第三次你说了算

命名风格并不是一成不变的，但是也不能乱变，所以，我提供一个统一的定制的入口，即Web类。

要对命名风格进行改变，可以实现自己的Web类（当然，你必须继承自Web）：

```php
<?php

class MyWeb extends Ke\Web\Web {

	// 过滤Router匹配得到的controller
	public function filterController(string $controller, bool $returnDefault = true): string
	{
	}

	// 过滤Router匹配得到的action
	public function filterAction(string $action, bool $returnDefault = true): string
	{
	}

	// 基于controller生成真正的ControllerClass
	public function makeControllerClass(string $controller)
	{
	}

	// 过滤Router匹配的结果值
	public function filterRouterResult(Result $result): array
	{
	}

	// 基于当前的controller#action，生成对应的view
	public function getActionView()
	{
	}
}

```

上述的两个接口，决定了整个应用程序是对controller和action进行命名的。当然自己实现一个Web的好处并不止于控制命名了，后面会具体介绍，这里点到即止，不然篇幅太长。

### 访问名和实际的类名、方法名分离

因为命名是可变的，所以访问名和实际类名、方法名也是分离的。

默认的行为里：

index控制器 => MyApp\Controller\Index

如果我想查询我现在在哪个控制器，统一使用访问名——就是index，小写的那个部分。

整个Router匹配回来的值，都会交给`filterController`，`filterAction`，进行强制的转换，框架默认的行为是强制转了小写。

而后再执行`makeControllerClass`，生成最终的ControllerClass。

是的，RoR面世已经10多年了，别再玩老把戏了。

当然，我们鼓励的，是开发者（团队）形成自己的约束和命名习惯，这样既不会被框架绑架，同时也更好的保证自己项目代码的私密性。同时，应该将这种实现形成自己的类库，随时可以和kephp结合。这是我们最希望做到的局面，真正的开放，包容并序。这才是我们开放这种层级定制的真实意图所在，而不是仅仅只为了一个华而不实的特性——这也是我思考了很久的事情。

## 动作链

新版本的控制器，使用动作链。但框架的默认的动作链，只对非get请求生效，并且不强制控制中断动作链的断点。

默认行为的动作链方式，假定有login的动作，

当作为get请求时：

```
login
```

当作为post请求时：

```
login
post_login
```

虽然php很少会提及put和delete请求，但她是同样存在的：

```
login
put_login or delete_login
```

### 自定制的动作链

好低级的动作链啊！

是的，其实我无心于将kephp默认的动作链做得过分花哨。但是其实他是可以很花哨的。

改进动作链，基于对Controller的方法重载，这里就落实到具体每个Controller了。实际上我们推荐使用类似这样的controller结构：

```

abstract class Abs exnteds Ke\Controller // 声明了抽象化，他就不会再分发时被实例化。
class Index extends Abs
class User extends Abs

abstract class Admin\Abs exnteds Ke\Controller // 声明了抽象化，他就不会再分发时被实例化。
class Admin\Index exnteds Admin\Abs
class Admin\XXX exnteds Admin\Abs

```

当然，其实我们更鼓励：

```

abstract class MyCompany\Controller exnteds Ke\Controller

abstract class Abs exnteds MyCompany\Controller
class Index extends Abs

```

定制动作链，主要实现重载以下接口：

```php
<?php

class MyController exnteds Ke\Controller {
	
	// 这里是基于传入的一个基础的action，生成相关的动作链
	public function makeActions(string $action)
	{
	}

	// 这里是传入一个动作名，启动执行动作的入口
	public function action(string $action)
	{
	}

	// 这里是当一个动作不存在时，该如何做的接口，默认行为是直接抛出了一个错误
	protected function onMissing(string $action)
	{
	}

	// 这里，返回的是一个数组，对应的是执行具体的action时传递给action的参数
	protected function getActionArgs(array $params): array
	{
	}
}

```

是的，很显然，`action`这个接口，是直接定制整个Controller如何执行动作的关键点，然而有时候我们又很懒，不想搞那么多东西，所以我暴露出深浅不同的接口。

所以不要问能不能这样，能不能那样，请直接上代码吧，用代码说话。

## 动作的结束 - 输出

默认的框架行为，支持如下三种行为去控制输出

1. 什么都不做，什么都不返回，因为默认的行为是View输出，他会调用`Web::getActionView()`的方法来取得输出的view。
2. 返回，默认的行为是View输出，则根据你返回的内容来尝试寻找View匹配，然而你也可以试试`return 'widget/hello'`，他会用widget来输出。
3. 不返回，但执行强制的输出方法，分别有：`$this->view`、`$this->json`、`$this->text`、`$this->status`、`$this->redirect`。

### 什么是Status

特别说说，其他的都好理解，特别说说`$this->status`，这个东西返回的是一个表示状态类的实例，最终输出的实际上是json格式。

什么叫状态类呢，就是除了包含`true` or `false`之类的对或者错的状态外，还包含基本的`message`和`data`。除了`Success(true)`和`Failure(false)`两种状态外，还有一种叫做`CodeStatus`，即具体的状态值，是一个具体的代码，而非简单的true false。

具体的介绍请看：

* [Ke\Utils\Status](http://kephp.herokuapp.com/doc/class/Ke/Utils/Status/)
* [Ke\Utils\Success](http://kephp.herokuapp.com/doc/class/Ke/Utils/Success/)
* [Ke\Utils\Failure](http://kephp.herokuapp.com/doc/class/Ke/Utils/Failure/)
* [Ke\Utils\CodeStatus](http://kephp.herokuapp.com/doc/class/Ke/Utils/CodeStatus/)

Status并不是简单将状态和数据作为JSON格式输出，而是用于简化整个开发流程，并且可以到处流转的一个类。比如：

```php
<?php

// 用户行为接口封装
trait User_Auth_Ops {
	
	public static function login(array $data) {
		if ($ok) {
			return new Ke\Utils\Success('登录成功');
		}
		elseif ($error1) {
			return new Ke\Utils\Failure('登录失败！', ['account' => 'error1']); // 往前面输出部分错误信息
		}
		return new Ke\Utils\Failure('无效请求！'); // 虽然都是失败了
	}
}

// 然后我们的用户模型
class User extends Ke\Model {
	
	use User_Auth_Ops;
}


namespace Controller;

// 在控制器层面
class User extends Abs {
		
	public function login() {
		// login没什么可做的，就输出user/login的view好了。
	}

	public function post_login() {
		// 真正的处理在这里，是的，多么的简单，我们直接把这个状态朝前推送就是了
		// 当然，这里假定我们前端已经设定好了，登录是json返回的结果。
		$this->status(User::login($this->http->getSecurityData()));
	}
}

```

`$this->http->getSecurityData()`这个又是啥呢，这个到Http部分再说。

### 定制输出

输出也是可以定制的：

```php
<?php

class MyController exnteds Ke\Controller {
	
	// 默认的返回行为，默认的框架，在这里定制了返回输出View，但其实你完全可以让他返回成别的方式输出
	protected function defaultReturn(...$return)
	{
	}

	// 这是一个事件，完全交给开发者去定制。你完全可以在这里，接到Renderer，然后将它变为另外一个Renderer
	protected function onRender(Renderer $renderer)
	{
	}
}

```

## 其他

### onConstruct

这个是每个控制器实例化时会被调用的接口，也是开放给开发者重载的接口。

### Controller内部的公共属性

呃，只有4个：

```php

// 当前的Web实例
protected $web = null;

// 当前的请求的http数据实例
protected $http = null;

// 输出到View层的页面Title
public $title = '';

// 输出时使用的layout
public $layout = null;

```

## 控制之名

### Where am I?

要知道自己现在在哪个控制器、动作：

```php
$this->web->getController(); // 取回当前控制器的访问名，注意不是类名
$this->web->getAction();     // 取回当前的动作名的访问名，注意不是方法名
$this->web->getFormat();     // 取回当前请求匹配的后缀格式

$this->web->isController('index'); // 当前是不是某个controller，注意都是访问名
$this->web->isAction('index');     // 当前是不是某个action

$this->web->is('admin/index#index'); // 当前是不是某个namespace/controller#action
$this->web->is('index#index');       // 当前是不是某个controller#action
$this->web->is('#index');            // 当前是不是某个#action

$this->web->in('index#index', 'index#login'); // 当前是不是在某个controller#action区间之内？

$this->web->isRender();      // 当前的Web是不是已经渲染输出了（包括recirect）
```

### 取得更多分发的数据细节：

```php

$this->web->params();                   // 取得分发时所获得的全部数据
$this->web->params('class', null);      //  取得Class，如果没有，指定一个默认返回值
$this->web->params('controller', null); // 同上
$this->web->params('action', null);     // 同上
$this->web->params('data', []);         // 取得url匹配时，通过正则匹配到的特殊数据

$this->web->tail();        // 取得Url匹配剩余的tail部分的数据，不指定参数，返回整段tail，字符串格式
$this->web->tail(0, null); // 取得tail[0]位的数据，并指定一个默认返回。

```

tail的处理，是以`/`进行分割的。比如：`aa/bb/cc`，`tail(0)`，返回的是aa

### goto anywhere

我们需要到处去，到处走的亲：

```php

$this->web->controllerLink('path', []); // 生成基于当前控制名前缀匹配的连接

$this->web->uri('path', 'queryString'); // 生成基于当前项目的http base的uri
$this->web->getBaseUri();               // 取得这个项目的http base对应的uri
$this->web->setBaseUri(Uri $uri);       // 我需要设定别的http base的uri

// 当然，实际上，有时候我们也可以温柔的这样做：
// 这儿样就全局使用$web->uri()生成的连接都带有了user_token了。
$this->web->getBaseUri()->setQuery(['user_token' => '123']); 

$this->http->newUri('path', 'query');   // 基于当前请求的uri生成一个新的uri。

// controller
$this->redirect('path', 'query');       // 我们要到处跳转

```

Uri是基础的Uri对象属性和方法的封装。Http继承自Uri，但包含了更多的信息和数据。

具体的使用请参考API文档：

* [Ke\Uri](http://kephp.herokuapp.com/doc/class/Ke/Uri/)
* [Ke\Web\Http](http://kephp.herokuapp.com/doc/class/Ke/Web/Http/)

特别说明一下，Uri和Http的`newUri`的问题。

newUri会基于Uri对象的数据，克隆出一个新的Uri实例。包括Http::newUri，也只会克隆Uri部分的数据，而不会克隆多余的数据。

这个Uri的类我重构了3次，尽量确保其精致度，以完全可以供开发者后继的继承使用，来实现自己需要的类。并且有足够的接口。Http就是一个例子。

并且，Uri完全支持外链，比如：`$this->web->uri('http://www.163.com/')`，实际上他自己掌控着，判断当前Uri的数据，是否是一个本机数据，如果是本机数据，则不会输出Authrity部分的信息（scheme host port user password），而仅输出path、querystring、fragment。

---------------------------------------------------------

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)