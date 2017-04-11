# 1.认识Linux文件系统
划重点！！！inode block superblock. if时间宽裕->1.du与ls命令的不同 2.filehole概念原理


“什么是文件系统”。文件系统是对一个存储设备上的数据和元数据进行组织的机制。由于定义如此宽泛，支持它的代码会很有意思。正如前面提到的，有许多种文件系统和媒体。由于存在这么多类型，可以预料到 Linux 文件系统接口实现为分层的体系结构，从而将用户接口层、文件系统实现和操作存储设备的驱动程序分隔开。ps:体会Unix设计哲学，即如何把底层的复杂性抽象成一个简单概念，从而大大简化用户接口。
## 1.1简要复习磁盘组成与分区的复习
1>扇区（Sector）为最小的物理存储单位，一句磁盘设计的不同，目前主要有512Bytes和4K两种格式

2>将扇区组成一个圆就是柱面（Cylinder）ps:早期的分区主要以柱面为最小分区单位，现在的分区通常使用扇区为最小分区单位（每个扇区都有其号码）

3>磁盘分区表主要有两种格式: 1.MBR（限制较多）2.GPT(少)

ps:[MBR/EBR Partition Tables](http://thestarman.pcministry.com/asm/mbr/PartTables.htm)
## 1.2文件系统特性
磁盘分区完毕后还需要进行格式化（format），之后操作系统才能够使用这个文件系统。 为什么需要进行“格式化”呢？这是因为每种操作系统所设置的文件属性/权限并不相同， 为了存放这些文件所需的数据，因此就需要将分区进行格式化，以成为操作系统能够利用的“文件系统格式（filesystem）”。

文件系统是如何运行的呢？
这与操作系统的文件数据有关。较新的操作系统的文件数据除了文件实际内容外， 通常含有非常多的属性，例如 Linux 操作系统的文件权限（rwx）与文件属性（拥有者、群组、时间参数等）。 文件系统通常会将这两部份的数据分别存放在不同的区块，权限与属性放置到 inode 中，至于实际数据则放置到 data block 区块中。 另外，还有一个超级区块 （superblock） 会记录整个文件系统的整体信息，包括 inode 与 block 的总量、使用量、剩余量等。

superblock：记录此 filesystem 的整体信息，包括inode/block的总量、使用量、剩余量， 以及文件系统的格式与相关信息等；

inode：记录文件的权限与相关属性，一个文件占用一个inode，同时记录此文件的数据所在的 block 号码；

block：实际记录文件的内容，若文件太大时，会占用多个 block 。

由于每个 inode 与 block 都有编号，而每个文件都会占用一个 inode ，inode 内则有文件数据放置的 block 号码。 因此，我们可以知道的是，如果能够找到文件的 inode 的话，那么自然就会知道这个文件所放置数据的 block 号码， 当然也就能够读出该文件的实际数据了。

![inode/block数据存取示意图](https://wizardforcel.gitbooks.io/vbird-linux-basic-4e/content/img/filesystem-1.jpg)
inode/block 数据存取示意图

![FAT文件系统数据存取示意图](https://wizardforcel.gitbooks.io/vbird-linux-basic-4e/content/img/filesystem-2.jpg)
FAT文件系统存取示意图
## 1.3Linux的EXT2 Filesystem(inode)
inode 的内容在记录文件的权限与相关属性，至于 block 区块则是在记录文件的实际内容。 而且文件系统一开始就将 inode 与 block 规划好了，除非重新格式化（或者利用 resize2fs 等指令变更文件系统大小），否则 inode 与 block 固定后就不再变动。但是如果仔细考虑一下，如果我的文件系统高达数百GB时， 那么将所有的 inode 与 block 通通放置在一起将是很不智的决定，因为 inode 与 block 的数量太庞大，不容易管理。

为此之故，因此 Ext2 文件系统在格式化的时候基本上是区分为多个区块群组 （block group） 的，每个区块群组都有独立的 inode/block/superblock 系统。
### inode table
inode记录的文件数据至少有以下这些：

* 该文件的存取模式（read/write/excute）
* 该文件的拥有者群组（owner/group）
* 该文件的容量
* 该文件创建状态或 改变 的时间（ctime）
* 最近一次的 读取 时间（atime）
* 最近 修改 的时间（mtime）
* 定义文件特性的旗标（flag），如SetUID...
* 该文件真正内容的指向（pointer）

inode 的数量与大小也是在格式化时就已经固定了，除此之外 inode 还有些什么特色呢？
* 每个 inode 大小均固定为 128 bytes；
* 每个文件都仅会占用一个 inode 而已；
* 承上，因此文件系统能够创建的文件数量与 inode 的数量有关；
* 系统读取文件时需要先找到 inode，并分析 inode 所记录的权限与用户是否符合，若符合才能够开始实际读取 block 的内容。

系统很聪明的将 inode 记录 block 号码的区域定义为12个直接，一个间接, 一个双间接与一个三间接记录区
### Superblock(超级区块)
Superblock 是记录整个 filesystem 相关信息的地方， 没有 Superblock ，就没有这个 filesystem 了。他记录的信息主要有：
* block与inode的总量
* 未使用与已使用的inode/block数量
* block与inode的大小（block为1，2，4K，inode为128bytes）
* filesystem的挂载时间，最近一次写入数据的时间，最近一次检验磁盘（fsck）的时间等文件系统的信息
* 一个valid bit数值，若此文件系统已被挂载，则为0，若为被挂载，则为1

Superblock 是非常重要的，因为我们这个文件系统的基本信息都写在这里，因此，如果 superblock 死掉了， 你的文件系统可能就需要花费很多时间去挽救啦！一般来说， superblock 的大小为 1024bytes。相关的 superblock 信息可以使用 dumpe2fs命令来查看

dumpe2fs [-bh] 装置文件名

选项与参数：
* -b ：列出保留为坏轨的部分(一般用不到吧！？)
* -h ：仅列出 superblock 的数据，不会列出其他的区段内容！

此外，每个 block group 都可能含有 superblock 喔！但是我们也说一个文件系统应该仅有一个 superblock 而已，那是怎么回事啊？ 事实上除了第一个 block group 内会含有 superblock 之外，后续的 block group 不一定含有 superblock ， 而若含有 superblock 则该 superblock 主要是做为第一个 block group 内 superblock 的备份