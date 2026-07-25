# WP13 — Siri Remote 播放/暂停实体键

基线：`main@4eb47983814231bd5b793c6b2af8ceb66f368a77`（WP12 v5 真机可用版）  
开发分支：`feature/siri-remote-play-pause`  
补丁：`patches/0011-wiliwili-tvos-play-pause.patch`

## 原有控制

wiliwili 的播放器公共快捷键通过 `ShortcutHelper::getVideoPause()` 注册，默认值是 `space`：

- 默认定义：`wiliwili/source/utils/config_helper.cpp`，`SHORTCUT_VIDEO_PAUSE = "space"`；
- 执行动作：`wiliwili/source/view/video_view.cpp`，调用 `togglePlay()`；
- 手柄 A/遥控器中心 Select 在 TV 模式中是上下文相关的焦点确认，不是始终直达播放/暂停。

## tvOS 事件链

WP12 v5 使用 UIKit press → SDL keyboard：

```text
Siri Remote Play/Pause
  → UIPressTypePlayPause
  → SDL_SCANCODE_PAUSE
  → BRLS_KBD_KEY_PAUSE
```

borealis 已支持 SDL/BRLS 的 Pause scancode，但 wiliwili 原本没有为该键注册播放器 action。

## 实现

`VideoView::registerCommonActions()` 抽取统一 `pauseFunc`，保留用户现有快捷键，并在 `TVOS` 下额外注册：

```cpp
BRLS_KBD_KEY_PAUSE → VideoView::togglePlay()
```

该 action 由所有普通视频、番剧、直播和 DLNA 播放 activity 复用；无需 OSD 聚焦。非 tvOS 平台不增加绑定。

## 验证清单

1. 播放中按 Siri Remote Play/Pause：立即暂停；
2. 再按一次：立即继续；
3. OSD 显示和隐藏时都有效；
4. 普通视频、番剧、直播至少各验证一次；
5. 中心 Select、四方向和 Menu 保持 WP12 v5 行为；
6. 蓝牙手柄及桌面 Space 快捷键不变。
