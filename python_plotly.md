# 安装

* 基本命令

  ```sh
  pip install plotly
  ```

* 配合jupyter-lab

  ```sh
  pip install jupyterlab

  # JupyterLab renderer support
  jupyter labextension install jupyterlab-plotly

  # OPTIONAL: Jupyter widgets extension
  jupyter labextension install @jupyter-widgets/jupyterlab-manager plotlywidget
  ```

* 用Kaleido输出静态图片

  kaleido通过内嵌headless的chromium浏览器来完成输出。

  ```sh
  pip install -U kaleido
  ```

# 常用import

```python
import plotly.graph_objects as go
import plotly.io as pio
```

# 常用配置

## renderer

### 列出支持的renderer

```py
pio.renderers
```

### 修改缺省renderer

```py
pio.renderers.default = "browser"
```

### 指定renderer

```py
fig.show(renderer="svg")
```

### 配置rederer

```py
png_renderer = pio.renderers["png"]
png_renderer.width = 500
png_renderer.height = 500

pio.renderers.default = "png"
```

```py
fig.show(renderer="png", width=800, height=300)
```

### 常见renderer

* ``notebook``

  配合``Jupyter Notebook``使用。完整的``plotly.js``库会被放到notebook中，因此可以离线使用

* ``notebook_connected``

  配合``Jupyter Notebook``使用。依赖CDN的``plotly.js``，``.ipynb``文件体积小，但不能离线使用

* ``browser``

  使用本机的浏览器进行输出

* ``iframe``/``iframe_connected``

  生成独立的``HTML``文件，并使用``<iframe>``嵌入到``.ipynb``中，适合有大量大图片的NoteBook，可以有效降低NoteBook文件大小。

* ``plotly_mimetype``

   生成``JupyterLab``/``nteract``/``Visual Studio Code``等工具认识的格式，可以在这些工具中展示（``jupyterlab``, ``nteract, and vscode``都是它的别名）

* 静态类型（``png``, ``jpeg``, 和 ``svg``）

  输出静态文件。依赖``kaleido``等工具的辅助。

* ``PDF``

  适合于用``nbconvert``输出PDF文件的格式。

### 多个renderer

可用于需要同时支持多种环境的代码，如``notebook+plotly_mimetype+pdf``可以在``NoteBook``/``JupterLab``中运行，也可以通过``nbconvert``转换为PDF。

# 使用

```python
import plotly.graph_objects as go
fig = go.Figure(
    data=[go.Bar(y=[2, 1, 3])],
    layout_title_text="A Figure Displayed with fig.show()"
)
fig.show()
```