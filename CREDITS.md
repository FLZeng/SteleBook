# 第三方数据说明

## Unicode Unihan

检索映射来自 Unicode Consortium 的 Unihan 数据库：

- 数据文件：`Unihan_Variants.txt`
- 数据版本：18.0.0（文件日期：2026-07-31）
- 下载地址：https://www.unicode.org/Public/UCD/latest/ucd/Unihan.zip
- 字段说明：https://www.unicode.org/reports/tr38/
- 许可：https://www.unicode.org/license.txt

本项目使用 `kTraditionalVariant`、`kSimplifiedVariant` 处理繁简关系，使用 `kZVariant`、`kJapaneseOldVariant`、`kJapaneseNewVariant` 补充字形变体。仅保留能唯一归并到当前碑用字的连通分量；存在多个碑文归一字的冲突分量全部排除。生成结果位于 `steles/cao-quan-bei/data/search-aliases.json`，原始下载包不进入网页产物。

UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2026 Unicode, Inc.

NOTICE TO USER: Carefully read the following legal agreement. BY DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING DATA FILES, AND/OR SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

Permission is hereby granted, free of charge, to any person obtaining a copy of data files and any associated documentation (the "Data Files") or software and any associated documentation (the "Software") to deal in the Data Files or Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, and/or sell copies of the Data Files or Software, and to permit persons to whom the Data Files or Software are furnished to do so, provided that either (a) this copyright and permission notice appear with all copies of the Data Files or Software, or (b) this copyright and permission notice appear in associated Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF THIRD PARTY RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder shall not be used in advertising or otherwise to promote the sale, use or other dealings in these Data Files or Software without prior written authorization of the copyright holder.


## 史晨前后碑释文、拼音与检索映射

- 前碑行款参照故宫博物院著录的 17 行、行 36 字：https://www.dpm.org.cn/collection/impres/228527.html 。
- 前碑释文参照维基文库《史晨碑》及公开释文，按用户提供的册页与全拓图片校核为 526 字简体文本；敬空和行末余白不计入释字：https://zh.wikisource.org/wiki/史晨碑 。
- 后碑释文以同一来源为底本，按用户提供的 29 张册页与全拓逐格校核为 424 字简体文本，并按原碑 14 行记录坐标；敬空和段落余白不计入释字。
- 逐字拼音由 pypinyin 0.55.0 生成，并按碑语文境校订多音字、通假字和生僻字；运行页面不加载拼音库。项目：https://github.com/mozillazg/python-pinyin ，许可：MIT License。
- 繁体映射由 OpenCC s2t（opencc-python-reimplemented 0.1.7）生成，并合并本项目既有 Unihan 映射和碑刻异体、常见释文替代用字。项目：https://github.com/BYVoid/OpenCC ，许可：Apache License 2.0。
- 前后碑单字图与全拓图均由用户提供；全拓仅转换色彩模式和 WebP 编码，未裁切或修补碑面。


## Lenis

非线性滚轮缓动使用 Lenis 1.3.30：

- 项目：https://github.com/darkroomengineering/lenis
- 许可：MIT License

MIT License

Copyright (c) 2024 darkroom.engineering

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


## pinyin-pro

逐字拼音由 pinyin-pro 3.29.5 按释文语境生成，并对第 0163、0217、0385、0732 字进行语境校订。运行页面不加载 pinyin-pro 库，仅使用生成后的拼音数据。

- 项目：https://github.com/zh-lx/pinyin-pro
- 许可：MIT License

MIT License

Copyright (c) 2022-present zh-lx

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


## 宣纸质感背景照片

- 来源：用户提供的工作区文件 `xuan_paper.jpg`。
- 使用方式：按用户指示用作集字宣纸背景；未声明该图片的外部版权许可、产地或纸种。
- 处理：按 EXIF 信息校正方向，保留完整 1023 × 739 画面并转换为 WebP；未裁切，未添加纤维、斑点或其他纹理。
- 文件：`rubbing/xuan-paper.webp`；独立版离线导出使用 `data/xuan-paper.js` 中的同一图片数据。
