package com.eyemeasure;

import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.event.lifecycle.v1.ClientTickEvents;
import net.fabricmc.fabric.api.client.keybinding.v1.KeyBindingHelper;
import net.fabricmc.fabric.api.client.rendering.v1.HudRenderCallback;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.gui.DrawableHelper;
import net.minecraft.client.util.math.MatrixStack;
import net.minecraft.client.options.KeyBinding;
import net.minecraft.client.util.InputUtil;
import net.minecraft.entity.Entity;
import net.minecraft.entity.EyeOfEnderEntity;
import net.minecraft.text.LiteralText;
import net.minecraft.util.math.MathHelper;
import org.lwjgl.glfw.GLFW;

import java.util.ArrayList;
import java.util.List;

public class EyeMeasureClient implements ClientModInitializer {
    // Each throw: {x, z, yaw}
    private final List<double[]> throwsList = new ArrayList<>();
    private boolean overlay = true;
    private String status = "";
    private KeyBinding kToggle, kRecord, kEye, kUndo, kClear;

    @Override
    public void onInitializeClient() {
        String cat = "category.eyemeasure";
        // Defaults only. Change them in Options > Controls > Eye Measure.
        kToggle = reg("key.eyemeasure.toggle", GLFW.GLFW_KEY_K, cat);
        kRecord = reg("key.eyemeasure.record", GLFW.GLFW_KEY_J, cat);
        kEye    = reg("key.eyemeasure.eye",    GLFW.GLFW_KEY_L, cat);
        kUndo   = reg("key.eyemeasure.undo",   GLFW.GLFW_KEY_U, cat);
        kClear  = reg("key.eyemeasure.clear",  GLFW.GLFW_KEY_H, cat);
        ClientTickEvents.END_CLIENT_TICK.register(this::tick);
        HudRenderCallback.EVENT.register(this::render);
    }

    private KeyBinding reg(String name, int key, String cat) {
        return KeyBindingHelper.registerKeyBinding(new KeyBinding(name, InputUtil.Type.KEYSYM, key, cat));
    }

    private void tick(MinecraftClient mc) {
        if (mc.player == null) return;
        while (kToggle.wasPressed()) overlay = !overlay;
        while (kRecord.wasPressed()) {
            add(mc, mc.player.getX(), mc.player.getZ(), MathHelper.wrapDegrees(mc.player.yaw));
        }
        while (kEye.wasPressed()) {
            Entity e = nearestEye(mc);
            if (e == null) { status = "No eye of ender nearby"; continue; }
            add(mc, mc.player.getX(), mc.player.getZ(), yawTo(mc, e));
        }
        while (kUndo.wasPressed()) {
            if (!throwsList.isEmpty()) throwsList.remove(throwsList.size() - 1);
            status = "Removed last throw";
        }
        while (kClear.wasPressed()) { throwsList.clear(); status = "Cleared"; }
    }

    private void add(MinecraftClient mc, double x, double z, double yaw) {
        throwsList.add(new double[]{x, z, yaw});
        status = String.format("Throw %d: %.1f, %.1f at %.2f", throwsList.size(), x, z, yaw);
        mc.inGameHud.getChatHud().addMessage(new LiteralText("[Eye Measure] " + status));
    }

    private Entity nearestEye(MinecraftClient mc) {
        Entity best = null; double bd = 64 * 64;
        for (Entity e : mc.world.getEntities()) {
            if (e instanceof EyeOfEnderEntity) {
                double d = e.squaredDistanceTo(mc.player);
                if (d < bd) { bd = d; best = e; }
            }
        }
        return best;
    }

    private double yawTo(MinecraftClient mc, Entity e) {
        double dx = e.getX() - mc.player.getX(), dz = e.getZ() - mc.player.getZ();
        return Math.toDegrees(Math.atan2(-dx, dz));
    }

    /** Least squares intersection of all throw lines. Returns {x, z} or null. */
    private double[] solve() {
        if (throwsList.size() < 2) return null;
        double a = 0, b = 0, c = 0, e = 0, f = 0;
        for (double[] t : throwsList) {
            double r = Math.toRadians(t[2]), dx = -Math.sin(r), dz = Math.cos(r);
            double m11 = 1 - dx * dx, m12 = -dx * dz, m22 = 1 - dz * dz;
            a += m11; b += m12; c += m22;
            e += m11 * t[0] + m12 * t[1];
            f += m12 * t[0] + m22 * t[1];
        }
        double det = a * c - b * b;
        if (Math.abs(det) < 1e-4) return null;
        return new double[]{(c * e - b * f) / det, (a * f - b * e) / det};
    }

    private void render(MatrixStack ms, float tickDelta) {
        MinecraftClient mc = MinecraftClient.getInstance();
        if (!overlay || mc.player == null || mc.options.hudHidden) return;
        int w = mc.getWindow().getScaledWidth(), h = mc.getWindow().getScaledHeight();
        int cx = w / 2, cy = h / 2;
        double fov = Math.toRadians(mc.options.fov);
        double f = (h / 2.0) / Math.tan(fov / 2.0); // pixels per radian at screen centre

        // Degree ruler: 0.5 degree ticks, labelled every degree
        for (double d = -20; d <= 20; d += 0.5) {
            int x = cx + (int) Math.round(f * Math.tan(Math.toRadians(d)));
            if (x < 0 || x >= w) continue;
            boolean major = Math.abs(d % 1) < 0.01;
            int len = major ? 6 : 3;
            DrawableHelper.fill(ms, x, cy + 14 - len, x + 1, cy + 14 + len, d == 0 ? 0xFFFF4D4D : 0xCC3DDC97);
            if (major && d != 0 && Math.abs(d) % 2 == 0) {
                DrawableHelper.drawCenteredString(ms, mc.textRenderer, String.valueOf((int) Math.abs(d)), x, cy + 24, 0xFF3DDC97);
            }
        }

        double yaw = MathHelper.wrapDegrees(mc.player.yaw);
        mc.textRenderer.drawWithShadow(ms, String.format("Yaw %.3f", yaw), 6, 6, 0xFFFFFFFF);

        Entity eye = nearestEye(mc);
        if (eye != null) {
            double off = MathHelper.wrapDegrees(yawTo(mc, eye) - yaw);
            int x = cx + (int) Math.round(f * Math.tan(Math.toRadians(off)));
            if (Math.abs(off) < 80) DrawableHelper.fill(ms, x - 1, cy - 10, x + 1, cy + 10, 0xFFFFD84D);
            mc.textRenderer.drawWithShadow(ms, String.format("Eye offset %+.2f", off), 6, 18, 0xFFFFD84D);
        }

        double[] s = solve();
        int y = 30;
        mc.textRenderer.drawWithShadow(ms, "Throws: " + throwsList.size(), 6, y, 0xFFCCCCCC);
        if (s != null) {
            mc.textRenderer.drawWithShadow(ms, String.format("Stronghold %d, %d", Math.round(s[0]), Math.round(s[1])), 6, y + 12, 0xFF3DDC97);
            mc.textRenderer.drawWithShadow(ms, String.format("Nether %d, %d", Math.round(s[0] / 8), Math.round(s[1] / 8)), 6, y + 24, 0xFF3DDC97);
        }
        if (!status.isEmpty()) mc.textRenderer.drawWithShadow(ms, status, 6, y + 38, 0xFFAAAAAA);
    }
}
