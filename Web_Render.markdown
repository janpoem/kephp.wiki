# 彻底重构的Web输出和WebContext

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]

---------------------------------------------------------

渲染部分，是这次重构最花精力，也最花心思的部分，渲染输出部分，涉及到输出控制的粒度，PHP作为网页开发方面的强势语言，其动态特性，良好的调试性，更注定应该在Web输出部分下大力气。

## Renderer基本结构

```php
<?php

abstract class Ke\Web\Render\Renderer {} // 这是一个抽象类，

// 视图输出
// 对应的就是$controller->view()
class Ke\Web\Render\View extends Ke\Web\Render\Renderer {} 

// 文本输出
// 对应的就是$controller->text()、$controller->json()、$controller->status()
class Ke\Web\Render\Text extends Ke\Web\Render\Renderer {} 

// http header跳转输出
// 对应的就是$controller->redirect()
class Ke\Web\Render\Redirection extends Ke\Web\Render\Renderer {} 

// Web部分的错误异常输出
// 所有抛出异常错误、或者触发了php错误，都会放弃已有的Renderer，而统一转用Error来进行渲染输出
class Ke\Web\Render\Error extends Ke\Web\Render\Renderer {} 

```

## 渲染的流程

从Controller调用了渲染输出的方法后：

1. 将当前Controller所持有的实例变量转移到全局Web实例上（实际上是朝WebContext绑定），这一步，是通过`Controller::rendering`实现的，这个方法是不允许重载的。
2. 完善并构建一个具体的Renderer实例，并执行这个Renderer实例的`Renderer::render`方法。
3. `Renderer::render`方法里，会控制并清理`OutputBuffer`，并朝全局Web实例注册当前正在输出的Renderer实例。经过这次注册，即表明当前Web已经渲染输出了，无法再执行任何的action和Renderer实例的render方法。
4. `Renderer::rendering`，执行具体Renderer的渲染输出方法，这个由上述的具体类自行控制。

### Renderer三接口

Renderer这个抽象类，定义了三个抽象接口：

```

// 启动渲染输出的执行点入口
abstract protected function rendering();

// 在开始渲染后，后调用这个接口，获取到这次渲染需要输出的内容，这里应该返回字符内容
abstract public function getContent();

// 这是一个反向控制向Renderer传入、改变输出内容的接口
abstract public function setContent($content);

```

这三个接口具有无比的意义（呀呸，你丫要脸不），下文会详细介绍。

### Web在输出时候的接口

Web实例本身也具有输出时的接口，这些接口如下：

```

// Web实例是否已经开始渲染了，开始渲染的话，其他所有action和渲染都会禁止再执行。
public function isRender();

// 取回当前的渲染器实例，注意，如果没启动到渲染流程，这里是有可能返回null的
public function getRenderer()

// 注册当前的渲染器实例，这里是触发Web后续的渲染接口的入口
public function registerRenderer(Renderer $renderer, $assign = null)

// 渲染事件接口，这里会将正在渲染的实例传回
public function onRender(Renderer $renderer)


```

当然，实际上Controller也保持了`onRender`的接口，所以到底是从Controller层面去控制，还是从Web实例的层面去控制，这个完全交给开发者去控制，kephp并不做任何限定。

### 接口弄啥咧？

显然，除了反向控制输出的内容外，还有一个很重要的点：ViewCache。

是的，这是一个最最重要的一个特性。

然而大侠，你的kephp并没有实现什么鸟ViewCache之类的东西吧——是的。

因为，我们决定将这个实现交给开发者自己，我们依然不预定任何默认的行为，何况我个人认为，PHP的渲染（不是那些什么狗屁模板），已经很快很奇葩了。

首先我们实现了一个[CacheModelTrait](http://kephp.herokuapp.com/doc/class/Ke/Adm/CacheModelTrait/)，这个特质的设计意图，就是希望能简单、快速的让任何类，都具有将自己持有的数据、状态迅速的存入缓存引擎，乃至再次被快速的激活。

并且我们提供了完善的控制接口，去朝渲染输出类反向输出。

如何实现，实现哪些细节，只是一个Idea，关键是如何抛开各种复杂的细节，去针对业务需求实现一个ViewCache。

一个ViewCache

1. 首先我们要基于uri乃至别的条件生成一个hash
2. 允许特别的查询参数
3. 其次，要有一个默认的生命周期
4. 并且可以被外部激活重新生成缓存（更细节的，他是跟随某些数据模型更新而更新的）。
5. 之后，也许这个ViewCache应该如Model般，具有各种各样可编程可控制的方法。
6. 最后的最后，需要有接口可以反向输出到渲染实例上。

这些东西 ，kephp已经提供了。kephp不做大全，只做最核心的部分。

## 更多输出时的控制

Web实例提供了接口，可以进行更多的设置。

```php

$this->web->setFormat($format); // 指定输出的格式
$this->web->setStatusCode();	    // 设定Http输出的状态码
$this->web->setHeaders();	    // 设置http headers
$this->web->addHeaders();	    // 追加http headers

```

特别的，Web实例有一个protected的属性`$autoDetectFormats`，这个属性，是用来添加自动匹配格式的。比如：

```php
$autoDetectFormats['json'] = true;
$autoDetectFormats['html'] = true;
$autoDetectFormats['txt'] = true;
```

如果指定了上述内容，那么对应请求的后缀格式为：`.json`、`.html`、`.txt`，会对应转换为相应的格式。

但是这个只作为一个保留特性，默认行为里并不去支持这个特性（个人觉得这种特性挺无聊的）。

## WebContext

变量如何从Controller传递到View层面的呢？就是通过WebContext。

```php

$this->web->setContext($ctx); // 指定你需要的Context实例，但应该在Controller输出渲染前执行
$this->web->getContext();     // kephp取得当前Web的Context实例，都是使用这个接口进行的。

```

如上文中的渲染流程所述，在Controller开始渲染的时候，就已经朝Web执行`assign`方法，以将当前Controller自身的所有 **public** 的属性转移到WebContext上。

其中除了Controller类自身声明的属性，在action执行过程中通过：`$this->xxx = 'yyy'`所赋值的属性，也属于 **public**，都会被转移到Context上。

假如有一些属性你并不希望转移，可以在Controller中，将这些属性声明为 **protected** 或 **private**。

并且，`$this->view()`方法，也取消了过去传入局部变量的机制，正式确定，所谓超级全局变量的定义。

### 超级全局变量 x 组件私有变量 x 组件公共变量

即指在Controller渲染时，直接转移给Context的变量，这种变量，在渲染过程中的任何view、layout、widget（新版本应该叫做component）中都同时共享，并且允许在任意环节中修改，到下一个环境中都会生效。

组件私有变量，是指在加载widget、layout时候所传入的局部变量，这些局部变量，只在加载当前的组件中有效。并且，如果一个组件被作为View（视图）使用时，也不存在局部变量。

组件公共变量，实际上是组件加载过程，获取到相应的变量，并且每次加载过程中都会混入加载时的私有变量中，使其成为每个组件都能访问到的变量。

目前只暴露了2个组件内的公共变量，包括：

* `$web`，特指当前Web的实例。
* `$this`，特指当前的Context实例。

实际上与Web相关的大多数属性，都可以通过这两者或者：

* `$web->ob`，输出缓冲控制器
* `$web->http`，当前的http请求实例
* `$this->html`，html构造器

### 大哥，能做个动态属性访问吗？

这个存在于早期的MST 3.2版本框架的时候，这是在mixmedia公司使用的版本，我看到有程序员吐槽：

> 说`$this->xxx`变量不存在时，会报错哦，很烦躁。能不能加个__get的动态属性访问的实现。

起初我觉得，其实做一个__get并不是什么难事，可是我看到某人的回答，也就瞬间忘记这件事了：

1. 养成isset的判断习惯
2. 如果变量不存在，在开发过程时出错，不是更好吗？难道你希望放入正式上线环境才报错吗？

回答的真好，也是我到今天为止都不加入__get的原因。除了Uri和Http是为了达成一种快速访问的效果外，包括Model层，我都删除了动态方法的实现。我寄望于，在Golang或者Java或者C#重新实现一套ke框架（Golang其实已经实现了半个ORM了，Java的话，之前为了掌握Servlet，刨了一下tomcat的源代码，但是我一直耿耿于怀于，每次更新网站都要重启servlet容器这个事情，所以我觉得resin是一个很好的容器，他支持到php5.6的语言特性，整个resin后台管理就是用php做web模板的，只是他是收费的），所以我不希望被PHP的某些小特性、语法糖所宠坏。

事实上，PHP加入了`??`操作符，已经大大的简化了isset的判断了。再次向PHPNG的团队致敬！

### 目录存放

项目源代码的目录：

```

app/src/AppNamespace/View               // 视图根目录
app/src/AppNamespace/Component  		// 组件根目录
app/src/AppNamespace/Component/layout   // layout存放目录

```

事实上，kephp对于弱化这三者之间的关系，做了很多努力。

首先，所有View、Component、Layout的路径管理，都是通过一个叫做Component的类去控制的。这个类初始时，会加入如下三个目录：

```
appView        => app/src/AppNamespace/View,      100,  [view]
appComponent   => app/src/AppNamespace/Component, 100,  [component, layout]
kephpComponent => kephp/Component,                1000, [component, layout]


```

上述的0位，是路径，1位，是他的优先级，2位，是有效的内容的搜索范围。

也即，当要搜索某个component文件，会先到`appComponent`目录检查，如果存在，则返回，如果不存在，则再望`kephpComponent`目录区查找。

这套机制，允许开发者后加入乃至改变默认的组件（View）存放的目录。尤其是针对有组织、有意图的重用组件、视图部分的代码做的准备。当然除了compoent部分的努力以外，还有Html构造器。

然后这三者之间，界限也是可以打破的，使用的方式是：

```
$web->getComponentPath('abc', 'view');        // 指定view范围加载abc.phtml
$web->getComponentPath('widget/abc');         // 加载widget/abc.phtml
$web->getComponentPath('view/index/index');   // 指定取得view下的index/index.phtml
$web->getComponentPath('layout/default');     // 指定取得layout下的default.phtml 

// 也包括$context实例的加载方法
// 比如在某个view中，$this就是Context实例
$this->component('hello/world'); // 获取hello/world组件
$this->component('view/index/login'); // 我就是任性，非要将某个view作为组件加载。
```

或者如DocMen\DocController中，直接以某个widget作为布局：`$layout = 'widget/docmen/layout';`，也是可以的。

### 加载组件

因为View部分的加载也是直接使用Context的`import`方法实现的，所以都集中在一起说了。

这时候轮到[OutputBuffer](http://kephp.herokuapp.com/doc/class/Ke/OutputBuffer/)登场了。这个类具体我就不介绍了，简单说就是设定一种机制，允许通过制定的节点名称去回滚（取回）输出缓冲。


```php
<?php

// 比如在某个view中，$this就是Context实例
$this->component('hello/world');      // 加载hello/world组件

$this->component('hello/world', 'profile_box', ['user' => $this->user ?? new User()]);
// 加载hello/world组件，并使用layout/profile_box作为布局，实际上这里不应该叫做布局，而应该叫做包裹器。具体有什么好处，自己体会吧。

$comp = $this->loadComponent('hello/world'); // 我也可以只是加载，但不输出它的内容

print $this->html->tag('div', $comp); // 然后给个div标签才来输出

```

目前加载组件，还有一个小问题，就是到底加载组件不存在的时候，仅仅只是输出一段文字描述呢，还是作为异常抛出呢？想破了脑袋。

所以，现在加载组件的时候，有第四个参数，是用来控制转换为一种严谨模式，即当组件或者布局文件不存在时，就会抛出错误。View加载时，就是严谨模式。否则一般的调用，默认为非严谨模式，不存在时，只会输出一段文字描述。

## Render\Error

错误渲染，是一个特殊的渲染器。他通过Web实例，会得知目前Web运行的阶段。

目前kephp，Wen有三个运行阶段：

1. dispatch之前（也就是在分发前或者分发时就抛出错误了，导致无法分发，或分发失败）。
2. 控制器初始化失败（包括类不存在），或者动作执行过程中出错了。
3. 渲染过程内出错。

所以，相应的，每个阶段，都会有对应的文本进行提示，以帮助开发者更容易排查故障。经过再三的甄别，个人认为，上述三个阶段，对外描述只是一些模棱两可的文字，所以在报错的过程也公布了这些文字。

实际上Error渲染器，也是可选的。

```php
 
// 可以指定别的错误渲染器，不过一定要继承自Render\Error类
public function setErrorRenderer(Error $renderer)

// 取得当前的错误渲染器，如果本身未指定，会自动创建一个Render\Error类的实例。
public function getErrorRenderer()

// 这里是实际接管errorHandle和exceptionHandle时输出错误的入口，理论上应该是final
public function renderError($error)

// 当发生错误时的事件接口，这个接口允许返回false来控制Web是不是继续错误渲染器继续渲染。
protected function onError($error, Renderer $renderer)

```


---------------------------------------------------------

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]
