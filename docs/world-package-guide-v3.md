# 云梦引擎世界包开发指南

世界包是云梦引擎的可移植内容单元。它定义世界背景、角色、权威状态、主控规则、桌面与移动界面、视觉资源、知识库、沙箱逻辑、工具和可选 OAG 本体。

本文只描述当前格式：`dream-world-package` version **10**，UI runtime **3**。世界包界面是两份独立 HTML 文档，不是 JSONC 节点树。

制作剧情、冒险或角色扮演世界时，建议先读[叙事 RPG 世界包制作手册](world-package-rpg-cookbook.md)，再按本文补齐字段。

## 1. 先确定世界的运行方式

| 运行方式 | 适用内容 | 谁生成回复 |
|---|---|---|
| `world_sim` | 叙事、冒险、多角色世界 | 世界主控规划回合，角色模型生成台词 |
| `agent_chat` | 单助手、工具型应用、个人工作台 | `default_agent_id` 指定的角色直接服务玩家 |

无论哪种方式，都先回答四个问题：

1. 玩家每回合通过什么界面输入？
2. 哪个状态是唯一事实来源？
3. 谁在什么条件下改变状态？
4. 玩家在哪里看到改变后的结果？

核心状态使用引擎属性、场景和背包。独立工具数据使用世界存储。不要把同一份“体力”“任务进度”“余额”同时写进属性、KV 和 records。

## 2. 包结构与 manifest

ZIP 根目录直接放 `manifest.json`，不要再套一层文件夹。

```text
my-world.zip
├── manifest.json
├── world/
│   ├── world.json
│   ├── ui.desktop.html
│   ├── ui.desktop.css
│   ├── ui.mobile.html
│   ├── ui.mobile.css
│   ├── logic.js                 # 可选
│   ├── ontology.json            # 可选
│   └── objects.json             # 可选
├── characters/
│   └── guide/
│       └── character.json
├── assets/
│   ├── scenes/
│   └── portraits/
└── tools.json                   # 可选
```

### 2.1 manifest 示例

```json
{
  "format": "dream-world-package",
  "version": 10,
  "world_file": "world/world.json",
  "desktop_ui_file": "world/ui.desktop.html",
  "mobile_ui_file": "world/ui.mobile.html",
  "ui_runtime_version": 3,
  "desktop_ui_stylesheet_file": "world/ui.desktop.css",
  "mobile_ui_stylesheet_file": "world/ui.mobile.css",
  "logic_file": "world/logic.js",
  "mcp_tools_file": "tools.json",
  "ontology_file": "world/ontology.json",
  "objects_file": "world/objects.json",
  "character_files": [
    {
      "source_character_id": "guide",
      "character_name": "向导",
      "file_path": "characters/guide/character.json"
    }
  ],
  "assets": [
    {
      "source_path": "assets/scenes/start.webp",
      "archive_path": "assets/scenes/start.webp",
      "owner_type": null,
      "owner_id": null
    }
  ]
}
```

| 字段 | 要求 | 说明 |
|---|---|---|
| `format` | 必填 | 固定为 `dream-world-package` |
| `version` | 必填 | 固定为 `10` |
| `world_file` | 必填 | 世界数据文件路径 |
| `desktop_ui_file` | 必填 | 桌面 HTML 文件路径 |
| `mobile_ui_file` | 必填 | 移动 HTML 文件路径 |
| `ui_runtime_version` | 建议填写 | 固定为 `3` |
| `desktop_ui_stylesheet_file` | 可选 | 桌面 CSS 文件路径 |
| `mobile_ui_stylesheet_file` | 可选 | 移动 CSS 文件路径 |
| `logic_file` | 可选 | `logic.js` 路径 |
| `mcp_tools_file` | 可选 | 内嵌工具定义文件路径 |
| `ontology_file` | 可选 | OAG 本体文件路径 |
| `objects_file` | 可选 | OAG Canon 对象与关系文件路径 |
| `character_files` | 必填 | 至少一个角色，`file_path` 指向 `character.json` |
| `assets` | 必填 | 资源声明数组，没有资源时写 `[]` |

路径必须使用 `/`，不能是绝对路径，不能包含 `..`。manifest 中指向的每个文件都必须真实存在于 ZIP。`ontology_file` 与 `objects_file` 可分别省略；没有本体文件时不导入包内 OAG 定义，没有对象文件时按空 Canon 处理。

### 2.2 资源声明

`source_path` 是资源在源项目中的逻辑路径，`archive_path` 是 ZIP 内路径。手工制作包时可以都写成 `assets/...`。`owner_type` 与 `owner_id` 可为空。

资源引用遵循三条规则：

1. ZIP 中存在真实文件。
2. `manifest.assets` 已声明该文件。
3. `world.json` 或角色文件通过 `assets/...` 路径引用它。

没有图片时保持数组为空，不要虚构资源路径。

## 3. world.json

### 3.1 最小世界数据

```json
{
  "name": "雾港来信",
  "genre": "悬疑 / 剧情",
  "background_prompt": "故事发生在一座常年有雾的海港城市。玩家经营一间代写书信的小铺，通过来访者的叙述接触城市往事。",
  "opening_scene": "书信铺",
  "summary": "接收来信、询问来访者、在城市中寻找线索，并决定是否公开真相。",
  "time_system": "虚构历法",
  "map_nodes": {
    "version": 1,
    "nodes": [
      { "id": "letter-shop", "label": "书信铺" },
      { "id": "harbor", "label": "旧码头" }
    ],
    "edges": [
      { "source": "书信铺", "target": "旧码头" }
    ]
  },
  "time_config": {
    "mode": "story",
    "label": "雾月十二日"
  },
  "director_config": {
    "service_mode": "world_sim",
    "allow_npc_spawn": true,
    "memory_mode": "oag",
    "history_dialogue_rounds": 30,
    "memory_summary_interval_rounds": 10,
    "director_tool_loop_limit": 4,
    "director_interaction_kinds": ["choice"],
    "runtime_context_prompt": "地点变化、线索和人物关系必须与当前剧情阶段一致。",
    "world_director_prompt": "你负责推进剧情、选择发言者并写回权威状态。",
    "allowed_mcp_tool_ids": [
      "mcp-tool-list-scenes",
      "mcp-tool-list-characters",
      "mcp-tool-change-scene"
    ]
  },
  "ui_assets_config": {
    "background_source_mode": "local-first",
    "portrait_source_mode": "local-first",
    "runtime_image_generation_enabled": false,
    "local_background_assets": [],
    "local_scene_backgrounds": {}
  },
  "attribute_schemas": [],
  "opening_messages": [
    {
      "role": "system",
      "content": "清晨，书信铺的门被轻轻推开。"
    }
  ],
  "opening_character_names": ["向导"],
  "player_character_name": null,
  "opening_character_source_ids": ["guide"],
  "player_character_source_id": null,
  "ui_runtime_version": 3,
  "ui_capabilities": [],
  "platform_features": [],
  "storage": {},
  "logic": {}
}
```

以下键必须存在，但允许使用空字符串、空数组或空对象：

- `name`
- `genre`
- `background_prompt`
- `opening_scene`
- `summary`
- `time_system`
- `map_nodes`
- `time_config`
- `director_config`
- `ui_assets_config`
- `opening_messages`
- `opening_character_names`
- `opening_character_source_ids`

`player_character_name` 和 `player_character_source_id` 可为 `null`。`attribute_schemas`、`character_attribute_values`、`ui_runtime_version`、`ui_capabilities`、`platform_features`、`storage`、`logic`、`stickers` 和 `knowledge_bases` 可省略。

### 3.2 开场与角色引用

- `opening_character_names` 使用角色显示名。
- `opening_character_source_ids` 使用 manifest 中的包内角色 ID。
- `player_character_name` 与 `player_character_source_id` 成对指定玩家角色；单助手模式可为空。
- 只把开场真正在场的角色放入开场名单。
- `opening_messages` 只写开场直接呈现的消息，不把整个背景资料塞进去。

### 3.3 地图

地图只描述空间，不负责解锁角色、触发剧情或推进章节。

```json
{
  "version": 1,
  "nodes": [
    { "id": "letter-shop", "label": "书信铺" },
    { "id": "old-harbor", "label": "旧码头" }
  ],
  "edges": [
    { "source": "书信铺", "target": "旧码头" }
  ]
}
```

也支持 `root` / `children` 层级树。所有显式连线都写在顶层 `edges`，端点填节点 `label`，不是节点 ID。

### 3.4 权威属性与背包

核心玩法状态使用 `attribute_schemas`。schema 定义初值和展示方式，主控通过结构化更新改变值，HTML 界面从快照读取并显示。

```json
{
  "scope": "session_character",
  "key": "fogport_stamina",
  "label": "体力",
  "value_type": "number",
  "description": "奔跑、攀爬和负重会消耗体力。",
  "default_value": 100,
  "enum_options": [],
  "display_policy": {
    "group": "状态",
    "presentation": "meter",
    "max": 100,
    "order": 10
  },
  "access_policy": {
    "agent_self_read": true,
    "creator_read": true,
    "director_read": true,
    "player_read": true,
    "plugin_read": true
  },
  "mutation_policy": {
    "allowed_ops": ["set"],
    "creator_write": true,
    "player_action_write": true,
    "rule_write": true,
    "trigger_write": true
  }
}
```

| 字段 | 说明 |
|---|---|
| `scope` | 世界包运行时属性使用 `session` 或 `session_character` |
| `key` | 稳定属性键，建议加世界前缀 |
| `value_type` | `text`、`number`、`boolean`、`list`、`json` |
| `default_value` | 新存档初值 |
| `display_policy` | 分组、顺序、数值条或列表展示 |
| `access_policy` | 控制角色、导演、玩家等读取范围 |
| `mutation_policy` | 控制写入者和允许的操作 |

背包也是一个列表属性：

```json
{
  "scope": "session_character",
  "key": "fogport_inventory",
  "label": "随身物品",
  "value_type": "list",
  "default_value": ["空白信纸 x3", "旧钥匙 x1：书信铺抽屉的钥匙"],
  "display_policy": {
    "group": "随身状态",
    "presentation": "list"
  }
}
```

获得、消耗或丢失物品时，主控写回完整列表。不要另建 records 或 KV 复制背包。

## 4. 角色定义与提示词

### 4.1 character.json

```json
{
  "source_character_id": "guide",
  "name": "向导",
  "role": "港城引路人",
  "background_prompt": "熟悉雾港的旧街与码头，说话谨慎，知道一些尚未公开的旧事。",
  "model": "",
  "memory_strategy": "recent",
  "recent_dialogue_rounds": 30,
  "attributes": [
    "身份：港城向导",
    "风格：简短、克制"
  ],
  "portrait_assets": [],
  "avatar_asset": "",
  "system_prompt_template": "你是「{{speaker}}」，{{background_prompt}} 只依据当前场景和角色已知信息行动，不替玩家做决定。",
  "response_contract_prompt": "",
  "narration_prompt": "旁白只描写当前场景中可观察到的变化。",
  "runtime_system_prompt": "",
  "knowledge_base_ids": []
}
```

必填键：

- `source_character_id`
- `name`
- `role`
- `background_prompt`
- `model`
- `memory_strategy`
- `recent_dialogue_rounds`
- `attributes`
- `portrait_assets`
- `system_prompt_template`
- `response_contract_prompt`
- `narration_prompt`
- `runtime_system_prompt`

`avatar_asset` 和 `knowledge_base_ids` 可省略。`model` 为空时使用应用默认模型。`knowledge_base_ids` 为空表示沿用世界主控的可查询知识库范围；填写后只查询列出的知识库，文档受众过滤仍会继续执行。角色包中的 `attributes` 是字符串数组，不是持久化属性 schema。

### 4.2 角色提示词怎么写

- `background_prompt` 写角色背景、经历与关系。
- `system_prompt_template` 写人设、语气、行为边界。
- `response_contract_prompt` 留空时使用内置返回契约；非空时完全替代内置契约。
- `narration_prompt` 写旁白风格。
- `runtime_system_prompt` 写简短运行时追加规则。

自定义返回契约时，必须同时给出完整字段说明和一个可直接解析的 JSON 示例，并明确要求：

```text
只输出 JSON 本身，不要使用代码围栏。
字符串内的换行写成 \n，双引号写成 \"。
```

内置角色契约要求 `speaker`、`content`、`narration`。需要属性写回时，在自定义契约中完整说明 `session_attribute_updates` 或 `character_attribute_updates`。只列字段不给示例，容易导致解析失败。

## 5. HTML/CSS 双端界面

### 5.1 运行边界

桌面与移动端各有一份 HTML 文档。宿主把 HTML、CSS 和窄范围 `world` SDK 注入不透明来源的 sandbox iframe。

- HTML 自己创建 DOM、绑定事件和渲染消息。
- JavaScript 必须内联在 HTML 的 `<script>` 中。
- 外部 `<script src>` 与 `<link rel="stylesheet">` 会被移除。
- 独立 CSS 通过 manifest 的 stylesheet 文件注入。
- 页面没有网络、Node、Tauri、数据库或任意文件系统权限。
- 点击链接与提交表单由宿主接管，系统导航使用 `world.actions.navigate`。
- `shared/game-ui/catalog.json` 是宿主 UI 元数据，不是 HTML 标签表。`scene_header`、`message_list` 等名称不会自动挂载到自定义 HTML 中。

### 5.2 最小桌面页面

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>雾港来信</title>
  <style>
    html, body { height: 100%; }
    body { margin: 0; display: grid; grid-template-rows: auto minmax(0, 1fr) auto; }
    header, footer { padding: 12px 16px; }
    main { min-height: 0; overflow-y: auto; padding: 16px; }
    .message { margin-bottom: 12px; white-space: pre-wrap; }
    .message-player { text-align: right; }
    textarea { box-sizing: border-box; width: 100%; min-height: 48px; }
  </style>
</head>
<body>
  <header id="scene">正在载入世界…</header>
  <main id="messages" role="log" aria-live="polite"></main>
  <footer>
    <textarea id="input" maxlength="4000" placeholder="写下你的行动…"></textarea>
    <button id="send" type="button">发送</button>
  </footer>

  <script>
    const scene = document.getElementById('scene');
    const messages = document.getElementById('messages');
    const input = document.getElementById('input');
    const send = document.getElementById('send');

    function textOf(message) {
      if (typeof message.content === 'string') return message.content;
      return (message.content || []).map(part => part.text || '[附件]').join('\n');
    }

    function render(state) {
      scene.textContent = [
        state.world && state.world.name,
        state.session && state.session.location,
        state.session && state.session.time_label
      ].filter(Boolean).join(' · ');

      messages.replaceChildren();
      for (const message of state.messages || []) {
        const row = document.createElement('div');
        row.className = message.role === 'player' ? 'message message-player' : 'message';
        const speaker = document.createElement('strong');
        speaker.textContent = message.speaker || message.role;
        const content = document.createElement('div');
        content.textContent = textOf(message);
        row.append(speaker, content);
        messages.append(row);
      }
    }

    send.addEventListener('click', async () => {
      const content = input.value.trim();
      if (!content) return;
      send.disabled = true;
      try {
        await world.actions.sendMessage(content);
        input.value = '';
      } finally {
        send.disabled = false;
      }
    });

    world.subscribe(render);
  </script>
</body>
</html>
```

移动端提供独立 HTML，不要用桌面页面缩放代替。至少保留聊天、输入、状态入口和返回路径。

### 5.3 状态快照

`world.getState()` 返回当前快照；`world.subscribe(listener)` 在连接后立即回调一次，并在快照更新时继续回调。 unsubscribe 函数可停止监听。

| 路径 | 内容 |
|---|---|
| `available_actions` | 当前宿主提供的可执行动作元数据 |
| `capabilities` | 当前平台能力 |
| `world` | 世界 ID 与名称 |
| `session` | 存档 ID、地点、时间、玩家角色、在场角色 |
| `player` | 当前玩家角色 ID 与名称 |
| `world_characters` | 世界角色列表 |
| `attributes` | 会话属性与当前玩家属性的扁平视图 |
| `attributes_by_owner` | 按 owner type / owner id 分组的属性 |
| `attribute_items` | 属性条目数组 |
| `messages` | 当前渲染消息，含 `role`、`speaker`、`content`、`metadata` |
| `visible_characters` | 当前在场角色名 |
| `scene_focus` | 当前焦点发言者、正文和立绘路径 |
| `latest_narration` | 最新旁白 |
| `copyable_dialogue_text` | 最近一段可复制对话文本 |
| `side_tabs`、`active_side_tab` | 状态页签与当前页签 |
| `active_attribute_content` | 当前属性页签内容 |
| `active_attribute_items` | 当前属性页签的结构化条目 |
| `draft_input` | 草稿文本、图片、音频与录音状态 |
| `message_preferences` | 消息偏好，如自动滚动 |
| `editing` | 当前正在编辑的玩家回合 |
| `ui_state` | 加载、提交、流式回复、分支、切换与重试状态 |
| `errors` | 当前动作错误 |
| `current_save` | 当前存档信息 |
| `map_graph` | 当前存档地图节点与边 |
| `message_state` | 交互、主控 trace、提案与重试卡片的可序列化状态 |
| `viewport` | 宽高、键盘高度与安全区偏移 |

消息正文使用 `textContent` 渲染，不要把模型输出直接写入 `innerHTML`。`content` 可能是字符串，也可能是包含 `text`、`image_url`、`input_audio` 的 parts 数组。角色消息的动作与神态旁白位于 `metadata.narration`。

### 5.4 world SDK 动作

```js
await world.actions.sendMessage('调查旧码头');
await world.actions.submitMessage({ mode: 'edit', turnIndex: 4, content: '新内容' });
await world.actions.answerInteraction(messageId, interactionId, answer);
await world.actions.navigate('back');
```

| API | 用途 |
|---|---|
| `world.actions.sendMessage(content)` | 发送玩家消息 |
| `world.actions.submitMessage(options)` | 提交、编辑或重发 |
| `world.actions.setDraft(value)` | 设置宿主草稿 |
| `world.actions.setAutoScroll(enabled)` | 设置聊天自动滚动 |
| `world.actions.switchSideTab(tabKey)` | 切换状态页签 |
| `world.actions.navigate(target)` | `back`、`home`、`settings`、`debug` |
| `world.actions.copyText(text)` | 复制文本 |
| `world.actions.branch()` | 从当前状态创建分支 |
| `world.actions.retry(retryToken)` | 重试失败步骤 |
| `world.actions.editTurn(content, turnIndex)` | 开始编辑玩家回合 |
| `world.actions.cancelEdit()` | 取消编辑 |
| `world.actions.answerInteraction(...)` | 回答主控交互并进入下一回合 |
| `world.actions.pickImage()` | 打开宿主图片选择器 |
| `world.actions.startRecording()` | 开始录音 |
| `world.actions.stopRecording(send?)` | 停止录音，可同时发送 |
| `world.actions.removeImage(index)` | 移除草稿图片 |
| `world.actions.removeAudio(index)` | 移除草稿音频 |
| `world.actions.clearError()` | 清除当前动作错误 |
| `world.game.dispatch(event)` | 派发允许的世界事件 |
| `world.logic.run(handler, input)` | 调用世界包逻辑 |
| `world.kv.*` | 读写已声明 KV |
| `world.records.*` | 读写已声明 records |
| `world.platform.invoke(feature, params)` | 调用已授权平台能力 |

`world.game.dispatch` 支持 `player_message`、`game_action`、`end_turn` 和 `interaction_answered`。界面不能直接发起 `agent_action`，模型回合仍由宿主控制。

### 5.5 能力声明

在 `world.json` 中按实际用途声明：

```json
{
  "ui_capabilities": [
    "supports_world_storage",
    "supports_file_picker",
    "supports_mic"
  ]
}
```

- `supports_world_storage`：使用 KV、records 或沙箱逻辑时必须声明。
- `supports_file_picker`：使用图片选择能力。
- `supports_mic`：使用录音能力。
- `supports_hover`：声明桌面悬停交互能力。

平台文件能力另写在 `platform_features`，不替代 `ui_capabilities`。

### 5.6 移动端布局规则

宿主通过 `--world-inset-top/right/bottom/left` 预留系统栏与导航区，并在键盘弹出时调整可见高度。

- 根布局使用 `height: 100%` 和 `min-height: 0`。
- 不要重复添加 `env(safe-area-inset-*)`、`--world-inset-*` 或键盘偏移 padding。
- 不要写固定 `100vh` / `100dvh` 作为会话根高度。
- 输入框采用两行：textarea 独占一行，图片、语音和发送按钮放在下一行。
- 状态与自定义属性放在状态抽屉，不挤在聊天列顶部。
- 标题需要截断并避开可拖动的状态把手。
- 消息列表需要独立滚动所有权。
- 角色消息下提供复制与分支，玩家消息下提供编辑与重发。
- 世界主控与 NPC 思维链默认折叠，只显示前 200 字，展开后显示其余内容；NPC 正文始终完整显示。

## 6. 世界存储与沙箱逻辑

### 6.1 KV 与 records

KV 适合少量设置、路线开关和聚合值；records 适合日记、账单、任务等多条同构记录。

```json
{
  "storage": {
    "kv_namespaces": ["fogport.route"],
    "collections": {
      "fogport.letters": {
        "schema": {
          "type": "object",
          "required": ["date", "content"],
          "properties": {
            "date": { "type": "string", "maxLength": 10 },
            "content": { "type": "string", "maxLength": 4000 },
            "opened": { "type": "boolean" }
          },
          "additionalProperties": false
        },
        "indexes": ["date", "opened"]
      }
    }
  }
}
```

HTML 直接调用：

```js
await world.kv.set('fogport.route', 'harbor', true, { scope: 'session' });
const letters = await world.records.list('fogport.letters');
const letter = await world.records.create('fogport.letters', {
  date: '雾月十二日',
  content: '署名被海水晕开。',
  opened: false
});
await world.records.update('fogport.letters', letter.id, { opened: true });
await world.records.delete('fogport.letters', letter.id);
```

KV 作用域：

- `world`：跨存档共享，缺省值。
- `session`：当前世界存档。
- `character`：存档内指定角色，需要角色 ID。

HTML 的 `world.kv.get` 返回 `WorldKvEntry | null`，实际值在 `.value`；`world.kv.list` 返回条目数组。沙箱 `api.kv.get` 则直接返回值，并支持 fallback 参数。records 返回 `{ id, collection, data, ... }`，业务字段位于 `.data`。

records 按世界隔离，不属于单个存档。导出包不包含用户 records、KV、会话消息、向量或总结。

### 6.2 logic.js

需要计算、字段转换或多步存储操作时，在 `world/logic.js` 注册处理函数。

```js
world.register('letter.open', async (input, api) => {
  const id = String(input.id || '');
  const rows = await api.records.list('fogport.letters');
  const target = rows.find(row => row.id === id);
  if (!target) throw new Error('没有这封信');

  await api.records.update('fogport.letters', id, { opened: true });
  return target.data;
});
```

HTML 调用：

```js
const letter = await world.logic.run('letter.open', { id });
```

沙箱 handler 的第二个参数提供：

| API | 说明 |
|---|---|
| `api.records.list(collection)` | 列出记录 |
| `api.records.query(collection, options)` | 在内存中筛选、排序和分页 |
| `api.records.create(collection, data)` | 新建记录 |
| `api.records.update(collection, id, data)` | 更新记录 |
| `api.records.remove(collection, id)` | 删除记录 |
| `api.kv.list/get/set/remove` | KV 操作 |
| `api.platform.invoke(feature, params)` | 平台能力 |

沙箱没有 DOM、父页面、网络、Node、模型 API 或数据库对象。每次调用创建独立执行环境，超时后销毁。逻辑源码上限为 256 KiB，默认超时 1000 ms，可配置为 100–5000 ms。

### 6.3 自动事件

```json
{
  "logic": {
    "runtime": "sandbox-js-v1",
    "timeout_ms": 1000,
    "events": {
      "session_start": "onSessionStart",
      "turn_completed": "onTurnCompleted",
      "interaction_answered": "onInteractionAnswered"
    }
  }
}
```

| 事件 | 触发时机 |
|---|---|
| `session_start` | 每个存档一次 |
| `turn_completed` | 回合成功完成，包括编辑、重发和重新生成 |
| `interaction_answered` | 玩家首次回答交互；重复回答不会重复触发 |

正常剧情不依赖 `interaction_answered`。玩家回答会由宿主格式化为真实玩家消息并自动启动下一回合，这个事件只用于额外确定性逻辑。

### 6.4 宿主执行与角色工具

需要网页按钮和角色工具共用同一份权威规则时，可设置：

```json
{
  "logic": {
    "runtime": "sandbox-js-v1",
    "execution": "host",
    "timeout_ms": 3000,
    "entry": "game.getView",
    "ui_handlers": ["game.getView", "game.playerAct"],
    "tools": [
      {
        "name": "game_state",
        "description": "读取当前行动者有权知道的状态",
        "handler": "game.agentView",
        "speakers": ["对手"],
        "input_schema": {
          "type": "object",
          "properties": {},
          "additionalProperties": false
        }
      }
    ]
  }
}
```

宿主执行模式目前只提供声明过的 session KV，不提供 records、文件或网络。`speakers` 限定哪些角色能使用该逻辑工具；`actor` 由宿主注入，不能由模型伪造。

## 7. 平台文件能力

在 `world.json` 声明：

```json
{
  "platform_features": ["file.pick", "file.read", "file.write", "file.share"]
}
```

调用：

```js
const files = await world.platform.invoke('file.pick', {
  multiple: false,
  extensions: ['json', 'txt']
});
await world.platform.invoke('file.write', {
  path: 'imports/letter.json',
  data_base64: files[0].data_base64
});
const saved = await world.platform.invoke('file.read', {
  path: 'imports/letter.json'
});
```

| 能力 | 参数 | 结果 |
|---|---|---|
| `file.pick` | `multiple?`、`extensions?` | `[{ name, size, data_base64 }]` |
| `file.read` | `path` | `{ name, path, size, data_base64 }` |
| `file.write` | `path` 与 `text` 或 `data_base64` | `{ path, size }` |
| `file.share` | `path` | `{ shared: true }` |

`path` 必须是世界专属目录内的相对路径，拒绝绝对路径和 `..`。单文件上限 10 MB。能力必须在包中声明，并由玩家在“设置 → 世界权限”中允许；当前平台不支持时返回明确错误。桌面端支持选择、读写文件，但系统分享不可用；Android 支持世界文件读写与分享，文件选择器暂未开放。

## 8. 世界主控与工具权限

### 8.1 核心配置

| 字段 | 说明 |
|---|---|
| `service_mode` | `world_sim` 或 `agent_chat` |
| `default_agent_id` | 单助手模式使用的角色 ID |
| `allow_npc_spawn` | 是否允许主控生成新角色 |
| `memory_mode` | `history`、`embedding` 或 `oag`，默认 `embedding` |
| `history_dialogue_rounds` | 每个角色携带的近期可见对话轮数 |
| `memory_summary_interval_rounds` | 固定桶总结间隔，默认 10 回合 |
| `director_tool_loop_limit` | 主控工具循环上限 |
| `director_interaction_kinds` | 允许的玩家交互类型 |
| `runtime_context_prompt` | 运行时规则与变量消费说明 |
| `world_director_prompt` | 主控行为提示 |
| `prompt_presets` | 提示词模块 |
| `response_contract_prompt` | 自定义主控返回契约 |
| `allowed_mcp_tool_ids` | 主控工具授权白名单 |

场景切换与玩家角色切换只看白名单。不要把已经废弃的布尔字段当成授权方式。

```json
{
  "allowed_mcp_tool_ids": [
    "mcp-tool-list-scenes",
    "mcp-tool-list-characters",
    "mcp-tool-change-scene",
    "mcp-tool-switch-player-character",
    "mcp-tool-search-knowledge"
  ]
}
```

| 工具 ID | 能力 |
|---|---|
| `mcp-tool-list-scenes` | 查看场景目录 |
| `mcp-tool-list-characters` | 查看角色与可用立绘 |
| `mcp-tool-change-scene` | 改变地点、在场人物和场景资源 |
| `mcp-tool-switch-player-character` | 切换玩家角色 |
| `mcp-tool-search-knowledge` | 查询已授权知识库 |
| `mcp-tool-schedule-notification` | 创建到点提醒或日程通知 |
| `mcp-tool-background-generation` | 生成场景背景 |
| `mcp-tool-portrait-generation` | 生成角色立绘 |

### 8.2 结构化玩家交互

先声明类型：

```json
{
  "director_interaction_kinds": ["choice", "multi_choice", "form", "confirm", "slider"]
}
```

主控通过 `request_player_interaction` 工具发起交互：

```json
{
  "kind": "choice",
  "prompt": "你准备如何应对？",
  "options": ["投奔义军", "守护乡里", "避乱南下"]
}
```

| 类型 | 参数 |
|---|---|
| `choice` | `options` |
| `multi_choice` | `options`、`min`、`max` |
| `form` | `fields: [{ id, label, input, required }]` |
| `confirm` | `confirm_label`、`cancel_label` |
| `slider` | `min`、`max`、`step`、`default` |

调用后本回合立即结束。玩家回答会进入下一回合，主控像处理普通输入一样写回结果，不需要 logic.js 中转。

### 8.3 场景与状态写回

- 地点、在场角色、背景和立绘通过 `change_scene` 工具改变。
- 体力、线索、好感、背包等通过属性更新写回。
- 返回 JSON 的场景字段不能替代 `change_scene`。
- 只换图片时保持当前 `scene_name`，从资源目录选择精确路径。

主控 JSON 示例：

```json
{
  "planned_speakers": ["向导"],
  "character_attribute_updates": [
    {
      "character_name": "玩家角色名",
      "key": "fogport_stamina",
      "value": 92
    }
  ]
}
```

### 8.4 提示词模块

```json
{
  "prompt_presets": [
    {
      "name": "港城边界",
      "content": "只使用当前剧情阶段已经出现的线索和人物。",
      "position": "system_prefix",
      "scope": "both",
      "enabled": true,
      "order": 10
    },
    {
      "name": "码头知识",
      "content": "旧码头夜间禁止船只靠岸。",
      "position": "system_suffix",
      "scope": "director",
      "keywords": ["码头", "夜航"],
      "keyword_scan_depth": 10,
      "enabled": true,
      "order": 20
    }
  ]
}
```

`scope` 只允许 `director`、`character`、`both`。不填 `keywords` 表示常驻；填写后按近期消息命中条件注入。稳定世界背景放 `background_prompt`，运行规则和条件知识放 Prompt 模块。

### 8.5 提示词变量

| 变量 | 内容 |
|---|---|
| `{{time}}`、`{{date}}` | 当前时间与日期 |
| `{{user}}`、`{{player}}` | 玩家角色名 |
| `{{world_name}}` | 世界名 |
| `{{location}}`、`{{scene}}` | 当前地点与场景 |
| `{{var:key}}` | 已声明的 session KV 变量 |
| `{{random:甲,乙,丙}}` | 随机选项 |

世界级自定义变量放在 `director_config.prompt_variables`。角色模板另支持 `{{speaker}}`、`{{role}}`、`{{background_prompt}}`。

### 8.6 内嵌 MCP 工具

`tools.json` 使用独立工具包格式：

```json
{
  "format": "dream-mcp-tools",
  "version": 1,
  "tools": []
}
```

每条工具定义包含：

```json
{
  "id": "my-world-weather",
  "name": "查询港城天气",
  "description": "按日期查询虚构港城天气",
  "server_name": "weather",
  "tool_name": "forecast",
  "enabled": true,
  "exposure_policy": {},
  "risk_level": "low",
  "trigger_keywords": ["天气"],
  "input_schema": {
    "type": "object",
    "properties": {
      "date": { "type": "string" }
    },
    "required": ["date"],
    "additionalProperties": false
  },
  "server_id": "",
  "impl_kind": "mcp",
  "impl_config": {}
}
```

导入世界包时按 `id` 写入工具表。`director_config.allowed_mcp_tool_ids` 决定世界是否实际授权该工具。引擎内置工具由宿主提供，不需要也不能通过工具文件覆盖。

## 9. 知识库与图库

### 9.1 随包知识库

```json
{
  "knowledge_bases": [
    {
      "name": "雾港档案",
      "description": "可公开查阅的港城资料",
      "chunk_strategy": "auto",
      "chunk_max_chars": 1200,
      "chunk_overlap_chars": 150,
      "chunk_delimiter": "",
      "documents": [
        {
          "title": "旧码头夜间禁令",
          "content": "雾月期间，旧码头夜间停止民用船只靠岸。",
          "source_filename": "harbor-rule.txt",
          "audience": "public",
          "audience_character_id": null
        }
      ]
    }
  ]
}
```

文档 `audience` 可为：

- `public`：所有可检索角色可见。
- `director`：只供世界主控。
- `character`：只供 `audience_character_id` 指定角色。

检索使用关键词与向量混合召回。角色在检索前就按受众过滤，不是查出全库后再隐藏结果。知识库工具是否下发给主控，由 `mcp-tool-search-knowledge` 的授权决定。

### 9.2 图库贴纸

```json
{
  "stickers": [
    {
      "key": "letter",
      "label": "书信",
      "description": "递给玩家一封拆开的信",
      "asset_path": "assets/stickers/letter.webp"
    }
  ]
}
```

`key` 在包内唯一，`asset_path` 必须存在于 `manifest.assets` 和 ZIP。声明图库后，角色可使用 `search_sticker` 查找图片、使用 `send_sticker` 发送图片。

## 10. 视觉资源与主控生图

### 10.1 资源配置

```json
{
  "ui_assets_config": {
    "background_source_mode": "local-first",
    "portrait_source_mode": "local-first",
    "runtime_image_generation_enabled": false,
    "local_background_assets": [
      "assets/scenes/start.webp"
    ],
    "local_scene_backgrounds": {
      "书信铺": ["assets/scenes/letter-shop.webp"],
      "旧码头": ["assets/scenes/old-harbor.webp"]
    }
  }
}
```

角色的 `portrait_assets` 和 `avatar_asset` 同样使用 `assets/...` 路径。上传或导入后，资源由宿主注册到世界资源库；HTML 使用快照中返回的路径或 URL，不写本机绝对路径。

### 10.2 生成背景与立绘

主控生图统一开关为：

```json
{
  "ui_assets_config": {
    "runtime_image_generation_enabled": true
  }
}
```

同时授权两个专用工具：

```json
{
  "allowed_mcp_tool_ids": [
    "mcp-tool-background-generation",
    "mcp-tool-portrait-generation"
  ]
}
```

工具只对世界主控暴露：

| 模型工具 | 必填参数 |
|---|---|
| `generate_background` | `name`、`prompt` |
| `generate_portrait` | `character_name`、`name`、`prompt` |

`name` 是不含扩展名的简短语义图片名，例如 `雾中的旧码头` 或 `向导-雨夜`。落盘前会清理非法文件名字符，并使用 `{kind}-{name}-{无连字符 UUID}` 命名：

```text
background-雾中的旧码头-<UUID>.png
portrait-向导-雨夜-<UUID>.png
```

工具返回 `status: "accepted"` 只表示请求已接受，实际生成、落盘和资源登记由后续资源流程完成。

### 10.3 使用已有图片

已有图片的选择不依赖生图模型，也不依赖生图开关是否开启。只要 `change_scene` 获得授权，主控就可以从视觉资源目录选择：

- `background_asset_path`：世界背景清单中的精确路径。
- `character_portraits`：角色名到该角色立绘清单中精确路径的映射。

只换图时保持当前场景名。主控会同时收到可用背景、角色和立绘的文字目录，因此仅凭文本即可选择合适的已有资源。

## 11. 永久记忆与 OAG

### 11.1 记忆模式

| 模式 | 模型上下文 |
|---|---|
| `history` | 按消息观众隔离的近期可见对话 |
| `embedding` | 近期对话 + 关键词/向量召回 + 已生成的固定桶总结 |
| `oag` | 近期对话 + 语义召回 + OAG 可见子图投影 |

原始事件永久保存在本地。永久存储不等于把全部历史发送给模型；每回合只组装有界上下文。总结不会删除原始事件。

- 私聊与耳语只进入说话人和指定收件人的上下文。
- 场景切换不会把旧场景输入写进新名册。
- 固定桶总结默认每 10 回合一个桶，按场景拆条。
- OAG 与关键词/向量召回互补，不替代历史对话与总结。

### 11.2 本体文件

OAG 对象类型、属性和关系由世界包定义，不按题材硬编码。

`world/ontology.json`：

```json
{
  "object_types": [
    {
      "key": "character",
      "label": "人物",
      "actor": true,
      "platform_role": "character",
      "attributes": [
        {
          "key": "occupation",
          "label": "职业",
          "value_type": "string",
          "required": false,
          "default": "",
          "enum_options": [],
          "functional": true,
          "temporal": true
        }
      ]
    },
    {
      "key": "organization",
      "label": "组织",
      "actor": false,
      "platform_role": "",
      "attributes": [
        {
          "key": "influence",
          "label": "影响力",
          "value_type": "string",
          "required": false,
          "default": "",
          "enum_options": [],
          "functional": true,
          "temporal": true
        }
      ]
    },
    {
      "key": "location",
      "label": "地点",
      "actor": false,
      "platform_role": "location",
      "attributes": [
        {
          "key": "status",
          "label": "当前状态",
          "value_type": "string",
          "required": false,
          "default": "开放",
          "enum_options": [],
          "functional": true,
          "temporal": true
        }
      ]
    }
  ],
  "link_types": [
    {
      "key": "member_of",
      "label": "所属",
      "domain": ["character"],
      "range": ["organization"],
      "functional": false,
      "symmetric": false,
      "transitive": false,
      "temporal": true,
      "inverse": "has_member"
    },
    {
      "key": "has_member",
      "label": "拥有成员",
      "domain": ["organization"],
      "range": ["character"],
      "functional": false,
      "symmetric": false,
      "transitive": false,
      "temporal": true,
      "inverse": "member_of"
    }
  ],
  "character_object_type": "character",
  "location_object_type": "location"
}
```

`value_type` 支持 `string`、`number`、`boolean`、`enum`、`list`、`json`。属性可声明 `required`、`default`、`enum_options`、`functional`、`temporal`。关系可声明端点类型、函数性、对称性、传递性、时态和反向关系。

`scene`、`event`、`memory`、`document` 是引擎保留类型。

### 11.3 Canon 对象与关系

`world/objects.json`：

```json
{
  "objects": [
    {
      "object_type": "organization",
      "canonical_key": "fogport-guild",
      "name": "雾港行会",
      "aliases": ["行会"],
      "attributes": {
        "influence": "高"
      }
    },
    {
      "object_type": "location",
      "canonical_key": "old-harbor",
      "name": "旧码头",
      "aliases": ["码头"],
      "attributes": {
        "status": "夜间封锁"
      }
    }
  ],
  "links": []
}
```

`canonical_key` 是世界内稳定键，不使用运行时 UUID。角色和地图地点通过 `character_object_type`、`location_object_type` 与平台状态绑定。导入同名世界时，界面会先展示本体、对象和关系的新增、修改、退休差异，确认后才写数据库。

### 11.4 角色看到什么

OAG 先裁剪每个 actor 的可见子图，再生成投影。角色只能看到：

- 当前场景围栏内的实体和关系。
- 自己知道的事实与事件。
- 与当前输入相关的实体和多跳关系。
- 自己的记忆投影。

角色不会收到内部 ID、完整数据库、预算、trace 或隐藏事实。世界主控与调试视图可以使用更大范围，但角色投影仍按知识边界裁剪。

OAG 模式下，导演与普通角色可获得只读 `oag_query` 工具，用于实体解析、多跳遍历、聚合、否定、知情和时间线查询。世界、存档、actor 和当前回合由宿主固定，模型不能自行越权。

## 12. 导入、导出与调试

### 12.1 导入前检查

- ZIP 根目录直接包含 `manifest.json`。
- format 为 `dream-world-package`，version 为 `10`。
- 桌面与移动 HTML 都存在。
- 每个角色都在 `character_files` 中登记。
- 世界与角色的必填键齐全。
- 所有 manifest 路径真实存在。
- 所有 `assets/...` 引用都已登记且文件存在。
- Prompt scope 只使用 `director`、`character`、`both`。
- 存储或逻辑世界声明 `supports_world_storage`。
- 每个 logic handler 都能从 UI、事件或角色工具到达。
- 没有把核心状态复制到多套存储。
- OAG 本体、对象与关系能够通过校验。

### 12.2 导出内容

导出包包含：

- 世界定义与开场状态。
- 角色文件。
- 桌面与移动 HTML/CSS。
- 世界包引用的视觉资源。
- 知识库与图库声明。
- 沙箱逻辑。
- 授权引用的内嵌 MCP 工具。
- OAG 本体与 Canon。

导出不包含：

- 玩家会话与消息。
- 用户 records 与 KV。
- 向量、事实、记忆与总结区间。
- API key、MCP 凭据和本地绝对路径。

### 12.3 调试

在世界编辑器中先检查 UI 文档、桌面/移动 bundle、存储与逻辑配置。进入存档后，通过调试页检查：

- 最终发送给模型的完整 Prompt。
- 近期对话、语义召回、总结和 OAG 投影来源。
- 工具能力、调用参数和返回结果。
- 主控 JSON 解析与属性写回。
- 场景、背景和立绘解析结果。
- HTML iframe 与 SDK 动作错误。

Prompt 预览不能代替真实模型验证。发布前应在桌面与移动端各走一遍开场、普通回合、交互回答、场景切换、存档分支和失败重试。

## 13. 最小交付流程

1. 用世界编辑器创建世界，确定 `world_sim` 或 `agent_chat`。
2. 写世界背景、开场和角色，不提前投放后期人物。
3. 声明核心属性与背包，在主控提示词中明确写回规则。
4. 制作桌面与移动 HTML，使用 `world` SDK 渲染快照并提交动作。
5. 按需添加 KV、records、logic.js 和平台能力。
6. 配置主控工具白名单、交互类型与提示词模块。
7. 上传背景和立绘，或启用两个专用生图工具。
8. 按需添加知识库、图库与 OAG 文件。
9. 导出 ZIP，重新导入并检查资源重映射与 OAG 差异。
10. 在桌面和移动端验证完整游戏循环后发布。

## 14. 发布前检查表

- [ ] 桌面与移动端都有完整 HTML，不是同一页面缩放。
- [ ] 聊天、输入、状态入口和返回路径都可用。
- [ ] 移动端没有重复安全区或键盘 padding。
- [ ] 模型文本使用安全 DOM API 渲染。
- [ ] 玩家交互会形成真实玩家消息并启动下一回合。
- [ ] 场景变化通过 `change_scene`，属性变化通过结构化写回。
- [ ] 每个持久化值都有唯一写入者和明确消费方。
- [ ] 每个工具都有授权，白名单 ID 正确。
- [ ] 关闭生图后，主控仍能用已有背景与立绘。
- [ ] 生图工具使用语义 `name`，资源登记成功。
- [ ] 所有 `assets/...` 引用都对应真实文件。
- [ ] 角色只看到自己有权知道的记忆、知识和 OAG 事实。
- [ ] 包内没有凭据、会话数据和本机绝对路径。
- [ ] ZIP 根目录直接包含 `manifest.json`。
