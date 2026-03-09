# Technical Inspection & Internals

This page covers the advanced inspection tools and the logic behind how PerInfo handles chat data.

### 🔍 The `/iinfo` Command
The `/iinfo` command is a powerful tool for developers and server admins to inspect items in real-time. When executed while holding an item, it displays:

*   **Internal ID**: The technical name of the material (e.g., `MINECRAFT:DIAMOND_SWORD`).
*   **Custom Model Data**: Displays the value used for custom resource packs.
*   **NBT Data**: A full breakdown of the item's Hidden Tags, including attributes and persistent data containers.
*   **Display Name & Lore**: Shows the raw formatted text before translation.

### ⚙️ Low-Priority Interceptor Logic
PerInfo v1.2 uses a specialized injection method to bypass limitations of common chat plugins:

1.  **Event Priority**: The plugin listens at `EventPriority.LOWEST` to capture the "raw" message typed by the player.
2.  **Message Reconstruction**: Instead of just replacing text, it cancels the original event and broadcasts a new `BaseComponent[]` message using the **BungeeCord Chat API**.
3.  **JSON Compatibility**: This ensures that `ClickEvent` (to open GUIs) and `HoverEvent` (to show item tooltips) remain functional even on Minecraft 1.21+, which has stricter chat validation.

### 🛠️ Troubleshooting
If symbols aren't working:
*   Ensure no other plugin is forced to `MONITOR` priority and canceling the chat before PerInfo.
*   Check if **Vault** is installed if `[money]` shows as plain text.
*   Verify that the player has the `perinfo.chat` permission node.
