这一页的目的，是想着如果有朋友要做二次开发的话，可以更快的去看源代码。另外个人觉得源代码写得不算好，甚至有些地方很混乱。所以也希望有人给我提下优化的建议。

下面是RubberTranslator的总处理流程：

![image-20200516114354288](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200516114354288.png)

这里的所有模块（除了UI）都对应到源代码的module包：

![image-20200516114312940](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200516114312940.png)

分别说一下每个模块对应什么功能：

1. UI：也就是展示给用户，与用户交互的模块，UI对应的是controller包。

   ![image-20200516114539210](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200516114539210.png)

2.  后台输入，对应textinput包。包含：

   1. 剪切板监听线程
   2. 全局鼠标监听线程
   3. OCR识别，图像转文字
   4. 文本输入回调接口

3. Facade，Facade为后续所有模块的管理类，向外提供同意的翻译处理接口

4. 过滤器，对应filter包。包含：

   1. Active Windows监听线程（目前仅Windows可用）
   2. Active Window回调
   3. 过滤处理类

5. 文本前置处理，对应textprocessor/pre包。包含：

   文本格式化，pdf文本换行符等处理。

6. 翻译，对应translate包。包含：

   1. 谷歌
   2. 百度
   3. 有道
   4. TranslatorFactory，向外提供统一翻译接口，让具体翻译类解耦。

7. 文本后置处理，对应textpreocessor/post包。包含：

   译文词组替换

8. 翻译历史，对应history包。包含：

   1. 历史记录类
   2. 容量受限的链表结构。

9. 后置处理，对应afterprocess包。包含：

   1. 自动复制
   2. 自动粘贴

上面就是所有功能模块，还有一个系统配置持久化处理模块，也是**个人觉得设计得有问题的地方**，简单说一下。

**系统资源管理模块几乎耦合了所有模块：**

![image-20200516122401477](https://cdn.jsdelivr.net/gh/ravenxrz/PicBed/img/image-20200516122401477.png)

主要实现两个功能：

1. 系统初始化和系统销毁时，进行资源初始化和销毁
2. 用户修改任何配置，需要将配置持久化。

初始化和销毁结合JavaFX程序生命周期即可处理。重要得时如何保证用户产生的修改能够立马持久化到硬盘上呢？

这里我用到了静态代理和动态代理结合的方式。

也就是将一个功能（后台文本输入和Facade中的模块）对应的配置类先包装一份静态代理，再将静态代理包装到动态代理中。举个例子：

以TextInput模块为例，下面是它的配置类：

```java
    public static class TextInputConfig implements Serializable{
        // 序列化id?
        // 是否开启监听剪切板
        @SerializedName("open_clipboard_listener")
        private Boolean openClipboardListener;
        // 是否开启拖拽复制
        @SerializedName("drag_copy")
        private Boolean dragCopy;
        // ocr
        @SerializedName("baidu_ocr_api_key")
        private String baiduOcrApiKey;
        @SerializedName("baidu_ocr_secret_key")
        private String baiduOcrSecretKey;
        
        ...
  }
```

如果用户关闭了dragCopy。那我们需要实现两个功能，1. 当前程序立即关闭dragCopy。2. 持久化该设置到硬盘，用户下次启动程序也保持当前设置。

针对第一个问题，我加了一份静态代理, 对应到TextInputConfigStaticProxy 

```java
public class TextInputConfigStaticProxy extends SystemConfiguration.TextInputConfig {

    private SystemConfiguration.TextInputConfig textInputConfig;

    public TextInputConfigStaticProxy(SystemConfiguration.TextInputConfig textInputConfig) {
        this.textInputConfig = textInputConfig;
    }
		
    ...

    public void setOpenClipboardListener(Boolean openClipboardListener) {
        textInputConfig.setOpenClipboardListener(openClipboardListener);
        SystemResourceManager.getClipBoardListenerThread().setRun(openClipboardListener);
    }
    public void setDragCopy(Boolean dragCopy) {
        textInputConfig.setDragCopy(dragCopy);
        SystemResourceManager.getDragCopyThread().setRun(dragCopy);
    }
    public void setBaiduOcrApiKey(String baiduOcrApiKey) {
        textInputConfig.setBaiduOcrApiKey(baiduOcrApiKey);
        OCRUtils.setApiKey(baiduOcrApiKey);
    }
    public void setBaiduOcrSecretKey(String baiduOcrSecretKey) {
        textInputConfig.setBaiduOcrSecretKey(baiduOcrSecretKey);
        OCRUtils.setSecretKey(baiduOcrSecretKey);
    }
}
```

对应所有的set方法，通过系统资源管理拿到当前的功能模块实体对象，然后修改配置即可。这样就完成了第一步。

但是第二步如果也通过静态代理实现的，就会产生很多相同的代码，大体都是：

```java
FileUtils.writeConfiuration(xxx)
```

所以针对这样的重复代码，我又加了一层动态代理：

```java
public class ConfigProxy implements MethodInterceptor {

    private Object target;

    public ConfigProxy(Object target) {
        this.target = target;
    }

    @Override
    public Object intercept(Object obj, Method method, Object[] args, MethodProxy proxy) throws Throwable {
        if (method.getName().startsWith("set")) {
            Object ret = method.invoke(target, args);
            SystemConfiguration configurationProxy = SystemResourceManager.getConfigurationProxy();
            String json = JsonUtil.serialize(extractOriginConfig(configurationProxy));
            // 使用后台线程来写入
            SystemResourceManager.getExecutor().execute(()->{
                try {
                    FileUtil.writeStringToFile(new File(SystemResourceManager.configJsonPath), json, StandardCharsets.UTF_8);
                    Logger.getLogger(this.getClass().getName()).info("更新设置:"+json);
                } catch (IOException e) {
                    Logger.getLogger(this.getClass().getName()).log(Level.SEVERE,"更新设置时出错",e);
                }
            });
            return ret;
        }
        return method.invoke(target, args);
    }
}
```

看似思想很简单，但是我在实现持久化时，就会遇到很大的问题。既然要持久化，就需要把原对象剥离出来（也就是对应到`extractOriginConfig`方法：

该方法做两步：

1. 从动态代理对应中拿到静态代理对应，这里要用反射去拿。
2. 从静态代理去拿原对象，这里要强转对象类型。

**由于我的配置类嵌套层级很深，所以这里的代码非常丑陋，而且还要时刻注意对应引用之间的关系，稍不注意就会把系统当前内存中的配置类给修改了。**

举个例子：

```java
   /**
     * 由于采用了两级代理：静态+动态，所以在序列化时，需要去掉动态和静态代理的部分
     */
    private SystemConfiguration extractOriginConfig(SystemConfiguration configuration) {
        SystemConfiguration newConfiguration =  new SystemConfiguration();
        try{
            // 取回静态代理对象 动态->静态
            // xxx: 文本处理模块嵌套过深，等待重新设计 文本模块由于设计问题，单独处理。一次性去掉动静态代理
            // xxx: 动态->静态
            newConfiguration.setUiConfig(doExtract(configuration.getUiConfig()));
            newConfiguration.setTextInputConfig(doExtract(configuration.getTextInputConfig()));
            newConfiguration.setProcessFilterConfig(doExtract(configuration.getProcessFilterConfig()));
            newConfiguration.setTranslatorConfig(doExtract(configuration.getTranslatorConfig()));
            newConfiguration.setHistoryConfig(doExtract(configuration.getHistoryConfig()));
            newConfiguration.setAfterProcessorConfig(doExtract(configuration.getAfterProcessorConfig()));

            // xxx: 静态->原
            // 取回源对象 静态->原
            newConfiguration.setUiConfig(
                    newConfiguration.getUiConfig()
            );

            // textInput
            newConfiguration.setTextInputConfig(
                    ((TextInputConfigStaticProxy)newConfiguration.getTextInputConfig()).getTextInputConfig()
            );

            // 过滤器
            newConfiguration.setProcessFilterConfig(
                    ((ProcessFilterConfigStaticProxy) (newConfiguration.getProcessFilterConfig())).getProcessFilterConfig()
             );

            // 翻译
            newConfiguration.setTranslatorConfig(
                    ((TranslatorConfigStaticProxy) newConfiguration.getTranslatorConfig()).getTranslatorConfig()
            );
            // 历史
            newConfiguration.setHistoryConfig(
                    ((HistoryConfigStaticProxy) newConfiguration.getHistoryConfig()).getHistoryConfig()
            );
            // 后置处理
            newConfiguration.setAfterProcessorConfig(
                    ((AfterProcessorConfigStaticProxy) newConfiguration.getAfterProcessorConfig()).getAfterProcessorConfig()
            );

            // xxx: 单独处理文本模块
            //FIXME: 文本处理模块嵌套过深，等待重新设计
            SystemConfiguration.TextProcessConfig.TextPreProcessConfig textPreProcessConfig =
                    ((TextPreProcessConfigStaticProxy)doExtract(configuration.getTextProcessConfig().getTextPreProcessConfig())).getPreProcessConfig();

            SystemConfiguration.TextProcessConfig.TextPostProcessConfig.WordsReplacerConfig wordsReplacerConfig =
                    ((WordsReplacerConfigStaticProxy)doExtract(configuration.getTextProcessConfig().getTextPostProcessConfig().getWordsReplacerConfig())).getWordsReplacerConfig();
            SystemConfiguration.TextProcessConfig.TextPostProcessConfig textPostProcessConfig = new SystemConfiguration.TextProcessConfig.TextPostProcessConfig();
            textPostProcessConfig.setWordsReplacerConfig(wordsReplacerConfig);
            textPostProcessConfig.setOpenPostProcess(configuration.getTextProcessConfig().getTextPostProcessConfig().isOpenPostProcess());

            SystemConfiguration.TextProcessConfig textProcessConfig = new SystemConfiguration.TextProcessConfig();
            textProcessConfig.setTextPreProcessConfig(textPreProcessConfig);
            textProcessConfig.setTextPostProcessConfig(textPostProcessConfig);

            newConfiguration.setTextProcessConfig(textProcessConfig);

        } catch (IllegalAccessException e) {
            Logger.getLogger(this.getClass().getName()).log(Level.SEVERE,e.getLocalizedMessage(),e);
        }

        return newConfiguration;
    }
```

不用我说，这样的代码，没人想去看。。。但是目前的确是这样设计的，有空的时候，这个模块我想重构一下，但是目前还没有好的思路。



ok，关于整个流程的说明就到这里。