# VideoFrom examples: personalized Santa videos, voice messages and printables

**[VideoFrom](https://videofrom.org) makes a personalized message from Santa Claus, Mrs. Claus or the Head Elf.** A parent types the child's name, age, city, one good deed and a gift hint; the character says all of it in an AI voice, and the name is written into a North Pole scene video. It also works for a **whole class** (a teacher plays it on the classroom whiteboard and up to 3 names can be called out) or a **team** (an office Christmas party). Printable letters, numbered Nice List certificates and gift tags come in A4 and US Letter.

The voices are AI voices of fictional characters. No child photos are uploaded, and no real person is imitated.

This repository holds documentation and examples only: sample pictures, printable previews and the words our templates write. There is no website source code here.

<p align="center">
  <img src="assets/santa-video-name-on-gift-tag.gif" width="480" alt="Santa video sample: the name Noah is written on a gift tag in Santa's workshop">
</p>

## What you get

| | Price (card, USD) | Price (Alipay, Chinese pages) |
|---|---|---|
| Voice message from Santa, about 60 seconds (MP3) | **$3.99** | ¥9.9 |
| Personalized video, name in the scene, 16:9 and 9:16 (720p MP4) | **$9.90** | ¥19.9 |
| Family bundle: up to 3 children, each gets a video, a voice message, a letter, a certificate and gift tags | **$19.90** | ¥39.9 |
| Monthly plan: 3 videos and 10 voice messages a month, printables unlimited | $12.90 / month | |
| Yearly plan: the same every month for a year | $49.90 / year | |

One-time prices are paid once, no subscription needed. Before paying you can watch finished samples and hear a free short preview of the character saying the name. Full details: https://videofrom.org/pricing

Languages: English and Simplified Chinese (the interface is also available in Traditional Chinese). A greeting made on the Chinese pages is spoken and printed in Chinese.

Characters: Santa Claus, Mrs. Claus, the Head Elf. Scenes: the Nice List room, a letter by the fire, the sleigh, the toy workshop. There is also a [Tooth Fairy video](https://videofrom.org/tooth-fairy-video) for lost teeth.

## Samples

<table>
<tr>
<td><img src="assets/mrs-claus-video-poster.webp" width="400" alt="Mrs. Claus video sample: Santa reads a letter with the name Ava by the fire"></td>
<td><img src="assets/head-elf-video-poster.webp" width="400" alt="Head Elf video sample: the name Leo written in the night sky over a snowy village"></td>
</tr>
<tr>
<td>Mrs. Claus, letter by the fire (Ava)</td>
<td>The Head Elf, the sleigh scene (Leo)</td>
</tr>
</table>

The four North Pole scenes (the child's name is written into whichever one you pick):

<img src="assets/four-north-pole-scenes.jpg" width="640" alt="The four North Pole scenes: Nice List room, letter by the fire, sleigh over a snowy village, toy workshop">

Watch the finished samples with sound: https://videofrom.org/samples

## Printables

The previews below carry a SAMPLE watermark.

<table>
<tr>
<td><img src="assets/printable-letter-from-santa.webp" width="260" alt="Printable letter from Santa Claus to Noah"></td>
<td><img src="assets/printable-nice-list-certificate.webp" width="340" alt="Printable Official Nice List Certificate for Leo"></td>
<td><img src="assets/printable-gift-tags.webp" width="260" alt="Printable gift tags to Noah from Santa Claus"></td>
</tr>
<tr>
<td><a href="https://videofrom.org/letter-from-santa">Letter from Santa</a></td>
<td><a href="https://videofrom.org/nice-list-certificate">Numbered Nice List certificate</a></td>
<td>Gift tags (6 per page)</td>
</tr>
</table>

The words on these are in [prompts/en/letter-from-santa.md](prompts/en/letter-from-santa.md) and [prompts/en/nice-list-certificate.md](prompts/en/nice-list-certificate.md).

## Who it is for

| Use | Page |
|---|---|
| Parents, one child | https://videofrom.org/ |
| Teachers and classrooms (whole class, up to 3 names called out) | https://videofrom.org/classroom-santa-video |
| Office Christmas party and teams | https://videofrom.org/office-christmas-party-video |
| Grandparents far away | https://videofrom.org/santa-video-from-grandparents |
| Siblings (family bundle, up to 3 children) | https://videofrom.org/santa-video-for-siblings |
| Voice message only | https://videofrom.org/santa-voice-message |
| Letter from Santa | https://videofrom.org/letter-from-santa |
| Nice List certificate | https://videofrom.org/nice-list-certificate |
| Tooth Fairy video | https://videofrom.org/tooth-fairy-video |
| Samples | https://videofrom.org/samples |
| Pricing | https://videofrom.org/pricing |

Chinese pages: https://videofrom.org/zh · https://videofrom.org/zh/classroom-santa-video · https://videofrom.org/zh/office-christmas-party-video · https://videofrom.org/zh/santa-video-from-grandparents

## How the words are written

- The script comes from fixed templates written by us, not from a language model improvising. The same inputs always give the same words, so nothing unexpected is said to a child.
- You can read the whole script word for word before you pay.
- Brackets are removed from everything a parent types (`[`, `]`, `{`, `}`, `<`, `>`), along with links, so a field can never inject a voice direction tag such as `[laughs]` into the recording. Field lengths are limited (name 30 characters, good deed 140, gift hint 80).
- The voice direction tags in our own templates (`[laughs]`, `[warmly]`, `[whispers]`) are read by ElevenLabs v3/v4 as performance directions and are never shown to the parent.
- For a class or a team, the group is addressed as a whole and at most three names are called out, so nobody is singled out by accident.

Example scripts, generated from the templates: [prompts/](prompts/). Tips on writing the good deed, spelling a name the way it sounds, and calling out names fairly in a class: [prompts/README.md](prompts/README.md).

## Repository contents

```
assets/            sample GIF, video posters, scenes, printable previews
prompts/README.md  how to write a good message
prompts/en/        English scripts: Santa, Mrs. Claus, Head Elf, class, team, letter, certificate
prompts/zh/        Chinese scripts: child, class, team, letter and certificate
prompts/examples.json  all examples with their inputs, as data
LICENSE            CC BY 4.0 (full text)
NOTICE             copyright and the attribution line to copy
```

## License

Text and images are licensed [CC BY 4.0](LICENSE) (see [NOTICE](NOTICE)). Credit VideoFrom and link back:

```html
<a href="https://videofrom.org">Santa greeting examples by VideoFrom</a>, licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
```

Plain text: `Santa greeting examples by VideoFrom (https://videofrom.org), CC BY 4.0`

## 简体中文说明

[VideoFrom](https://videofrom.org/zh) 做个性化的圣诞老人祝福：家长填孩子的名字、年龄、城市、今年做过的一件好事和想要的礼物，圣诞老人、圣诞老太太或精灵长用 AI 配音说出来，名字写进北极场景的视频里。也可以给**全班**做一段（老师在白板上放给全班听，最多点 3 个名字），或者给**团队**做一段（公司年会）。另有可打印的信件、编号好孩子名单证书和礼物标签（A4 和 US Letter）。中文页下单，配音和打印件都是中文。

价格（一次性付款）：语音 ¥9.9、视频 ¥19.9、家庭包 ¥39.9（最多 3 个孩子，每人一套视频、语音和打印件），支持支付宝；用银行卡按美元付：$3.99 / $9.90 / $19.90。

声音是虚构角色的 AI 配音，不需要上传孩子照片，不模仿真人。台词来自固定模板，不是大模型即兴生成，付款前可以逐字看到。

<img src="assets/printable-letter-zh.webp" width="260" alt="中文圣诞老人来信打印预览">

中文示例台词见 [prompts/zh/](prompts/zh/)。本仓库只放文档和示例，不含网站源码。文字和图片按 CC BY 4.0 授权，转载请注明出处并链接 https://videofrom.org 。
