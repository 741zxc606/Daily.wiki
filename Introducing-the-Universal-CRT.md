# Introducing the Universal CRT
[Introducing the Universal CRT](https://blogs.msdn.microsoft.com/vcblog/2015/03/03/introducing-the-universal-crt/)
## Building Software using the Universal CRT
以前，所有的CRT头，源和库都作为Visual C ++ SDK的一部分分发，安装在Visual Studio安装的VC子目录（通常为C：\ Program Files（x86）\ Microsoft Visual Studio 14.0 \ VC）中） 。 VCRuntime的文件仍然是Visual C ++ SDK的一部分。标题，来源和库现在作为单独的Universal CRT SDK的一部分分发。此SDK包含在Visual Studio中;它默认安装到C：\ Program Files（x86）\ Windows Kits \ 10。调试ucrtbased.dll也作为此SDK的一部分包含在系统目录中。

我们已经更新了Visual C ++ MSBuild道具和目标文件，以将新的通用CRT目录添加到包含和库路径。如果您在Visual Studio 2015中创建新项目或将现有项目升级到Visual Studio 2015，则应通常自动选择这些新目录。如果升级不使用Visual C ++ MSBuild道具和目标文件的项目，或者不从这些道具和目标文件继承默认的包含和库路径，则需要手动更新项目以包括新目录。您可以使用以下MSBuild属性来查找通用CRT SDK文件：

    $(UniversalCRT_IncludePath)

    $(UniversalCRT_LibraryPath_x86)

    $(UniversalCRT_LibraryPath_x64)

    $(UniversalCRT_LibraryPath_arm)
只要您没有链接到/ nodefaultlib选项，在链接项目时将会找到所有正确的库文件。如果链接到/ nodefaultlib选项，则在链接时需要链接多个额外的库。例如，虽然您以前可能已经链接了msvcrt.lib以便使用CRT DLL，但现在您还需要链接vcruntime.lib和ucrt.lib。这是一个表格，它显示了您需要链接库的每个“flavor”的哪些库：

    Release DLLs   (/MD ): msvcrt.lib   vcruntime.lib      ucrt.lib

    Debug DLLs     (/MDd): msvcrtd.lib  vcruntimed.lib     ucrtd.lib

    Release Static (/MT ): libcmt.lib   libvcruntime.lib   libucrt.lib

    Debug Static   (/MTd): libcmtd.lib  libvcruntimed.lib  libucrtd.lib
## Distributing Software that uses the Universal CRT
过去，您可能已经使用“Visual C ++中的部署”中描述的许多方法之一，以便将Visual C ++库与软件一起重新分发。对于除通用CRT以外的所有Visual C ++库，部署方式都不会发生变化。以前使用的任何部署模式（中央，局部或静态链接）仍然可以使用。

然而，通过将通用CRT移动到Windows操作系统的上述更改，有一些值得注意的变化：

1. 通用CRT是Windows操作系统组件。它是Windows 10的一部分。对于Windows 10之前的Windows版本，通用CRT通过Windows Update分发。 Windows Vista通过Windows 8.1有Windows Update MSU软件包。目前这些MSU软件包是VCRedist安装的一部分。在未来的Visual Studio 2015版本中，这些MSU软件包也将作为Universal CRT SDK的一部分分开分发，并可在support.microsoft.com上下载。

2. 如果您构建的软件被设计用于Windows操作系统，其中通用CRT不能保证安装（即Windows 8.1及更低版本），则您的软件将需要依赖上述Windows Update软件包来安装通用CRT。

3. 如果您目前使用VCRedist（我们的可重新分发的软件包文件），那么事情将会像以前一样适用于您。 Visual Studio 2015 VCRedist软件包包含上述Windows Update软件包，因此只需安装VCRedist即可安装Visual C ++库和Universal CRT。这是我们推荐的部署机制。在没有通用CRT Windows Update MSU的Windows XP上，VCRedist将部署Universal CRT本身。

4. 如果您目前静态链接Visual C ++库，那么事情将继续工作，就像他们现在为您工作一样。我们强烈建议不要将性能和可维护性的原因与Visual C ++库进行静态链接，但我们认识到有一些需要静态库的用例，因为这些原因我们将继续支持静态库。

5. 通用CRT不会有一个合并模块。如果您目前使用CRT合并模块，并且仍然想集中部署Visual C ++库，我们建议您转到上述Windows Update软件包或VCRedist。或者，您可以选择静态链接到通用CRT和Visual C ++库。

6. 2015年9月11日更新：支持通用CRT的App-local部署。要获取应用程序本地部署的二进制文件，请为Windows 10安装Windows软件开发工具包（SDK）。二进制文件将安装到C：\ Program Files（x86）\ Windows Kits \ 10 \ Redist \ ucrt。您将需要使用您的应用程序复制所有的DLL（请注意，不同版本的Windows必需的DLL集合是不同的，因此您必须包括所有DLL，以使程序在所有受支持的Windows版本上运行）。

正如我们前面提到的，自从去年六月在CTP1中引入了重构的CRT以来，我们对CRT做了很多错误修复和其他改进。本周晚些时候，我们将会有第二篇文章更详细地讨论这些变化。同时，我们对您对新型通用CRT的反馈感兴趣。
