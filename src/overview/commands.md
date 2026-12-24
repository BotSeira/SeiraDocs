# 完整指令列表

## 账号、好友与群体功能

| 指令                                                     | 用法                       | 作用                       | 备注                             |
|----------------------------------------------------------|----------------------------|----------------------------|----------------------------------|
| [`/bind`        ](/commands/account-social#bind)         | `/bind`                    | 开始 osu! OAuth 绑定       | 授权链接 20 分钟内有效           |
| [`/unbind`      ](/commands/account-social#unbind)       | `/unbind`                  | 解除当前 QQ 用户的绑定     | -                                |
| [`/clearhistory`](/commands/account-social#clearhistory) | `/clearhistory`            | 清除自己在群聊中的成员记录 | 会影响群筛选和群排行             |
| [`/f`           ](/commands/account-social#f)            | `/f`                       | 获取好友关系               | 需绑定；群聊中只显示群内相关玩家 |
| [`/sup`         ](/commands/account-social#sup)          | `/sup [@用户]`             | 获取支持者状态             | -                                |
| [`/fall`        ](/commands/account-social#f)            | `/fall`                    | 获取完整好友关系           | 需绑定                           |
| [`/fclear`      ](/commands/account-social#fclear)       | `/fclear`                  | 清除已同步的好友记录       | 需绑定                           |
| [`/lb`          ](/commands/account-social#lb)           | `/lb [谱面目标] [UID列表]` | 表现分排行或谱面排行       | 无参数时使用当前群成员           |
| [`/mp`          ](/commands/account-social#mp)           | `/mp`                      | 查看当前多人房间           | 需绑定且 OAuth Token 有效        |

详见[绑定、好友与排行](/commands/account-social)。

## 成绩与玩家

| 指令                                 | 用法                                                                | 作用                                                                                 |
|--------------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`/bp`](/commands/scores#bp)         | `/bp [n/a-b] [UID/用户名/@用户] [过滤条件...]`                      | 无参数查最佳成绩详情；支持数量或 `a-b` 范围汇总                                      |
| [`/debp`](/commands/scores#debp)     | `/debp [n/a-b] [UID/用户名/@用户]`                                  | 获取最多200条所有成绩，包括非Ranked成绩                                              |
| [`/rs`](/commands/scores#rs)         | `/rs [n/a-b] [UID/用户名/@用户] [过滤条件...]`                      | 无参数查最近一条；支持数量或范围汇总，包含失败                                       |
| [`/rp`](/commands/scores#rp)         | `/rp [n/a-b] [UID/用户名/@用户]`                                    | 无参数查最近一条通过；支持数量或范围汇总最近通过成绩                                 |
| [`/tb`](/commands/scores#tb)         | `/tb [#N] [UID/用户名/@用户]`                                       | 获取近 N 天达成的 BP 及其完整 BP 编号                                                |
| [`/s` ](/commands/scores#s)          | `/s [成绩ID/快捷查询]`                                              | 获取单条成绩图                                                                       |
| [`/sm` ](/commands/scores#sm)        | `/sm [谱面ID/快捷查询]`                                             | 获取指定谱面上的一个成绩                                                             |
| [`/ss` ](/commands/scores#ss)        | `/ss [谱面ID/快捷查询]`                                             | 获取指定谱面上的多个成绩                                                             |
| [`/sa`](/commands/scores#sa)         | `/sa [成绩ID/快捷查询]`                                             | 获取成绩分析图                                                                       |
| [`/ma`](/commands/scores#ma)         | `/ma [成绩ID/快捷查询] [n/#n]` `                                    | 列出 Miss 或可视化第 n 个 Miss                                                       |
| [`/u` ](/commands/scores#u)          | `/u [UID/用户名/@用户]`                                             | 获取玩家资料和最好成绩摘要                                                           |
| [`/addpp`](/commands/addpp#addpp)    | `/addpp [user] X*Y` 或 `/addpp [user] m谱面ID或rs/bp/rp[N] 条件...` | 估算新增成绩后的总 PP、全球排名及变化；可在成绩参数前加 UID、用户名或 @用户 指定目标 |
| [`/whatif`](/commands/scores#whatif) | `/whatif <总PPpp 或 #排名>`                                         | 估算总 PP 与全球排名；纯数字默认按排名解析                                           |
| [`/ux` ](/commands/scores#ux)        | `/ux [UID/用户名/@用户]`                                            | 获取玩家基本数据（文字版）                                                           |
| [`/o` ](/commands/scores#o)          | `/o [UID/用户名/@用户]`                                             | 获取玩家头像                                                                         |
| [`/@` ](/commands/scores#ux)         | `/@` 或 `/@用户`                                                    | 相当于 `/ux [@用户]`                                                                 |
| [`/rbp`](/commands/scores#rbp)       | `/rbp [UID/用户名/@用户]`                                           | 获取随机BP                                                                           |
| [`/wx`](/commands/scores#wx)         | `/wx <start/stop> [参数]`                                           | 添加指定玩家的指定谱面成绩监视                                                       |
| [`/del`](/commands/scores#del)       | `/del <成绩ID>`                                                     | 删除指定成绩的缓存记录与回放                                                         |
| [`/etx`](/commands/scores#etx)       | `/etx [UID/用户名/@用户]`                                           | 查询玩家ETX                                                                          |
| [`/ppcalc`](/commands/scores#ppcalc) | `/ppcalc` | 查询可用的 PP 计算器 |
| [`/rework`](/commands/scores#rework) | `/rework [UID/用户名/@用户] [版本]`                                        | 重算或对比玩家的 BP                                                         |
| [`/res`](/commands/scores#res)       | `/res [成绩ID/快捷查询] [用户] [+Mod] [版本]`                                            | 获取指定成绩Rework数据                                                               |

详见[成绩查询与分析](/commands/scores)。

## 谱面与谱面集

| 指令                                 | 用法                                   | 作用                                       |
|--------------------------------------|----------------------------------------|--------------------------------------------|
| [`/m`    ](/commands/beatmaps#m)     | `/m [谱面目标] [Mod]`                  | 获取谱面信息                               |
| [`/bma`  ](/commands/beatmaps#bma)   | `/bma [谱面目标] [Mod]`                | 获取谱面分析                               |
| [`/ap`   ](/commands/beatmaps#ap)    | `/ap [谱面目标]`                       | 获取谱面音频预览                           |
| [`/mv`  ](/commands/beatmaps#mv)     | `/mv [谱面目标] [Mod] [[开始]-[结束]]` | 生成自动选段、指定片段或完整 autoplay 视频 |
| [`/mbg`  ](/commands/beatmaps#mbg)   | `/mbg [谱面目标]`                      | 获取谱面背景预览                           |
| [`/ms`   ](/commands/beatmaps#ms)    | `/ms [谱面集目标]`                     | 获取谱面集信息                             |
| [`/dl`   ](/commands/beatmaps#dl)    | `/dl [谱面集目标]`                     | 获取谱面集镜像下载入口；可使用 `mp`        |
| [`/sms`  ](/commands/beatmaps#sms)   | `/sms [#页数] <关键字>`                | 搜索谱面集                                 |
| [`/daily`](/commands/beatmaps#daily) | `/daily`                               | 获取 osu! 每日挑战信息                     |
| [`/luck` ](/commands/beatmaps#luck)  | `/luck`                                | 获取当天固定的“今日人品”和推荐谱面集       |

详见[谱面与谱面集](/commands/beatmaps)。

## 回放与视频

| 指令                                    | 用法                                        | 作用                             | 备注                             |
|-----------------------------------------|---------------------------------------------|----------------------------------|----------------------------------|
| [`/r`    ](/commands/replays#r)         | `/r [成绩目标] [[开始]-[结束]]`             | 渲染高光、片段或完整回放         | 省略目标时使用最近目标           |
| [`/snap`](/commands/replays#snap)       | `/snap [成绩目标] <时间/objN/#N> [±偏移ms]` | 生成完整游玩画面的回放快照       | 别名 `/snapshot`；可沿用最近目标 |
| [`/rsc`  ](/commands/replays#rsc)       | `/rsc [谱面目标] [+ID列表/=ID列表]`         | 生成多人同屏回放                 | 仅群聊                           |
| [`/rstat`](/commands/replays#rstat)     | `/rstat [任务ID]`                           | 查询渲染状态或重新取得已完成视频 | 省略 ID 时查自己的最近任务       |
| [`/rcancel`](/commands/replays#rcancel) | `/rcancel <任务ID>`                         | 取消排队中或正在运行的回放渲染   | 需要完整任务 ID                  |
| [`/rget`](/commands/replays#rget)       | `/rget <任务ID>`                            | 获取已完成的回放视频             | 需要完整任务 ID                  |

详见[回放与视频](/commands/replays)。

## 交互与娱乐

| 指令                                | 用法                                      | 作用                                                   | 备注   |
|-------------------------------------|-------------------------------------------|--------------------------------------------------------|--------|
| [`/rg`     ](/commands/fun#rg)      | `/rg <start/#Rank/end>`                   | 开始、参与或结束猜 Rank 游戏                           | 仅群聊 |
| [`/watch`  ](/commands/fun#watch)   | `/watch <add/del/list> [目标]`            | 开始/移除/列出当前群中的成绩监视                       | 仅群聊 |
| [`/gch`](/commands/gch)             | `/gch configure` → `/gch start`           | 配置并开始指定/随机谱面的群挑战，可选择难度和 Mod 规则 | 仅群聊 |
| [`/mpwatch`](/commands/fun#mpwatch) | `/mpwatch <start/status/stop> [房间/all]` | 按群成员推送多人房间逐图结果并在结束时停止             | 仅群聊 |
| [`/romai`](/commands/fun#romai)     | `/romai [目标]`                           | 开始监视自己或目标正在进行的RomAI比赛                  | 仅群聊 |
| [`/roll`](/commands/fun#roll)       | `/roll [dice]`                            | 掷骰子                                                 | -      |
| [`/mc`](/commands/fun#mc)           | `/mc [地址]`                              | 获取指定 Minecraft 服务器状态                          | -      |
| [`/mcbind`](/commands/fun#mcbind)   | `/mcbind`                                 | 开启 MC 服务器消息同步                                 | -      |
| [`/ai`](/commands/fun#ai)           | `/ai [on/off/reset/reset all]`            | 控制 AI 对话功能                                       | -      |
| [`/ncm`](/commands/fun#ncm)         | `/ncm <目标>`                             | 在网易云音乐搜索指定谱的音乐                           | -      |
| [`/ncmp`](/commands/fun#ncmp)       | `/ncmp <歌单ID> [A-B]`                    | 在谱面库中搜索指定网易云音乐歌单的音乐                 | -      |
| [`/gacha`](/commands/fun#gacha)     | `/gacha [参数]`                           | osu!gacha 相关功能                                     | -      ||
| [`/burning`](/commands/fun#burning) | `/burning <文本>`                         | 生成一张指定文字着火动图🔥🔥🔥                         | -      ||

详见[交互与娱乐](/commands/fun)。

## 状态与帮助

| 指令                                    | 用法       | 作用                                     |
|-----------------------------------------|------------|------------------------------------------|
| [`/stat`   ](/commands/general#stat)    | `/stat`    | 显示 Seira、oStella、osu! 状态及运行统计 |
| [`/inspect`](/commands/general#inspect) | `/inspect` | 显示当前用户、群组和消息 ID              |
| [`/help`   ](/commands/general#help)    | `/help`    | 显示机器人内置简要帮助                   |
| [`/usages` ](/commands/general#usages)  | `/usages`  | 显示机器人内置简要指令用法示例           |
| [`/faq`    ](/commands/general#faq)     | `/faq`     | 显示常见问题                             |

详见[状态与帮助](/commands/general)。
