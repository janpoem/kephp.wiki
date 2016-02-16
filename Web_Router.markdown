# Web —— 全新的Router分发机制

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]

---------------------------------------------------------

## 传统模式

所谓传统，是指最早模仿自ror分发模式。

在config/routes.php中，可以配置网站的分发，下面做简单的说明。

假定当前的routes.php配置如下（也是刚创建项目时的状态）：

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
];

```

### 默认的分发

传统的分发，遵循如下的规则：

```
controller/action/tail.format
```

比如：

```
index/login        => controller: index, aciton: login
hello              => controller: hello, action: index
post/edit/1/a/b/c  => controller: post,  action: edit, tail: 1/a/b/c
```

特别说明，tail部分，不会像ror那样作为键值对匹配，而是类似CI框架，以一个数组方式来记录：tail(0) => 1，tail(1) => a，如此类推。

默认模式的分发，不能包含namespace，比如：

```
admin/user/edit/new => controller: admin, action: user, tail: edit/new
```

### 指定前缀

指定前缀，也叫作前缀拦截模式。

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
	'admin' => [], // 这里我们指定了前缀为admin的拦截
];

```

这时，凡是以admin开头的uri就会自动匹配第二个节点的配置。

```
admin/user/edit/new => controller: admin/user, action: edit, tail: new
```

这里，我们并没有指定admin前缀的namespace，他会自动使用`admin`作为namespace，当然我们也可以指定：

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
	'admin' => [
		'namespace' => 'test',
	],
];

```

那么刚才的uri匹配会变成：

```
admin/user/edit/new => controller: test/user, action: edit, tail: new
```

事实上，我们还可以对匹配的路径进行指定：

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
	'admin' => [
		'namespace' => 'test',
		'path'      => 'my/admin',
	],
];

```

而刚才的uri，会恢复原来的匹配

```
admin/user/edit/new => controller: admin/user, action: edit, tail: new
```

要匹配中这次的修改，uri应该是：

```
my/admin/user/edit/new => controller: test/user, action: edit, tail: new
```

如果我们将`namespace`字段拿走的话：

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
	'admin' => [
		'path'      => 'my/admin',
	],
];

```

这条uri的匹配会变为

```
my/admin/user/edit/new => controller: admin/user, action: edit, tail: new
```

实际上，uri路径前缀的拦截，其实可以深层拦截

```php
<?php
/**
 * @var \Ke\Web\Route\Router $router
 * App routes config file.
 */

$router->routes = [
	'*' => [],
	'admin' => [],
	'admin/rebuild' => [
		'namespace' => 'admin',
	]
];

```

会有如下的匹配

```
admin/user         => controller: admin/user,  action: index
admin/rebuild      => controller: admin/index, action: index
admin/rebuild/user => controller: admin/user,  action: index // 又回来了。
```

### 重定向映射

```php

$router->routes = [
	'*' => [
		'mappings' => [
			['login', 'index#login'],
		],
	],
];

```

在`mappings`中，以数组的方式声明一个重定向的声明。

0: 重定向的基本规则
1: 重定向指向的controller action，字符格式为：namespace/controller#action
2: 基本规则中使用到的变量的正则

上述的例子，凡是：

```
login
login/xxxx/yyyy
```

都会匹配到`index#login`，也即：`controller: index, action: login`。

```php

$router->routes = [
	'*' => [
		'mappings' => [
			['user/{id}/{action}', 'user'],
		],
	],
];

```

上述例子，声明了一个包括变量的基本规则，变量以`{}`包裹。这条规则匹配：

```php
user/100/edit           => user#edit
user/100/edit/password  => user#edit, tail: password
user/100/profile        => user#profile
```

正常来说，在匹配规则中包含了变量，需要在第三个参数中指明这个变量对应的基本正则表达式，但是router本身也包含了一些内定好的基本正则表达式，包括如下：

```php

public $tokens = [
	'controller' => '[a-z0-9\_\-\.]+',
	'action'     => '[a-z0-9\_\-\.]+',
	'id'         => '[\d]+',
	'name'       => '[a-z\x7f-\xff][a-z0-9\x7f-\xff\_\-\.]*',
	'year'       => '19[\d]{2}|20[\d]{2}',
	'month'      => '[\d]{1}|0[\d]{1}|1[0-2]',
	'day'        => '[\d]{1}|[0-2][\d]{1}|3[0-1]{1}',
];

```

这些被作为公共的基本表达式，开发者可以在routes.php文件中，对这些基本表达式做修正：

```php
<?php

// 修改id的表达式
$router->tokens['id'] = '[a-z0-9]+';

$router->routes = [
	'*' => [
		'mappings' => [
			['user/{id}/{action}', 'user'],
		],
	],
];


```

下面是一个完整的重定向匹配的规则：

```php
<?php

$router->routes = [
	'*' => [
		'mappings' => [
			['user/{id}/{action}', 'user'],
			['log_{type}', 'index#auth', ['type' => 'in|out']],
			
		],
	],
];


```

相应的，落到action执行层面：

```php

// index controller
public function auth(string $type = 'in')
{
}

// user controller
public function edit($userId = null)
{
}

```

传统模式，默认的action会被指定为`index`，允许指定action，来调整默认的action：

```php

$router->routes = [
	'*' => [
		'action' => 'default',
	],
];

```

### action字段

注意，传统分发模式里，action的指定，具有很强的覆盖性，除非有其他的前缀拦截，否则全部的action都将变为你指定的action。

如上述这个例子中：

```
index           => index#default
user            => user#default
admin           => admin#default
```

```php

$router->routes = [
	'*' => [
		'action' => 'default',
	],
	'admin' => [
		
	],
];

```

假定我设定了一个admin的前缀拦截器，那么action = default只对除了admin前缀除外的规则生效：

```
index           => index#default
user            => user#default
admin           => admin/index#index
```


### 重定向的事件

原计划中，重定向的规则中，允许加入`onMatch`，来增加一个匹配时的事件，然而目前暂时不开放，原因是，会让事情变得复杂。


## Controller分发

以前缀拦截为基础，将所有请求都指向到具某个的controller上。

controller模式下的默认分发规则：

```
action/tail.format
```

```php
<?php

$router->routes = [
	'*' => [
		'controller' => 'index',
		'mappings' => [
			['logout', 'user#logout'],
		]
	],
];


```

这样，所有的url匹配都会指向到index的控制器上。因为已经指定了controller，所以uri path剩余的部分，会以action进行匹配：

```
login            => index#login
register         => index#register
user			 => index#user
```

mappings的重定向规则在这里仍然是有效的，他可以让你指定例外的情况。

同时，前缀拦截的模式，仍然高于任何分发的模式：

```php
<?php

$router->routes = [
	'*' => [
	],
	'user' => [
		
	]
];


```

如上修改，`user`的请求会被转发到：user/index#index，因为默认的传统分发模式，如果我们希望无namespace的话，我们可以指定controller：

```php
<?php

$router->routes = [
	'*' => [
	],
	'user' => [
		'controller' => 'user',
	]
];

```

Controller模式下，在namespace字段的处理方式会和传统模式有少许区别。

传统模式下，namespace字段如果不设定，会根据指定前缀自行添加namespace。

Controller模式下，namespace字段如果不设定，则不会自行添加。

```php
<?php

$router->routes = [
	'*' => [
	],
	'user1' => [
		'controller' => 'user1',
	],
	'user2' => [
	]
];

```

```
user1    => user1#index
user2    => user2/index#index
```

Controller模式下，action字段的识别，和传统模式是一样。

## Class分发

这是一种更高级的分发，具有极高的重用性，其中kephp的DocMen就是使用这种分发模式。

在Class分发模式下，namespace和controller字段将会失效。

Class模式下的默认分发规则与controller类似： 

```
action/tail.format
```

```php
<?php

$router->routes = [
	'*' => [
	],
	'doc' => [
		'class' => Ke\Utils\DocController::class,
	],
];

```

在Class模式下，mappings仍然有效。

Class模式下，action绝对优先的拦截性，如果指定了action字段，在mappings无匹配时，会全部转发到action字段上，不再使用默认的分发规则做匹配。比如：

```php
<?php

$router->routes = [
	'*' => [
	],
	'doc' => [
		'class'  => Ke\Utils\DocController::class,
		'action' => 'index',
		'mappings' => [
			['{scope}(/{name})', '#show', ['scope' => 'class|namespace|function|file']]
		]
	],
];

```

这组规则，会使匹配的规则如下：

1. 检查是否匹配mappings的规则，如匹配，则转到show动作。
2. 无论什么路径，都全部交给index动作。

而DocMen的实际规则设定是：

```php
<?php

$router->routes = [
	'*' => [
	],
	'doc' => [
		'class'  => Ke\Utils\DocController::class,
		'mappings' => [
			['{scope}(/{name})', '#show', ['scope' => 'class|namespace|function|file']]
		]
	],
];

```

这组规则，会使匹配的规则如下：

1. 检查是否匹配mappings的规则，如匹配，则转到show动作。
2. 按照`action/tail.format`规则进行匹配。

所以，如果你请求一个奇怪的路径，他会报错，说动作不存在，比如：[一个不存在的动作 - doc/nothing](http://kephp.herokuapp.com/doc/nothing)

## 高级定制

Router提供了更多可扩充的空间：

```php
<?php

// 修改默认的符号表
// 注意，这里最好用$router->symbols['xxx']的方式来修改
$router->symbols = [];
// 当前符号表里面默认的内容
// public $symbols = [
//		'('           => '(?:',
//		')'           => ')',
//		')?'          => ')?',
//		'$action'     => '{action}',
//		'$controller' => '{controller}',
//		'*'           => '{name}',
//	];

// 默认的令牌，刚才已经说明过
$router->tokens = [...];

// 传统模式下的默认分发规则，以下是当前默认值，这里是一个数组，你可以加很多很多...
$this->controllerMappings = [
	'({controller}(/{action})?)?', // 当前的默认值
];

// controller和Class模式下的默认分发规则，以下是当前默认值，这里是一个数组，你可以加很多很多...
$this->actionMappings = [
	'({action})?', // 当前的默认值
];

$router->routes = [
	'*' => [
	],
];

```

一条uri匹配规则的正则表达式建立过程，简单的说，遵循下述的顺序：

1. 用符号表中的内容（symbols），进行简单的字符替换
2. 用公共令牌表中的内容（tokens），结合这条规则的自定义令牌，合并，而后替换规则中的变量。
3. 最后构建出完整的正则表达式。

## Web的前置routes

在加载项目配置中的`routes.php`之前，Web容器本身有一个前置的routes空间，会在加载`routes.php`之前，先行装载到Router中。

这部分前置routes，是用于实现未来的扩展使用的，同时kephp本身不会内置任何默认的前置routes，所有前置routes都由开发者自己的行为造成。

比如：

```php
<?php

usee Ke\Utils\DocMen;

$doc = new DocMen($app->path('doc/kephp2'), $app->kephp(), 'kephp_doc', function() {
	$this->setGenerable(false);
});

DocMen::register($doc);
```

这里我们创建了一个DocMen的实例，并为其设定了`kephp_doc`的路径前缀名。

其后我们调用`DocMen::register($doc)`将这个DocMen实例进行注册，注意，这个注册行为，就会将`kephp_doc`这个前缀拦截器正式添加进Web的前置Routes中，实际上他执行的是：

```php
<?php

Web::registerRoutes([
	'kephp_doc' => [
		...
	],
]);
```

再未执行Web实例的分发（dispatch）之前，我们都可以对前置的Routes进行操作：

```php
<?php

Web::updateRoute('kephp_doc', [...]);

Web::removeRoute('kephp_doc');

```

一旦Web实例开始分发（dispatch），我们仍然可以在`routes.php`中进行最终的设定：

```php
<?php

// routes.php

unset($router->routes['kephp_doc']);

```

或者我们可以在这里，做一个高明的拦截：

```php
<?php

// routes.php

$router->setNode('kephp_doc', [
    'class'      => null,    // 我们将它原来的class抹除掉
    'controller' => 'mydoc', // 并将其指向给我们自定义的控制器
]);

```

注意，如果有前置的Routes，那么routes.php的声明，就需要指定具体的字段了，而不能直接用一个`=`来解决了。

```php
<?php

$router->routes['*'] = [
	// ...
];

// routes.php

$router->setNode('kephp_doc', [
    'class'      => null,    // 我们将它原来的class抹除掉
    'controller' => 'mydoc', // 并将其指向给我们自定义的控制器
]);

```

---------------------------------------------------------

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)