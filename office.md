## 微软 Microsoft PowerPoint（PPT）幻灯片模板网站

* 站长之家：http://sc.chinaz.com/ppt/free_3.html
* 优品PPT：http://www.ypppt.com/moban/
* 51PPT模板：http://www.51pptmoban.com/ppt/
* pptfans：http://www.pptfans.cn/pptmuban
* 第1PPT：http://www.1ppt.com/moban/
* PPT宝藏：http://www.pptbz.com/ppt/

## Excel

### 根据公司名，匹配企查查的公司名或者曾用名

* 企查查导出的结果中，曾用名字段如果有多个值，用全角分号（``；``）分隔，因此可以利用这点，把当前公司名与曾用名拼接起来，用分号分隔，前后再加上分号，让每个公司名前后都有分号
  ```excel
  ="；" & A2 & "；" & U2 & "；"
  ```
  其中，``A``列为当前公司名；``U``列为曾用名。

* 在要查找的表中，利用``MATCH()``公式支持``*``作为通配符的功能进行匹配
  ```excel
  =MATCH("*；" & A1 & "；*", '[企查查]数据'!$AA:$AA, 0)
  ```
