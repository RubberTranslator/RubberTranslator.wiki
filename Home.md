Welcome to the RubberTranslator wiki!
我将分以下几个部分介绍RubberTranslator：

1. 功能介绍
2. OCR、百度翻译、有道翻译的api配置
3. 自定义样式

本页为”功能介绍“。

下面是RubberTranslator的主界面，界面非常简单，包含可进行配置的菜单，原文显示，译文显示和触发翻译的按钮。

![image-20200515202214609](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200515202214609.png)

## 1. 基础功能

### 1.1 手动翻译

作为翻译软件最基础的功能，RubberTranslator也是支持手动翻译的，如：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/oRsHcgsqvQ.gif)

### 1.2 翻译引擎选择&源/目标语言设置

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/S24b0bnOaP.gif)

默认支持，谷歌翻译，百度翻译和有道翻译。（百度和有道翻译需要配置API信息才可以使用，详情可参看：）

### 1.3 文本格式化

文本格式化是用来做什么的呢？我们平常在阅读pdf文档的时候，经常有这样的一个问题，从pdf中拷贝的文本粘贴到其它地方会多出很多换行，如：

![image-20200515203036559](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200515203036559.png)

可以看到，因为多出很多空行，翻译会变得非常的不准确，一般来说，我们会手动替换掉所有的换行符，RubberTranslator默认开启”文本格式化“功能，可以用来解决问题，在替换掉换行符的同时，**尽量保持分段格式**，功能展示：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/HpgwWgEwNd.gif)

*注意：谷歌翻译引擎不支持保持分段格式。*

### 1.4 监听剪切板

开启监听剪切板功能，只要PC剪贴板中有新文本或图片时，RubberTranslator会自动翻译，也就是说只要有”复制“(Ctrl+C或鼠标复制）动作，RubberTranslator就会复制。如：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/iasVDY9BIQ.gif)

### 1.5 拖拽复制

每次都手动进行复制显得过于麻烦，所以拖拽复制可以实现自动复制，拖拽复制在以下两种情况下会触发：

1. 鼠标双击；
2. 鼠标点击->移动一定距离->释放。如果移动距离过近，则不会触发复制。

配置监听剪切板功能，即可实现自动翻译。演示：

双击：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/bG2PZ7pfaF.gif)

拖拽：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/94VVcyPHtK.gif)

### 1.6 自动复制

自动复制用于自动复制译文，RubberTranslator在翻译完一段文本后，会自动将文本放入到系统剪切板中，此时用户通过”粘贴“功能即可在任何地方输入译文了。演示：

![](https://cdn.jsdeliver.net/gh/ravenxrz/PicBed/img/iZxFZS5tV4.gif)



### 1.7 自动粘贴

自动粘贴用于就地替换原文，如下：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/mYHGWcR1eQ.gif)

### 1.8 增量复制

增量复制用于解决阅读过程中，”文本翻页“的情况，如：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/AncXUT56Pq.gif)

### 1.9 OCR翻译

对于一些无法复制的pdf文本，可以通过ocr进行翻译，如：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/vI26MTVGa3.gif)

ocr功能需要配置百度ocr api key。

### 1.10 历史记录

RubberTranslation也支持历史记录，默认支持10条内的记录，可在高级设置中进行修改。

### 1.11 专注模式

专注模式只保留译文，整体布局更为紧凑，适合在阅读论文时使用。

![image-20200515211515270](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200515211515270.png)

## 2. 高级设置

### 1. 过滤器

此功能暂时仅限Widnows平台。

过滤器用于设置不需要进行复制翻译的程序，考虑一个场景，在看论文时，我们需要在浏览器中搜寻一些资料，但是我们并不需要自动翻译浏览器中的内容，这时就可以将浏览器加入我们的过滤名单中。

操作：高级设置->过滤器,点击添加，找到浏览器的exe文件(快捷方式也可以）即可：

![image-20200515211034440](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200515211034440.png)

### 2. 翻译文本替换

这个功能用于将译文中的特定词组替换为自己想要的词组，可以用于替换为专有名词。举个例子，在计算机数据结构或算法上，有一个术语叫做binary search，一般中文称为二分查找，而使用翻译引擎翻译，则会被翻译为二进制搜索，这让人非常的别扭。通过”翻译文本替换“功能，我们可以还原为二分查找。

先看，没有添加词组前：

![](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/Gu9OkaJ3Q8.gif)

再看添加词组后：

![](https://pic.downk.cc/item/5ebe9775c2a9a83be5dbc6da.gif)

### 3. 历史记录数量设置

可以设置历史记录的数量，历史记录并不会持久化到硬盘上，每次启动程序都会清空，所有历史记录都会保留在内存中，所以不建议将历史记录数量设置过大。

### 4. 自定义样式

RubberTranslator支持自定义css样式。 如，设置护眼模式，更改字体大小的css：

```css
#main {
    -fx-font-size: 10pt;
}

#focus{
}

.text-area {
	-fx-font-size: 10pt;
}

.text-area .content{
    -fx-background-color: rgb(199,237,204);
}


```

效果：

![image-20200515212539191](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200515212539191.png)

更多可设置效果，请参考

https://docs.oracle.com/javafx/2/api/javafx/scene/doc-files/cssref.html

### 5. 百度和有道APi设置

**这个会单独出一篇文章进行说明，要使用百度翻译和有道翻译，必须设置此项。**

## 3. 帮助

帮助菜单中的项目会链接到本项目。

