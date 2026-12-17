# 两种交付样例

学选择与取舍，不套用示例的画风、时长、角色或模型语法。

## 纯文本，有切镜

用户剧本为《未被选择的动作》。少女在雨后奔跑，能看见自己下一步的多种可能。她放弃保持鞋子干净的路线，主动踩进水里。15 秒，无对白。用向前出现的草稿区分预见和拖影。

```text
Timed director shot list for this video.

FORMAT
15 seconds, 16:9, four shots with three hard cuts. Hand-drawn 2D animation. A runner sees two ways around a puddle and invents a third.

LOOK AND RULE
An empty pedestrian arcade after rain. Late sun cuts across damp ochre tiles. Fine ink, two flat shadow values. Mira has a blunt black bob, an ivory windbreaker and bright red sneakers. She runs screen-left to screen-right. Only the real Mira has solid color, a reflection and audible footsteps.
A possible move appears ahead of her as a stationary blue pencil key pose, with loose construction circles at the joints. Each pose stays pinned to one spot on the ground. When she reaches a pose, her inked silhouette fits it for an instant and the guide vanishes. Rejected drawings rub away like pencil on paper.

SHOTS
0–3 s — Low lateral tracking. A blue outline of a shoe is already hovering just above a dry tile on the right. Her red shoe enters from the left, fits that outline and lands with a squeak. Track forward to the next pencilled footfall. The tile ends at a broad puddle.
3–7 s — Hard cut to a high three-quarter wide. A yellow handrail marks the far side. Two blue poses appear ahead at once. One balances on the narrow dry edge by the rail. The other is airborne, stretching clear across the puddle. The real girl shortens her stride at the near edge. Hold long enough to see both options.
7–10 s — Hard cut to her profile at knee height, reflected in the water. Her gaze drops to her own reflection. A grin. Both blue drawings erase from the feet up. She bends her knees and springs forward, feet together.
10–15 s — Hard cut to a locked wide from the original side. Both red shoes land together in the middle of the puddle. A crown of white water breaks the reflection. She comes up laughing silently. As the water settles, a single small blue outline of a raised heel appears just ahead. Hold before the next stomp.

SOUND
Dry graphite strokes just before each prediction. Two quiet eraser strokes, a breath of silence, one outsized splash, then drops tapping the handrail. No music, dialogue or screen text.
```

## 带素材，受限输入，一镜到底

假设用户提供了角色转面图、车站场景图和合格首帧，入口只接收一张起始图。角色转面图中的橙色发夹、场景图中的窗和时钟已在首帧中出现。剧本要求 10 秒连续表演，女人放弃追车，给母亲打电话。台词必须保留原文。

操作说明示例：将 platform-start.png 放在首帧槽。lin-turnaround.png 只参考造型，hall.jpg 只参考场地，两者都已写入正文，无需作为生成输入。这里的文件名与内容均为示例。

```text
Timed director shot list for this video.

FORMAT
10 seconds, 16:9. One continuous live-action shot. Begin exactly on the supplied opening frame. Natural station sound, no score or subtitles.

OPENING AND SPACE
Lin, a woman in a navy raincoat with an orange clip above her left ear, stands in left profile facing the departing train to screen-left. A black phone is already in her right hand at waist height. Keep the station clock above the far window and the bench to her right. Cool overcast light through the glass.

ONE TAKE
0–3 s — Continue from the opening pose. Lin takes one hurried step left. Track beside her at shoulder height. A stripe of light from the last carriage slides across her cheek and off it. Her second step stalls.
3–6 s — The camera drifts a little farther left before settling. Her grip on the phone loosens. She looks down and taps once with her right thumb, keeping the screen turned toward her. The wheels fade beneath a single ring tone.
6–10 s — She brings the phone to her right ear. Stay on her left profile. A faint click. Her shoulders drop and she says quietly in Mandarin, “妈，我今天不走了。” Hold her listening face through the end.

KEEP
No reverse angle or inserts. The voice at the other end remains unheard.
```

如用户实际提供的是额外参考输入和经过确认的标签，按其接口替换操作说明并将对应标记放在角色、场景或动作首次出现处。若没有起始图，删除首帧指令，用明确的画面描述开场。
