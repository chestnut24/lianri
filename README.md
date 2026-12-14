# 练日

适配电脑和手机的 16 周训练日志。打开 [在线版](https://chestnut24.github.io/lianri/) 即可查看计划和动作图解。下载 index.html 也可以离线使用。

- 每周两次全身力量训练，第三次可选游泳或有氧。支持更改日期安排、记录每组重量与次数、按轮完成手臂超级组。
- 点动作旁的图解查看起始姿势、结束姿势和常见错误。训练记录、身体数据和趋势可按日期查看。
- 未登录时仅保存到当前浏览器。更换浏览器或清理网站数据前，请先在设置中导出 JSON 备份。
- 云端同步仅对项目所有者开放。每台设备分别申请一次登录链接，在发起请求的同一浏览器打开邮件。切换设备前请检查「已同步」状态。
- 同时修改不同日期的日志可以自动合并。同一天冲突时先导出本机备份，再选择使用的记录。
- 从离线文件迁移时，先在离线版导出，再登录在线版并导入。导入会替换当前整份日志。

## 自行部署

单文件 HTML，无需构建。复制到自己的站点时请改为自己的 Supabase 项目。项目地址和 publishable key 是公开连接参数。请勿将数据库密码、secret key、service role key 或个人备份放入仓库。

1. 创建独立项目，使用 Auth 管理界面创建并确认自己的邮箱用户，关闭公开注册和匿名登录。在 URL Configuration 设置准确的 HTTPS 站点网址，保留末尾斜杠。
2. 在 SQL Editor 执行以下初始化脚本。先将占位符替换成自己的 Auth 用户 UUID。表中预建一行，普通用户无新增和删除权限。按原始 JSON 文本保存，保留动作顺序。

```sql
begin;
create table public.lianri_log (
  owner_id uuid primary key references auth.users(id),
  version integer not null default 0 check (version >= 0),
  data text check (octet_length(data) <= 1600000 and json_typeof(data::json) = 'object')
);
alter table public.lianri_log enable row level security;
revoke all on public.lianri_log from public, anon, authenticated;
grant select, update(version, data) on public.lianri_log to authenticated;
create policy owner_read on public.lianri_log for select to authenticated using ((select auth.uid()) = owner_id);
create policy owner_write on public.lianri_log for update to authenticated using ((select auth.uid()) = owner_id) with check ((select auth.uid()) = owner_id);
insert into public.lianri_log(owner_id) values ('YOUR_AUTH_USER_UUID');
commit;
```

3. 修改 index.html 中 endpoint、pubKey 和 CSP 的 connect-src。修改内联脚本时需重新计算脚本内容的 SHA-256，并更新 CSP 中的 script-src。可在项目目录运行以下命令获取新值。

```sh
python3 -c "import pathlib,hashlib,base64; s=pathlib.Path('index.html').read_text().split('<script>')[1].split('</script>')[0]; print('sha256-'+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())"
```

4. 发布到自己的 HTTPS 静态站点。应仅在信任的域名上托管应用，避免与不受信任的脚本共用同源存储。
