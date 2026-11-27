# Developer API

Integrate your plugin with nonchat channels, message processing, private messages, and broadcasts.

> **Version scope:** verified against nonchat **1.6.7**, source commit [`439c77e`](https://github.com/utophii/nonchat/tree/439c77e). This page distinguishes callable hooks from interfaces that are declared but not connected to the delivery pipeline.

## Choose an integration point

| Task | Integration point |
|---|---|
| Inspect channels and player access | `ChannelAPI` and `Channel` |
| Reject a channel message | `MessageFilter` (`true` blocks) |
| Transform or silently cancel a channel message | `MessageProcessor` (return new text or `null`) |
| Inspect, edit, or cancel a private message | `NonchatPrivateMessageEvent` |
| Observe a delivered private message | `NonchatPrivateMessageSentEvent` |
| Edit, cancel, or change recipients of a broadcast | `NonchatBroadcastEvent` |
| Add a Java-backed interactive placeholder | `InteractivePlaceholder` plus the **core** placeholder manager |
| Listen for channel-message events | **Not connected in 1.6.7**, use filters/processors instead |

API packages are `com.nonxedy.nonchat.api` and `com.nonxedy.nonchat.api.event`. Ordinary channel hooks and event listeners do not need a dependency on implementation classes from `nonchat-core`.

## 1. Add a compile-time dependency

The repository contains a separate `api` module with Maven coordinates:

```text
com.nonxedy.nonchat:nonchat-api:1.6.7
```

These coordinates identify the module; they are **not a claim that it is published to Maven Central or JitPack**. The repository does not configure a public API deployment. Use a locally built API JAR or an artifact hosted in your own Maven repository.

### Build the API JAR

Use Maven and a suitable JDK (the project's CI uses JDK 25; the shared Java source/target level is 21):

```bash
git clone https://github.com/utophii/nonchat.git
cd nonchat
git checkout 439c77e
mvn -B -ntp -pl api -am clean package
```

The artifact is `api/target/nonchat-api-1.6.7.jar`. This builds the API and its parent, not the complete server plugin.

### Maven

Install the JAR with an explicit standalone POM. This avoids exposing the source reactor's `${revision}` parent reference (including the POM embedded in the JAR) to a separate consumer project:

```bash
cat > nonchat-api-local.pom.xml <<'EOF'
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.nonxedy.nonchat</groupId>
  <artifactId>nonchat-api</artifactId>
  <version>1.6.7</version>
  <packaging>jar</packaging>
</project>
EOF

mvn org.apache.maven.plugins:maven-install-plugin:3.1.4:install-file \
  -Dfile=api/target/nonchat-api-1.6.7.jar \
  -DpomFile=nonchat-api-local.pom.xml
```

In your plugin's `pom.xml`:

```xml
<dependency>
    <groupId>com.nonxedy.nonchat</groupId>
    <artifactId>nonchat-api</artifactId>
    <version>1.6.7</version>
    <scope>provided</scope>
</dependency>
```

Keep your own Paper API dependency with `provided` scope. The standalone local POM has no transitive dependencies; Paper/Adventure types must also be on your compile classpath. The nonchat API module itself compiles against Paper API `1.21.11-R0.1-SNAPSHOT` and Adventure API `5.0.1`.

### Gradle (Kotlin DSL)

Copy the built JAR into your plugin project's `libs` directory:

```kotlin
dependencies {
    compileOnly(files("libs/nonchat-api-1.6.7.jar"))
    // Keep your existing compileOnly Paper API dependency too.
}
```

**Do not shade or relocate the API into your plugin.** The installed nonchat plugin supplies these classes at runtime. A second copy can separate static registrations or cause class-loader/type problems. The API JAR is a development dependency, not a second plugin to put in the server's `plugins` directory.

## 2. Declare the runtime dependency

For a plugin that requires nonchat, add this to `plugin.yml`:

```yaml
name: ChatExtension
version: 1.0.0
main: example.ChatExtension
api-version: '1.21'
depend: [nonchat]
```

Register hooks in `onEnable()`, after nonchat has initialized its API, not in a static initializer or `onLoad()`.

For optional integration, use `softdepend: [nonchat]`, check that nonchat is enabled, and isolate all nonchat-dependent classes so they are not loaded when it is absent. A `softdepend` entry does not make references to missing API classes safe by itself.

## 3. Read channels

```java
import com.nonxedy.nonchat.api.Channel;
import com.nonxedy.nonchat.api.ChannelAPI;

// Inside a method with an org.bukkit.entity.Player named player:
Channel current = ChannelAPI.getPlayerChannel(player);
if (current != null) {
    player.sendMessage("Current channel: " + current.getDisplayName());
}

ChannelAPI.getChannelOptional("global").ifPresent(channel -> {
    if (channel.isEnabled() && channel.canSend(player)) {
        player.sendMessage("You have access to " + channel.getDisplayName());
    }
});
```

### ChannelAPI lookup reference

| Method | Result / important detail |
|---|---|
| `getAllChannels()` | Collection of channels; empty before initialization |
| `getChannel(String channelId)` | Channel or `null` |
| `getChannelOptional(String channelId)` | `Optional<Channel>` |
| `getPlayerChannel(Player player)` | Current/fallback channel; may be `null` |
| `getEnabledChannels()` | Only enabled channels |
| `getGlobalChannels()` | Channels matching `Channel.isGlobal()`; not an enabled-only query |
| `getAccessibleChannels(Player player)` | Enabled channels for which `canSend(player)` is true |
| `getPlayersWithAccess(String channelId)` | Online players with send **or** receive access; **not** the actual recipients of a message |
| `findChannels(Predicate<Channel> predicate)` | All matches |
| `findChannel(Predicate<Channel> predicate)` | First match as an `Optional`; do not assume ordering |
| `isMessageForChannel(String message, String channelId)` | Checks an enabled channel's trigger prefix; does not resolve a player's active/default channel |

Use configured channel IDs such as `global`, not display names. Access queries do not replace all delivery checks: enabled state, range, ignore lists, cooldown, and message length can still affect delivery.

### Channel reference

- Identity/format: `getId()`, `getDisplayName()`, `getFormat()`, `getPrefix()`, `hasPrefix()`.
- State/permissions: `isEnabled()`, `setEnabled(boolean)`, `getSendPermission()`, `getReceivePermission()`, `canSend(Player)`, `canReceive(Player)`.
- Scope: `getRadius()`, `getWorld()`, `getWorlds()`, `getWorldRadii()`, `isGlobal()`, `isWorldSpecific()`, `isInRange(Player sender, Player recipient)`.
- Limits: `getCooldown()` (seconds), `getMinLength()`, `getMaxLength()`.
- Switching text: `getSwitchMessage()`, `hasSwitchMessage()`.
- Formatting: `formatMessage(Player player, String message)` returns an Adventure `Component`.

`setEnabled()` changes the in-memory channel; it does not save `config.yml`. Re-fetch channels after a configuration reload rather than retaining old channel objects.

**Formatting is not sending.** `formatMessage()` does not run the complete chat pipeline or deliver a message. The standalone API has no public send-channel-message, set-player-channel, or create/delete-channel method. Use the documented [channel commands](Channels) for administration; implementation classes are a separate, version-coupled integration.

## 4. Register channel filters and processors

A `MessageFilter` implements:

```java
boolean shouldFilter(Player player, String message);
```

Return **`true` to block**, `false` to allow. The first matching filter stops further filtering. The normal chat pipeline sends the configured `message-filtered` response when a registered filter blocks a message.

A `MessageProcessor` implements:

```java
String process(Player player, String message);
```

Processors execute in registration order. Each receives the previous result. Return a replacement string to continue, or **`null` to cancel silently**. Returning an empty string is not the documented cancellation mechanism.

### Complete API-only example

`src/main/java/example/ChatExtension.java` (use the `plugin.yml` above):

```java
package example;

import com.nonxedy.nonchat.api.ChannelAPI;
import com.nonxedy.nonchat.api.MessageFilter;
import com.nonxedy.nonchat.api.MessageProcessor;
import com.nonxedy.nonchat.api.event.NonchatBroadcastEvent;
import com.nonxedy.nonchat.api.event.NonchatPrivateMessageEvent;
import com.nonxedy.nonchat.api.event.NonchatPrivateMessageSentEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public final class ChatExtension extends JavaPlugin implements Listener {
    private static final String CHANNEL = "global";

    // Keep the SAME instances for unregistering in onDisable().
    private final MessageFilter filter = (player, message) ->
            player.hasPermission("chatextension.global-muted");

    private final MessageProcessor processor = (player, message) ->
            message.replace(":wave:", "👋");

    @Override
    public void onEnable() {
        if (ChannelAPI.getChannel(CHANNEL) != null) {
            ChannelAPI.registerMessageFilter(CHANNEL, filter);
            ChannelAPI.registerMessageProcessor(CHANNEL, processor);
        } else {
            getLogger().warning("No global channel; channel hooks were not registered.");
        }
        getServer().getPluginManager().registerEvents(this, this);
    }

    @Override
    public void onDisable() {
        ChannelAPI.unregisterMessageFilter(CHANNEL, filter);
        ChannelAPI.unregisterMessageProcessor(CHANNEL, processor);
    }

    @EventHandler(ignoreCancelled = true)
    public void onPrivateMessage(NonchatPrivateMessageEvent event) {
        if (event.getReceiver().hasPermission("chatextension.pm-disabled")) {
            event.setCancelled(true);
            event.getSender().sendMessage("This player is not accepting private messages.");
        }
    }

    @EventHandler(priority = EventPriority.MONITOR)
    public void onPrivateMessageSent(NonchatPrivateMessageSentEvent event) {
        // Observe delivery without logging private message contents.
        getLogger().fine("Private message delivery observed; reply=" + event.isReply());
    }

    @EventHandler(ignoreCancelled = true)
    public void onBroadcast(NonchatBroadcastEvent event) {
        if (event.isAutomatic()) {
            event.getRecipients().removeIf(player ->
                    player.hasPermission("chatextension.hide-auto-broadcasts"));
        }
    }
}
```

The `chatextension.*` permission nodes above are illustrative permissions owned by this example, not built-in nonchat permissions. Grant them explicitly when testing.

### Registration and lifecycle

- `registerMessageFilter(channelId, filter)` / `unregisterMessageFilter(channelId, filter)`.
- `registerMessageProcessor(channelId, processor)` / `unregisterMessageProcessor(channelId, processor)`.
- Both unregister methods return whether an entry was removed.
- `getMessageFilters(channelId)` and `getMessageProcessors(channelId)` expose registered lists; use the registration methods rather than modifying those lists directly.
- Register once and unregister your own instances on disable. Duplicate registrations are not deduplicated.
- Channel deletion clears that channel's hooks; disabling nonchat clears all hooks and the API access provider. Re-register when your integration is enabled again; do not assume hooks survive deletion/recreation or a plugin restart.
- **Do not call `initialize()`, `cleanupChannel()`, or `cleanupAll()` from an ordinary extension.** These are owner/lifecycle operations and can disrupt other plugins.

`processMessage(Player, String, String channelId)` and `shouldFilterMessage(Player, String, String channelId)` are also public, but only run the registered processor/filter lists. They do not perform permission checks, built-in moderation, routing, or delivery.

### Actual channel pipeline in 1.6.7

1. Basic validation and built-in [moderation](Moderation) (word/caps/spam/advertisement rules from `moderation.yml`, including strikes and tier actions). Player formatting permissions.
2. Resolve the channel and remove the routing prefix.
3. Validate channel access, length, and cooldown; record the cooldown.
4. Run registered API filters, then processors.
5. Apply mention coloring/notifications (when `mentions.enabled`), format (including the optional ChatColor selection on the message body), deliver, and create eligible chat bubbles.

Built-in moderation runs **before** your filters. A message it blocks never reaches them, and a strike given by moderation stays even if your filter cancels the message later. A filter/processor cancellation happens **after** cooldown recording. Text returned by processors is not run back through the preceding moderation and length checks. Keep transformations bounded and do not introduce untrusted formatting or prohibited content.

These hooks apply to channel chat, **not** private messages, `/broadcast`, `/me`, or `/roll`.

## 5. Bukkit events

Register listeners with Bukkit's plugin manager. All four event classes are in `com.nonxedy.nonchat.api.event` and are declared as synchronous events.

| Event | Fired in 1.6.7? | Mutable / cancellable |
|---|---|---|
| `NonchatPrivateMessageEvent` | Yes, from `MessageManager` before delivery | `setMessage(String)`, `setReceiver(Player)`, `setCancelled(boolean)` |
| `NonchatPrivateMessageSentEvent` | Yes, after PM delivery, spy handling, and reply-target updates | Read-only; not cancellable |
| `NonchatBroadcastEvent` | Yes, for `/broadcast` and scheduled broadcasts | `setMessage(String)`, live `getRecipients()` set, cancellation |
| `NonchatChannelMessageEvent` | **No call site in the current channel pipeline** | Class declares text editing, a live recipient set, and cancellation, but listeners will not receive normal channel chat |

### Private messages

Both PM events expose `getSender()` (`CommandSender`, possibly console), `getReceiver()` (`Player`), `getMessage()`, and `isReply()`.

The pre-delivery event fires after the `private-chat.enabled` check and the original recipient's availability, `/msgtoggle` (sender and receiver, unless the sender has `nonchat.msgtoggle.bypass`), world-scope, and ignore checks. Cancellation prevents delivery, spy notification, and reply-target updates. Text edits happen before color stripping and formatting. The sent event exposes the post-color-permission message text, not the final formatted Adventure components; it records the server-side send, not client acknowledgement.

**Recipient-redirection warning:** after `setReceiver()`, 1.6.7 rechecks whether the replacement recipient is online, but does not repeat ignore, world-scope, or `/msgtoggle` checks. Avoid redirecting a private message unless your integration explicitly enforces those restrictions for the new recipient.

**Built-in moderation:** since 1.6.6, player-sent private messages run through the built-in word, caps, spam, and advertisement filters **after** `NonchatPrivateMessageEvent`, on the (possibly edited) message text. A filter block (and, since 1.6.7, the strike and tier actions of a violation) happens after your listener ran, so a non-cancelled pre-delivery event does not guarantee delivery. Use `NonchatPrivateMessageSentEvent` to observe actual delivery. Console senders are not filtered. Registered channel `MessageFilter`/`MessageProcessor` hooks still do not apply to private messages.

### Broadcasts

`getSender()` is the command sender, or console for automatic broadcasts. `isAutomatic()` distinguishes the two paths. Edit the live `Set<Player>` returned by `getRecipients()` before the handler returns to adjust delivery. Cancelling suppresses the broadcast.

Recipient removal controls player delivery, **not console output**. Manual broadcasts are also sent to console; automatic broadcasts use the configured per-message console logging setting.

### Channel event limitation

`NonchatChannelMessageEvent` declares `getPlayer()`, `getChannel()`, `getMessage()`, `setMessage(String)`, `getRecipients()`, and cancellation. However, the 1.6.7 implementation does not construct/fire it in `ChatManager`. Use `MessageFilter` / `MessageProcessor` for working channel hooks. The existence of the event class or its Javadoc is not a guarantee that it is emitted.

Calling `Bukkit.getPluginManager().callEvent(...)` yourself only notifies listeners; it does **not** make nonchat send a message.

## 6. Interactive placeholders: API contract vs core registration

For configuration-only placeholders, prefer [Interactive Placeholders](Placeholders). No Java code is needed for a configured text, hover, or click action.

For a Java-backed placeholder, implement `InteractivePlaceholder`:

| Method | Purpose |
|---|---|
| `getPlaceholder()` | Registration key: return `health`, **not** `[health]`, for the current core manager |
| `getDisplayName()`, `getDescription()` | Metadata |
| `process(Player player, String... arguments)` | Return a non-null Adventure `Component` |
| `isEnabled()`, `setEnabled(boolean)` | Enabled state |
| `getPermission()`, `setPermission(String)` | Required permission; null/empty means unrestricted |

The current manager parses `[health]` or `[health:arg1:arg2]`, looks up a lower-case bare name, and passes colon-separated arguments to `process()`. Names match `\w+`. Disabled, unknown, or unauthorized placeholders remain literal text.

**Registration is not exposed by the standalone API.** It currently requires a compile-time dependency on the core implementation (or the matching complete nonchat plugin JAR), also `provided`/`compileOnly` and never shaded:

```java
import com.nonxedy.nonchat.Nonchat;
import com.nonxedy.nonchat.api.InteractivePlaceholder;
import org.bukkit.plugin.java.JavaPlugin;

// Inside your plugin after nonchat has enabled:
Nonchat nonchat = JavaPlugin.getPlugin(Nonchat.class);
InteractivePlaceholder placeholder = /* your implementation */;
nonchat.getPlaceholderManager().registerPlaceholder(placeholder);

// During your cleanup, remove only your own registration:
if (nonchat.getPlaceholderManager().getPlaceholder(placeholder.getPlaceholder()) == placeholder) {
    nonchat.getPlaceholderManager().unregisterPlaceholder(placeholder.getPlaceholder());
}
```

This is a registration sketch, not a complete class. The placeholder implementation must supply all interface methods. If compiling against a locally built complete JAR, build it with `mvn -B -ntp clean verify -pl plugin -am`. Its path is `plugin/target/nonchat-1.6.7.jar`.

Use a unique key: registering an existing name replaces the previous entry. `/nonchat reload` clears and rebuilds the placeholder registry from configuration, so Java registrations must be restored explicitly by your integration. There is no dedicated reload event in this API. Do not promise automatic re-registration based on an event that does not exist.

## 7. Threading and scope

- The normal channel pipeline moves processing onto the Bukkit main thread. Built-in command and scheduled broadcast paths also invoke their hooks synchronously.
- Treat API registries as main-thread-only: their `HashMap`/`ArrayList` storage is not a concurrent registration API.
- Do not perform network requests, database operations, or other blocking work in filters, processors, or event handlers. Cache results ahead of time.
- Apply event edits/cancellation before the handler returns. An asynchronous task cannot retroactively cancel an already delivered message.
- `IChatFormatter`, `IConfigurable`, `INotificationSettings`, `IMessageHandler`, `IPlatformAdapter`, and `ServiceAdapter` are additional contracts used by nonchat's implementation/platform modules. Their presence does not provide a public global formatter-replacement or service-registration method.

## Sources and related pages

- [API module and exact method signatures](https://github.com/utophii/nonchat/tree/439c77e/api/src/main/java/com/nonxedy/nonchat/api)
- [Channel pipeline](https://github.com/utophii/nonchat/blob/439c77e/core/src/main/java/com/nonxedy/nonchat/core/ChatManager.java)
- [Private-message pipeline](https://github.com/utophii/nonchat/blob/439c77e/core/src/main/java/com/nonxedy/nonchat/core/MessageManager.java)
- [Placeholder manager](https://github.com/utophii/nonchat/blob/439c77e/core/src/main/java/com/nonxedy/nonchat/util/InteractivePlaceholderManager.java)
- [Plugin integration](Integration) · [Channels](Channels) · [Configuration](Configuration)
