# 读取游戏的 PAK 文件

[English](paks.md)

Unreal 的 `.pak` 归档包含文件路径索引和文件数据。想找资源、确认资源来自哪个归档，或者定位脚本缓存时，可以先看索引。需要查看文件内容时，再导出实际文件。

## 打开归档

1. 在安装目录里找到游戏项目目录。主要的归档都在它的 `Content/Paks/` 里，其中包括 `Pak02.pak` 之类的编号文件。要查看原版内容，就从这些基础归档开始，暂时别在查看器里加载自定义 PAK。
2. 把 PAK 目录交给 FModel 之类的 Unreal 归档读取工具。工具需要支持第 12 版 PAK 索引。它要求选择引擎配置时，请选与游戏构建匹配的配置。基础归档的索引经过加密，读取时需要你已经可以使用的对应 AES 密钥。[FModel 入门](https://github.com/4sval/FModel/wiki/Getting-Started) · [CUE4Parse 的 PAK 读取器](https://github.com/FabianFG/CUE4Parse/blob/master/CUE4Parse/UE4/Pak/PakFileReader.cs)
3. 在 **Archives** 视图中加载归档，再浏览里面的目录。可以搜文件名或一段路径，找到后同时记下归档名和条目的完整路径。如果两个归档中有同一路径，可以一次只加载一个来区分它们。[FModel 归档浏览说明](https://github.com/4sval/FModel/wiki/Getting-Started#archives)

Dollhouse 的**模组**选项卡可以列出模组 PAK 里的文件路径，并统计它覆盖了多少游戏资源。想浏览游戏原有的文件或导出内容时，请用归档读取工具。

## 只导出你需要的文件

- 想看某个纹理或网格时，可以打开烘焙后的资源，用查看器预览或导出。读取属性可能需要正确的引擎配置。如果资源使用无版本属性，还需要匹配的 `.usmap`。[FModel 设置说明](https://github.com/4sval/FModel/wiki/Settings-Explanation)
- 要查看烘焙文件或脚本 `.Cache`，可以把原始数据导出到工作目录。FModel 的 **Views → Export Session** 提供 **Raw Data** 导出。导出后确认拿到的是实际的 `.Cache`，或者烘焙包及其配套文件，例如同时存在的 `.uasset`、`.uexp` 或 `.ubulk`。[FModel 导出选项](https://github.com/4sval/FModel/releases/tag/aug-2026)
- 如果能列出 PAK 内容，但某个资源不能预览，可以试着导出原始文件。列目录、提取文件和解析对象是不同的步骤。提取失败时，可能是工具不支持该条目用的压缩方式。预览失败时，则可能是资源格式或映射不匹配。

## 根据路径制作替换资源

归档内置的挂载点和条目路径共同决定了游戏从哪里读取资源。例如，如果一个纹理在游戏项目里的路径是 `Content/UI/Icons/T_Status.uasset`，替换资源也应解析到同一位置。制作替换包时，记下完整路径和所有配套文件。磁盘上的 PAK 文件名不会决定包内资源的路径。

把做好的 PAK 放进模组的 `Content/`。如果两个已启用的模组提供同一个游戏内路径，最后挂载的版本生效。[Content 和 Script 目录](../modding/content-and-script.zh-Hans.md)

要找游戏自带的 AngelScript，可以接着看[如何读取脚本缓存](scripts.zh-Hans.md)。
