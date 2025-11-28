# RAYTRON 图片资源指南

## 目录结构
public/images/
├── products/ # 产品图片
│ ├── cca/ # 铜包铝产品
│ ├── ncc/ # 镍包铜产品
│ ├── scc/ # 银包铜产品
│ └── ccs/ # 铜包钢产品
├── og/ # Open Graph 图片 (1200x630px)
├── icons/ # 图标和小图标
├── hero/ # 首页和页面 Hero 图片
└── logos/ # 公司 Logo

text


## 图片规格要求

### 产品图片
- **格式**: WebP (首选), JPG (备选)
- **尺寸**: 
  - 产品主图: 800x800px
  - 产品缩略图: 400x400px
  - 产品画廊: 1200x800px
- **文件大小**: < 200KB
- **命名**: `产品slug-[variant].webp`
  - 例如: `cca-flat-wire-main.webp`

### Hero 图片
- **格式**: WebP
- **尺寸**: 1920x1080px (16:9)
- **文件大小**: < 300KB
- **用途**: 首页和栏目页顶部横幅

### Open Graph 图片
- **格式**: JPG
- **尺寸**: 1200x630px (必须严格遵守)
- **文件大小**: < 200KB
- **用途**: 社交媒体分享

### Logo
- **格式**: SVG (首选), PNG (备选)
- **变体**:
  - `logo.svg` - 彩色版本
  - `logo-white.svg` - 白色版本（深色背景用）
  - `logo-icon.svg` - 图标版本（favicon用）

## 图片优化工具

### 推荐工具
1. **Squoosh** (https://squoosh.app/) - 在线压缩
2. **ImageOptim** (Mac) - 批量优化
3. **TinyPNG** (https://tinypng.com/) - PNG/JPG 压缩

### 命令行工具
```bash
# 安装 Sharp（已在项目中）
npm install sharp

# WebP 转换脚本（见 scripts/convert-to-webp.js）
npm run convert-images
Alt 文本规范
英文版
格式: [Product Name] - [Key Feature/Use Case]
示例: Copper Clad Aluminum Flat Wire - Lightweight Solar Ribbon
中文版
格式: [产品名称] - [关键特性/应用场景]
示例: 铜包铝扁线 - 轻质光伏焊带
占位图片
在实际图片准备好之前，使用占位服务：

https://placehold.co/800x800/png
https://via.placeholder.com/800x800
注意事项
版权: 确保所有图片拥有使用权
一致性: 保持产品图片风格统一
命名: 使用小写字母和连字符
压缩: 上传前必须优化
备份: 保留原始高分辨率文件
自动化
项目包含自动图片优化：

构建时自动转换为 WebP
响应式图片生成
Lazy loading 自动启用
EOF
echo -e "
G
R
E
E
N
✅图片优化指南创建完成
GREEN✅图片优化指南创建完成{NC}"