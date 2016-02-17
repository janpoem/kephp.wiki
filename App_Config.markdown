# 项目配置

**App**部分索引

* [启动引导流程（Bootstrap）](App_Bootstrap)
* [应用程序配置（Config）](App_Config)
* [全局常量说明（Constants）](Base_Constant)

---------------------------------------------------------

一般来说，项目的配置目录包含以下的几个文件：

* common.php - 公共配置文件
* development.php - 针对开发环境的配置文件
* test.php - 针对测试环境的配置文件
* production.php - 针对正式上线环境的配置文件
* routes.php - 网站url路由分发配置文件

在项目初始化引导的过程中（new App过程中），会优先加载common.php文件，然后根据当前的执行的环境，决定加载相应的环境配置文件（development.php、test.php、production.php）。

在初始化Web实例，并执行了`$web->dispatch()`进行分发时，会开始加载routes.php文件。

## 如何确定当前的运行环境

默认的框架行为，是以PHP运行时的`$_SERVER['SERVER_NAME']`来判定当前运行环境的。

当`$_SERVER['SERVER_NAME']`为`localhost`、`127.0.0.1`、`0.0.0.0`、``(空字符)时，会认为当前为开发环境（KE_DEV），否则，则认为是正式上线环境（KE_PRO）。

然而这只是默认的框架行为。

以`myapp`为例，打开`src/MyApp/App.php`文件，第50行有一个属性`$servers`，这里可用来声明服务器和环境的对应关系：

```php
<?php

protected $servers = [
	'192.168.1.100' => KE_TEST, // 测试环境
	'kephp.com'     => KE_PRO,  // 正式环境
	'www.kephp.com' => KE_PRO,  // 正式环境
];

```

当然，如何判定当前的运行环境，不可能单纯的只靠SERVER_NAME来做识别，这实在太低能了。最根本的，可以通过重载`App`的`detectEnv`方法，来实现终极的判定。

```php
<?php

namespace MyApp;

use Ke\Loader;

class App extends \Ke\App

class App {

 	// 中间省去很多代码
	
	public function detectEnv()
	{
		$env = parent::detectEnv();
		if (KE_APP_MODE === CLI) {
			// 增加脚本环境下的环境识别
			// 具体如何做 ...
			$env = KE_DEV;
		}
		return $env;
	}
}

```

假如`detectEnv`返回的值，不是KE_DEV、KE_TEST、KE_PRO，kephp会直接将当前环境判定为KE_PRO，即正式上线的运行环境。所以请确保这个方法返回了你需要的值。

## 配置文件应该放什么内容

一般来说，数据库、缓存引擎会放在环境的配置文件中，很显然，不同的环境肯定有不同的访问。当然，还有一些情况，比如，开发时，我们要请求的是某个沙箱环境，而正式服务器需要换成正式的环境。

而common.php，则会放一些公共的配置信息，比如项目的SESSION_NAME，特定的接口uri、token等等。

## 如何配置数据库、缓存引擎

这里只演示目前默认的配置：

```php
<?php

use \Ke\Adm;

// Database config
Adm\Db::define([
	'default' => [
		'adapter'    => 'mysql',
		'db'         => 'myapp_db',
		// 'host'	 => '127.0.0.1',
		// 'port'	 => 3306
		'user'       => 'root',
		'password'   => '',
		'prefix'     => '', // 表前缀名
		// 'charset'    => 'utf8',
		// 'slaves'     => [], 
		// 从服务器配置，主要用于读写分离，kephp目前版本没有开放主从功能，只在agimvc中有效，暂时可以忽略这个字段
		// 'pdoOptions' => [],
		// PDO配置
	],
]);

// Cache config
Adm\Cache::define([
	'default' => [
		'adapter'    => 'redis',
		// 'prefix'     => '',
		// 缓存的key前缀
		// 'colon'      => CacheAdapter::DEFAULT_COLON,
		// key的分隔符，默认为 .
		'host'       => '127.0.0.1',
		'port'       => 6379,
		'pconnect'   => true,
		// 'db'         => null,
		// 这是redis专有的
		// 'serializer' => Redis::SERIALIZER_PHP,
		// 序列化方法，可选值
		// Redis::SERIALIZER_NONE,
		// Redis::SERIALIZER_IGBINARY
	],
]);

```

Memcached的配置：

```php
<?php

use \Ke\Adm;

// Cache config
Adm\Cache::define([
	'default' => [
		'adapter'    => 'memcache',
		// 'prefix'     => '',
		// 缓存的key前缀
		// 'colon'      => CacheAdapter::DEFAULT_COLON,
		// key的分隔符，默认为 .
		'host'       => '127.0.0.1',
		'port'       => 11211,
		'pconnect'   => true,
		// 'compressThreshold' => 0,
		// 压缩的阙值，比如1024
		// 'compressRatio'     => 0,
		// 压缩的比例，比如：0.5
	],
]);

```


## Asset配置

Asset主要是用来指定前端所需的资源，特指js和css。

但这里，kephp的asset和ror的asset概念有很大区别，我们不包含构建和打包的功能，实际上现在nodejs在前端资源构建上，已经非常非常强大了，都会用各种工具，less、glup什么的，虽然说国内这环境，npm跑起来还真费老劲了。

所以kephp的Asset，关注的是声明什么东西在哪里，并且是否已经加载了。通过他来指定相应的资源所在的位置（可以是本地环境，也可以是外部CDN的），他和glup等构建工具也没有任何冲突。

以下是一个简单的示例：

```php
<?php

use Ke\Web\Asset;

Asset::getInstance()->setLibraries([
	'jquery'     => [
		['js/jquery.js', 'js'],
		['js/jquery.cookie.js', 'js'],
		['js/jquery.address.js', 'js'],	
	],
	'underscore' => [
		['js/underscore', 'js'],
	],
	'uikit'		 => [
		['css/uikit', 'css'],
		['css/uikit_default', 'css', ['id' => 'uikit_theme']], // 这里我们指定一个id，我们还要换肤
		['css/uikit', 'js'],
	],
	'plupload'   => [
		['js/plupload', 'js'],
		['js/plupload.zh_CN', 'js'],
	],
	'ckeditor'   => [
		['js/ckeditor', 'js'],
	],
	'datepicker'   => [
		['js/datepicker', 'js'],
	],
	// header，只是一个象征性的取名，你完全可以叫别的什么名字，在这里我将他定义为需要页头引用的内容
	'header'     => [
		'jquery', // 引用上面我们定义的jquery
		'underscore', 
		'uikit',
	],
	'footer'     => [
//		'all-js',
	],
]);

```

如何使用呢？在任意的view、component、layout里使用`$web->asset('name')`方法，比如我在layout/default.phtml中

```php
<?php
/**
 * @var \Ke\Web\Web $web
 * @var \Ke\Web\Context $context
 * @var string $content
 */
?>
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title><?php print $this->title; ?></title>
	<?php 
	$web->asset('header');
	// 这里，引用了名叫header所定义的相关资源，header包含了jquery、undersscore、uikit 
	?>
</head>
<body>
<div>
	<?php print $content; ?>
</div>
</body>
</html>

```

Asset是全局索引的，任意已经加载过的前端类库，不会重复被加载。比如上述的例子，在layout中已经加载了`header`，而`header`已经包含了`jquery`、`underscore`、`uikit`，那么我在别的视图或者组件中，再调用`$web->asset('jquery')`，他都不会再加载了，因为页头已经加载过了。

这个是非常重要的，虽然说，现在安哥拉js、requirejs的，弄得js满天飞，好像很强大的样子（说真，我只感受到了繁琐的工作量，却没看到有什么特别的改善），可是js重复加载，你的js就像玩具散架了一样。网站的js、css还是要围绕网站的业务走，比如我们开发了一个上传的组件，需要加载`plupload`库，那么我们只需要：

```php
<?php

$web->asset('plupload');

?>
...html代码
<script type="text/javascript">
plupload.xxxxx;
</script>
```

假定某天，有路人甲开发的组件也需要用到`plupload`，他也只要保证执行一次`$web->asset('plupload')`即可，然后就可以安心的写代码了，两者并不会产生重复加载的冲突。

假定你的项目中使用了cdn，然而本地开发时，又希望能加载本地资源，可以在不同的环境配置文件，配置相应的Asset即可。

也包括，比如你使用了glup的构建工具，只要在不同环境中，声明引用不同资源即可。

```php
<?php
// production.php文件

Asset::getInstance()->setLibraries([
	'jquery'     => [
		['js/jquery.combine', 'js'], // 已经合并构建了
	],
	'underscore' => [
		['某cdn/underscore', 'js'], // 改用了外部的cdn
	],
	'uikit'		 => [
		['某cdn/uikit', 'css'],
		['某cdn/uikit', 'js'],
	],
	'plupload'   => [
		['某cdn/plupload', 'js'],
		['某cdn/plupload.zh_CN', 'js'],
	],
	'ckeditor'   => [
		['某cdn/ckeditor', 'js'],
	],
	'datepicker'   => [
		['某cdn/datepicker', 'js'],
	],
	// header，只是一个象征性的取名，你完全可以叫别的什么名字，在这里我将他定义为需要页头引用的内容
	'header'     => [
		'jquery', // 引用上面我们定义的jquery
		'underscore', 
		'uikit',
	],
	'footer'     => [
//		'all-js',
	],
]);

```

很显然，通过Asset，我们已经将相关资源做了正确的声明和引用，至于是不是有前端大神跑来拯救我们的项目，优化一下前端什么的，都不会影响项目的功能了。

在开发时，我们还是需要看到具体的每一个js文件，做得再好的开源类库，总会有出现bug的时候，能够分离调用，便于我们正确的找到问题所在，并作出调整。至于产品正式上线，进，可以采用各种公共cdn，为自己流量省点，其次，可以自己构建打包，然而再不行，我直接把开发环境切换过去，也能让网站功能正确运行，而不是对着混编了的js干瞪眼。我们要的是迅速能得到效果，但同时能尽快解决问题。


---------------------------------------------------------
