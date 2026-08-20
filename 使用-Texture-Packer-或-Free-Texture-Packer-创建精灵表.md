点击左侧的某个精灵表，然后双击右侧的特定精灵：

在新窗口中，点击 Options，然后点击 Save sprite as image：

---

精灵动画主要在数据库 JSON 文件中设置，例如：interactable_objects_db.json、npc_db.json 和 misc_animations_db.json。以 NPC 为例，它可以有多个动作（action），每个动作可以有多个动画（animation）。目前，每个动作应有自己的精灵表文件（JSON 文件和精灵图像）。

按定义，动作是一组动画的集合，动画是一组帧的集合。对于 NPC，"walk"（行走）可以是一个动作，包含多个动画如 up、down、right、left 等，每个动画有特定数量的帧。

数据库文件中的示例：

```json
"actions": {
    "walk": {
        "spritesheet": {
            "json": "assets/images/spritesheets/main_chars/isaac_walk.json",
            "image": "assets/images/spritesheets/main_chars/isaac_walk.png"
        },
        "animations": [
            "down",
            "up",
            "left",
            "right",
            "down_left",
            "down_right",
            "up_left",
            "up_right"
        ],
        "frames_count": 6,
        "frame_rate": 8
    }
}
```

上述示例中，walk 动作有多个动画，每个方向一个。所有动画都有 6 帧，帧率为每秒 8 帧。默认情况下，动画会无限循环。

---

但有时我们可能希望为每个动画单独设置不同参数，这时可以不使用单一数值，而是为 frames_count、frame_rate 或 loop 设置一个数组。数组的索引需要与 animations 属性中动画的索引一一对应。

以下是“冰冻”（Frost）灵力的可交互对象示例，包含一个水潭（pool）和一个冰柱（pillar）：

```json
"actions": {
    "frost_pool": {
        "animations": ["pool", "pillar"],
        "frame_rate": [5, 8],
        "frames_count": [2, 6],
        "loop": [true, false],
        "spritesheet": {
            "image": "assets/images/interactable_objects/psynergy_frost.png",
            "json": "assets/images/interactable_objects/psynergy_frost.json"
        }
    }
}
```

水潭动画（pool）有 2 帧，帧率 5，会循环；而冰柱动画（pillar）有 6 帧，帧率 8，不循环。这里的冰柱动画用于水潭结冰变成冰柱的过程。

---

如果你需要更精细的控制，还可以设置逐帧帧率，即不为动画设置一个数字，而是设置一个数组。

“生长”（Growth）灵力的嫩芽示例：

```json
"actions": {
    "growth": {
        "animations": ["sprout", "growing", "no_target"],
        "frame_rate": [[0.4, 2], 8, 10],
        "frames_count": [2, 6, 7],
        "loop": [true, false, false],
        "spritesheet": {
            "image": "assets/images/interactable_objects/psynergy_growth.png",
            "json": "assets/images/interactable_objects/psynergy_growth.json"
        }
    }
}
```

其中，“growing”和“no_target”动画分别有固定的帧率 8 和 10；而“sprout”动画有 2 帧，第一帧帧率为 0.4，第二帧为 2。