# 给同事看的使用说明

## 方式 A（最简单）
1. 解压 `share_bundle_20260310.zip`
2. 双击打开 `index.html`
3. 在页面里直接播放 10 条视频并查看 FB 链接和分析文件

## 方式 B（同一局域网分享）
在 `share_bundle_20260310` 目录运行：

```bash
python3 -m http.server 8787
```

然后同事访问：

`http://你的电脑IP:8787/`

## 包内文件
- `index.html`：主页面
- `videos/*.mp4`：10 条视频
- `analysis_report_zh_20260310.md`：分析报告
- `sample_index_20260310.csv`：样本数据
- `video_links_20260310.txt`：链接清单
