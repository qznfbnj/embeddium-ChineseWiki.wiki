In order to avoid confusion and frustration over Embeddium's mod compatibility policy, this document aims to provide objective categorization of interactions between Embeddium and other mods, and outline the exact support policy for each.

为了避免对 Embeddium 的模组兼容性方针产生疑惑和沮丧，本文档旨在对 Embeddium 和其他模组之间的交互进行客观分类，并概述每个模组的确切支持方针。

The overwhelming majority of mods are regular content mods that do not patch vanilla chunk rendering, Rubidium chunk rendering, or access Rubidium internals directly. For the most part, these mods are expected to work out of the box, and if there are issues, it is usually Embeddium's fault, and should be reported to Embeddium.

绝大多数模组都是常规内容模组，不会向原版/铷的区块渲染系统打补丁，或直接访问铷的内部代码。在大多数情况下，这些模组应该开箱即用，如果有问题，通常是 Embeddium 的错，应该报告给 Embeddium。

There are, however, some mods that require more invasive patches to accomplish their rendering. It is usually not trivial to support these mods from Embeddium's end as it would require custom logic to be added for each mod (which is not maintainable long-term). Often, the issue is relatively easy to solve from the other mod's end, and I am happy to work with developers to provide suggestions to reimplement their code in a manner that works regardless of whether or not Embeddium is installed.

但是，有些模组需要更具侵入性的补丁来完成渲染。在 Embeddium 这边去支持这些模组通常并不容易，因为这需要为每个模组添加自定义逻辑，是无法长期维护的。通常，这类问题在另一个模组那边解决相对容易一些，而且我也很乐意与开发人员合作，提供建议，以无论是否安装 Embeddium 都有效的方式重新实现他们的代码。

## 已知的不兼容性（Known incompatibilities）

* Chunk Animator - patches the vanilla renderer to achieve the effect; a dedicated version of the mod would need to be made for Embeddium.

* 区块加载动画 - 为达到预期效果，给原版渲染器打了补丁；需要专门给 Embeddium 制作另一个版本。

* [1.20.1] Valkyrien Skies

* [1.20.1] 瓦尔基里天空

* [1.20.1] Rubidium addons - on 1.19.2 and earlier these will work. On 1.20.1 there are issues since Embeddium upgraded to a newer version of Sodium, and you should look for Embeddium versions of the same mods (for example, [Embeddium Extra](https://legacy.curseforge.com/minecraft/mc-mods/rubidium-extra/files/4740935) and [TexTrue's Embeddium Options](https://legacy.curseforge.com/minecraft/mc-mods/textrues-embeddium-options)).

* [1.20.1] 铷的附属模组 - 在 1.19.2 及之前的版本，这些附属运行正常。在 1.20.1 上有问题，这是因为 Embeddium 升级到了较新版本的 Sodium，你应该寻找这些附属的 Embeddium 版本。例如，[铷 · 扩展](https://legacy.curseforge.com/minecraft/mc-mods/rubidium-extra/files/4740935)（[MC百科](https://www.mcmod.cn/class/7180.html)） 和 [TexTrue的Embeddium视频界面](https://legacy.curseforge.com/minecraft/mc-mods/textrues-embeddium-options)（[MC百科](https://www.mcmod.cn/class/12057.html)）。

* [1.18.2/1.19.2] Effective - it relies on a mixin into vanilla chunk rendering to know when to display particles. Fixes have already been [provided](https://github.com/bottomtextdanny/Effective-Forge-/pulls) to the mod, but it has not received an update since October 2022.

* [1.18.2/1.19.2] Effective - 它依赖于注入到原版区块渲染系统中的 Mixin 来知道何时显示粒子。已经有人为该模组[提供](https://github.com/bottomtextdanny/Effective-Forge-/pulls)了修复程序，但该模组自 2022 年 10 月至今再没有更新过。

* [1.20.1] Physics Mod - interacts with Sodium code directly, and therefore broke when Embeddium upgraded to Sodium 0.5.2.

* [1.20.1] 真实物理 - 直接与钠代码交互，因此在 Embeddium 更新到钠 0.5.2 后就出问题了。

## 已过时的不兼容性（Former incompatibilities）

* [1.20.1] Snow Real Magic versions before 9.0.2, as the mod uses mixins into Sodium internals, which will break with updates.

* [1.20.1] 雪！真实的魔法！⛄ 9.0.2 之前的版本，因为该模组使用了注入钠的内部代码的 Mixin，这会随着钠更新代码而出问题。

* [1.20.1] Some Create blocks didn't render by default with Rubidium/Embeddium; updating to Create 0.5.1e or newer should resolve this. If you cannot update for some reason, use the workaround [here](https://github.com/embeddedt/embeddium/issues/14) at the cost of degraded performance.

* [1.20.1] 默认情况下，机械动力的某些方块无法使用铷/Embeddium 进行渲染；将机械动力更新到 0.5.1e 或更高版本应该可以解决此问题。如果由于某种原因无法更新，请使用[此处](https://github.com/embeddedt/embeddium/issues/14)的解决方法，代价是性能会下降。