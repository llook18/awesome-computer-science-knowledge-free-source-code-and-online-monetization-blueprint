# YouTip 静态个人网站

YouTip 是一个完整、免费共享的英文开发者教程静态网站。GitHub 仓库用于提供可复现的演示站体验，访客可以直接下载完整网站数据并部署。

## 这个数据包包含什么

- 完整静态站点快照：文章、分类、图片、站点地图、RSS 和 robots 规则
- 可直接托管的 `static_site` 目录
- 不包含数据库、CMS 后台、PHP 运行环境、弹窗广告或服务端应用
- 面向个人学习、测试和演示的全站免费数据包

演示站采用 **所见即所得** 的方式：线上演示站看到的内容，就是下载后部署得到的内容。

## 在线演示与下载

- 演示站：`https://youtip.online/`
- 全站数据包下载：`https://github.com/llook18/youtip-static-site/releases/download/v1.0.0/youtip-static-site-20260807.tar.gz`

请将 `https://github.com/llook18/youtip-static-site/releases/download/v1.0.0/youtip-static-site-20260807.tar.gz` 替换为网站实际提供的公开下载地址。

## 快速部署

1. 下载并解压数据包。
2. 将 `static_site` 设置为网站根目录。
3. 使用 Nginx、Apache、GitHub Pages、Cloudflare Pages 或其他静态托管服务发布。
4. 按实际域名更新 canonical 链接、站点地图、robots、品牌和联系方式。

Nginx 示例：

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/youtip/static_site;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 注意事项

这是生成后的静态网站快照，不是原始 CMS 源码。这个演示版本明确不包含弹窗广告代码。再次发布或分发前，请检查文章、图片、外链、商标及第三方素材的使用权和授权条款。

## 许可说明

静态站点包装和部署配置可以按照仓库选择的许可证使用。文章文字、图片、商标及其他第三方素材可能受独立授权条款约束，需要单独核查。

