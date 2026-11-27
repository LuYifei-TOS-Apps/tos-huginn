# Huginn for TOS

Install the package matching your NAS architecture on TOS 7 with Docker Engine. Open Huginn from the TOS desktop or visit `http://<NAS IP>:19192` on a trusted network. Sign in as `admin` with the password in `secrets/admin-password` in the TOS application data directory. Set a new password in your account. The invitation code for additional accounts is stored in `secrets/invitation-code`.

Create an agent to receive a webhook, read an RSS feed or deliver a notification. Put the hostname and optional port clients use to reach Huginn in `secrets/domain`, then restart the app to update the hostname in generated links. Use a trusted HTTPS reverse proxy if Huginn is accessed remotely.

Back up `database` and `secrets` together while Huginn is stopped. Keep the secrets private.

[Upstream guide](https://github.com/huginn/huginn/wiki) · [Upstream license](https://github.com/huginn/huginn/blob/v2026.11.19/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。在可信网络从 TOS 桌面打开 Huginn，或访问 `http://<NAS IP>:19192`。使用 `admin` 和应用数据目录中 `secrets/admin-password` 内生成的密码登录，然后在账号设置中修改密码。新增账号所需的邀请码位于 `secrets/invitation-code`。

可创建代理来接收 Webhook、读取 RSS 订阅或发送通知。把客户端访问 Huginn 的主机名及端口写入 `secrets/domain` 并重启，即可更新生成链接中的主机名。远程访问请使用可信的 HTTPS 反向代理。备份前停止应用，并一起备份 `database` 与 `secrets` 目录。

[隐私政策](PRIVACY.md)
