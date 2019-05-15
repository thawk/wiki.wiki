# 音乐相关

**目录**

<!-- vim-markdown-toc GFM -->

- [LilyPond（荷花池）](#lilypond荷花池)
  - [基本用法](#基本用法)
    - [音符](#音符)
      - [音名](#音名)
      - [时值](#时值)
      - [升降调（accidentals）](#升降调accidentals)
      - [音高标定](#音高标定)
    - [休止符（Rest）](#休止符rest)
    - [三连音？（Tuplets）](#三连音tuplets)
    - [连奏（Slurs）](#连奏slurs)
    - [谱号（Clef）](#谱号clef)
    - [调号（Key signature）](#调号key-signature)
    - [Time Signature](#time-signature)
  - [检查](#检查)
  - [音符上的标记](#音符上的标记)
  - [变调（Transpose）](#变调transpose)
  - [歌词](#歌词)
  - [排版](#排版)
  - [其他](#其他)
    - [赋值](#赋值)
    - [显示处理后（转调等）的LilyPond代码](#显示处理后转调等的lilypond代码)

<!-- vim-markdown-toc -->

## LilyPond（荷花池）

[LilyPond](http://lilypond.org)是一个音乐制谱软件。

### 基本用法

#### 音符

##### 音名

* ``c``/``d``/``e``/``f``/``g``/``a``/``b``
* 自动选择前一个音符上下4度内的音
* 音符后加一个``'``升一个八度
* 音符后加一个``,``降一个八度

##### 时值

* ``1``/``2``/``4``/``8``/…
* 缺省沿用前一个音符的时值
* 第一个音符缺省为四分音符

##### 升降调（accidentals）

* 音符的升降调标记与所使用的调号无关
  - 音符的升降调标记决定了音高
  - 调号决定如何显示这个音符
* 升调在音符后面加``is``
* 降调在音符后面加``es``

##### 音高标定

* 缺省使用绝对音高
  - ``c'``代表中央``C``
  - ``c``到``b``代表中央``C``下面的八度
  - 可以显式指定
    ```lilypond
    \absolute musicexpr
    ```
* 可以使用相对音高
  ```lilypond
  \relative startpitch musicexpr
  ```
  - 每个音符都是与前一个音符最接近的，即每个音符与前一音符少于五度
  - 可以用``'``和``,``在上述相对音符基础上增减八度
  - 如果忽略``startpitch``，则``musicexpr``中第一个音符是绝对音高，以此决定后续音符的音高
    * ``\relative { gis''' … })`` 相当于 ``\relative gis''' { gis … }``

#### 休止符（Rest）

* 普通休止符``r``
  ```lilypond
  r1 r2 r4 r8 r16 r32 r64 r128
  ```

* 不可见休止符（Invisible rest/Spacer rest）
  - ``s``

#### 三连音？（Tuplets）

```lilypond
\tuplet fraction { music }
```

``fraction``表示为分数，如三连音是``3/2``

```lilypond
a2 \tuplet 3/2 { b4 b b }
```

#### 连奏（Slurs）

* 相同音可以使用``~``（连结线）
  ```lilypond
  a2~ a4~ a16 r r8
  ```

* 不同音用小括号``()``
  ```lilypond
  c4( e g2)
  ```
  三个音（``c``/``e``/``g``）的连奏

* 分句线（Phrasing slurs）
  - 划分乐句
  - ``\( \)``


#### 谱号（Clef）

```lilypond
\clef treble c2 c \clef alto c2 c \clef tenor c2 c \clef bass c2 c
```

![](images/music/lilypond/clef.png)

#### 调号（Key signature）

```lilypond
\key pitch mode
```

* mode
  - 一般为``\major``或``\minor``
  - 也可以用标准调号（standard mode names, church modes）

	``\ionian``, ``\dorian``, ``\phrygian``, ``\lydian``, ``\mixolydian``, ``\aeolian``, and ``\locrian``

#### Time Signature

```lilypond
\time 3/4
```

``4/4``拍、``2/2``拍都有专门的符号，但也可以改为数字形式：

```lilypond
\numericTimeSignature
```

可以指定节奏型：

```lilypond
\score {
  \new Staff {
    \relative {
      \time 2,2,3 7/8
      \repeat unfold 7 { c'8 } |
      \time 3,2,2 7/8
      \repeat unfold 7 { c8 } |
    }
  }
}
```

![](images/music/lilypond/time_beat_structure.png)

### 检查

* 八度检查（Octave checks）

  使用相对音高时，音高容易搞错。本检查可以确认一个音符在指定八度中。

  - 为一个音符指定绝对音高。如果原音高不等于指定音高则告警。

    * 在音符后，加``=``，再加上八度的绝对标记

    * 样例
      ```lilypond
      \relative c'' {
        c2 d='4 d
        e2 f
      }
      ```

  - 检查前一个音符在指定音符上下四度内
    * ``\octaveCheck controlpitch``，其中``controlpitch``使用绝对音高
    * 不改变前一个音符的音高
    * 后续音符以``controlpitch``为基准进行相对定位
    * 样例
      ```lilypond
      \relative c'' {
        c2 d
        \octaveCheck c'
        e2 f
      }
      ```


### 音符上的标记

基本形式为``note\name``。其中``name``可以为：

* 表达性标记

  ![](images/music/lilypond/articulation_scripts.png)

* 装饰性标记

  ![](images/music/lilypond/ornament_scripts.png)

* 延音标记

  ![](images/music/lilypond/fermate_scripts.png)

* 乐器相关标记

  ![](images/music/lilypond/instrument_specific_scripts.png)

* 重复记号

  ![](images/music/lilypond/repeat_sign_scripts.png)


### 变调（Transpose）

* 格式
  ```lilypond
  \transpose frompitch topitch musicexpr
  ```

* ``\transpose``块中的音符缺省使用绝对音高，除非加上``\relative``
  ```lilypond
  \transpose d e {
    \relative c' {
      \key d \major
      d4 fis a d
    }
  }
  ```
  D大调变调为E大调。

* 调号会自动变更

* 样例
  - 以A大调写，变调为B大调
    ```lilypond
    \transpose d e { … }
    ```
  - 为A调乐器写的谱，显示为C调
    ```lilypond
    \transpose c a { … }
    ```

### 歌词

``\skip``

### 排版

* 指定纸张大小
  - 增加自定义纸张大小

    ```lilypond
    #(set! paper-alist (cons '("kpw" . (cons (* 90 mm) (* 120 mm))) paper-alist))

    \paper {
      #(set-paper-size "kpw")
    }
    ```

    ```lilypond
    \paper {
      #(set-paper-size "kpw")
    }
    ```

* 改变字体大小

  ```lilypond
  #(set-global-staff-size 15) % defaults to 20 points
  ```

* 换行``\break``
* 换页``\pageBreak``

### 其他

#### 赋值

```lilypond
music = \relative c' { c d e f }
\new Staff {
  \music
}
```

#### 显示处理后（转调等）的LilyPond代码

```lilypond
{
  \displayLilyMusic \transpose c a, { c4 e g a bes }
}
```

