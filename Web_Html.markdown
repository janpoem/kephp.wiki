# Html构造器 —— 慢慢的告别Html标签吧

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]

---------------------------------------------------------

其实决定做标签构造器，源自2014年AgiMVC最后一个版本更新的时候，那时候正在对市面的CSS框架做调研，当时主要的调研目标是Bootstrap、UIKit、Semantic-UI，其实我是更看好Semantic-UI的，只是当时Semantic-UI逼近1.0发布，顾虑他的稳定性，所以暂时排除了，剩下的就是在Bootstrap和UIKit两者之间。

起初引入这些CSS框架，并没有打算做相关的标签生成器，可是两个CSS框架都分别投入实际生产环境时，发现他们两各自有自己的一些根深蒂固的问题，尤其是Bootstrap。后来UiKit在后期的版本渐渐优化了，到最后才终于尘埃落定——在Semantic-UI没发布稳定版本前，先临时用着UIKit。

然而这也是后来的事情了，过程是很痛苦的，一会切换Bootstrap，一会切换UIKit，让我的Html代码异常肥大（本来这些CSS框架的标签就异常肥大，尤其是Bootstrap）。由此就萌生了开发一个标签构造器，我管你Bootstrap还是UiKit，老子都给你兼容了。

呃，想法很好，但是为此付出的代价实在不少，并不止于实现，而是在于标签构造器运行性能，以及class selector和tag selector的运行性能的问题，其实这个已经是鸡蛋里面挑骨头的事情了，只是我有这个奇怪的癖好，所以做了一个版本，推翻，再来，做了一个版本，推翻再来。所以直到AgiMVC最后一个HTMLBuilder出炉的时候，CSS框架兼容的问题，已经彻底解决了，剩下的只是实现的性能问题。

而且吧，当时还有一个根深蒂固的问题，解决的不好，即，不同CSS类库之间，使用不同的标签结构，和不同的CSS Class的组合，而那个版本所实现的配置方式，是基于数组的，比如：

```php
public $paginationOptions = array(
    'baseUri'       => null,
    'pageParam'     => 'page',
    'count'         => 7, # 定义分页的link的数量
    'isForward'     => true, # 是否有导向按钮 定义是否出现上一页、下一页
    'isPolar'       => true, # 是否有两极按钮 定义是否出现第一页、最后一页
    'jsJump'        => true,
    'item'          => '%s',
    'prev'          => null,
    'next'          => null,
    'omission'      => '...',
    'classWrap'     => 'pagination-box',
    'classUl'       => 'pagination-list uk-pagination',
    'classItem'     => 'pagination-item',
    'classActive'   => 'uk-active',
    'classDisable'  => 'uk-disable',
    'classPrev'     => 'pagination-item pagination-prev pagination-forward',
    'classNext'     => 'pagination-item pagination-next pagination-forward',
    'classOmission' => 'pagination-item pagination-omission',
    'classSelect'   => 'pagination-item pagination-select-wrap uk-form',
);
```

这个继承起来，实在是太不优雅了，因为要整个数组全部重新定义，如果我希望局部某个特性定义，就得自己写array_merge。

除了这个问题之外，还存在以下的问题：

1. 属性命名没有规律，随意性太强，今天定义完，明天就忘了，事后还得翻代码，看看他是用在什么地方的，关联到什么地方。
2. 没有做标签selector，而是靠重载方法来实现标签切换的，成本还是比较高的，判断属性和执行一次方法，猪也看出来了。

为什么那么执意这些执行时的性能上的细节呢，因为毕竟标签的构建，是涉及较高的使用量的，过去写一个标签组，在php层面，仅仅只是渲染文本输出而已。可是你将标签构造写成了可执行的函数，那所需要的执行时间，定然比渲染文本输出要多。

当然，事实上，这次重做kephp，通过Web的接口、以及CacheModelTrait，已经能很好的将页面输出内容变为一个ViewCache，已经可以不再顾虑标签构造上的性能损耗了。因为除了ViewCache以外，我可以控制更细的粒度就是ComponentCache，我并不需要将整个视图缓存，只要将耗时的局部缓存就好了。

目前HTML构造器已经达到70%的可用度了，包括如：[DocMen API手册](http://kephp.herokuapp.com/doc/)就是基本上通过这个方式构造出来的。结果还是满意的。

我看过一下国外的开源类库，他们会使用面向对象的 特性来构建标签，我经过再三思量，放弃了这种方式，呃，太低能了。不过这种方式我会用来实现一个很重要的特性，暂时先不公布了。

## 基本用法

区别以前版本，这次所有的构造标签方法，都返回生成标签的字符串，默认不再输出，需要自己执行print或者echo来输出，是print还是echo还是printf，就完全由你自己决定了，他们各有各的妙用：

```php
$html = $this->html;

// echo等于实现了一个自动串联的机制，蛮实用的。
echo $html->tag('div', 'a'), $html->tag('strong', 'b'), $html->input('text');

// print就没什么好说的了
print $html->tag('label', 'hello');

// printf和sprintf也有他的用处
printf('<strong>%s %s %s</strong>', $html->tag('span', '1'), $html->tag('span', '2'), $html->tag('span', '3'), )

```

## attr部分

```php

$html->attr('ui label blue'); // 输出 class="ui label blue";
$html->attr(['id' => 'abc', 'class' => 'hello']); // 输出id="abc" class="hello"

```

特别说明

* id, name, class这三个属性，如果是空值，是不会输出的。
* id和name如果是数组的话，则会基于`id_id_id`和`name[name][name]`的方式进行拼装。
* class如果是一个数组，而且可以是任意层级的数组，会自动把这个数组推平，并筛选出重复的，最后拼接输出。
* 当然如果class只是一个非空字符的话，我们就不做特别的过滤了。

### attr拆招

```php

$html->attr2array($attr); // 任意的$attr，字符或者对象，转为数组。

```

* attr2array并不推平属性，并且大多数的属性里，只有有限的几个，会基于数组生成属性，多数的数组类型的属性会直接丢弃掉，包括style，大哥写css去，别再这里瞎闹。
* 也包括`['data' => ['id' => 1]]`，以前版本是会拼出`data-id`，现在直接弃了，别闹，用`data-id`谢谢。
* 如果$attr是字符串，直接作为class使用，其实class才是最常用的，搞什么parseAttr


当然我们保留了parseAttr的方法，并且还提供了两个版本

```php

$html->parseAttrByDOM('id="hello"'); // 使用XML的DOM对象来解析。
$html->getDOM(); // 你也可以获取一个DOM实例来做点别事情。

// 使用正则表达式来解析，这个还有一个小问题：
// attr-a="ab" attr-b=bb cc
// ['attr-a' => 'ab', 'attr-b' => 'bb', 'cc' => '']
// 如果你需要：['attr-a' => 'ab', 'attr-b' => 'bb cc']
// 请这样写：attr-a="ab" attr-b="bb cc"
$html->parseAttrByPreg('');

$html->parseAttr('');

```

默认的parseAttr方法，使用的是parseAttrByPreg。我还没对Dom方法做过基准测试，不确定两者性能和内存使用的差异，以后有时间会做个比较。

### attr之class

```php
// 过滤class，清理掉重复的，如果是数组，会将他们打扁，所以请到最后的时刻才给出这致命一击吧
// 这个方法返回的内容是以不重复的className为key的一个map（当然map怎么能重复key呢，原谅我）
// ['a' => '', 'b' => '', 'c' => '' ...]，所以请记得加上array_keys
$html->filterClass('a b c d e f g');

// 连接classes，把他们打扁连接，并去重。最终返回字符串，如果最终过滤出的结果为空会是一个空的字符串。
$html->joinClass('aa bb cc dd', ['aa', 'bb', 'ccc'], 'ddd');

// 连接classes，并生成attr的字符，如：class="xxx"，但如果连接的结果是空字符，就不会生成class，而是空字符
$html->attrClass(...$classes)

// 朝一个attr中添加class，$attr必须是数组，并且返回的结果也是这个attr的数组。
// 这个函数并不会触发执行过滤class，他只是很粗暴的将当前已经有的class，变为一个数组，然后把新添加的class push进行
$html->addClass($attr, 'hello world');
```

### 定义attr

```php
$html->defineAttributes(array $attributes); // 允许你自行定义特定的属性名的类型

```

但目前这个机制还没有深入扩展，type只有bool和link两种：

```php
protected $attributes = [
	'readonly'    => ['type' => 'bool'],
	'disabled'    => ['type' => 'bool'],
	'checked'     => ['type' => 'bool'],
	'selected'    => ['type' => 'bool'],
	'required'    => ['type' => 'bool'],
	'multiple'    => ['type' => 'bool'],
	'src'         => ['type' => 'link'],
	'href'        => ['type' => 'link'],
	'action'      => ['type' => 'link'],
	'data-url'    => ['type' => 'link'],
	'data-href'   => ['type' => 'link'],
	'data-src'    => ['type' => 'link'],
	'data-ref'    => ['type' => 'link'],
	'data-action' => ['type' => 'link'],
];

```

### attr特定的属性生成

```php

$html->id('a', 'b', 'c', 'd');
$html->specialAttr('id', 'a', 'b', 'c', 'd'); // 'a_b_c_d';

$html->name('a', 'b', 'c', 'd');
$html->specialAttr('name', 'a', 'b', 'c', 'd'); // 'a[b][c][d]';

$html->specialAttr('claass', 'a', 'b', 'c', 'd'); // 'a-b-c-d';

```

name属性的生成比较特殊，不允许生成`[abc][efg]`这样的name，前缀必须不为空。

### filterAttr

属性过滤，但是这个方法仍不够完善，所以请暂时不要理会他。

### filterLink

这是上面的`defineAttributes`中，定义type为link的，会自动调用这个方法来生成相关的连接。

这个方法的执行有效于上述属性，也包括通过attr传入的值。

过滤标签针对传入的数据的类型，会做相应的过滤处理：

```php

$attr = ['href' => 'http://www.163.com/']; // 字符串，当然是使用$web->uri()去生成最终的uri了。

$attr = ['href' => ['hello_world', 'id' => 'what']]; 
// 数组形式是比较特殊的，0为将认为是path，用array_shift以后，剩下的则作为query string。
// 当然如果发现你没有设置0位的值，就会直接作为query string了。

$attr = object; // 一个对象，会先判断是否为一个Uri实例，不是的话，则将这个对象作为参数，传入new Uri()，好可怜

```

## 各种杂工

这里原谅我，我直接贴代码了：

```php

// 是否闭合标签
public function isClosingTag(string $tag): bool
public function getClosingTags(): array
public function setClosingTag(string $tag, bool $isClosing)

// 使用xhtml风格，默认是
public function setXhtmlStyle(bool $isXhtmlStyle)
public function isXhtmlStyle(): bool

// getText系列，目前只是作为输出一些特定的文本信息，以后会和多语言体系结合。
public function getText($key)
public function setText($key, string $text)
public function getTexts(): array
public function setTexts(array $texts)

// 生成一个自动id，特别针对未指定id的radio和checkbox使用。当然，其实你一般不会直接使用他
public function autoId(string $prefix): string

// 过滤内容，非常重要的一个方法
public function filterContent($content, array &$buffer = null): string

// 对指定的内容，进行前后夹击保卫，并重新包一层标签。如果$tag为空字符则不会包围标签。
public function wrap($content, $before = null, $after = null, $attr = null, string $tag = 'div')
```

好，上述都是一些杂鱼，下面就是戏玉了（粤语）。

## 核心方法

其实他已经出现了好多次了。

```php

$html->tag('div', 'okok', 'ui label blue'); // 为何没看出他有啥特别呢？
$html->tag('div', ['a', 'b', 'c', 'd'], 'ui label blue'); // 哦，拼接数组嘛，我也会啊

$html->tag('div', [
	['div', 'a'],
	[
		'div',
	    [
		    ['strong', 'ok'],
	        ['p', 'what'],
	    ]
	],
	['div', 'c'],
]); // 这样如何？<div><div>a</div><div><strong>ok</strong><p>what</p></div><div>c</div></div>

$html->tag('page-link', 1); // 等等等，这是什么鬼？

$html->tag('page-button', '转到'); // What ... ?

$html->tag('page-wrap', [
	[
		'form',
		[
			['page-link', 1, ['href' => '?page=1']],
			['page-link', 2, ['href' => '?page=2']],
			['page-link', 3, ['href' => '?page=3']],
			['page-link', 4, ['href' => '?page=4']],
			['input', 3, ['type' => 'number', 'min' => 1, 'max' => 4, 'step' => 1, 'value' => $web->http->query('page', 1)]],
			['page-button', 'goto'],
		],
	],
]); // wooooo...
// <div class="page-wrap"><form><a href="/myapp/" class="page-link">1</a><a href="/myapp/" class="page-link">2</a><a href="/myapp/" class="page-link">3</a><a href="/myapp/" class="page-link">4</a><input type="number" min="1" max="4" step="1" value="1"/><button class="page-button">goto</button></form></div> 

```

简单的说明一下：

通过tag方法，会挂钩内定的tag和class selector

最基本的匹配规则

1. div => $tagDiv
2. div => $classDiv

小进阶（以下包括-和_）

1. page-link => $tagPageLink
2. page-link => $classPageLink

attr的type

1. input [type => 'number'] => $tagInput
2. input [type => 'number'] => $classInputNumber

进一步

1. page-span:ellipsis => $tagPageSpan
2. page-span:ellipsis => $classPageSpanEllipsis

最后这两个例子会触发double select

1. 如果没有：$classInputNumber，$classPageSpanEllipsis
2. 则看有没有：$classInput，$classPageSpan

其实通过tag的方法，还是无法做到一些高级的标签组合。这时候就是剩下的内容了。

## 已经设定好的标签组合

以下这些标签或者标签组合，使用几率非常高，所以直接封装成了具体的方法

```php

$html->button('text', 'submit');
$html->button('百度', 'http://www.baidu.com/'); // 这是针对众多css框架的伪装成按钮的连接

// 一堆按钮组
$html->buttons([
	['text', 'submit'],
	['百度', 'http://www.baidu.com/', ['id' => 'goto_baidu']],
]);


$html->link('hello', 'http://www.kephp.com/'); // 这就是一个连接

$html->img('http://www.kephp.com/logo.png', 'ui img'); // 这就是一个连接

// 第一个参数是 options，key value数组
// 第二个参数是 当前选定的值，可以是一个数组，针对mulitple的多选结果
// 第三个参数是 attr
// 第四个参数是 默认的选项
$html->select([
	1 => '你好',
	2 => '你不好',
], 2, null, '请选择状态');


$html->input('password', '123123', ['placeholder' => 'Input your password!']);
$html->text('123'); // text input
$html->hidden('123'); // hidden input
$html->password('123'); // password input
$html->textarea('123'); // textarea

// 第二个参数，是关联的for的id值
$html->label('登录账号', 'login_account');

// 执行tag('label-inline')，对应 tagLabelInline 和 classLabelInline
$html->labelInput('登录账号', 'text', ['id' => 'login_account']);
// 注意，如果是checkbox和radio，会是 $input . $label
// 其他则相反：$label . $input

// 生成一堆label inlinee input，尤其针对checkbox和radio
// 第三个参数是选中的值，多选的checkbox允许是一个数组
$html->groupInputs('checkbox', [
	0 => '激活',
	1 => '停用', 
], 0, $attr);


// 生成一组input，第一个参数传入的是键值对的name => value，支持多维数组。
// 第三个参数，是需要忽略的字段。
$html->inputSet(['a' => 'a', 'b' => 'b', 'c' => 'c'], 'hidden', ['c' => true]);


$html->message('aaaa', 'warning'); // 调用的是tagMessage, classMessageWarning, classMessage
$html->success('success');
$html->notice('notice');
$html->warning('warning');
$html->error('error'); 
// 同message

```

## 更高级的标签组合

```php


// 基于第三个参数指定的参数，来生成一个input的属性
$html->mkInputAttr('email', 'janpoem@163.com', []); 

// 参数同上，但是基于第三个参数直接生成一个Form相关的字段。其中构造form字段的标签结构，调用的是fieldSet方法
$html->mkFormColumn('email', 'janpoem@163.com', []);

// 生成一个fieldSet结构
$html->fieldSet($label, $content = null, $attr = null);
// 这里面的结构，大致上就是：
// <fieldSet $attr>
// 	   <fieldSetLegend>$label</fieldSetLegend>
//     <fieldSetContent>$content</fieldSetContent>
// </fieldSet>
// 对应的Selector
// tagFieldSet, classFieldSet
// tagFieldSetLegend, classFieldSetLegend
// tagFieldSetContent, classFieldSetContent

// 过滤合并并生成一个table的字段设定
$html->mkTableColumn($field, $column, $type, $mergeColumn);
// 过滤一个table的字段的值
$html->filterColumnValue($field, $value, $column);

```

上述这几个方法，是构成form组件和tableList组件的基本要素，kephp这个版本，form和tableList最终还是选择了component的方式来生成，但都尽量与html构造器紧密结合。

并且上述的这几个方法，是和整个框架的Model层配置打通的（但不是耦合）的，真正做到一次配置，多处运行。

```php
<?php

$user = User::findOne(100);

// 实际上因为这个数据时基于User Model的，可以不指定columns，他也会默认生成编辑的模式
// 但是，通过手动指定columns，可以特别指定需要编辑的字段，并且混合Model字段设置，做更详细的设置
print $html->form($user, [
	'prefix' => 'user', // 指定表前缀，如果传入数据是Model其实他是会自己添加一个前缀的。
	'columns' => [
		'name' => ['label' => '姓名', 'edit' => 'text', 'showLabel' => false, 'default' => ''],
		'email' => ['label' => '邮箱', 'edit => 'text'],
		'status' => ['label' => '状态', 'edit' => 'select', 'options' => [0 => '停用', 1 => '启用']],
		'active_email' => ['label' => '邮箱激活', 'edit' => 'radio', 'options' => [0 => '未激活', 1 => '已激活'], 'default' => 0],
	],
	'errors' => [
		'email' => '就是让你出错！',
	],
	'attr' => [ // 这里的attr是针对form
		'data-id' => 100,
	],
	'method' => 'post', // 默认就是post，可以不用设定
	'action' => 'hello_world', // 提交
	'submit' => '保存',
	'rest'   => '重来',
	'return' => 'back_uri', // 这里设定是返回的uri，如果不指定这个，但是$_GET['ref']中有值，也会生效
	'isUpload' => true, // 上传，默认是false，其实已经很久没用了
	'isForm' => false, // 是否包裹form标签，默认为true，不包裹的目的是为了构建一个表中表。
]);

// form实际上调用的kephp/Component/form.phtml组件，上述参数同样有效于加载这个组件。

```

```php
<?php

$users = User::query()->paginte(10)->find();

print $html->tableList($users, [
	'checkbox' => 'name',
	'checked' => ['janpoem'],
	'columns' => [
		'name' => ['label' => '姓名', 'edit' => 'text', 'showLabel' => false, 'default' => ''],
		'email' => ['label' => '邮箱', 'edit => 'text'],
		'status' => [
			'label' => '状态', 
			'edit' => 'select', 
			'options' => [0 => '停用', 1 => '启用'],
			// 好像这种有options的值，是会自动取得options中表示的字符内容
			'onShow' => function($html, $value) {
				// 这个方法，提供来具体调控每个字段属性的时候用的，不过这里有一些问题，这个闭包函数的参数会进行调整。
			}
		],
		'active_email' => ['label' => '邮箱激活', 'edit' => 'radio', 'options' => [0 => '未激活', 1 => '已激活'], 'default' => 0],
	],
	'attr' => [ // 这里的attr是针对tableList
		
	],
	'onRow' => function($html, User $user, ArrayObject $clone) {
		// 这个闭包，是用于控制每一行的数据输出的
		// $user是行数据源
		// $clone则是实际上要输出的字段的内容，他是数据源的clone
		// 这里将name变为一个标签
		// 注意，在输出的啥时候，源数据也会保留，并作为td的属性data-value
		$clone['name'] = $html->link($clone['name'], 'edit/?name=' . $clone['name']);
	},
	'tail' => function($html, User $user, ArrayObject $clone) {
		// 每一行的末尾，提供一个输出一些特定功能的按钮的接口
		// 这里直接输出即可。
		print $html->link('edit', 'edit/?id='.$user->id);
	}
]);

// form实际上调用的kephp/Component/form.phtml组件，上述参数同样有效于加载这个组件。

```

tableList实际上使用的是kephp/Component/table_list.phtml组件，上述配置参数也适用该组件。

上述示例其实并不是太恰当，呃，因为columns一般不会直接在vieew层面去设置，大部分是直接透过数据库执行Cli脚本自动生成，只有少数是需要自己手动配置的，而一般也直接配置在Model中。

最后一个大型组件，分页，这个就没有使用component了，直接是一个函数：

```php

$users = User::query()->paginte(10)->find();

print $html->paginate($users->getPagination()); // 很简单，不过这里的实现，其实我优化过一次，这次的效能很好。

```

html构造器到此为止。

---------------------------------------------------------

**Web部分索引**

* [全新的Router分发机制](Web_Router)
* [超超超超高级可定制化的控制器 —— 动作](Web_Controller_Action)
* [彻底重构的Web输出和WebContext](Web_Render)
* [Html构造器 —— 慢慢的告别Html标签吧](Web_Html)

[TOC]