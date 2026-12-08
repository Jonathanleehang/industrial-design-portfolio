# 3D 舞台实现要点（Three.js）

模板 `templates/portfolio-template.html` 已实现以下要点与交互契约的主要条款，改版时不要删减。

- **引入方式**：importmap 指向 jsdelivr 的 three@0.160.0。离线版把 `build/three.module.js` 与 `examples/jsm/` 所需文件放进 `templates/vendor/` 并改相对路径（注意 GLTFLoader 依赖 `utils/BufferGeometryUtils.js`）。
- **加载器**：`GLTFLoader` 载 `assets/model.glb`；`RGBELoader` 载 `assets/env.hdr` 作环境贴图。无 HDR 时用 `RoomEnvironment` 兜底并向用户说明。有 HDR 时同时设为 `scene.background`，`backgroundBlurriness≈0.55`、`backgroundIntensity≈0.9`，形成影棚背景而非纯色舞台。
- **渲染设置**：ACES 色调映射、sRGB 输出、像素比上限 2；相机按模型包围球与舞台宽高比取景（投影几何范围，不留大画布小模型）；默认不持续自动旋转，用户可手动开启。
- **指针契约**：拖动旋转；点击在 pointerup 判定且移动 ≤9px；指针停在模型上长按 680ms 切换爆炸（空白处长按不触发），移动 >9px、第二根手指、失焦、pointercancel 取消；长按后不触发点击。舞台内启用滚轮/双指缩放（`enableZoom=true`，设 min/maxDistance）并提供放大、缩小按钮；舞台外滚轮仍滚动页面。
- **爆炸**：默认沿包围盒最短轴（产品厚度方向）分层分离、径向少量扩散，部件几乎同层时提高径向扩散；位置始终由 `orig + dir × t × spread` 计算（t 动画 0↔1），复位不累积位移、不留半爆炸；目标模式单独记录，不以动画中间值猜意图。机构动作（项目特有）与爆炸互斥，复位被打断先合拢再动作。
- **部件特写**：射线拾取后打开面板（部件名 + 素材支持的说明），相机目标平滑移向部件中心；同时生成可键盘访问的部件按钮。面板不遮挡部件本身。
- **光线**：曝光滑杆控制 `toneMappingExposure`；环境旋转在 r163+ 用 `scene.environmentRotation`，r160 回退为旋转模型组（模板已内置判断）。
- **动效纪律**：尊重 `prefers-reduced-motion`（关自动旋转、动画直达）；画布离屏或页面后台暂停渲染（IntersectionObserver + visibilitychange）。
- **失败处理**：GLB 加载失败显示中文错误条，不白屏；GLB > 50 MB 提醒减面。
