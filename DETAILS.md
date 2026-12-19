# 每日健身视频全细节执行手册（照抄执行，禁止临场发挥）

## 0. 开工前
- 先读本仓库 README.md + ISSUES.md + 本文件，再动手。
- 分工：6.3(tokenfree gpt-6.3-astra, key文件GPT.txt, 带浏览器UA, https://api.tokenfree.dev/v1/chat/completions)分析参数检测；Claude(apikey.fan haiku-4-5 helper)写全部提示词；Muse只调用验收记账合并填发布页。
- 余额先查：apikey.fan、tokenfree页面余额、Grok官方。失败调用也记账。

## 1. 人物锁（每帧核）
180cm弱女子，腿91.5cm占50.83%，肩宽39cm，腰臀比0.65-0.70，ass丰满圆润不过，散发长黑发，细软手臂无肌肉线条无血管，背柔，皮肤美颜平滑无坑，平底运动鞋，全程背影零正面。身材唯一标准云盘model180背面(model180-back-hd.png)，ass体积参考ai-pose P007 low(img/full_sexy_P007_low.png)只取曲线不取姿势。

## 2. 场景参数（6.3定版，换场景先迭代3次）
杠下沿240cm，杠中心241.6cm，黄杠直径3.2cm净长114cm，蓝柱中心距124cm柱径10cm双柱外宽134cm柱高253cm固定盘直径24cm，握距54cm，直臂悬垂离地17.6cm。相机正后方离地75cm距人400cm，人物中轴X50%，左右柱X24.4%/75.6%，人物占高58-61%。老松40-60年净高280cm冠宽140cm干径18cm花坛外径155cm高65cm含花坛345cm，松在杠后800cm右偏280cm，护栏120cm。整树入镜不裁，横杠水平，双柱平行等高接地。

## 3. 关键帧
香蕉3 tokenfree gemini-nano-banana-3，POST /v1/chat/completions图生图返回markdown base64，images接口404不用。双参考：图1场景构图竖屏，图2 P007 low。Claude提示词验收点：衣服款式颜色写对、相机离地75cm不是75度、竖屏9:16、站杠下双臂下垂准备起跳杠高于指尖。输出756x1344左右。新文件名带时间。验收：放大看ass/腿/臂/鞋/杠高/柱接地/老松整树/机位低。peiru点头才跑视频，不过自己返工不发定版。

## 4. 段1上杠（5秒）
Grok官方API POST https://api.x.ai/v1/videos/generations 模型grok-imagine-video-1.5 720p5秒$0.71，key文件grok____-api.txt不回显。apikey.fan网关同价但会503。Claude I2V提示词只写运动：站定测高深呼吸→摆臂小跳抓杠→悬空轻晃→直臂悬垂停住，背影零正面固定低机位。抽帧1fps验收动作顺序，尾帧抽jpg备用。

## 5. 段2拉杠（5秒，禁用10秒）
tokenfree造片工厂 muse-video-2.0，POST https://creative.tokenfree.dev/v1/videos，Bearer key在连接器custom.tokenfree-zaopian，helper tokenfree_zaopian_video.py generate <首帧HTTPS URL> <prompt> <out> --model muse-video-2.0 --duration 5。首帧尾帧图先上传Muse内置存储取HTTPS URL，base64被忽略。轮询GET /v1/videos/{id}，done后curl下载(urllib断)。时间轴写进提示词：0-1.5第一拉完整慢放下，1.5-3第二拉更慢吃力，3-4第三个半程卡住手抖腿乱蹬上不去，4-4.5松手落地膝软，4.5-5弯腰手撑大腿喘。提示词首句保同一人衣服场景不变。抽帧2fps数个数，第三个不清晰如实报不自称pass。

## 6. 合并混音（ffmpeg参数照抄）
视频concat段1+段2，720x1280 24fps，删元数据-map_metadata -1。
BGM bgm-drum126.mp3 Trap Electro Vibes Mixkit126 139BPM，从10秒取，0-0.3s volume1.2重鼓钩子，0.3-5s 0.75，5-8.2s 0.55，8.05s起0.15秒淡出抽空。
呼吸breath-clean.mp3三层：b1 atrim0.8:2.2 volume24dB adelay5300，b2 atrim1.2:2.6 volume28dB adelay6800，b3 atrim0.8:3.0 volume32dB compressor adelay7900；每层highpass=f=120,afftdn=nf=-20。
amix后alimiter0.89，loudnorm I=-16 TP=-1 LRA=11，AAC192k。逐秒volumedetect实测：开头约-19dB，拉杠段呼吸递进，最后一秒约-18dB，无静音尾。钢琴全程禁用。

## 7. 封面标题
封面1080x1440，弯腰帧或悬垂帧，两行大字白/黄描边：上行换了衣服/换了地方，下行还是2个半？字体NotoSerifCJK-Bold。标题真实细节：换了衣服换了地方，还是2个半。话题5个#拉杠 #180女生 #女生健身 #新手健身 #每天进步一点点。合集健身逐集。

## 8. 发布门（逐项打勾才叫peiru）
预览能播、标题话题封面合集齐、横封面提示留意、自主声明peiru选、助手填页peiru点发、不替不声明发布、没挂车就称流量测试、总粉不等于有效粉。

## 9. 成本账
段1 $0.71，段2 muse2.0约0.03/s截图价实际扣费核账，Claude提示词每次400-1000 tokens，香蕉3/6.3 tokenfree余额扣。失败/审核/503/429都记。
