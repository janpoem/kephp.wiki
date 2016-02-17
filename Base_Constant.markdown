# 全局常量说明

**App**部分索引

* [启动引导流程（Bootstrap）](App_Bootstrap)
* [应用程序配置（Config）](App_Config)
* [全局常量说明（Constants）](Base_Constant)

---------------------------------------------------------

大部分的全局常量，集中在Base.php、App.php、Uri.php这几个文件中。

## Base.php部分

Base.php实际上应该是kephp最先加载的（实际项目会先加载App.php，App.php文件则会优先加载Base.php）

**KE_BOOTSTRAP_TIME** 框架启动时的时间戳。

**KE_SCRIPT_PATH** 当前执行脚本的文件的绝对路径（`$_SERVER['SCRIPT_FILENAME']`在CLI模式下，没有目录，只有一个文件名，这里经过realpath函数）

**KE_SCRIPT_DIR** 执行脚本的目录（不包含执行文件）。

**KE_SCRIPT_FILE** 执行脚本的文件（不包含目录）。

**KE_VER** kephp的版本号

**KE_CLI** cli字面值

**KE_WEB** web字面值

**KE_DEV** 开发环境，字面值`development`

**KE_TEST** 开发环境，字面值`test`

**KE_PRO** 开发环境，字面值`production`

以下内容对用的是gettype函数取得的结果值

**KE_NULL** null类型，`NULL`

**KE_BOOL** 布尔类型

**KE_INT** 整型

**KE_FLOAT** 浮点类型

**KE_STR** 字符类型

**KE_ARY** 数组类型

**KE_OBJ** 对象类型

**KE_RES** 资源类型

一般来说，判断类型，如果判断的次数在1-2次，会直接使用`is_string`、`is_object`、`is_array`。但是如果一个变量可能存在多种可能性，需要来回的去判断类型，最好的做法是：

```
$type = gettype($var); // +1

if ($type === KE_STR) {
}
elseif ($type === KE_ARY) {
}
elseif ($type === KE_OBJ) {
}
```

`gettype`执行损耗的时间，和执行一次`is_string`或`is_object`或`is_array`等类型判断的函数，是一样的。如上的例子，getype只执行了一次，而如下，则执行了3次。

```
if (is_string($var)) { // +1
}
elseif (is_array($var)) { // +1
}
elseif (is_object($var)) { // +1
}
```

这在类型擦写时，损耗就更明确了：

```
$type = gettype($var); // +1

if ($type === KE_STR) {
	$var = [$var];
	$type = KE_ARY;
}
elseif ($type === KE_OBJ) {
	$var = get_object_vars($var);
	$type = KE_ARY;
}

if ($type === KE_ARY) {
}
```

如果用`is_`系列，上述的过程要这样写：

```
if (is_string($var)) { // +1
	$var = [$var];
}
elseif (is_object($var)) { // +1
	$var = get_object_vars($var);
}

if (is_array($var)) { // +1
	// ...
}
```

**DS** 全地球的PHP框架都会有的一个常量

**KE_DS_CLS** 类名中的目录分隔符

**KE_DS_WIN** Windows系统的目录分隔符

**KE_DS_UNIX** Unix系统的目录分隔符

**KE_IS_WIN** 当前系统是否windows操作系统

**KE_PATH_NOISE** 路径名的噪音值，用法为：`trim($path, KE_PATH_NOISE)`

Base.php有部分常量是和函数使用捆绑的，后面会在Base.php文件中介绍。

## App.php部分

App部分的全局常量，也声明在了refs.php文件中，方便各种IDE生成一个常量的索引（部分IDE对define方式声明的常量无法感知）。

以下部分，为App进行引导时自动生成。

**KE_APP_MODE** 当前App运行的模式，`KE_CLI` or `KE_WEB`

**KE_APP_ENV** 当前App的运行环境，`KE_DEV`、`KE_TEST`、`KE_PRO`，三者必为其一。

**KE_APP_ROOT** 项目的根目录的绝对路径，比如：/var/www/myApp

**KE_APP_DIR** 项目的目录名，比如：myApp

目前版本来说，绝对路径，请不要再使用这些常量了，在App的类介绍中会说明。

**KE_APP_CLASS** 全局引导的App的类名（应用程序的App类，不是Ke\App），比如：/MyApp/App。

**KE_APP_NS** 全局应用程序的Namespace，比如：MyApp。

**KE_APP_NS_PATH** 全局应用程序的Namespace对应的绝对路径。

以下部分，基于App类的属性而生成。请不要再外部定义这些常量。

**KE_APP_NAME** 项目的名称

**KE_APP_HASH** 项目的Hash（短hash）

**KE_APP_SALT** 项目基础的加密盐

**KE_APP_TIMEZONE** 项目的时区

**KE_APP_ENCODING** 项目的基础编码

**KE_HTTP_BASE** 项目的http基础

**KE_HTTP_REWRITE** http是否启用了rewrite

**KE_HTTP_SECURITY_FIELD** http安全验证的提交字段

**KE_HTTP_SECURITY_SALT** http安全验证的加密盐

**KE_HTTP_SECURITY_SESS_FIELD** http安全验证的session字段名

**KE_REQUEST_SCHEME** 当前php请求（执行）的scheme，如果是cli，则为cli，一般为http、https。

**KE_REQUEST_HOST** 当前php请求（执行）的hostname，cli一般为locahost

**KE_REQUEST_URI** 当前php请求（执行）的uri，cli为：/项目绝对路径/执行文件.php，比如：/var/www/myApp/ke.php。

**KE_REQUEST_PATH** 当前php请求（执行）的路径

**KE_PROTOCOL_VER** 当前php的protocol version，一般为http/1.1

---------------------------------------------------------