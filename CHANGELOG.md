# CHANGELOG

所有版本变更记录按时间倒序排列。

***

## [2.8.6] - 2026-12-10

### 问题修复

- IPAM：修复 SQLite 下 DECIMAL(39,0) 走 NUMERIC affinity 导致 IPv6 超大整数写入失真的问题，subnets.startInt/endInt 与 ip_addresses.ipInt128 改为字符串列存储
- IPAM：修复网段树排序在 SQLite 返回 number 时 localeCompare 抛 TypeError，统一改用 BigInt 数值比较
- IPAM：网段列表与 IP 列表改为 LENGTH + 值双键排序，保证字符串列下的数值升/降序正确
- 机房管理：修复房间列表 LEFT JOIN Rack 导致分页 total 虚高的问题，findAndCountAll 增加 distinct

### 功能改进

- 数据库迁移：新增 migrateIpamDecimalToString 迁移，SQLite 重建表将目标列改为 TEXT 并从 cidr/ipAddress 重算回填，幂等可重复执行

### 其他

- 升级版本至 2.8.6

***

## [2.8.5] - 2026-11-24

### 问题修复

- 设备管理：修复点击编辑设备触发 DatePicker 崩溃（e.isValid is not a function），日期字段回显统一转为 dayjs 对象
- 设备管理：自定义日期字段提交时格式化为 YYYY-MM-DD，避免回填后写成 ISO 字符串造成数据格式不一致
- 待上架设备：修复编辑回显时日期字段为字符串导致 DatePicker 渲染报错

### 功能改进

- deviceUtils 新增 normalizeDateFieldValues 工具，按字段配置 fieldType=date 统一转换表单日期值

***

## [2.8.4] - 2026-11-06

### 新增功能

- 前端错误日志上报：新增 frontendLogger 全局捕获（window.onerror / unhandledrejection / ErrorBoundary）并上报后端统一日志，新增 POST /api/frontend-logs 接口
- 事故诊断脚本：新增 scripts/incident-doctor.js（只读诊断工具，产出事故卡），新增 doctor 命令

### 功能改进

- 权限种子初始化：后端启动时幂等 upsert 补齐权限种子，角色管理页新增加载/错误/空态处理
- 后端错误处理：新增 /api 404 JSON 兜底与统一错误中间件 errorHandlerMiddleware，替代 Express 默认 HTML

### 其他

- 升级版本至 2.8.4

---

## [2.8.3] - 2026-10-13

### 新增功能

- IPAM IP 地址与设备关联：IpAddress 新增 ipType（management/business/public/storage/other 固定枚举）、customTag（自定义标签）、isPrimaryForDevice（设备主 IP）、statusAutoDriven（状态自动驱动追踪）四个字段
- IPAM 网段用途标记：Subnet 新增 purpose 字段，标记网段默认用途，网段内 IP 绑定时自动推荐 ipType
- IPAM 绑定/解绑 API：PATCH /ips/:id/bind、PATCH /ips/:id/unbind、POST /ips/batch-bind，支持事务、主 IP 互斥、状态自动驱动（free→used、used→free）
- IPAM 全局 IP 查询：GET /ips 支持 deviceId / ipType / status / keyword 筛选，用于设备侧反向查询
- 设备删除级联清理：删除设备时自动解绑所有已绑 IP，自动驱动的 used 状态回退 free

### 功能改进

- Device.ipAddress 旧字段自动迁移：5266 条旧数据导入 IpAddress 表（ipType=management, status=used, subnetId=NULL），旧字段保留但废弃
- PUT /ips/:id 增强：支持修改 ipType/customTag/isPrimaryForDevice，绑定中的 IP 禁止改为 gateway/excluded，status 手动变更自动标记 statusAutoDriven=false
- IpamManagement 前端表格新增 IP 类型彩色标签列、已绑设备列（主 IP 带 ★ 标记）

### 其他

- 数据库迁移脚本迁移到 migrate-all.js 集合，幂等可重跑

---

## [2.8.2] - 2026-10-13

### 新增功能

- 自动化测试 新增 Playwright E2E 测试框架：root 引入 @playwright/test 依赖与 test:e2e* 脚本，新增 playwright.config.js（api/ui/perm/biz/e2e 五个项目，自动拉起前后端、串行规避 SQLite 写锁）与 e2e/ specs/fixtures/global-setup

- 错误处理 后端新增 friendlyDbErrorMessage 工具：唯一约束冲突（序列号/设备编号重复等）转为友好中文提示

### 功能改进

- 在线更新 update.js 依赖检测重构：逐个核对 package.json 直接依赖（含 devDependencies）是否已安装，并比对依赖清单与安装记录时间，精确发现"整体装了但缺个别新包"；移除对 git diff HEAD~1 的脆性依赖

### 问题修复

- 设备管理 创建设备 deviceId 自动分配并发撞号重试：MAX+1 生成策略并发下撞号时重新生成再试（最多 8 轮 + 随机退避），仅限自动分配场景，用户自定义 ID 不覆盖
- 设备管理 新增 U 位越界校验：设备占用的 U 位范围不得超过机柜物理高度上限（如 42U 机柜不允许 U50）
- 设备管理 修复 try 块内 const 作用域隔离导致 catch 块日志记录访问不到变量的问题（import/batch-status/batch-move/batch-warranty/to-idle/batch-delete/单条删除等）
- 设备管理 机柜功耗累加改为 Number 数值安全计算，避免字符串拼接
- 空闲设备 上新/编辑/恢复上架增加 U 位冲突校验，空闲设备不允许与在位设备占用同一 U 位段
- 空闲设备 转入空闲与批量转入空闲时从原机柜扣减功耗，与 to-idle 语义一致（空闲设备不计机柜功耗）
- 空闲设备 删除空闲设备时级联清理端口/网卡/工单/盘点记录，避免外键约束导致删除失败
- 接线管理 批量创建线缆补齐四向冲突检查（含反向），防止通过反向端口分配绕过占用校验
- 接线管理 编辑线缆时校验新端口未被其它接线占用（排除自身），冲突返回 409
- 盘点任务 限制生成 recordId 去重：时间戳毫秒 + 4 位随机存在生日碰撞，改用集合去重避免批量生成时 ER_DUP_ENTRY
- 端口日志 logger.js 修复 shouldLog 优先级误判：error 优先级为 0，被 `||` 错误吞掉导致 error 级日志永远被拦截，改用 `??` 空值合并
- 端口日志 cables.js 修复日志模板字符串误用单引号导致 ${var} 不生效的问题

### 其他

- 项目规则 .gitignore 新增 Playwright 测试产物目录（e2e/report、e2e/test-results、playwright-report）
- 文档 新增「服务器端口自动化配置可行性分析报告」「测试用例」文档

---

## [2.8.1] - 2026-10-10

### 问题修复

- 端口采集 修复 `/api/port-discovery/apply` 参数校验处事务提前 rollback 报错：将 `sequelize.transaction()` 移到 try 内部参数校验之后，锁冲突异常可被正常捕获，校验不通过时不再需要（也无法）回滚未创建的事务
- 端口采集 自动采集落库不再覆盖端口使用状态：`apply` 新增/变更端口时跳过 `status` 字段，采集结果仅作参考，端口使用状态由用户手动管理，避免采集覆盖真实占用状态
- 接线管理 修复删除设备/批量删除设备时未释放对端端口 occupied 状态：删除接线/设备前先查询关联接线并释放对端端口为 free，杜绝删除后端口残留占用态无法重新接线
- 接线管理 空闲设备存在关联接线时拒绝删除，返回明确的接线数量与端口提示，避免删除后产生孤立接线
- 数据库连接 SQLite 增加 `PRAGMA busy_timeout = 30000`，并发写入锁冲突时等待而非立即失败，缓解多线程写库报错

### 功能改进

- 接线管理 重构为双向分组展示：同一根接线同时按源设备与目标设备分组显示（设备作为目标端时也能在列表中看到），端口连接状态/对端设备/线缆类型按双向端口匹配；一次性拉取全部接线并支持任意设备的双向筛选

---

## \[2.8.0] - 2026-09-21

### 新增功能

- 端口自动采集 新增交换机端口自动化采集功能，支持 SSH/SNMP/Telnet 多协议接入，内置华为/H3C/Cisco/锐捷厂商驱动与解析器；新增 POST /api/port-discovery/discover（采集并返回差异预览）与 /api/port-discovery/apply（差异批量落库，事务原子 + 幂等合并）
- 端口自动采集 新增设备采集凭据管理，新增 device_credentials 表与 GET/POST/PUT/DELETE /api/device-credentials 接口，密码/community/Token 经 crypto.js 加密存储、API 输出掩码；支持厂商自动识别与连通性测试；依赖新增 net-snmp
- 端口自动采集 前端新增 PortDiscoveryModal 采集弹窗、DevicePortCard 端口卡片与 DeviceCredentialSection 凭据管理区块；PortManagement 页面支持采集预览、差异合并与凭据维护
- 设备/耗材 新增图片上传功能，支持多图上传、预览与删除；新增通用图片附件接口 POST /api/images（上传）与 DELETE /api/images（删除），按 entity 分发到设备/耗材，权限分别校验 device:create/device:edit 与 consumable:create/consumable:edit

- 通用 后端新增 imageAttachment 工具模块（MIME/大小校验、安全文件名、目录穿越防护、旧图清理），前端新增共享 ImageUploader 组件（瓦片式预览、悬停浮起与图片微缩放、悬停显示删除、预览遮罩带图标）与 ImageManagerModal 弹窗（渐变头部 + 图标芯片 + 张数徽标 + 即时保存提示），列表内可直接管理图片；图片以 JSON 数组存于实体 images 列并落盘 uploads/{entity}/，纳入备份「包含文件」范围

### 功能改进

- 设备/耗材 列表「操作」列新增「图片」按钮（有图时高亮并在 Tooltip 显示张数），点击弹出图片管理弹窗，可直接查看/上传/删除该条记录的图片，上传与删除即时保存；设备详情弹窗新增图片画廊

- 端口自动采集 采集前自动校验设备实际厂商（version 命令），配置不符时自动纠正；解析结果为空时安全保护，避免误判已有端口全部失效

### 问题修复

- 数据库同步 修复已有库不会自动补列的问题：Device/Consumable 此前仅由 `sequelize.sync({ alter:false })` 建表，已存在的表不会新增字段，导致模型新增列（如 `images`）在 MySQL 上缺失，设备列表查询报 `Unknown column` 而接口 500。现将 Device/Consumable 纳入 safeSync 自动补列，并新增 `backend/scripts/add-images-column.js` 幂等迁移脚本

- 数据库同步 safeSync 在新增 MySQL 不支持 DEFAULT 的列（JSON/TEXT/BLOB/GEOMETRY）后按模型默认值回填历史行，避免旧数据为 NULL；列默认值规则抽为 `backend/utils/schemaUtils.js` 纯函数并补单测

- 数据库迁移 将 images 列迁移并入 `backend/scripts/migrate-all.js`（新增「设备/耗材图片字段」迁移项），升级到已有库时执行 `node scripts/migrate-all.js` 即可幂等补齐 devices/consumables 的 images 列并回填历史行，无需再单独运行 add-images-column.js

- 设备/耗材图片 修复「一次选择多张上传，只剩最后一张」的问题：上传/删除接口的「读 → 改 → 写」未加互斥，多文件并发时各请求读到同一份旧数组、各自写回互相覆盖（且未写入的图片文件成为孤儿文件）。新增实体级串行队列 `backend/utils/entityMutationQueue.js`，同一实体的图片操作用 `images:{entity}:{id}` 作为互斥键串行执行；落库失败时回滚刚写入的磁盘文件；前端 ImageUploader 同步串行化上传并合并提示（固定 message key），避免响应乱序回写与提示刷屏，并在并发选择时按「已存在 + 在途」正确判断数量上限

### 其他

- 数据库迁移 将线缆字段、设备凭据表、Telnet 协议扩展、重复索引清理、warehouseId 外键清理等历史迁移统一并入 `backend/scripts/migrate-all.js`，并归档清理 backend/scripts 下多个一次性历史脚本至 `backend/scripts/archive/`
- 安装脚本 新增 Linux 下 PM2 开机自启自动配置（root/普通用户分支，失败时提示手动命令）
- 数据库连接 MySQL 连接统一使用 utf8mb4 字符集与排序规则

---

## \[2.7.1] - 2026-09-14

### 新增功能

- 工单系统 新增快速报修「智能解析」入口，粘贴 SN/故障现象/紧急程度等自由文本自动解析并预填工单，支持按 SN 反查设备、多候选匹配与手动兜底

- 工单系统 新增 QuickReportModal 组件与 quickReportParser 离线规则解析工具（SN 抽取、故障分类、优先级识别）

---

## \[2.7.0] - 2026-09-01

### 新增功能

- 盘点任务 新增分配盘点员功能，支持为盘点任务分配/重新分配/取消盘点员，并新增 GET /api/inventory/my-tasks 接口查询当前用户被分配的任务

- 安装部署 新增 `--regen-nginx` 一键重新生成并同步 Nginx 配置命令，后端端口以 backend/.env 为准，避免修改端口后 Nginx 反向代理 502

### 功能改进

- 安装部署 Nginx 配置同步逻辑重构，提取 syncNginxConfig，宝塔 Nginx 目录识别改为检测实际 nginx 二进制/配置文件

### 问题修复

- 找回密码 修复 POST /api/auth/forgot-password/send-code 对通过 email 字段提交的无效邮箱格式未返回 400 的问题

- 安装部署 修复宝塔面板 Nginx 虚拟主机目录识别，根目录检测由面板标志改为实际文件判断

***

## \[2.6.0] - 2026-08-18

### 新增功能

- 设备二维码 新增设备二维码信息牌功能（单设备/批量生成），支持字段勾选、PNG 下载、A4 打印、复制链接

- 设备二维码 新增免鉴权公开设备信息页 GET /p/devices/:deviceId，字段白名单控制敏感信息展示

- 设备二维码 新增 deviceQr 工具模块（URL 拼接、字段解析、展示行生成）

- 设备二维码 新增 DeviceInfoCard / DeviceQrModal / DeviceQrBatchModal 组件

- 前端依赖 新增 qrcode 库用于二维码生成

### 功能改进

- DeviceFormModal 优化弹窗头部图标胶囊样式与按钮交互动画

***

## \[2.5.1] - 2026-08-18

### 新增功能

- 项目 新增双授权模式（GPL-3.0 开源 + 商业授权），新增 LICENSE-COMMERCIAL.md 商业授权协议

- 项目 LICENSE 由 MIT 切换为 GPL-3.0-or-later，README 更新双授权说明

### 功能改进

- 导航 侧边栏菜单重构，将端口/接线管理拆分为独立「线路管理」分组，优化 Logo 与菜单样式

- 用户管理 弹窗分组标题与配色统一，联系方式改为左右两列布局

- 设备字段管理 引入 designTokens 主题变量统一视觉规范，新增统计卡片与表格样式重构

### 问题修复

- 空闲设备 修复上架时未填 U 位导致原 U 位信息被覆盖丢失的问题，新增 U 位必填校验

- 空闲设备 上架弹窗回填原 U 位作为默认值，机柜/U位表单项新增必填校验

***

## \[2.5.0] - 2026-07-21

### 新增功能

#### 远端备份增强

- 远端备份 新增多目标远端备份管理（FTP/SFTP/WebDAV 协议目标配置）

- 远端备份 新增备份文件一键上传至远端目标功能

- 远端备份 新增远端目标连接测试接口

- 远端备份 新增 getRemoteTargets / getRemoteSettings / updateRemoteSettings / uploadToRemote / testRemoteTarget API

- BackupManagement 备份管理页面新增远端备份管理 UI（+847 行）

- AutoBackupSettings 自动备份设置页面扩展远端备份配置（+179 行）

### 问题修复

- remoteBackup 修复 SFTP 上传未拼接 rootPath，导致文件上传到错误目录的问题

- remoteBackup 修复 Windows 平台 path.dirname 将正斜杠当反斜杠处理的问题，改用 path.posix

- remoteBackup 优化 WebDAV 目录创建逻辑，避免 dirname='.' 或 '/' 触发多余调用

- RemoteBackupSettings 修复分步表单跨步骤字段丢失问题（getFieldsValue(true) 替代 validateFields）

### 功能改进

- backend package.json 新增 nodemonConfig 热重载配置（忽略 config/logs/uploads/temp/tests）

***

## \[2.4.2] - 2026-07-21

### 问题修复

- CableManagement 修复缺失的 FilterOutlined 图标导入

***

## \[2.4.1] - 2026-07-21

### 问题修复

- 前端组件 新增多个组件 catch 分支的 message.error 提示（ServerBackplanePanel/BatchStatusModal/BatchWarrantyModal/DeviceFormModal/TopologyModal/AutoBackupSettings）

- 内存泄漏 修复 CategoryManagement/ConsumableLogs/IdleDeviceManagement/InventoryManagement/TicketManagement 组件卸载后更新 state 的问题（新增 cancelledRef 模式）

- 代码清理 移除 CableManagement/PortManagement/BackupManagement/IdleDeviceManagement 中的多余 console.log 调试输出

- 代码清理 移除 CableManagement/PortManagement/TicketManagement 未使用的 import 引用

- ConsumableManagement 修复 Tag 组件 key 从 index 改为 sn，消除 React key 警告

- PortManagement 修复 clearInterval 在 importProgressInterval 上的变量作用域问题

***

## \[2.4.0] - 2026-07-21

### 新增功能

#### 权限管理体系

- 权限校验 新增 requirePermission 中间件，支持细粒度按钮级权限控制

- 权限初始化 新增 init-permissions.js 种子脚本，预设三层权限结构（模块→菜单→按钮）

- 角色管理 新增 RoleManagement 角色管理页面（前端页面 + 后端路由）

- 权限路由 新增 permissions.js 路由，所有 backend 路由批量接入权限中间件

- 权限模型 扩展 Permission 模型字段定义

#### 网络拓扑重构

- 拓扑图 新增 CustomEdge 自定义边组件，支持线缆类型（以太网/光纤/铜缆）与状态着色

- 拓扑图 新增 GlassNodeShell / NodeShell / DeviceIcon 节点壳组件，提升设备节点视觉表现

- 拓扑布局 新增 TopologyLayout 模型与 API，支持拓扑节点位置持久化

- 拓扑侧边栏 TopologySidebar 全面重构，布局与交互优化

- 拓扑模态框 TopologyModal 交互优化

- TopologyControls 布局优化

### 功能改进

- 用户管理 UserManagement 页面增强，集成角色分配与搜索筛选

- 登录页 Login 页面 UI 优化

- 3D 组件 DeviceModel / RackModel / Scene 渲染优化

- 前端路由 App.jsx 重构，优化页面组织结构

- backend package.json 新增 init-database / init-permissions 脚本

- hooks/useAuth 认证 hooks 优化

- 前后端多个路由模块通用代码优化（26+ 个路由文件）

### 问题修复

- 拓扑路由 修复布局计算与查询逻辑

- 端口管理 PortManagement 页面优化

- 线缆管理 CableManagement 页面优化

- 各路由统一接入鉴权中间件，修复未受保护的路由

***

## \[2.3.5] - 2026-07-21

### 功能改进

- 耗材统计 页面 UI 全面重构：卡片数据驱动渲染、出入库对比改进度条+净流量徽章、类别分布改 SVG 环形图、新增快速筛选按钮

- CI 升级 GitHub Actions 依赖版本（actions/checkout\@v5、docker/login-action\@v4、setup-buildx-action\@v4、build-push-action\@v6）

- 项目规则 新增 git-push-workflow\.md 仓库提交推送标准工作流

- 项目规则 更新 git-push-workflow\.md 版本发布流程说明

### 问题修复

- systemSettings 修复 projectPath 路径错误（update.js 所在位置指向）

- DeviceDetailDrawer 修复端口列表按名称数字段自然排序（支持 1/0/10 正确排序）

***

## \[2.3.4] - 2026-07-21

### 新增功能

- 系统监控 新增基于 os.cpus().times 差值的 CPU 使用率采样器，跨平台准确获取（替代 os.loadavg）

- 工单统计 新增工单趋势折线图组件（纯 SVG，无第三方依赖），支持悬浮查看每日设备详情

- 工单统计 新增工单统计时间范围筛选预设（全部/7天/30天/90天/1年）

- 工单管理 新增 cancelled（已取消）工单状态支持

### 功能改进

- 盘点模块 后端 inventory.js 重构优化（+445/-209行）

- 盘点任务执行 前端 InventoryTaskExecution 页面优化

### 问题修复

- 系统信息 修复 os.hostname() 引用 osUtils 冗余导入的问题

- TicketStatistics 修复日期范围选择器支持清空（显示全部数据）

***

## \[2.3.3] - 2026-07-21

### 功能改进

- 在线更新 后端新增 isDocker 检测，区分 Docker/非Docker 环境的更新提示

- 在线更新 前端 UI 优化：加载态改为骨架屏脉搏动画，圆形图标增加背景容器，版本标签样式精简

- 在线更新 更新命令区域区分 Docker 环境提示（需拉取最新镜像重建容器）

***

## \[2.3.2] - 2026-07-21

### 新增功能

- 在线更新 新增系统版本在线检查功能，调用 GitHub API 获取最新 tag 并与当前版本比较

- SystemSettings 系统设置页面新增「在线更新」卡片，支持一键检查新版本

- API 新增 GET /api/system-settings/system/check-update 接口（5 分钟缓存）

***

## \[2.3.1] - 2026-07-21

### 问题修复

- 备份恢复 修复 JSON 字段反序列化仅处理 Device.customFields，其他表 JSON 字段丢失的问题

- 备份恢复 修复增量恢复中 JSON 字段未做反序列化的问题

- 备份日志 修复日志模板字符串 ${var} 在单引号中不生效的问题

- DeviceFieldManagement 修复 OptionsEditor 组件 value 传入 undefined 导致 .map() 报错

### 功能改进

- 备份模块 新增 Warehouse（仓库）、OperationLog（操作日志）的备份配置

- 备份列表 过滤规则新增 incremental\_ 文件前缀支持

***

## \[2.3.0] - 2026-07-21

### 新增功能

- 邮箱验证 新增邮箱验证码登录与找回密码功能，支持 6 位验证码 5 分钟有效期

- SMTP 邮件服务 新增邮件服务配置管理，支持发送测试邮件与验证码邮件

- EmailVerifyBanner 组件 新增邮箱验证状态横幅，提醒未验证用户

- 找回密码页面 新增基于邮箱验证码的密码重置流程

- 邮件模板 新增测试邮件与验证码邮件的 EJS 模板

### 功能改进

- SystemSettings 邮件服务页面 基于 ui-ux-pro-max 优化交互体验

- AccountSettings 账户设置页面增强，支持邮箱绑定与验证

- Login 登录页面新增「忘记密码」入口

- auth 路由 简化密码重置与找回密码接口逻辑

- crypto 工具 新增 SMTP 密码加密存储功能

### 问题修复

- authStore 修复 /profile 返回的 roles 未合并到 user 对象导致前端权限判断失败

- SystemSettings 修复邮件服务页面表单控件大小不一致问题

- SystemSettings 修复发送测试邮件错误提示逻辑

***

## \[2.2.4] - 2026-07-17

### 新增功能

#### 操作日志审计增强

- 增强操作日志审计功能，提升日志记录与查询能力

#### 3D 可视化重构

- 重构设备前面板布局与硬盘细节，提升 3D 机柜中设备的视觉辨识度

### 修复

- 修复端口管理中交换机子页签误显示防火墙/路由器/存储设备的问题

- 修复仪表盘 5 个 P0 级功能正确性问题

### 优化

- 版本号升级至 2.2.4

***

## \[2.2.3] - 2026-07-17

### 新增功能

#### 端口管理支持自定义设备类型

- 放开准入过滤，允许自定义设备类型进入端口管理

- 网络设备引导下新增「其他」Tab，展示自定义类型设备

- 子类型过滤支持「其他」Tab 及无引导大类包含自定义类型

- 自定义类型设备走无需网卡分支，并展示原始类型名

- 自定义类型设备图标改用 `DeploymentUnitOutlined` 与交换机区分

- 引导弹窗文案补充自定义网络设备类型说明

- 新增端口管理支持自定义设备类型的设计文档与实现计划

#### 端口管理图标优化

- 设备类型图标优化：交换机=`PartitionOutlined`，路由器=`GatewayOutlined`

- 设备图标背景色按类型全套区分，提升辨识度

### 优化

#### 3D 可视化

- 优化 3D 机柜设备辨识度，修复侧面闪烁问题

- 优化 3D 机柜可视化页面布局与交互

#### 代码质量

- 禁用 eslint `react-hooks/preserve-manual-memoization` 规则

- 状态字段过滤 `idle` 选项

***

## \[2.2.2] - 2026-07-16

### 优化

#### 分页配置

- 更新设备管理分页配置

- 调整 `DeviceFormModal` 与 `DeviceManagement` 分页参数

### 修复

- 修复 `backend/routes/devices.js` 设备列表查询逻辑

***

## \[2.2.1] - 2026-07-11

### 新增功能

#### 批量维保更新

- 新增 `BatchWarrantyModal` 组件，支持设备批量维保信息更新

- 新增设备批量维保 API（`backend/routes/devices.js`）

- 新增设备维保字段校验规则（`deviceSchema.js`）

#### 端口选项配置

- 新增 `backend/config/portOptions.js` 端口选项配置模块

- 新增 `backend/routes/portOptions.js` 端口选项管理 API

- 路由配置（`config/routes.js`）注册端口选项路由

### 优化

#### 3D 可视化重构

- 重构 3D 场景核心组件（`Scene`、`RackModel`、`DeviceModel`、`LODManager`）

- 移除旧的 3D 材质模块（`materials/constants`、`devicePanel`、`rackFrame`、`utils`）

- 优化 `CascadingRackPanel` 级联面板逻辑

#### 端口与网卡组件重构

- 重构 `PortCreateModal` 端口创建弹窗

- 重构 `NetworkCardPanel`、`NetworkCardCreateModal` 网卡组件

- 优化 `PortManagementPanel`、`PortPanel` 端口面板

- 优化 `DeviceDetailDrawer` 设备详情抽屉

#### 数据模型

- 调整 `Cable`、`DevicePort` 模型字段定义

***

## \[2.2.0] - 2026-07-03

### 新增功能

#### 端口管理模块重构

- 重构 `backend/routes/devicePorts.js` 设备端口路由（+121 行）

- 重构 `frontend/src/pages/PortManagement.jsx` 端口管理页面（+473 行）

- 优化 `CableWizardModal` 线缆向导、`PortAddGuideModal` 端口引导弹窗

- 优化 `CableManagement` 线缆管理页面

#### 数据库索引修复

- 新增 `backend/scripts/fixCompoundIndexes.js` 复合索引修复脚本

- 新增 `backend/scripts/fixDuplicateIndexes.js` 重复索引修复脚本

### 优化

#### 系统功能

- 优化 `backend/server.js` 启动流程

- 优化 `backend/utils/backup.js` 备份工具

- 调整多个数据模型字段定义（`DeviceBusiness`、`DevicePort`、`NetworkCard`、`Permission`、`Role`）

#### 文档

- Docker 部署引导至文档站链接

- 更新 README，添加文档教程链接，精简功能特性与手动安装章节

***

## \[2.1.2] - 2026-07-02

### 新增功能

#### 端口管理

- 新增设备分组端口列表 API 与前端实现

### 修复

- 修复注册页面用户名重复渲染问题

- 注册页面邮箱、手机号改为选填

- 修复 `systemSettings` 中 `package.json` 路径错误（`../../` → `../`）

### 优化

#### Docker 部署

- 重构镜像仓库配置，支持多镜像源拉取

- 改用覆盖文件方式重写 `docker-compose.prod.yml`

- 优化 Docker 部署教程的目录创建流程

- 完善 README 和新增 Docker 部署文档

***

## \[2.1.1] - 2026-06-16

### 优化

#### Docker 部署

- 完善 Docker 部署目录结构与教程

- 更新镜像默认 tag 为 `latest` 并新增部署文档

- 调整默认镜像版本从 `latest` 改为 `v2.1.0`

***

## \[2.1.0] - 2026-06-12

### 新增功能

#### 设备字段必填规则与可见性同步

- 新增动态 Joi Schema 生成器（`dynamicDeviceSchema.js`），设备创建/编辑时从 `DeviceField` 表动态读取字段配置

- 前端设备表单（`DeviceFormModal`）完全适配字段管理配置，取消 `rackId/position/height` 的硬编码排除

- 新增字段管理页面防护，强制锁定系统核心字段（`name`/`serialNumber`/`position`/`height`）的必填和可见性开关

- 同步前端默认常量与后端 `initDeviceFields.js` 一致（`deviceId` required 改为 `false`，`powerConsumption` required 改为 `true`）

### 修复

- 修复字段管理页面修改配置后，设备添加/编辑页面配置不生效的问题

- 修复 `powerConsumption` 前后端默认值不一致的问题

***

## \[2.0.0] - 2026-05-06

### 新增功能

#### 备份管理模块

- 新增数据库备份与恢复功能，支持手动创建备份

- 新增自动备份调度，支持 Cron 表达式配置定时备份

- 新增远端备份，支持 FTP/SFTP/WebDAV/SMB 多协议上传

- 新增备份文件上传/下载/删除/验证管理

- 新增备份恢复进度实时推送（SSE）

- 新增备份日志管理，支持日志查询/详情/清理

- 新增 BackupLog 数据模型

#### 操作日志审计模块

- 新增操作日志查询，支持按模块/操作类型/时间范围筛选

- 新增操作日志统计，提供模块和操作类型维度分析

- 新增 OperationLog 数据模型

- 新增操作日志页面，支持日志详情查看

#### 空闲设备管理模块

- 新增空闲设备列表查询与管理

- 新增设备转入空闲状态功能

- 新增空闲设备激活（重新上架）功能

- 新增 IdleDeviceManagement 前端页面

#### 仓库管理模块

- 新增仓库增删改查功能

- 新增 Warehouse 数据模型

- 支持仓库与耗材关联管理

#### 网络拓扑可视化模块

- 新增网络拓扑图可视化展示（基于 ReactFlow）

- 新增交换机拓扑查询，展示设备间连接关系

- 新增设备拓扑查询，展示单设备网络连接

- 新增拓扑控制面板（缩放/布局/筛选）

- 新增拓扑侧边栏（设备详情/连接信息）

- 新增自定义拓扑节点组件（服务器/交换机/路由器/防火墙/存储/通用）

- 新增拓扑数据与布局自定义 Hooks

#### 机房平面图模块

- 新增机房平面图可视化展示（Canvas 渲染）

- 新增机柜位置拖拽编辑功能

- 新增热力图模式，按机柜使用率着色

- 新增小地图导航，快速定位机柜

- 新增平面图工具栏（缩放/搜索/视图切换/机房选择）

- 新增机柜详情面板，展示机柜容量与设备信息

- 新增布局编辑器与位置验证器

- 新增机房布局 API（获取/更新/初始化/批量更新机柜位置）

#### 危险操作日志模块

- 新增危险操作记录功能

- 新增危险操作日志查询与清理

- 新增危险操作确认弹窗组件

#### 维护模式

- 新增维护模式状态查询与解除功能

- 新增维护模式横幅组件

#### Swagger API 文档

- 集成 swagger-jsdoc + swagger-ui-express

- 新增交互式 API 文档，访问路径 `/api-docs`

- 支持在线调试 API 接口

#### 设备管理增强

- 新增设备导入预览功能，导入前可预览数据

- 新增设备 ID 自动生成规则配置

- 新增设备搜索支持自定义字段

- 新增设备导入模板字段与字段配置同步

- 新增设备导入必填验证与机房机柜区分

- 新增设备批量导入性能优化

- 新增设备转入空闲状态 API（`PUT /api/devices/:deviceId/to-idle`）

- 新增设备 U 位可用性检查 API

#### 耗材管理增强

- 新增耗材批量导入功能（支持 Excel/CSV）

- 新增耗材导入模板下载

- 新增耗材导入任务状态查询

- 新增耗材 SN 序列号追踪功能

- 新增耗材操作日志归档功能

- 新增耗材日志修改与修改历史查询

- 新增耗材日志导出与导入

- 新增耗材出入库记录导出

- 新增耗材库存调整功能（增加/减少/设置）

- 新增耗材乐观锁并发安全控制

- 新增耗材与操作日志解耦

- 新增 ConsumableLogArchive 数据模型

- 新增耗材扫码添加功能

#### 工单管理增强

- 新增工单导出功能

- 新增工单统计页面

- 新增工单评价功能

- 新增工单操作记录（操作步骤/配件/耗时/结果）

- 新增工单分类统计 API

#### 端口与网卡管理增强

- 新增网卡批量导入功能

- 新增端口批量导出功能

- 新增端口添加引导弹窗

- 新增端口命名模板功能

- 新增端口批量导入重新设计

- 新增服务器背板面板组件

- 新增服务器网卡组件

#### 线缆管理增强

- 新增线缆向导弹窗（CableWizardModal）

- 新增设备选择弹窗性能优化

- 新新增设备选择弹窗筛选优化

#### 系统配置增强

- 新增系统设置导出/导入功能

- 新增系统 Logo 上传功能

- 新增系统信息公开查询 API

- 新增背景图片上传功能

- 新增字段管理选项可视化编辑功能

#### 业务关联

- 新增 Business 数据模型

- 新增 DeviceBusiness 数据模型

- 支持设备与业务关联管理

#### 待确认设备管理

- 新增 PendingDevice 数据模型

- 新增待确认设备管理页面

- 支持盘点暂存设备管理

### 优化

#### 3D 可视化性能优化

- 优化 Canvas DPR 配置，提升渲染清晰度

- 优化背板渲染控制，减少不必要的渲染

- 重构状态管理，分离 3D 场景状态

- 优化回调函数引用稳定性

- 优化几何体和材质复用

- 优化 LODManager 距离计算性能

- 优化 DeviceModel useFrame 状态更新

- 优化悬停状态避免频繁更新

- 优化 3D 机柜相机控制，支持完整查看

- 固定旋转中心为机柜中轴线

- 为机柜添加 U 位标识

- 优化 3D 设备视觉区分

- 新增 3D 机柜头部重新设计

- 新增纹理缓存机制（TextureCache）

#### 前端性能优化

- 优化前端组件渲染性能

- 新增虚拟列表支持（react-window）

- 新增 html2canvas 截图支持

- 优化设备详情抽屉展示

#### 安全优化

- 修复注册权限漏洞

- 修复 JWT Secret 安全问题

- 新增全局认证中间件

- 新增路由自动注册机制

- 新增路由排序 Bug 修复

#### 数据库优化

- 新增外键约束修复脚本

- 新增线缆字段迁移脚本

- 新增日志迁移脚本

- 优化迁移脚本幂等执行

### 修复

- 修复设备字段初始化覆盖自定义配置问题

- 修复设备导入必填验证问题

- 修复设备导入机房机柜区分问题

- 修复设备详情功率字段显示问题

- 修复 3D 设备详情自定义字段 displayName 显示问题

- 修复机柜已用 U 统计不准确问题

- 修复空闲设备状态不同步问题

- 修复空闲设备状态不更新问题

- 修复耗材乐观锁并发安全问题

- 修复数据恢复外键约束错误

- 修复 ID 生成器错误处理

- 修复路由排序 Bug

### 数据库模型

| 模型                   | 说明     | 状态 |
| -------------------- | ------ | -- |
| BackupLog            | 备份日志   | 新增 |
| Business             | 业务     | 新增 |
| ConsumableLogArchive | 耗材日志归档 | 新增 |
| DeviceBusiness       | 设备业务关联 | 新增 |
| OperationLog         | 操作日志   | 新增 |
| PendingDevice        | 待确认设备  | 新增 |
| Warehouse            | 仓库     | 新增 |

### API 接口概览

| 模块   | 接口数 | 主要功能                       |
| ---- | --- | -------------------------- |
| 备份管理 | 28  | 备份创建/恢复/上传/下载/自动备份/远端备份/日志 |
| 统计分析 | 1   | 仪表盘统计数据                    |
| 操作日志 | 5   | 日志查询/模块/类型/统计/详情           |
| 空闲设备 | 4   | 空闲设备管理                     |
| 仓库管理 | 5   | 仓库增删改查                     |
| 危险操作 | 3   | 危险操作日志                     |
| 拓扑管理 | 2   | 网络拓扑查询                     |
| 维护模式 | 2   | 维护模式管理                     |
| 背景设置 | 3   | 背景配置/上传                    |

### 技术栈更新

| 依赖                 | 旧版本     | 新版本     | 说明             |
| ------------------ | ------- | ------- | -------------- |
| Three.js           | 0.160.0 | 0.183.2 | 3D 渲染引擎升级      |
| basic-ftp          | -       | 5.0.3   | 新增 FTP 协议支持    |
| ssh2-sftp-client   | -       | 9.1.0   | 新增 SFTP 协议支持   |
| webdav             | -       | 5.3.1   | 新增 WebDAV 协议支持 |
| smb2               | -       | 0.2.2   | 新增 SMB 协议支持    |
| node-cron          | -       | 4.2.1   | 新增定时任务调度       |
| swagger-jsdoc      | -       | 新增      | API 文档生成       |
| swagger-ui-express | -       | 新增      | API 文档展示       |
| framer-motion      | -       | 12.34.0 | 新增动画库          |
| reactflow          | -       | 新增      | 新增拓扑图组件        |
| dagre              | -       | 新增      | 新增图布局算法        |
| styled-components  | -       | 6.3.9   | 新增 CSS-in-JS   |
| swr                | -       | 2.4.0   | 新增数据请求缓存       |
| html2canvas        | -       | 新增      | 新增截图功能         |
| react-window       | -       | 新增      | 新增虚拟列表         |

### 升级注意事项

- 本版本为重大更新，新增多个功能模块，建议在升级前完整备份数据库

- 新增了备份管理、操作日志、空闲设备、仓库、拓扑等数据表，首次启动时会自动创建

- 如使用 MySQL 数据库，务必运行 `node scripts/migrate-all.js` 进行数据迁移

- 3D 渲染引擎已升级到 Three.js 0.183.2，请确认浏览器兼容性

- 新增了 Swagger API 文档，可通过 `/api-docs` 访问

- JWT Secret 安全性已增强，建议更新生产环境的 JWT\_SECRET 配置

***

## \[1.2.0] - 2026-02-05

### 新增功能

#### 端口与线缆管理

- 新增设备端口管理模块，支持端口类型（网口、光口）、速率、状态配置

- 新增网卡（NetworkCard）管理功能，支持网卡与端口绑定

- 新增线缆（Cable）管理模块，支持机柜间线缆连接追踪

- 端口面板可视化展示，直观管理设备端口

#### 系统功能增强

- 新增系统设置管理，支持站点名称、Logo等配置

- 新增背景配置管理，支持自定义系统背景图

- 完善用户权限管理，支持角色权限分配

### 优化

#### 3D可视化性能优化

- 优化 Scene.jsx 渲染配置，降低设备像素比至 \[1, 1.2]

- 减小阴影贴图尺寸至 \[1024, 1024]

- 移除 ContactShadows 组件以减少阴影计算

- 简化光源配置，移除冗余 pointLight

- 优化环境光分辨率配置

#### 设备模型优化

- 实现性能模式（PERFORMANCE\_MODE）以简化设备细节

- 添加设备滑轨动画控制开关

- 设备弹出动画默认关闭，可通过界面开关启用

- 优化设备状态指示灯渲染性能

#### LOD（多级细节）系统

- 实现 LOD 管理器，根据相机距离自动切换设备细节级别

- 高细节模式：完整设备模型，包含所有端口和细节

- 中等细节模式：简化设备模型，使用 InstancedMesh 渲染端口

- 低细节模式：极简设备模型，仅保留基本轮廓和状态灯

### 修复

- 修复 AnimationManager 导入错误，移除对不存在文件的引用

- 修复设备在缩放时位置偏移的问题

- 修复 LOD 模型中状态灯位置计算错误

- 修复 LODManager 中的几何体参数错误

### 升级注意事项

- 本版本对 3D 渲染进行了优化，建议在性能较低的设备上测试后再升级生产环境

- 新增的端口管理功能需要在管理员后台配置相关字段

***

## \[1.1.0] - 2026-01-26

### 新增功能

#### 盘点管理模块

- 新增盘点计划（InventoryPlan）管理，支持制定定期盘点计划

- 新增盘点任务（InventoryTask）分配，支持按机房/机柜分配盘点任务

- 新增盘点记录（InventoryRecord），记录实际盘点结果

- 支持盘点任务状态跟踪：待执行 → 执行中 → 已完成

#### 故障分类管理

- 新增故障分类（FaultCategory）管理

- 支持故障类型自定义

### 优化

#### 用户体验改进

- 优化页面加载速度，减少首屏渲染时间

- 改进数据表格分页机制，支持大数据量展示

- 优化表单验证提示，提供更友好的错误反馈

#### API性能优化

- 优化数据库查询，使用索引提升查询效率

- 增加API响应缓存，减少重复查询

### 修复

- 修复设备批量导入时字段映射错误的问题

- 修复工单分配给不存在用户时的错误处理

- 修复报表导出时日期格式不正确的问题

- 修复部分页面在移动端显示错位的问题

### 升级注意事项

- 本版本新增了盘点管理相关数据表，首次启动时会自动创建

- 如使用 MySQL 数据库，建议运行 `node scripts/migrate-v2.js` 进行数据迁移

***

## \[1.0.0] - 2026-01-21

### 新增功能

#### 机房管理模块

- 机房列表查询与展示，支持分页和搜索

- 机房创建、编辑、删除功能

- 机房位置、面积、负责人等详细信息管理

#### 机柜管理模块

- 机柜增删改查操作

- 按机房分类管理机柜

- 机柜容量统计与状态展示（已用U数、剩余U数）

- 3D机柜可视化展示

#### 设备管理模块

- 设备全生命周期管理（采购 → 上线 → 运行 → 维护 → 报废）

- 设备批量导入/导出功能（支持 Excel/CSV）

- 自定义设备字段配置，满足不同业务需求

- 设备状态跟踪与筛选

- 设备详情面板，展示完整设备信息

#### 工单管理模块

- 工单创建与处理流程

- 工单分类（TicketCategory）管理

- 工单自定义字段（TicketField），灵活扩展工单属性

- 工单操作记录（TicketOperationRecord）审计

- 工单状态：待处理 → 处理中 → 已完成 → 已关闭

#### 耗材管理模块

- 耗材（Consumable）分类管理

- 耗材库存管理，支持库存预警

- 耗材领用记录（ConsumableRecord）

- 耗材使用日志（ConsumableLog）追踪

- 耗材使用统计报表

#### 用户权限模块

- 用户（User）管理，支持CRUD操作

- 角色（Role）管理

- 权限（Permission）控制

- 认证授权（JWT）机制

#### 系统配置模块

- 系统设置（SystemSetting）管理

- 背景配置管理

- 设备字段初始化配置

- 工单字段初始化配置

### 技术架构

#### 前端技术栈

- React 18.2.0 - UI框架

- Vite 4.4.9 - 构建工具

- Ant Design 5.8.6 - UI组件库

- Three.js 0.160.0 - 3D渲染引擎

- React Router 6.15.0 - 路由管理

- Axios 1.5.0 - HTTP客户端

- Day.js 1.11.19 - 日期处理

- SheetJS (xlsx) 0.18.5 - Excel处理

- PapaParse 5.5.3 - CSV解析

#### 后端技术栈

- Node.js ≥14.0.0 - 运行时环境

- Express 4.18.2 - Web框架

- Sequelize 6.32.1 - ORM框架

- SQLite 5.1.6 / MySQL 8.0+ - 数据库支持

- JWT 9.0.3 - 身份认证

- bcryptjs 3.0.3 - 密码加密

- Winston 3.19.0 - 日志管理

- Jest 30.2.0 - 测试框架

- Joi 18.0.2 - 数据验证

### 数据库模型

| 模型                    | 说明      |
| --------------------- | ------- |
| Room                  | 机房      |
| Rack                  | 机柜      |
| Device                | 设备      |
| DeviceField           | 设备自定义字段 |
| DevicePort            | 设备端口    |
| NetworkCard           | 网卡      |
| Cable                 | 线缆      |
| Ticket                | 工单      |
| TicketField           | 工单自定义字段 |
| TicketCategory        | 工单分类    |
| TicketOperationRecord | 工单操作记录  |
| Consumable            | 耗材      |
| ConsumableCategory    | 耗材分类    |
| ConsumableRecord      | 耗材领用记录  |
| ConsumableLog         | 耗材日志    |
| InventoryPlan         | 盘点计划    |
| InventoryTask         | 盘点任务    |
| InventoryRecord       | 盘点记录    |
| User                  | 用户      |
| Role                  | 角色      |
| Permission            | 权限      |
| UserRole              | 用户角色关联  |
| SystemSetting         | 系统设置    |

### API接口概览

| 模块   | 接口数 | 主要功能      |
| ---- | --- | --------- |
| 认证   | 2   | 登录、注册     |
| 机房   | 4   | 增删改查      |
| 机柜   | 4   | 增删改查      |
| 设备   | 5   | 增删改查、批量导入 |
| 设备字段 | 4   | 字段管理      |
| 工单   | 4   | 工单流程管理    |
| 工单分类 | 4   | 分类管理      |
| 工单字段 | 4   | 字段管理      |
| 耗材   | 4   | 库存管理      |
| 耗材分类 | 4   | 分类管理      |
| 耗材记录 | 4   | 领用管理      |
| 用户   | 4   | 用户管理      |
| 角色   | 4   | 角色管理      |
| 系统设置 | 2   | 配置管理      |

### 升级注意事项

- 这是初始正式版本，从 Beta/Alpha 版本升级时需注意数据迁移

- 建议在升级前备份数据库

- 首次部署需要运行 `node scripts/init-database.js` 初始化数据库

***

## 版本号规范

本项目使用语义化版本号（Semantic Versioning）：

```
主版本号.次版本号.修订号
MAJOR.MINOR.PATCH
```

| 版本类型            | 变更规则       |
| --------------- | ---------- |
| **主版本 (MAJOR)** | 不兼容的API变更  |
| **次版本 (MINOR)** | 向后兼容的新功能   |
| **修订号 (PATCH)** | 向后兼容的bug修复 |

### 版本号示例

- `1.0.0` - 初始正式版本

- `1.1.0` - 新增功能，向后兼容

- `1.1.1` - Bug修复，向后兼容

- `2.0.0` - 重大变更，不兼容

***

## 格式说明

本 CHANGELOG 遵循 [Keep a Changelog](https://keepachangelog.com/) 规范：

| 类型                  | 说明        |
| ------------------- | --------- |
| **新增 (Added)**      | 新功能添加     |
| **优化 (Changed)**    | 功能改进和性能优化 |
| **修复 (Fixed)**      | Bug修复     |
| **废弃 (Deprecated)** | 即将移除的功能   |
| **移除 (Removed)**    | 已移除的功能    |
| **安全 (Security)**   | 安全相关的修复   |

***

## 更新日志格式

每个版本更新应包含：

```
## [版本号] - 发布日期

### 新增功能
- 功能描述

### 优化
- 改进内容

### 修复
- 修复的问题

### 升级注意事项
- 升级时需要注意的事项
```

***

**文档维护建议**：

- 每次发布新版本时及时更新本文件

- 在 `### 升级注意事项` 中详细说明可能导致不兼容的变更

- 使用清晰的描述，避免过于技术化的术语

