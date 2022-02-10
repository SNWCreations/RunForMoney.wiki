# RFM API

这是一个自 v1.1.6 起增加的，面向开发者的 API 。

开发者可以使用 API 提供的 ItemEventListener 和 events 包内的事件对游戏做出干涉。

RFM API 并不独立于此插件，并且暂时没有 Maven 或 Gradle 的开发配置方法，因此想要依赖此API开发，需要导入插件本体进行开发。

## ItemEventListener

这是一个接口。在 snw.rfm.api 包下。

此方法在一个开发者定义的物品被使用时调用。
如果希望操作后物品被消耗，请返回 true ，反之返回 false 。

这个接口有一个需要实现的方法，它的签名如下:

    boolean onPlayerUseRequiredItem(Player player);

其中，player 参数是物品的使用者。

返回值表示你的实现是否希望物品被消耗。
* 注意: 插件内部处理了所有匹配的 ItemEventListener 的调用后，只要有方法返回 true ，会也只会让物品减少 1 个。

你可以用 snw.rfm.ItemRegistry.register(ItemStack, ItemEventListener) 方法注册这个接口的实现。

## ItemRegistry

这是一个类。用于存放对特定物品的监听器。

### register(ItemStack item, ItemEventListener listener)

此方法用于注册一个对特定物品的监听器。

完整签名是:

    public static void register(ItemStack item, ItemEventListener listener)

其中:

    item 表示 将被监听的物品
    listener 表示 监听器实例

### getByItem(ItemStack item)

此方法用于获取所有针对 item 物品的监听器实例。

完整签名是:

    public static List<ItemEventListener> getByItem(ItemStack item)

其中:

    item 表示 (可能)被监听的物品

返回值是一个可存放 ItemEventListener 的实例 的 List 实例。

注意，此方法一定不会返回 null ，但列表有没有 ItemEventListener 的实例就要用 isEmpty() 方法判断了。