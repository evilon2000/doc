# DJI Cloud API Loudspeaker Related Q&A Transcript (上云API)

- Generated at (UTC): 2026-03-06 05:49:24Z
- Category ID: 900001352083
- Match rule: title contains 喊话器 / TTS / drc_speaker / 探照灯 / speaker
- Article count: 17

## 1. 上云API如何识别喊话器

- Article ID: `54933668177049`
- Section: `上云API对接PSDK`
- Updated At: `2026-02-06T06:35:25Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/54933668177049

### Body Transcript

目前只有机场上云支持接入喊话器并远程调用
机场1,2仅支持三方喊话器，机场3支持三方和dji官方喊话器
喊话器是否接入可以通过监听无人机state上报的psdk相关参数，若未上报相关参数，可以尝试重启飞机或者重新插拔喊话器

### Comment Transcript

暂无评论
---

## 2. 上云API对接喊话器时序图

- Article ID: `24666651084825`
- Section: `上云API对接PSDK`
- Updated At: `2026-01-27T08:28:59Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/24666651084825

### Body Transcript

暂无评论

### Comment Transcript

1. `[author_id=10846325548]` `2026-01-27T08:28:59Z`

是否支持实时播放，就是边录制边播放？

2. `[author_id=13117713860249]` `2024-04-07T09:11:30Z`

请问每一次录音喊话都要先设置播放模式和音量，然后才speaker_audio_play_start吗？

---

## 3. M400支持喊话器吗

- Article ID: `53801117406617`
- Section: `上云API对接PSDK`
- Updated At: `2025-12-30T09:43:23Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/53801117406617

### Body Transcript

M400不支持喊话器，pilot上云的设备都不支持PSDK等外接设备

### Comment Transcript

暂无评论
---

## 4. 喊话器的work_mode和system_state字段详解

- Article ID: `52984517641113`
- Section: `上云API对接PSDK`
- Updated At: `2025-12-03T03:26:11Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/52984517641113

### Body Transcript

work_mode :

|  
| 0X00
| TTS模式（负载）

|  
| 0X01
| 录音喊话模式

|  
| 0X02
| TTS模式（APP）

|  
| 0X03
| 对讲机模式（暂不支持）

|  
| 0X04
| 实时喊话模式（即录即播模式）

|  
| 0x05
| 边传边播模式

system_state:

|  
| 0X00
| 空闲中

|  
| 0X01
| 传输中

|  
| 0X02
| 播放中

|  
| 0X03
| 异常中

|  
| 0X04
| 文本转换中（仅针对于TTS）

|  
| 0X05
| 边传边播中

### Comment Transcript

暂无评论
---

## 5. 上云如何接入机场3的大疆探照灯

- Article ID: `45298845605145`
- Section: `机场上云常见问题及排障方案`
- Updated At: `2025-11-21T09:31:43Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/45298845605145

### Body Transcript

目前探照灯的使用需要进入drc链路

1.调用drc_mode_enter进入指令飞行控制模式

2.成功进入指令飞行模式后，需要以1hz的频率持续下发heart_beat维持drc连接

 

探照灯功能需要drc链路稳定，可以监听thing/product/{gateway_sn}/drc/up看高频osd是否有在持续上报，持续上报说明drc链路稳定。

也可以跳转下面文档排查drc链路是否稳定：怎么判断DRC链接状态

 

 

3.监听drc_psdk_state_info获取psdk状态信息上报，拿到探照灯的psdk_index（drc_psdk_state_info这个报文在连上drc，会立即上报一次，也可以通过drc_initial_state_subscribe主动获取）

 

4.调用drc_light_mode_set设置探照灯模式

### Comment Transcript

1. `[author_id=37224926899225]` `2025-11-21T09:31:43Z`

thing/product/{gateway_sn}/events 是第三方负载的

/drc/up是大疆官方负载

2. `[author_id=29809825344025]` `2025-04-14T09:07:47Z`

你好，你们上云api文档中，关于psdk信息的上报写的主题都是thing/product/{gateway_sn}/events，我看你这个帖子里面用的又是/drc/up，所以哪个是准确的

---

## 6. 喊话器功能中的psdk-ui资源包是什么？

- Article ID: `30234330191385`
- Section: `上云API对接PSDK`
- Updated At: `2025-10-16T15:11:15Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/30234330191385

### Body Transcript

psdk-ui资源包是喊话器内部自带的，包含喊话器展示的一些图标信息。每个厂家通过PSDK实现的喊话器，可以提供不同的psdk-ui资源包。如：可以在psdk-ui资源包提供相关厂家的专有标识等。

- 无人机安装喊话器，并通过机场上云后，机场会请求云端获取资源上传凭证。

- 机场获取到上传凭证后，会上传到指定的对象存储中。

- 机场上传成功后，会通过psdk-ui资源包上传结果上报给云端。云端通过上报信息可以从对象存储中获取到psdk-ui资源。

### Comment Transcript

1. `[author_id=45172722154521]` `2025-10-16T15:11:15Z`

上云通过 psdk控制喊话器，网关是不是必须是机场，遥控器可以吗

---

## 7. 机场3 探照灯的 左右微调功能

- Article ID: `50166864785305`
- Section: `上云API 系列文档`
- Updated At: `2025-08-27T09:39:05Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/50166864785305

### Body Transcript

Q：我在进行探照灯的左右微调功能的时候，调整数据时发现，设置的值与我预期的效果是不符的，例如，当前的右侧值为0.1，我发送一个 0 的信令，saved参数为保存true,但值不会发生变化，我在发送一个0.9的信令，值又会变成2.8，请问具体的操作流程正确是怎样的？saved的使用场景是怎样的？
A：逻辑; saved的作用，是生效出发条件，防止用户频繁点击后写探照灯flash，输入的left_value（0.9）是步长，即要加多少，最后saved，即累积计算完写到flash里
返回2.8 是天空返回值的，按照这个逻辑，跳变到2.8 不合理，第一个合理
 
因为0.1+0=0.1，没有改变是对的。2.8这个需确认在下发之前是不是1.9了

### Comment Transcript

暂无评论
---

## 8. drc_speaker_tts_set中volume和drc_speaker_play_volume_set中的play_volume 有什么区别？

- Article ID: `49783118350233`
- Section: `上云API对接PSDK`
- Updated At: `2025-08-14T04:27:23Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/49783118350233-drc-speaker-tts-set%E4%B8%ADvolume%E5%92%8Cdrc-speaker-play-volume-set%E4%B8%AD%E7%9A%84play-volume-%E6%9C%89%E4%BB%80%E4%B9%88%E5%8C%BA%E5%88%AB

### Body Transcript

tts设置的是tts文本转换的参数配置，drc_speaker_play_volume_set是配置的喊话器的播放音量

### Comment Transcript

暂无评论
---

## 9. 机场3 探照灯的 左右微调功能

- Article ID: `49378481637529`
- Section: `指令飞行`
- Updated At: `2025-07-31T09:34:39Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/49378481637529

### Body Transcript

例如，当前的右侧值为0.1，我发送一个 0 的信令，saved参数为保存true,但值不会发生变化。发送一个0.9的信令，值会变成1
探照灯的左右微调功能逻辑; saved的作用，是生效出发条件，防止用户频繁点击后写探照灯flash，输入的left_value（0.9）是步长，即要加多少，最后saved，即累积计算完写到flash里

### Comment Transcript

暂无评论
---

## 10. 探照灯drc_light_fine_tuning_set中的saved作用

- Article ID: `49167232456985`
- Section: `远程控制`
- Updated At: `2025-07-24T07:17:16Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/49167232456985

### Body Transcript

作用是否把当前设置保存为持久配置。
saved: false 当前飞行中生效，重启后失效 
saved: true 保存设置，设备下次重启也按此运行

### Comment Transcript

暂无评论
---

## 11. 机场2代是否支持LP20探照灯？

- Article ID: `48997477301785`
- Section: `设备管理`
- Updated At: `2025-07-18T11:02:45Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/48997477301785

### Body Transcript

机场2代暂时不支持接入探照灯。

### Comment Transcript

暂无评论
---

## 12. 上云psdk功能模块和远程控制模块里的喊话器功能有什么区别？

- Article ID: `44419059127705`
- Section: `上云API开发须知`
- Updated At: `2025-07-01T03:06:49Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/44419059127705

### Body Transcript

psdk功能模块：支持在普通链路使用，无需进入drc链路（大疆自研和三方协议都支持）
远程控制模块：topic里带drc和以drc为前缀的method都需要进入drc链路调用，优点在于响应更快（仅大疆设备支持）

### Comment Transcript

1. `[author_id=18298338310681]` `2025-07-01T03:06:49Z`

那psdk功能,, 是可以在航线飞行过程中使用,
远程控制模块的,在进入drc是否必须暂停航线飞行, 再控制?

---

## 13. 关于机场3在远程控制模块内的喊话器和探照灯使用

- Article ID: `44380853318937`
- Section: `上云API对接PSDK`
- Updated At: `2025-05-16T07:11:39Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/44380853318937

### Body Transcript

1.seq需要遵循递增的规则

2.无需连续下发，单次触发即可

3.需要进入drc链路才能下发

4.大疆自带探照灯的group恒为0

5.喊话器文件名最大为32字符

6.大疆喊话器可以使用psdk功能模块和远程控制模块的喊话器API，三方喊话器只能使用psdk功能模块的API

7.md5要求32个字符

### Comment Transcript

1. `[author_id=39941549854489]` `2025-05-16T07:11:39Z`

三方探照灯使用哪个模块的api可以接入？

---

## 14. 上云API无法使用喊话器怎么排查

- Article ID: `39517005434265`
- Section: `上云API对接PSDK`
- Updated At: `2024-12-13T08:25:01Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/39517005434265

### Body Transcript

1.PSDK版本问题：上云使用喊话器要求PSDK3.6及以上

2.音量问题：调用speaker_play_volume_set将音量调到最大

3.文件问题：上云目前只支持文本格式和PCM文件（文本字符限制：1000个字符（汉字算一个字符），pcm最大3min）

4.喊话器问题：咨询喊话器商家是否支持以上两种格式进行播放

5.网络问题：网络不稳定导致接口丢包

### Comment Transcript

暂无评论
---

## 15. 上云API支持喊话器，psdk_index的命名规则是什么？

- Article ID: `24666752048793`
- Section: `上云API对接PSDK`
- Updated At: `2024-08-24T02:41:32Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/24666752048793

### Body Transcript

psdk_index对应产品支持中的gimbalindex。

### Comment Transcript

暂无评论
---

## 16. 上云API-开始播放TTS文本-参数说明

- Article ID: `24934041345561`
- Section: `上云API对接PSDK`
- Updated At: `2023-11-07T12:32:56Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/24934041345561

### Body Transcript

文件名就是一个字符串，没有路径后缀，只是一个标识的字段。

MD5只和文本内容有关(和文件名无关)

### Comment Transcript

暂无评论
---

## 17. 上云API 1.7支持哪些喊话器

- Article ID: `23437942309529`
- Section: `其他`
- Updated At: `2023-09-27T09:00:23Z`
- URL: https://sdk-forum.dji.net/hc/zh-cn/articles/23437942309529

### Body Transcript

只要第三方喊话器支持PSDK并升级到PSDK3.6就可以支持。

### Comment Transcript

暂无评论
---
