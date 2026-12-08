# Galaxy Christmas Tree · Supabase 分享后端部署清单

本目录提供圣诞树的二维码分享后端。请使用自己管理的 Supabase 项目。未配置时，圣诞树、祝福、本地照片和手势功能仍可使用。

## 隔离资源清单

- 数据表：`public.tree_share_capacity`、`public.tree_share_quota`、`public.tree_shares`、`public.tree_share_sessions`、`public.tree_share_objects`、`public.tree_share_object_refs`、`public.tree_share_cleanup`、`public.tree_share_revoked_targets`
- 事务 RPC：`public.tree_share_transaction(p_action text, p_input jsonb)`
- 私有 Storage 桶：`tree-share-photos`（仅允许 `image/jpeg`，单文件上限 300 KiB）
- Edge Function：`tree-share`

## 上线步骤

1. **安装数据库与私有桶**：在 Supabase SQL Editor 执行 [tree-share.sql](./tree-share.sql)。
2. **审计 Storage 策略**：确认 `storage.objects` 中没有允许 `anon`/`authenticated` 通配读写 `tree-share-photos` 的既有策略。
3. **部署 Edge Function**：部署 `supabase/functions/tree-share/`。
4. **关闭旧网关校验**：在 Supabase 控制台将 `tree-share` 的 **Verify JWT with legacy secret** 设为关闭（项目使用 Publishable Key，函数内部按匿名浏览器凭证和 `tree_shares` 权限校验）。
5. 将根目录的 `.env.example` 复制为 `.env.local`。将 `VITE_SUPABASE_URL` 设为项目 URL，将 `VITE_SUPABASE_PUBLISHABLE_KEY` 设为项目的 Publishable Key。Edge Function 在服务端使用 `SUPABASE_URL` 和 `SUPABASE_SERVICE_ROLE_KEY`。Service Role Key 须保留在服务端。
6. 本地修改配置后重启 `npm run dev`。部署前，在运行 `npm run build` 的环境中设置同样的两个 `VITE_` 变量。用合成小图验证 `begin → upload → finish → read → revoke → clear`，然后清理测试数据。
