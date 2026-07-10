# Upwork Helper

Upwork Helper Chrome MV3 扩展的发版归档仓库。

每个版本 zip 发布在 [Releases](https://github.com/menghanjun001/upwork-helper-archive/releases) 页面。

---

## 下载

[Releases](https://github.com/menghanjun001/upwork-helper-archive/releases) → 找到最新版本 → 下载 `upwork-helper-x.x.x.zip`

![图1：Releases 页面下载位置](pics/1.png)

---

## 安装

### ① 解压

把 zip 解压到固定目录，比如 `D:\UpworkHelper`（路径不含中文/空格）。

解压后应该有这些文件：

```
manifest.json    background.js    list.js
detail.js        popup.html       popup.js
```

### ② 打开扩展管理页

Chrome 地址栏输入 `chrome://extensions/`，回车。

### ③ 开开发者模式 → 加载

右上角打开「**开发者模式**」→ 左上角点「**加载已解压的扩展程序**」→ 选解压目录。

![图2：chrome://extensions/ 页面，开发者模式开关 + 加载已解压按钮](pics/2.png)

看到「**Upwork Helper**」卡片即安装完成。


> 弹窗提示「禁用开发者模式扩展」→ 点「**保留**」。

---

## 配置

点 Chrome 右上角 **拼图图标** → 点 **Upwork Helper**，弹出配置窗口。

3 个标签页，**必须先做「准入」**，否则「简历」和「AI 配置」会锁定无法操作。

### ① 准入

切到「**准入**」标签 → 输入 → 点「**验证 Token**」→ 看到绿色 = 完成。

```
UPWORK-HELPER-TEST-TOKEN-001
```

![图4：准入标签页，已输入 Token 并验证成功](pics/4.png)

### ② AI 配置

切到「**AI 配置**」标签 → 填 DeepSeek API Key（`sk-` 开头）→「**测试连通**」→ 绿色通过 →「**保存配置**」。

![图5：AI 配置标签页，连通测试成功](pics/6.png)

> 去 [platform.deepseek.com](https://platform.deepseek.com) 注册即可获取 API Key，新用户有免费额度。

### ③ 简历

切到「**简历**」标签 → 按模板填 →「**保存简历**」。

必填这几个，AI 靠它们打分：

| 字段 | 写什么 |
|------|--------|
| 时薪期望 | 数字，比如 `35` |
| 所在地区 | `中国上海` |
| 英语水平 | `C1` / `流利` |
| 技能标签 | `Web Scraping, Python, Puppeteer` |

![图6：简历标签页，关键字段已填写](pics/5.png)

---

## 使用

### 列表页：自动打分

打开 [Upwork 找活页面](https://www.upwork.com/nx/find-work/)，每张职位卡右上角自动出分数（0-100）。

![图7：Upwork 列表页，职位卡右上角分数徽章，至少 3 张卡同框](pics/7.png)

**鼠标悬停**分数徽章，弹出详细分析：

![图8：hover 弹出分析窗口，含综合评分、AI 评语、4 维明细](pics/8.png)

### 详情页：一键写 Cover Letter

进入职位详情页（`upwork.com/jobs/...`），在 Apply 按钮**下方**出现：

![图9：详情页，Apply（绿）+ AI 按钮（紫蓝）同框](pics/9.png)

点击 → 弹窗生成信件 → 可在文本框里**直接改** → 三个按钮：

- **复制** — 复制到剪贴板
- **重新生成** — 让 AI 再写一版
- **关闭** — 关闭弹窗

![图10：Cover Letter 弹窗，信件正文 + 复制/重新生成/关闭三按钮](pics/10.png)

> 注意替换文中 `[在此填入...]` 占位符，填你的真实链接和项目。

---

## FAQ

**Q：徽章显示「!」？**
去 AI 配置 → 检查 API Key → 测试连通。

**Q：API Key 从哪来？**
[platform.deepseek.com](https://platform.deepseek.com) 注册 → 创建密钥。

**Q：Chrome 重启插件没了？**
每次重启点「保留」即可，正常现象。

**Q：数据安全吗？**
简历、密钥全存本地 `chrome.storage.local`，不上传。
