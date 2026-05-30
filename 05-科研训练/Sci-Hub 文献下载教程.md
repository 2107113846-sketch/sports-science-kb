# Sci-Hub 文献下载完整教程

## 一、什么是 Sci-Hub

Sci-Hub 是全球最大的免费学术论文数据库，收录了超过 8500 万篇论文。对于系统综述/Meta 分析中遇到的付费论文（如 JSCR、IJSPP、MSSE 等期刊），通过 DOI 即可免费获取全文。

---

## 二、找到文章的 DOI

每篇论文都有一个唯一的 **DOI**（Digital Object Identifier），例如：`10.1519/JSC.0000000000005385`

### 方法1：从 PubMed 获取
- 在 [PubMed](https://pubmed.ncbi.nlm.nih.gov/) 搜索文章标题
- 进入文章详情页
- DOI 显示在标题下方：`doi: 10.xxxx/xxxxx`

### 方法2：从你的筛选索引表获取
- 打开 `桌面/论文筛选/_articles_index.csv`
- 每篇文章的 DOI 在第 3 列

### 方法3：Google Scholar
- 搜索文章标题
- 点击 `"` 引用按钮 → 即可看到 DOI

---

## 三、下载步骤

### Step 1：复制 DOI
选中 DOI → `Ctrl + C`

### Step 2：打开 Sci-Hub
在浏览器地址栏输入（按推荐顺序）：

| 序号 | 网址 | 说明 |
|------|------|------|
| 1 | `https://sci-hub.ru` | 首选 |
| 2 | `https://sci-hub.se` | 备用 |
| 3 | `https://sci-hub.st` | 备用 |
| 4 | `https://sci-hub.ee` | 备用 |
| 5 | `https://sci-hub.ren` | 备用 |

> Sci-Hub 域名经常变动。如全部失效，Google 搜索 "Sci-Hub 最新网址"。

### Step 3：粘贴 DOI
- 在页面中间搜索框粘贴 DOI（`Ctrl + V`）
- 点击搜索或按 Enter

### Step 4：下载 PDF
- 页面会自动加载 PDF 全文
- 点击右上角下载图标保存
- 偶尔需要输入验证码，输入即可

---

## 四、文件命名规范

下载后统一命名保存：

```
PMID{编号}_{第一作者}_{年份}.pdf
```

例如：`PMID41961006_Staton_2026.pdf`

保存路径：`桌面/论文筛选/`

---

## 五、常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 网站打不开 | 域名失效 | 换备用域名，或搜最新域名 |
| 要求输入验证码 | 短时间下载太多 | 输完继续，或等几分钟 |
| 提示文章未找到 | 文章太新，尚未收录 | 试 ResearchGate 或联系作者 |
| 下载了错误的文章 | DOI 复制不完整 | 检查 DOI，别多复制末尾句号 |

---

## 六、Sci-Hub 也找不到时的备选方案

### 方案 A：邮件联系作者（成功率很高）

模板：

> Dear Dr. [姓氏],
>
> I am a student at Southwest University conducting a meta-analysis on plyometric training and countermovement jump performance. Would it be possible to share a copy of your paper "[文章标题]" (DOI: xxx)?
>
> Thank you very much.
>
> Best regards,
> [你的名字]

### 方案 B：ResearchGate
- https://www.researchgate.net
- 搜文章标题 → 点 "Request full-text"

### 方案 C：西南大学图书馆
- 通过学校数据库入口访问期刊官网
- 学校购买的期刊可直接下载

### 方案 D：Google Scholar 免费 PDF
- 搜标题 → 结果右侧如有 `[PDF]` 链接可直下

---

## 七、效率参考

- 单篇下载：约 10-15 秒
- 53 篇付费文章批量过一遍：约 10-15 分钟
- 建议每次集中下载 10-20 篇，避免验证码

---

## 八、注意事项

- PDF 仅供个人学术研究使用
- 论文引用时标注原始期刊出处，而非 Sci-Hub 链接
- PRISMA 流程图中，确实无法获取的可标注"无法获取全文"并计入排除
- 已成功通过 Sci-Hub 下载的文章，可在 `_articles_index.csv` 的"下载状态"列标注 ✅
