
# discourse-wechat-silent-login-20250821-v3

修复：`ActionController::Redirecting::UnsafeRedirectError`  
做法：对跳转到 `https://open.weixin.qq.com/...` 的外域重定向使用 `allow_other_host: true`。

其余逻辑与 v2 相同：仅首页路径、仅微信 UA、支持 cookie 直登、详细日志写入 `/var/www/discourse/public/wechat.txt`。
