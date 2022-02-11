# RFM API

这是一个自 v1.1.6 起增加的，面向开发者的 API 。

API 包位于 snw.rfm.api 。

开发者可以使用 API 提供的 ItemEventListener 和 events 包内的事件对游戏做出干涉。

## 如何用 RFM API 进行开发？

因为 RFM API 并不独立于此插件，并且暂时没有 Maven 或 Gradle 的开发配置方法，因此想要依赖此API开发，需要导入插件本体作为依赖项进行开发。

插件本体可以在 Github Releases 下载。

因不同的 IDE 导入方法不同，故以下内容建立在你已经将插件本体导入为依赖项的情况下进行。

你应该在 plugin.yml 的 depend 项里加上 "RunForMoney" (不带双括号)。

**并且，要在 loadbefore 项里也加上 "RunForMoney" (不带双括号) 。**

然后，就可以用 API 开发了。

## API 内容

### ItemEventListener

这是一个接口。

这个接口有一个需要实现的方法，它的签名如下:

    boolean onPlayerUseRequiredItem(Player player)

其中，player 参数是物品的使用者。

此方法在一个开发者定义的道具被使用时调用。

返回值表示你的实现是否希望物品被消耗。
* 注意: 插件内部处理了所有匹配的 ItemEventListener 的调用后，只要有方法返回 true ，会也只会让物品减少 1 个。

你可以用 snw.rfm.ItemRegistry.registerItemEvent(ItemStack, ItemEventListener) 方法注册这个接口的实现。

### ItemRegistry

这是一个类。用于存放对特定道具的监听器。

以下方法除非特殊说明，所有参数传入时均不可为 null 。

#### registerItem(String name, ItemStack item)

此方法用于注册一个道具。

完整签名是:

    public static void registerItem(String name, ItemStack item)

其中:

    name 表示 道具的内部名称
    item 表示 道具物品实例

它有 1 个重载方法:

##### registerItem(String name, ItemStack item, ItemEventListener listener)


其中:

    name 表示 道具的内部名称
    item 表示 道具物品实例
    listener 表示 监听器实例

可以视为 这个方法的原始版 + registerItemEvent 方法 。内部实现也是这样做的。

#### registerItemEvent(ItemStack item, ItemEventListener listener)

此方法用于注册一个对特定道具的监听器。

完整签名是:

    public static void register(ItemStack item, ItemEventListener listener)

其中:

    item 表示 将被监听的道具
    listener 表示 监听器实例

#### getProcessorByItem(ItemStack item)

曾用名: getByItem (v1.1.7 及以前)

此方法用于获取所有针对 item 道具的监听器实例。

完整签名是:

    public static List<ItemEventListener> getByItem(ItemStack item)

其中:

    item 表示 (可能)被监听的道具

返回值是一个可存放 ItemEventListener 的实例 的 List 实例。

注意，此方法一定不会返回 null ，但列表有没有 ItemEventListener 的实例就要用 isEmpty() 方法判断了。

#### getProcessorByName(String name)

此方法可以只用道具内部名称获取道具的所有监听器实例。

完整签名是:

    public static List<ItemEventListener> getProcessorByName(String name)

其中:

    name 表示 道具的内部名称

效果同 getProcessorByItem 方法。

#### getRegisteredItemNames()

此方法可以获取所有已注册的道具的内部名称。

完整签名是:

    public static Set<String> getRegisteredItemNames()

#### getRegisteredItemByName(String name)

此方法可以用道具的内部名称获取到道具的物品实例。

完整签名是:

    public static ItemStack getRegisteredItemByName(String name)

其中:

    name 表示 目标物品的内部名称

注意: 返回值可能为 null 。还请在使用的时候判断一下。