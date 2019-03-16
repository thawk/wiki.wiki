// vim: set filetype=asciidoc fileencoding=utf-8:
= Haskell技巧
:numbered:
:encoding: UTF-8
:toc: macro
:toc-title: 目录
:icons: font
:data-uri:

toc::[]

== 学习教程

=== 参考书

* link:http://learnyouahaskell.com/[Learn You a Haskell for Great Good!]
+
link:https://github.com/igstan/learn-you-a-haskell-kindle[mobi格式下载]

=== 教程

* link:https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours[Write Yourself a Scheme in 48 Hours]
* link:https://wespiser.com/writings/wyas/home.html[Write You A Scheme, Version 2]
* link:http://learn.hfm.io/[Learning Haskell]
* link:https://www.haskell.org/tutorial/[A Gentle Introduction To Haskell, version 98]

== 安装

[source,haskell]
----
cabal update
cabal list <模块名称>
cabal install <模块名称>
----

== 语言

[source,haskell]
----
fromIntegral :: (Integral a, Num b) => a -> b
----
