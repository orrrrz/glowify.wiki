版本: v0.2: 

日期: 2025.01.02

Glowify是一个运行于Chrome桌面浏览器之上的阅读辅助扩展， 可以方便地对网页上的文本进行高亮、解释、翻译及评论（以下统称为笔记）。 高亮的文本及解释/翻译/评论的内容均会保存在本地，并在再次打开网页时重新加载。 用户也可以选择让这些数据同步到Notion笔记软件上， 这样可以通过Notion的Web、桌面和移动端软件查看笔记中的内容。

# 安装

## 1. 通过 Google Web Store 安装 (推荐)。

Glowify已经上架至Google Web应用商店， 可以通过应用商店直接安装， 见 [Glowify - Your Reading Assistant](https://chromewebstore.google.com/detail/glowify-your-reading-assi/cponpggghojjgjglfpcagclobgcghjig?authuser=0&hl=en)。 

## 2. 手动安装
如果无法科学上网， 也可以手动下载安装， 方法如下:

- 打开Glowify下载页面: `https://github.com/orrrrz/glowify/blob/master/release/glowify-v1.0.2.zip`
- 点击右侧的下载按钮开始下载。 
- 下载完成后，将 glowify-v1.0.2.zip 解压至合适的位置。 
- 进入Chrome扩展页面（可通过在地址栏输入 `chrome://extensions`进入）， 开启开发者模式。
- 点击『加载已解压的扩展程序』， 选择 glowify 所解压的目标目录。 

注意， 无论哪种安装方式，默认情况下新安装的扩展都不会出现在Chrome右上方的工具栏， 需要手动固定：点击拼图按钮， 然后点击 Glowify 右侧的PIN按钮即可。
<img width="394" alt="image" src="https://github.com/user-attachments/assets/a62ee708-63f4-4fb3-b6de-256ef341aa72" />


# 配置
在使用Glowify之前， 你需要一个AI大模型服务的API Key。在中国大陆， 你可以选择Kimi, 阿里云或者DeepSeek， 国外则可以选择OpenAI。

以Kimi为例， 进入 platform.moonshot.cn 并注册后， 进入『用户中心』，选择『API Key 管理』， 点击『新建』即可创建一个 API Key。

有了API Key后， 接下来就可以快速对 Glowify 进行配置了。

右键点击浏览器右上方的"Glowify" 图标， 在弹出的菜单中选择『选项』，即可进入Glowify设置页:

<img width="436" alt="image" src="https://github.com/user-attachments/assets/e50471e5-49f6-438f-9500-4f70401fdbf6" />

在 LLM Provider 一栏中， 选择 "Moonshot(月之暗面Kimi)", 在其下方的 LLM API Key 处填上刚才申请的 API Key。

其他选项可以按需要设置， 参考如下:

<img width="637" alt="image" src="https://github.com/user-attachments/assets/9b6424a0-ddae-4402-913e-bcf8aff493f9" />

好了， 现在可以开始使用了。 

注意， 默认情况下， 在所有的页面Glowify的功能是默认关闭的， 需要点击Glowify图标后， Glowify的系列功能才会生效。 如果您想对某个域名或者某类网址默认开启， 可以在选项里的 "Enabled URLs" 一栏进行配置。 
若当前页面已开启笔记标功能，则在其图标上会出现一个"ON"标记， 如下:

<img width="490" alt="image" src="https://github.com/user-attachments/assets/2b4c6ce3-ddd5-405c-945e-702bdfcde494" />


# 使用

- 对于任何网页， 点击Glowify按钮， 即可以在选定文本时， 弹出 Glowify 工具栏。可以选择对当前文本进行高亮、翻译、解释或者评论。
- 侧面板: 可以通过右键打开Glowify的浏览器侧面板， 在这里， 你可以查看到当前页面的所有笔记， 并可以隐藏/显示或删除所有笔记， 或是将笔记以文本形式导出。 
- 可以通过定制提示词来产生不同的解释/翻译结果。比如， 默认情况下， 翻译仅仅会输出翻译结果，如果想增加语法方面的解释， 可以通过自定义系统提示词实现， 如图:

<img width="629" alt="image" src="https://github.com/user-attachments/assets/3225aff0-4292-4679-9474-931651b48bd8" />

Happy Glowify!


# 声明
本插件为免费开源插件， 没有服务器， 也不会存储和泄漏用户的任何隐私。Glowify目前为上线第一版，功能和体验一定会有不如人意的地方，欢迎大家反馈任何问题！

- 邮箱: lcm.hust@gmail.com
- 微信:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/355aa6fd-7e8a-4ad6-b9f7-3e135f50d720" />






