# 读取游戏的 AngelScript

[English](scripts.md)

独立版游戏把自带的游戏逻辑放在已编译的 AngelScript 缓存里，而模组里的 `.as` 文件是源码。想确认要打补丁的方法，或弄清某个方法怎样调用其他函数时，可以把游戏缓存作为参考。[Unreal 的 AngelScript 集成如何使用预编译数据](https://angelscript.hazelight.se/cpp-bindings/precompiled-data/)

## 找到脚本文件

1. 在 [PAK 查看器](paks.zh-Hans.md)里打开基础归档 `Pak02.pak`，找到游戏项目下 `Script/` 中的条目。
2. 把 `PrecompiledScript_Shipping.Cache` 和 `Binds.Cache` 作为原始文件导出到同一个工作目录。前者保存已编译的脚本模块，后者描述游戏向脚本开放的原生类型和函数。两份文件应来自同一个构建。
3. 如果正在检查一个已经替换了脚本缓存的模组环境，先确认哪个归档提供了该路径。研究原版行为时用原缓存，检查当前模组环境实际执行的代码时，用最终生效的缓存。

## 查找名称或查看方法

如果已经知道要找的名字，可以先在导出的缓存里做一次文本搜索。例如，安装 ripgrep 后，在导出文件所在的目录运行下列命令。

```powershell
rg --text --only-matching --fixed-strings "EvaluatePlacement" .\PrecompiledScript_Shipping.Cache |
    Sort-Object -Unique
```

匹配到的名字可能来自声明、调用或其他引用。单凭这一步无法确认方法所属的类或签名。没有匹配时，也可能是文本编码或引用方式不同。想列出函数或读取字节码，可以用支持这个游戏构建的缓存读取器。如果它能解析原生符号，再把对应的 `Binds.Cache` 交给它。Dollhouse 的公开启动器没有内置缓存读取器，这一步需要另有兼容工具。

查看清单时，先确定完整的类名或命名空间，再记下方法的返回类型、参数顺序和限定符。如果方法是继承来的，确认真正执行的方法体属于哪个类。如果有重载，就找到准确的签名。要修补方法内部时，查看编译后的指令，确认里面有哪些调用、读取和写入。同一模块里的同名符号也可能属于别的方法或重载。

## 把查到的信息用在补丁里

假设清单显示 `A_Arcade::Score` 直接调用了 `GetBase`，就可以考虑把 `GetBase` 作为 [`WrapCall`](../scripting/wrap-call.zh-Hans.md) 或[内部 `Inject`](../scripting/inject.zh-Hans.md#方法内部注入) 的目标。如果方法里调用了两次，先确认要改的是编译后哪一处，再填写从零开始的 `index`。游戏更新或模组替换缓存后，如果方法变了，就重新检查该位置。

用纯文本 `.as` 文件编写[补丁](../scripting/README.zh-Hans.md)，放进模组的 `Script/`。反汇编结果或还原的源码可以留在工作目录里做参考。还原出的代码有助于理解分支，但补丁选择器用到的是实际的签名和编译指令。
