# 诊序 2.0

用于直接覆盖现有 GitHub Pages `/zhenxu/` 的全新版本。

## 已实现
- 默认首页：今天
- 底部导航：今天 / 周 / 患者
- 日视图 A/B 双诊位
- 周视图
- 桌面拖动 + 手机长按约 0.45 秒拖动
- 30 / 60 / 90 分钟预约
- 不同患者使用低饱和浅色区分
- 患者档案：姓名必填、手机号后四位选填、长期备注选填
- 每次预约：疾病、本次治疗备注
- 患者治疗历史自动汇总
- 从历史记录再次预约
- 正式 PWA 图标（192 / 512 / Apple Touch Icon）
- 2.0 使用新的 localStorage key `zhenxuV2Fresh`，不会迁移旧版数据

## 覆盖线上版本
把本压缩包中的所有文件上传/替换到 `zhenxu` 仓库根目录：
- index.html
- manifest.json
- icon-192.png
- icon-512.png
- apple-touch-icon.png

GitHub Pages 会自动重新部署。

注意：患者姓名、疾病和备注属于敏感信息。本版仍是浏览器本地存储方案，不会把患者数据提交到 GitHub；但 localStorage 不是医疗级加密数据库。
