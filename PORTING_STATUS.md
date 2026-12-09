# Статус порта 1.16.5 -> 1.21.11 (Yarn)

Собрать проект я не мог (нет Minecraft/Gradle в моём окружении), поэтому всё ниже не проверено компилятором.

## Сделано
- build.gradle, gradle.properties, fabric.mod.json (Java 21, Yarn 1.21.11+build.4)
- gui/render/RenderUtils (на DrawContext, построчная растеризация)
- gui/font/CustomFont, gui/render/FontAdapter
- ReallyVisualsMod (KeyBinding.Category, setScreen)
- Screen-классы: ввод через Click/KeyInput/CharInput (адаптеры legacy*)
- ReallyVisualsScreen, ReportConfirmationScreen, часть HUD-модулей: MatrixStack -> DrawContext
- Механические замены: LiteralText->Text.literal, new Identifier->Identifier.of, openScreen->setScreen

## Не тронуто: файлы с API 1.16.5 (по грубому поиску)
### Не миксины
- gui/ReallyVisualsScreen.java (2651 строк): getHandle()
- gui/render/CrosshairRenderUtils.java (98 строк): MatrixStack, Vec3f
- gui/render/RenderUtils.java (420 строк): RenderSystem, Tessellator
- gui/render/RenderUtils3D.java (463 строк): BufferBuilder, Matrix4f, MatrixStack, RenderSystem, Tessellator, Vec3f, getModel()
- module/AnimationHandler.java (269 строк): ChunkBuilder
- module/AutoSethome.java (61 строк): getPos()
- module/BlockOverlay.java (57 строк): MatrixStack, getPos()
- module/ChinaHat.java (52 строк): MatrixStack, Vec3f, getPos()
- module/ConsumeNotifier.java (64 строк): ThrowablePotionItem
- module/CreateMarker.java (16 строк): getPos()
- module/FastExperience.java (26 строк): isPressed()
- module/FreeLook.java (92 строк): getHandle()
- module/JumpCircles.java (113 строк): BufferBuilder, Matrix4f, MatrixStack, RenderSystem, Tessellator, Vec3f, getModel(), getPos()
- module/MarkerSettings.java (33 строк): getPos()
- module/Potions.java (148 строк): DrawableHelper, MatrixStack, RenderSystem, StatusEffect
- module/ShulkerPreview.java (62 строк): NbtCompound, NbtList
- module/ShulkerPreviewRenderer.java (81 строк): DrawableHelper, MatrixStack, RenderSystem
- module/Slipstream.java (147 строк): getPos()
- module/TargetESP.java (451 строк): BufferBuilder, Matrix4f, MatrixStack, RenderSystem, Tessellator, Vec3f, getModel(), getPos()
- module/TargetHud.java (377 строк): DefaultSkinHelper, DrawableHelper, MatrixStack, RenderSystem, Vec3f, getModel()
- module/Trails.java (175 строк): BufferBuilder, Matrix4f, MatrixStack, RenderSystem, Tessellator, getModel(), getPos()
- module/Waypoints.java (78 строк): MatrixStack, RenderSystem, getPos()
- module/WorldParticles.java (129 строк): getPos()
- module/Zoom.java (67 строк): getHandle()

### Миксины (все требуют переписывания под новые классы)
- mixin/BackgroundRendererMixin.java (58 строк): BackgroundRenderer, FluidTags, RenderSystem, net.minecraft.tag
- mixin/BossBarHudMixin.java (38 строк): MatrixStack
- mixin/BuiltChunkMixin.java (17 строк): ChunkBuilder
- mixin/ChatHudMixin.java (100 строк): MatrixStack
- mixin/ChatScreenMixin.java (103 строк): MatrixStack, getHandle()
- mixin/ClientPlayerInteractionManagerMixin.java (37 строк): StatusEffect
- mixin/EntityRenderDispatcherMixin.java (56 строк): MatrixStack, VertexConsumer
- mixin/GameRendererMixin.java (67 строк): Matrix4f, MatrixStack
- mixin/HandledScreenMixin.java (86 строк): MatrixStack, getHandle()
- mixin/HeldItemRendererMixin.java (98 строк): HeldItemRenderer, MatrixStack, Vec3f
- mixin/InGameHudMixin.java (185 строк): MatrixStack
- mixin/InGameOverlayRendererMixin.java (22 строк): MatrixStack
- mixin/ItemEntityRendererMixin.java (47 строк): MatrixStack, VertexConsumer
- mixin/ItemRendererMixin.java (93 строк): MatrixStack
- mixin/LivingEntityRendererMixin.java (71 строк): MatrixStack, VertexConsumer
- mixin/PlayerEntityMixin.java (44 строк): StatusEffect
- mixin/PlayerEntityRendererMixin.java (39 строк): MatrixStack, VertexConsumer
- mixin/PlayerListHudMixin.java (52 строк): MatrixStack
- mixin/ScreenMixin.java (29 строк): MatrixStack
- mixin/TextFieldWidgetMixin.java (67 строк): DrawableHelper, MatrixStack, RenderSystem
- mixin/TextRendererMixin.java (79 строк): Matrix4f, VertexConsumer
- mixin/TitleScreenMixin.java (128 строк): MatrixStack
- mixin/WorldRendererChunkAnimatorMixin.java (43 строк): ChunkBuilder, MatrixStack
- mixin/WorldRendererMixin.java (239 строк): BufferBuilder, ChunkBuilder, Matrix4f, MatrixStack, RenderSystem, Tessellator, VertexConsumer, getModel(), getPos()

### Миксины без явных признаков, но тоже нужно проверить
- mixin/ArmorFeatureRendererMixin.java
- mixin/CameraMixin.java
- mixin/ClientPlayerEntityMixin.java
- mixin/ClientWorldMixin.java
- mixin/ClientWorldPropertiesMixin.java
- mixin/DeathScreenMixin.java
- mixin/DebugHudMixin.java
- mixin/EntityMixin.java
- mixin/FeatureRendererMixin.java
- mixin/KeyboardMixin.java
- mixin/LivingEntityMixin.java
- mixin/MixinMinecraftClient.java
- mixin/MouseMixin.java
- mixin/OverlayTextureMixin.java
- mixin/WorldMixin.java
- mixin/accessor/ItemCooldownManagerAccessor.java
- mixin/accessor/KeyBindingAccessor.java
- mixin/accessor/MinecraftClientAccessor.java
- mixin/accessor/WorldRendererAccessor.java
- mixin/sodium/ChunkCameraContextMixin.java
- mixin/sodium/ChunkGraphicsStateMixin.java
- mixin/sodium/ChunkRenderManagerMixin.java
