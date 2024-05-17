`
fun processChatResults(): String {
        chatResultPanacheQuery().list().forEach { chatResult ->
            val originalText = chatResult.originalText ?: return@forEach
            val annoId = originalText.annoId ?: return@forEach

        }
        return "ok"
    }
`
1. 从`chatResultPanacheQuery().list()`获取聊天结果列表，并对每个聊天结果执行以下操作：
   - 获取`originalText`，如果为空，则跳过当前聊天结果。

# kotlin return @return什么意思
在你提供的代码示例中，`return@forEach`表示从`forEach` lambda表达式中返回，而不是从整个`processChatResults`函数中返回。这允许你在处理聊天结果列表时跳过当前聊天结果，并继续处理列表中的下一个聊天结果。
# foreach 里是否可以用continue代替return@foreach
在Kotlin中，`forEach`是一个高阶函数，它接受一个lambda表达式作为参数。在这种情况下，使用`continue`是不允许的，因为`continue`关键字仅适用于常规循环（如`for`或`while`循环）。

在`forEach` lambda表达式中，你应该使用`return@forEach`来达到类似`continue`的效果。这将使你跳过当前迭代并继续处理下一个元素。

如果你想使用`continue`，你可以将`forEach`替换为常规`for`循环，
