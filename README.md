# weread-heatmap

> 微信读书每日阅读时长热力图。零依赖单页应用,基于官方 WeRead Agent Skill 输出数据。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## 截图

打开 `index.html` 后,默认载入 `sample-data.json`,显示 2026 年的模拟阅读热力图,含:

- GitHub 贡献图风格的年视图(53 周 × 7 天)
- 5 级颜色梯度(无阅读 / 短读 / 中读 / 长读 / 马拉松)
- Hover 显示当日具体分钟数
- 统计卡:总分钟、阅读天数、最长连读、日均分钟

## 快速开始

```bash
git clone https://github.com/YunhaoDou/weread-heatmap.git
cd weread-heatmap
open index.html
```

或者用任意本地 HTTP 服务器:

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 数据格式

JSON 文件,key 是 ISO 日期(`YYYY-MM-DD`),value 是当天阅读分钟数:

```json
{
  "2026-01-01": 45,
  "2026-01-02": 30,
  "2026-01-03": 0
}
```

## 接入微信读书 Skill

1. 通过任一 [WeRead Skill](https://github.com/YunhaoDou/awesome-weread#skill-安装包) 拉取你的每日阅读统计
2. 转换为上述 JSON 格式
3. 替换本仓库的 `sample-data.json`,或通过界面"导入数据"按钮上传

例如用 [taxueseek/taxue-weread](https://github.com/taxueseek/taxue-weread):

```bash
taxue-weread daily-stats --start 2026-01-01 --end 2026-12-31 \
  | jq '[.[] | {(.date): .read_minutes}] | add' > my-data.json
```

(具体命令视所用 Skill 而定,参考各 Skill 的 README)

## 自定义

修改 `index.html` 顶部的:

- `COLORS` 数组:5 级颜色梯度
- `getColor()`:分钟数到颜色的映射阈值

例如要改成 4 级:删一个颜色,调整 `getColor()` 的判断。

## 隐私

- 所有数据处理都在浏览器本地完成
- 无网络上传、无追踪、无第三方依赖
- `index.html` 是单文件,可离线使用

## 许可

[MIT](LICENSE)
