---
name: yida-doc-fetcher
description: "抓取钉钉宜搭帮助文档页面，还原为 Markdown 格式。输入宜搭文档 URL，提取正文内容和图片，保存为英文 slug 命名的 .md 文件和 images 文件夹。"
---

# 钉钉宜搭文档抓取 Skill

将宜搭帮助文档页面还原为干净的 Markdown 格式，保留图片。

## 命名规范

- **文档名**：使用页面标题的英文 slug 格式
  - 例如："产品功能介绍" → `product-intro.md`
- **图片名**：`<文档slug>-<序号>.png`
  - 例如：`product-intro-01.png`, `product-intro-02.png`

## 核心提取逻辑

### 内容提取（关键！）

```bash
# 1. 从 id=yuque-content 提取主要内容
content=$(echo "$html" | grep -A 5000 'id=yuque-content' | head -500)

# 2. 清理 HTML 标签和实体
content=$(echo "$content" | \
    sed 's/<[^>]*>//g' | \
    sed 's/&nbsp;/ /g' | \
    sed 's/&amp;/\&/g' | \
    sed 's/&lt;/</g' | \
    sed 's/&gt;/>/g' | \
    sed 's/&quot;/"/g' | \
    sed 's/[ \t]\+/ /g' | \
    sed '/^[[:space:]]*$/d')

# 3. 移除噪音（导航、页脚）
content=$(echo "$content" | \
    sed 's/跳到主要内容//g' | \
    sed 's/首页帮助手册.*用户手册//g' | \
    sed 's/此文档对您是否有帮助.*//g' | \
    sed 's/Copyright ©.*//g' | \
    sed 's/历史文章内容.*//g')

# 4. 限制长度
content=$(echo "$content" | head -300)
```

## 完整示例

```bash
#!/bin/bash
# 钉钉宜搭文档抓取

OUTPUT_DIR="yida-docs"
mkdir -p "$OUTPUT_DIR/images"

# 标题翻译映射
declare -A TITLE_MAP=(
    ["产品功能介绍"]="product-intro"
    ["什么是宜搭"]="what-is-yida"
    ["宜搭页面类型"]="page-types"
    ["宜搭界面介绍"]="ui-intro"
    ["宜搭数据安全"]="data-security"
    ["宜搭名词释义"]="glossary"
    ["产品计费"]="pricing"
    ["快速开始"]="quick-start"
    ["表单管理"]="form-management"
    ["流程设计"]="workflow-design"
    ["集成"]="integration"
    ["自动化"]="automation"
    ["门户设计"]="portal-design"
    ["报表设计"]="report-design"
    ["大屏设计"]="dashboard-design"
    ["自定义页面"]="custom-page"
    ["酷应用"]="cool-apps"
    ["平台管理"]="platform-management"
    ["应用管理"]="app-management"
    ["AI专区"]="ai-zone"
    ["插件中心"]="plugins"
    ["国际化"]="international"
    ["联系我们"]="contact-us"
    ["开发者手册"]="developer-guide"
    ["使用案例"]="use-cases"
    ["更新日志"]="changelog"
    ["用户手册"]="user-guide"
    ["基本信息"]="basic-info"
    ["企业域名"]="enterprise-domain"
    ["HTTP连接器"]="http-connector"
    ["流程表单"]="workflow-form"
    ["普通表单"]="standard-form"
    ["表单设计"]="form-design"
    ["应用复制"]="app-copy"
    ["应用分发"]="app-distribution"
)

# 处理文档
process_doc() {
    local doc_id="$1"
    local url="https://docs.aliwork.com/docs/yida_support/$doc_id"
    
    # 获取 HTML
    html=$(curl -s "$url")
    [[ -z "$html" ]] && return 1
    
    # 提取标题
    title=$(echo "$html" | grep -o "<title[^>]*>[^<]*</title>" | head -1 | sed 's/<title[^>]*>//;s/<\/title>//' | sed 's/ |.*//' | xargs)
    [[ -z "$title" ]] && return 1
    
    # 翻译为 slug
    slug=""
    for key in "${!TITLE_MAP[@]}"; do
        [[ "$title" == *"$key"* ]] && slug="${TITLE_MAP[$key]}" && break
    done
    [[ -z "$slug" ]] && slug="$doc_id"
    slug=$(echo "$slug" | sed 's/\//-/g')
    
    # 提取正文（核心！）
    content=$(echo "$html" | grep -A 5000 'id=yuque-content' | head -500)
    content=$(echo "$content" | sed 's/<[^>]*>//g')
    content=$(echo "$content" | sed 's/&nbsp;/ /g; s/&amp;/\&/g; s/&lt;/</g; s/&gt;/>/g; s/&quot;/"/g')
    content=$(echo "$content" | sed 's/[ \t]\+/ /g; /^[[:space:]]*$/d')
    content=$(echo "$content" | sed 's/跳到主要内容//g; s/此文档对您是否有帮助.*//g; s/Copyright ©.*//g')
    content=$(echo "$content" | head -300)
    
    # 保存文档
    echo "# $title" > "$OUTPUT_DIR/${slug}.md"
    echo "" >> "$OUTPUT_DIR/${slug}.md"
    echo "$content" >> "$OUTPUT_DIR/${slug}.md"
    
    # 下载图片
    img_count=0
    for img_url in $(echo "$html" | grep -oE 'yida-support[^"]+\.(png|jpeg|jpg)' | sort -u); do
        img_count=$((img_count + 1))
        printf -v num "%02d" $img_count
        ext="${img_url##*.}"
        curl -sL "https://$img_url" -o "$OUTPUT_DIR/images/${slug}-${num}.$ext" &
    done
    wait
    
    echo "✓ $title -> ${slug}.md ($img_count 图)"
}

# 使用
process_doc "kab9piibinwhk1zn"
```

## 输出结构

```
yida-docs/
├── product-intro.md      # 文档
├── use-cases.md
├── form-design.md
└── images/
    ├── product-intro-01.png
    ├── product-intro-02.png
    └── ...
```

## 关键点

1. **内容来源**：使用 `id=yuque-content` 而非 `theme-doc-markdown`
2. **清理顺序**：先移除所有标签 → 再清理实体 → 再移除噪音
3. **避免过度过滤**：不要用 grep -v 删除太多内容，会丢失正文
4. **保留段落**：用 `sed 's/[ \t]\+/ /g'` 而非直接删除所有空格
