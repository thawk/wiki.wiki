# Far Manager

## 目录

<details>
<summary></summary>
<!-- vim-markdown-toc GFM -->

- [概述](#概述)
- [快捷键](#快捷键)
  - [Panels](#panels)
  - [Select](#select)
  - [File list](#file-list)
  - [Copy](#copy)
  - [Fast find](#fast-find)
  - [Command line](#command-line)
  - [Folder shortcut](#folder-shortcut)

<!-- vim-markdown-toc -->
</details>

## 概述

``Far``是``Windows``下的一个文本模式文件和档案管理器。类似``Total Commander``。

在``ConEmu``中，可以以一下命令启动``Far``以启用``ConEmu``的专有插件。

```command
Path\To\Far.exe /w /p"%ConEmuDir%\Plugins\ConEmu;%FarHome%\Plugins"
```

## 快捷键

### Panels

  Swap panels                                                 #Ctrl+U#
  Re-read panel                                               #Ctrl+R#
  Toggle info panel                                           #Ctrl+L#
  Hide/show both panels                                       #Ctrl+O#
  Temporarily hide both panels                        #Ctrl+Alt+Shift#
  Hide/show inactive panel                                    #Ctrl+P#
  Show/Hide functional key bar at the bottom line.            #Ctrl+B#

### Select

  Select group                                                #Gray +#
  Deselect group                                              #Gray -#
  Invert selection                                            #Gray *#
  Select files with the same extension as the          #Ctrl+<Gray +>#
    current file
  Deselect files with the same extension as the        #Ctrl+<Gray ->#
    current file
  Invert selection including folders                   #Ctrl+<Gray *>#
    (ignore command line state)
  Select files with the same name as the current file   #Alt+<Gray +>#
  Deselect files with the same name as the current      #Alt+<Gray ->#
    file
  Select all files                                    #Shift+<Gray +>#
  Deselect all files                                  #Shift+<Gray ->#
  Restore previous selection                                  #Ctrl+M#

### File list 

  Scroll long names and descriptions              #Alt+Left,Alt+Right,Alt+Home,Alt+End#
  Toggle hidden and system files displaying                   #Ctrl+H#

### Copy

  Copy the names of selected files to the clipboard         #Ctrl+Ins#
  Copy the names of selected files to the clipboard   #Ctrl+Shift+Ins#
   (ignore command line state)
  Copy full names of selected files to the clipboard   #Alt+Shift+Ins#
   (ignore command line state)
  Copy network (UNC) names of selected files to the     #Ctrl+Alt+Ins#
  Copy the files to clipboard                                 #Ctrl+C#

### Fast find

  Fast find in panels   #Alt+Shift#
  Cycle fast find files   #Ctrl+Enter#

### Command line

### Folder shortcut

  Create a ~folder shortcut~@FolderShortcuts@              #Ctrl+Shift+0# to #Ctrl+Shift+9#
  Jump to a folder shortcut               #RightCtrl+0# to #RightCtrl+9#
