

## Linux shell

> Computers these days have a variety of interfaces for giving them commands; fanciful graphical user interfaces, voice interfaces, and even AR/VR are everywhere. These are great for 80% of use-cases, but they are often fundamentally restricted in what they allow you to do — you cannot press a button that isn’t there or give a voice command that hasn’t been programmed. To take full advantage of the tools your computer provides, we have to go old-school and drop down to a textual interface: The Shell.

请学习[本小节对应的基础课程](https://missing.csail.mit.edu/2020/course-shell/), 学有余力的读者也可以学习[本小节对应的提高课程](https://missing.csail.mit.edu/2020/shell-tools/)

## Version Control (Git)

> Version control systems (VCSs) are tools used to track changes to source code (or other collections of files and folders). As the name implies, these tools help maintain a history of changes; furthermore, they facilitate collaboration. VCSs track changes to a folder and its contents in a series of snapshots, where each snapshot encapsulates the entire state of files/folders within a top-level directory. VCSs also maintain metadata like who created each snapshot, messages associated with each snapshot, and so on.

请学习[本小节对应的基础课程](https://missing.csail.mit.edu/2020/version-control/)

## Github

> GitHub is a code hosting platform for version control and collaboration. It lets you and others work together on projects from anywhere.

请根据[教程](https://docs.github.com/en/get-started/quickstart/hello-world)完成本章节任务

## Tasks

请在学完并理解本章节所有基础课程后参照官方文档及网上资料完成以下任务.

1. 从github上fork[本仓库](https://github.com/UoN-Lancet/AlgorithmGroupTrainingPlan)
2. 将你fork的仓库clone到本地
3. 使用`git checkout -b`命令创建一个名为学校邮箱前缀的分支
4. 打开终端, cd到`AlgorithmGroupTrainingPlan/0x02_LinuxShellAndGit/data`
5. 使用`tar`命令解压`data.tar.gz`
6. 删除文件data.tar.gz
7. 使用`mkdir`命令新建三个文件夹`src`, `doc`和`build`
8. 使用`mv`命令将所有以`.md`结尾的文件放入`doc`文件夹, 将所有以结尾`.hpp`和`.cpp`结尾的文件放入`src`文件夹
9. 使用文本编辑器将`src/main.cpp`中第5行`#define MESSAGE "Goodbye, world!"`的字符串"Goodbye, world!"改为"Hello, world!"
10. 使用`g++`命令编译修改过后的`src/main.cpp`, 并将编译好的文件放入`build`文件夹
11. 在上一级目录(0x02_LinuxShellAndGit/data)运行编译好的文件, 并使用管道将标准输出重定向到output.txt
12. 在本级目录中(0x02_LinuxShellAndGit/data)添加`.gitignore`文件, 忽略`build`文件夹
13. 使用git, add所有文件并commit, commit message写"chores: restructure the project"
14. 将本地修改push到github上
15. [向上游repo](https://github.com/UoN-Lancet/AlgorithmGroupTrainingPlan)提一个pull request, 标题为0x02_HW_邮箱前缀, 目标分支也是学校邮箱前缀 (如果这个分支不存在, 请通过issue的方式通知相关负责人 @RIvance @BSSNBSSN @spanning-tree 创建)

p.s. 14为必做项, 方便确定每个人当前的进度并进行相应指导