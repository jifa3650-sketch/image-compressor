# 产品需求文档 v2.6

## 社交分享增强（P3）

### 背景
海外用户习惯在Twitter/LinkedIn/Facebook分享工具。现有分享功能依赖navigator.share，移动端体验有限。需要更灵活的社交分享方式。

### 用户场景
**场景：YouTuber分享工具给粉丝**
```
用户想发推："我用这个免费工具压缩了10张图，节省了5MB！"
期望：点击推特图标直接打开分享页面，附上预设文案
```

### 功能设计

#### 1. 社交分享按钮组
在batch-result面板增加社交图标按钮：
- Twitter/X
- Facebook
- LinkedIn
- WhatsApp

#### 2. 分享链接生成
生成包含压缩设置的分享链接，其他用户打开后自动应用相同设置：
```
https://yoursite.com/?preset=wechat&quality=85&maxWidth=1440
```

#### 3. 分享URL解码
页面加载时检测URL参数，自动还原压缩设置

### 技术实现

```javascript
// 社交分享函数
function shareToTwitter(message) {
    const url = `https://twitter.com/intent/tweet?text=${encodeURIComponent(message)}`;
    window.open(url, '_blank');
}

function shareToFacebook(message) {
    const url = `https://www.facebook.com/sharer/sharer.php?quote=${encodeURIComponent(message)}`;
    window.open(url, '_blank');
}

// 分享链接生成
function generateShareLink() {
    const suffix = currentLang === 'zh-CN' ? 'Zh' : ...
    const quality = document.getElementById('quality' + suffix).value;
    const maxWidth = document.getElementById('maxWidth' + suffix).value;
    const format = document.getElementById('outputFormat' + suffix).value;
    const baseUrl = window.location.origin + window.location.pathname;
    return `${baseUrl}?q=${quality}&w=${maxWidth}&f=${format}`;
}

// URL参数解码
function loadSettingsFromURL() {
    const params = new URLSearchParams(window.location.search);
    if (params.has('q')) {
        document.getElementById('quality' + suffix).value = params.get('q');
    }
    // ...
}
```

### i18n 需求
| Key | 中文 | English | 日本語 | 한국어 |
|-----|------|---------|--------|--------|
| shareOnTwitter | 分享到Twitter | Share on X | Twitterで 공유 | Twitter에서 공유 |
| shareOnFacebook | 分享到Facebook | Share on Facebook | Facebookで共有 | Facebook에서 공유 |
| shareLinkCopied | 分享链接已复制 | Share link copied | 共有リンクがコピーされました | 공유 링크가 복사됨 |

### 工时估算
2h