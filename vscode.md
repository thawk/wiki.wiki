# VSpaceCode

一个用于``vscode``的``Spacemacs``风格的热键插件。

主页为： https://github.com/VSpaceCode/VSpaceCode

缺省的热键： https://github.com/VSpaceCode/VSpaceCode/blob/gh-pages/KEYBINDINGS.md

## ``Ctrl``-``h``/``j``/``k``/``l``在窗口间移动

在``keybindings.json``（可通过``SPC f e K``打开）中加入：

```json
	{
		"key": "ctrl+h",
		"command": "workbench.action.navigateLeft",
		"when": "!inQuickOpen && !suggestWidgetVisible && !parameterHintsVisible"
	},
	{
		"key": "ctrl+j",
		"command": "workbench.action.navigateDown",
		"when": "!inQuickOpen && !suggestWidgetVisible && !parameterHintsVisible"
	},
	{
		"key": "ctrl+k",
		"command": "workbench.action.navigateUp",
		"when": "!inQuickOpen && !suggestWidgetVisible && !parameterHintsVisible"
	},
	{
		"key": "ctrl+l",
		"command": "workbench.action.navigateRight",
		"when": "!inQuickOpen && !suggestWidgetVisible && !parameterHintsVisible"
    }
```