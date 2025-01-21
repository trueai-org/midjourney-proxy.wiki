## 关于自动登录 2FA 开启说明

![baec137802b853bd7546a12f9cfb9af4](https://github.com/user-attachments/assets/15641854-817c-408a-98ae-c9ced86bd95f)

1. discord 必须开启 2FA 功能，注意是 2FA 双因素验证/验证器，而不是备用识别码。
2. 开启 2FA 时（启用验证器），你要进行扫码获取 2FA 密钥，可以通过支付宝扫码，获取识别内容，例如：otpauth://totp/Discord:liuxxx@foxmail.com?secret=PG6C2D6BPBP5ZUM4E3JK4CYPIY7L&amp;issuer=Discord。其中 secret 就是你的 2FA 密钥，即：PG6C2D6BPBP5ZUM4E3JK4CYPIY7L，请务必记住。
3. 然后打开验证器地址 <http://47.76.110.222:8081/PG6C2D6BPBP5ZUM4E3JK4CYPIY7L> 或者下载 google/微软 身份验证器，保存你的 2FA 密钥，就会自动输出 6 位的验证码，每分钟刷新。
4. 输入6位验证码，确认开启 2FA。