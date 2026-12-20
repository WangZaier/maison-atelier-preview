# 法式居所 · Blueprint

[打开图册](./index.html) · [俯视图](./plan.jpg) · [鸟瞰图](./doll.jpg) · [尺寸平面](./plan.svg) · [玄关柜立面与剖面](./entry.svg) · [上一版](../tour.html)

这套住宅按勾选的平面布置图建模。图册给出 24 个视角。点击房间名称选景，点击大图可看原幅并保存。每张原幅 3000 × 2250。点「原尺寸」可拖动查看布纹、线脚和砖缝。

[自由漫游](./walk/index.html) · 图册和全景都可以进入。WASD 或方向键行走，按住鼠标拖动转向，手机用左下摇杆和右侧画面。双击可直达的地面会自动向前走，按空格或点一下停步。点当前房间名选房，坐姿和站姿也可切换。按 H 隐藏或恢复工具，按 Home 回到选中的图册机位。在线漫游时，停下后复制地址即可分享站位和朝向。

漫游使用同一模型的网页网格、日夜两套 Cycles 光照和经相机深度核对的视角纹理。离开原机位后，遮挡、玻璃和高光会与离线效果图有差异。使用 [Three.js](https://threejs.org/) 和 [meshoptimizer](https://github.com/zeux/meshoptimizer) 加载压缩的 glTF，附[开源许可](./walk/LICENSE.txt)。需要支持 WebGL 2 的浏览器。

[下载日夜对照图册](./maison.pdf) · 28 页，包含 24 组照片、室内定位、尺寸图与入户隔断剖面。

在照片下方选择「晚景」或「日景」，即可对照同一位置的照明和表面质感。

进入「360° 环视」可以上下左右拖动，用双指或滚轮缩放。点门口的导航标记前往相邻房间，或从底部菜单选择 12 个站位。点「导航」可隐藏标记。全景浏览采用同一个空间模型的等距柱状渲染，视点固定。浏览器不支持 WebGL 时会尝试用二维画布环视。两种方式都不可用时可查看展开图。

[从平面到家](./maison.mp4) 展示了地面、墙体和家具就位，再从俯视进入客厅的过程。

## 尺寸与边界

横向总轴距 11,300 mm，图左边轴线进深 12,100 mm，图右边 11,500 mm。客厅和主卧通往阳台的图面洞宽分别为 2,660 和 3,220 mm。转角半径暂取 286 mm，黑色套板和门洞净高待定。

层高按 2,800 mm 演示。入户隔断总宽 1,600 mm、总深 400 mm，暂分为 300 mm 柜身与 100 mm 背面基层。挂柜的基层材料、荷载与锚固方式须现场复核。浴缸、墙砖排版、照明和窗外景观均为设计示意。

## 素材

住宅以 [Blueprint](https://github.com/Nyxera0x/blueprint) 的 Blender 建模工具与 Cycles 渲染。附 [工具许可](./Blueprint-LICENSE.txt)。图册沿用 [house-plan-designer](https://github.com/ZWD11/house-plan-designer) 项目的平面数据和上一版选景方式。[设计器许可](../HOUSE-PLAN-DESIGNER-LICENSE.txt)。

环境、材质与家具取自 Poly Haven 的 CC0 库，包括 [Chandelier 01](https://polyhaven.com/a/Chandelier_01)、[Chandelier 03](https://polyhaven.com/a/Chandelier_03)、[american walnut veneer](https://polyhaven.com/a/american_walnut_veneer)、[antique ceramic vase 01](https://polyhaven.com/a/antique_ceramic_vase_01)、[brass pan 01](https://polyhaven.com/a/brass_pan_01)、[cotton jersey](https://polyhaven.com/a/cotton_jersey)、[croissant](https://polyhaven.com/a/croissant)、[curly teddy natural](https://polyhaven.com/a/curly_teddy_natural)、[exterior aircon unit](https://polyhaven.com/a/exterior_aircon_unit)、[kloofendal 48d partly cloudy puresky](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky)、[lemon](https://polyhaven.com/a/lemon)、[modern arm chair 01](https://polyhaven.com/a/modern_arm_chair_01)、[oak veneer 01](https://polyhaven.com/a/oak_veneer_01)、[poly wool herringbone](https://polyhaven.com/a/poly_wool_herringbone)、[potted plant 01](https://polyhaven.com/a/potted_plant_01)、[potted plant 02](https://polyhaven.com/a/potted_plant_02)、[potted plant 04](https://polyhaven.com/a/potted_plant_04)、[rough linen](https://polyhaven.com/a/rough_linen)、[treetop balcony](https://polyhaven.com/a/treetop_balcony)、[velour velvet](https://polyhaven.com/a/velour_velvet)、[waffle pique cotton](https://polyhaven.com/a/waffle_pique_cotton)、[white marble](https://polyhaven.com/a/white_marble)、[white oak veneer](https://polyhaven.com/a/white_oak_veneer)。

画芯来自大都会艺术博物馆开放馆藏 [436534](https://www.metmuseum.org/art/collection/search/436534)、[437995](https://www.metmuseum.org/art/collection/search/437995)、[435988](https://www.metmuseum.org/art/collection/search/435988)、[438031](https://www.metmuseum.org/art/collection/search/438031)、[436293](https://www.metmuseum.org/art/collection/search/436293)、[436292](https://www.metmuseum.org/art/collection/search/436292)。

钢琴配乐由程序生成。拟音取自 Freesound 上的 CC0 录音，按场景剪短、调整速度和响度，并与合成声音混合。

- [Wood Surface Hit 2_5](https://freesound.org/people/Joao_Janz/sounds/485220/) · Joao_Janz · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [55_Coger_Foto.wav (Sliding Paper)](https://freesound.org/people/Atrius1/sounds/470189/) · Atrius1 · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Stone hit](https://freesound.org/people/CamoMano/sounds/431019/) · CamoMano · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Glass Clink 3](https://freesound.org/people/sokworks/sounds/868468/) · sokworks · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Person Rolling on Floor Clothing Rustle](https://freesound.org/people/KoimeMatsuchiya/sounds/872226/) · KoimeMatsuchiya · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Wood Floor Creak](https://freesound.org/people/sthran/sounds/572645/) · sthran · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
- [Switch-090](https://freesound.org/people/Moulaythami/sounds/842480/) · Moulaythami · [CC0](https://creativecommons.org/publicdomain/zero/1.0/)
