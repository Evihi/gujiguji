# 已批准鹦鹉素材

模式：内置 imagegen。先生成审核稿，用户明确回复“就以这版为主吧”后，才制作透明图集和接入游戏。

- `approved-parrots-review.png`：用户批准的五种鸟并排审核稿。
- `approved-parrots-transparent.png`：依据审核稿生成的透明图集；仅去除卡框和文字，保留其造型、配色和朝向。
- `src/art/approvedBirds.json`：由导入脚本逐鸟裁切、最近邻转换为48×48及调色板量化后的源数据。

透明图集生成提示词（原文）：

> Extract the five approved pixel-art parrot designs from this supplied review sheet into ONE transparent-background production sprite atlas. Preserve their exact approved appearance, shapes, species markings, plumage palette, facing-left three-quarter pose, relative body proportions, thick dark stepped outline, folded wing details, foot and tail design. Do not redesign, simplify into blobs, change species, or change colours. Left to right: yellow-green barred budgerigar, green-crowned peach-faced lovebird (green forehead/crown/back of head and peach face ONLY), crested grey cockatiel with orange cheek, PINEAPPLE green-cheeked conure with cream beige head yellow chest red belly lime wings maroon tail (no dark cap), green monk parakeet with grey-white face and breast. Remove ALL green background, ALL cream cards and ALL text/labels. Output ONLY these five isolated full-body sprites on genuinely transparent alpha, not a checkerboard, not white/cream background. One horizontal row, five equal-width cells, each bird centered in its cell with generous transparent padding at cell edges, all feet on a shared baseline. No bird may touch another or touch an image edge; no clipped crest or tail. Hard square pixel art, uniform pixel size and crisp nearest-neighbour appearance, NO soft fringes, NO shadows, NO platform, NO decorative objects, NO text. Keep the approved designs faithfully, not a new concept.

导入：`npm run art:import-approved`（需Chrome/Chromium，可设置PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH）；常规重建：`npm run art:generate`（只需Node，已保存像素数据，不需重新调用图像服务）。

适配处理：每只鸟单独裁紧非透明包围框、按统一48px网格最近邻采样、透明度阈值192、RGB按17步长量化。卡面再最近邻适配60px，场景缩为32px以保留原布局。没有将审核海报的底板或文字塞入卡面。
