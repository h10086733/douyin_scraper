# 抖音评论用户抓取工具

PC Web 端 + X-Bogus JS逆向 纯 Python 实现

## 项目结构

```
douyin_scraper/
├── main.py                 # 主入口（交互式）
├── test_core.py            # 单元测试
├── core/
│   ├── xbogus.py           # X-Bogus 签名算法（JS逆向还原）
│   ├── token.py            # msToken / ttwid 生成
│   └── scraper.py          # 评论抓取核心逻辑
├── utils/
│   └── helpers.py          # URL解析、Cookie解析、结果保存
└── output/                 # 抓取结果输出目录
```

## 安装依赖

```bash
pip install httpx
```

## 使用方法

### 方式一：交互式运行

```bash
python main.py
```

按提示输入 Cookie 和视频链接即可。

### 方式二：代码调用

```python
import asyncio
from core.scraper import DouyinCommentScraper
from utils.helpers import parse_cookie_string, save_csv

async def main():
    # 从浏览器复制 Cookie 字符串
    cookies = parse_cookie_string(
        "ttwid=xxx; passport_csrf_token=yyy; __ac_nonce=zzz; __ac_signature=www"
    )

    scraper = DouyinCommentScraper(cookies, delay=1.0)

    comments = await scraper.fetch_comments(
        aweme_id="7309816961963032842",
        max_count=200,
        with_replies=True,   # 同时抓子评论
    )
    save_csv(comments, "output/result.csv")

asyncio.run(main())
```

## 如何获取 Cookie

1. 浏览器打开 `https://www.douyin.com` 并登录
2. F12 → Application → Cookies → `www.douyin.com`
3. 重点复制以下字段：
   - `ttwid`
   - `passport_csrf_token`
   - `__ac_nonce`
   - `__ac_signature`
   - `sessionid`（需要登录态才能看到）

也可以直接复制整行 Cookie 字符串粘贴给程序。

## 输出格式

每次运行在 `output/` 目录生成 3 个文件：

| 文件 | 内容 |
|------|------|
| `comments_<id>_<ts>.json` | 完整评论数据（含子评论） |
| `comments_<id>_<ts>.csv`  | 评论扁平化表格，可用 Excel 打开 |
| `users_<id>_<ts>.json`    | 去重后的用户列表 |

## 注意事项

- **Cookie 有效期**：通常 24 小时，失效后重新复制
- **请求频率**：默认 `delay=0.8s`，建议不低于 0.5s
- **X-Bogus 校验失败**：检查参数顺序是否与 `BASE_PARAMS` 一致
- **返回 status_code=-1**：Cookie 失效或触发了风控，换 IP + 重新登录
# douyin_scraper
