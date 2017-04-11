# 2.文件系统的简单操作
## 2.1 磁盘与目录的容量：df,du
### df：列出文件系统的整体磁盘使用量
df [-ahikHTm] [目录或文件名]

选项与参数：
* -a  ：列出所有的文件系统，包括系统特有的 /proc 等文件系统；
* -k  ：以 KBytes 的容量显示各文件系统；
* -m  ：以 MBytes 的容量显示各文件系统；
* -h  ：以人们较易阅读的 GBytes, MBytes, KBytes 等格式自行显示；
* -H  ：以 M=1000K 取代 M=1024K 的进位方式；
* -T  ：连同该 partition 的 filesystem 名称 (例如 ext3) 也列出；
* -i  ：不用硬盘容量，而以 inode 的数量来显示

输出信息说明：
* Filesystem：代表该文件系统是在哪个 partition ，所以列出装置名称；
* 1k-blocks：说明底下的数字单位是 1KB 呦！可利用 -h 或 -m 来改变容量；
* Used：顾名思义，就是使用掉的硬盘空间啦！
* Available：也就是剩下的磁盘空间大小；
* Use%：就是磁盘的使用率啦！如果使用率高达 90% 以上时， 最好需要注意一下了，免得容量不足造成系统问题喔！(例如最容易被灌爆的 /var/spool/mail 这个放置邮件的磁盘)
* Mounted on：就是磁盘挂载的目录所在啦！(挂载点啦！)
### du：评估文件系统的磁盘使用量(常用在推估目录所占容量)
du [-ahskm] 文件或目录名称

选项与参数：
* -a  ：列出所有的文件与目录容量，因为默认仅统计目录底下的文件量而已。
* -h  ：以人们较易读的容量格式 (G/M) 显示；
* -s  ：列出总量而已，而不列出每个各别的目录占用容量；
* -S  ：不包括子目录下的总计，与 -s 有点差别。
* -k  ：以 KBytes 列出容量显示；
* -m  ：以 MBytes 列出容量显示；

与 df 不一样的是，du 这个命令其实会直接到文件系统内去搜寻所有的文件数据， 所以上述第三个范例命令的运行会运行一小段时间！此外，在默认的情况下，容量的输出是以 KB 来设计的
### 实体链接与符号链接： ln
在 Linux 底下的连结档有两种，一种是类似 Windows 的快捷方式功能的文件，可以让你快速的链接到目标文件(或目录)； 另一种则是透过文件系统的 inode 连结来产生新档名，而不是产生新文件！这种称为实体链接 (hard link)。 
#### Hard Link(实体链接, 硬式连结或实际连结)
* 每个文件都会占用一个 inode ，文件内容由 inode 的记录来指向；
* 想要读取该文件，必须要经过目录记录的文件名来指向到正确的 inode 号码才能读取.

也就是说 其实文件名只与目录有关，但是文件内容则与 inode 有关

有没有可能有多个档名对应到同一个 inode 号码呢？有的！那就是 hard link 的由来。 所以简单的说：hard link 只是在某个目录下新增一笔档名链接到某 inode 号码的关连记录而已
```
[root@www ~]# ln /etc/crontab .   <==创建实体链接的命令
[root@www ~]# ll -i /etc/crontab /root/crontab
1912701 -rw-r--r-- 2 root root 255 Jan  6  2007 /etc/crontab
1912701 -rw-r--r-- 2 root root 255 Jan  6  2007 /root/crontab
```
Hard Link限制：
* 不能跨越Filesystem（ hard link 应该仅能在单一文件系统中进行的，应该是不能够跨文件系统才对）
* 不能link目录（因为如果使用 hard link 链接到目录时， 链接的数据需要连同被链接目录底下的所有数据都创建链接）
#### Symbolic Link(符号链接，即快捷方式)
相对于 hard link ， Symbolic link 可就好理解多了，基本上， Symbolic link 就是在创建一个独立的文件，而这个文件会让数据的读取指向他 link 的那个文件的档名！由于只是利用文件来做为指向的动作， 所以，当来源档被删除之后，symbolic link 的文件会『开不了』， 会一直说『无法开启某文件！』。实际上就是找不到原始『文件名』而已啦！
```
[root@www ~]# ln -s /etc/crontab crontab2
[root@www ~]# ll -i /etc/crontab /root/crontab2
1912701 -rw-r--r-- 2 root root 255 Jan  6  2007 /etc/crontab
 654687 lrwxrwxrwx 1 root root  12 Oct 22 13:58 /root/crontab2 -> /etc/crontab
```
