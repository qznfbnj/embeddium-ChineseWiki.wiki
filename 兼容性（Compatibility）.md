The overwhelming majority of mods are regular content mods that do not patch vanilla chunk rendering or access Rubidium/Embeddium internals directly. For the most part, these mods are expected to work out of the box.

绝大多数模组都是常规内容模组，不会向原版的区块渲染系统打补丁，或直接访问铷/Embeddium 的内部代码。在大多数情况下，这些模组应该开箱即用。

There are, however, some mods that require more invasive patches to accomplish their rendering. It is usually not trivial to support these mods from Embeddium's end as it would require custom logic to be added for each mod (which is not maintainable long-term). Often, the issue is relatively easy for the other mod to solve themselves, and I am happy to get in touch with these mod developers to help them fix these issues.

但是，有些模组需要更具侵入性的补丁来完成渲染。在 Embeddium 这边去支持这些模组通常并不容易，因为这需要为每个模组添加自定义逻辑，是无法长期维护的。通常，其他模组自行解决这个问题相对容易一些，而且我也很乐意与这些模组开发人员联系，以帮助他们解决这些问题。

## Fabric 模组 (Sinytra Connector)（Fabric mods (Sinytra Connector)）

On 1.20.1+, a new mod has been developed called [Sinytra Connector](https://modrinth.com/mod/connector). This mod implements many necessary hooks & patches to Forge to allow it to load Fabric mods. Connector's reliability has improved significantly in recent times, but it is still not perfect, and it cannot completely hide the fact that Fabric & Forge are different mod platforms.

在 1.20.1+ 上，有人开发了一个新的模组 [Sinytra Connector](https://modrinth.com/mod/connector)。这个模组为 Forge 实现了许多必要的钩子和补丁，以允许它加载 Fabric 模组。最近 Connector 的可靠性显著提高，但仍然不够完美，并且不能完全掩盖 Fabric 和 Forge 是不同模组平台的事实。

Embeddium's goal is to provide the most reliable and performant rendering experience possible on Forge, and so it makes necessary changes to improve support for Forge's rendering systems. For that reason, **you will likely experience issues (even if very minor)** when using Fabric mods with Embeddium via Connector, and this combination is not officially supported.

Embeddium 的目标是在 Forge 上提供最可靠、最高性能的渲染体验，因此它进行了必要的更改，以改进对 Forge 渲染系统的支持。因此，当通过 Connector 将 Fabric 模组与 Embeddium 一起使用时，**可能会遇到问题（即使非常小）**，并且这种组合不受官方支持。

That being said, [Lazurite](https://modrinth.com/mod/lazurite) has been created by the Connector developer to implement Fabric API support back into Embeddium, and with that installed I expect many Fabric mods will "just work", especially if they are not too invasive.

话虽这么说，Connector 开发人员还创建了 [Lazurite](https://modrinth.com/mod/lazurite)，用于为 Embeddium 重新实现 Fabric API 支持，安装它之后，我预计许多 Fabric 模组将“正常工作”，特别是如果它们不太具有侵入性的话。

Here is an incomplete list of Fabric mods that are not compatible with Embeddium.

以下不完整列表列出了与 Embeddium 不兼容的 Fabric 模组。

* Replay Mod

* 录像回放

* --

* Immersive Portals

* [ImmPtl] 沉浸式传送门

## 其他已知的不兼容性（Other Known incompatibilities）

* Chunk Animator - patches the vanilla renderer to achieve the effect; a dedicated version of the mod would need to be made for Embeddium.

* 区块加载动画 - 为达到预期效果，给原版渲染器打了补丁；需要专门给 Embeddium 制作另一个版本。

* --

* [1.20.1] Valkyrien Skies

* [1.20.1] 瓦尔基里天空

* --

* Rubidium addons - ensure you are using the latest version of any addons.

* 铷的附属模组 - 确保你使用的是它们的最新版本。

* --

* [1.18.2/1.19.2] Effective - it relies on a mixin into vanilla chunk rendering to know when to display particles. Fixes have already been [provided](https://github.com/bottomtextdanny/Effective-Forge-/pulls) to the mod, but it has not received an update since October 2022.

* [1.18.2/1.19.2] Effective - 它依赖于注入到原版区块渲染系统中的 Mixin 来知道何时显示粒子。已经有人为该模组[提供](https://github.com/bottomtextdanny/Effective-Forge-/pulls)了修复程序，但该模组自 2022 年 10 月至今再没有更新过。

* --

* [1.20.1] Physics Mod - interacts with Sodium code directly, and therefore broke when Embeddium upgraded to Sodium 0.5.2.

* [1.20.1] 真实物理 - 直接与钠代码交互，因此在 Embeddium 更新到钠 0.5.2 后就出问题了。

## 已过时的不兼容性（Former incompatibilities）

* [1.20.1] Snow Real Magic versions before 9.0.2, as the mod uses mixins into Sodium internals, which will break with updates.

* [1.20.1] 雪！真实的魔法！⛄ 9.0.2 之前的版本，因为该模组使用了注入钠的内部代码的 Mixin，这会随着钠更新代码而出问题。

* --

* [1.20.1] Some Create blocks didn't render by default with Rubidium/Embeddium; updating to Create 0.5.1e or newer should resolve this. If you cannot update for some reason, use the workaround [here](https://github.com/embeddedt/embeddium/issues/14) at the cost of degraded performance.

* [1.20.1] 默认情况下，机械动力的某些方块无法使用铷/Embeddium 进行渲染；将机械动力更新到 0.5.1e 或更高版本应该可以解决此问题。如果由于某种原因无法更新，请使用[此处](https://github.com/embeddedt/embeddium/issues/14)的解决方法，代价是性能会下降。