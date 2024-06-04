`
   for (regNumRegex in regNumRegexLists) {
             regNumRegex.matches(lines.get(0)).let {
                 if (it) {
                     regNumRegex.find(lines.get(0))?.groupValues?.get(1)?.let {
                         log.info { "d71a0baa | find reg_num = $it" }
                         result = it 
                         return it
                     }
                 }
             
         }

`

简化后：
`
val result = regNumRegexLists.asSequence()
    .firstOrNull { it.matches(lines[0]) }
    ?.find(lines[0])?.groupValues?.get(1)
    ?.also { log.info { "d71a0baa | find reg_num = $it" } }
`



***
```
  var result: String? = null
         for (candidate in candidates) {
             result = regNumRegexLists.asSequence()
                 .firstOrNull { it.matches(candidate) }
                 ?.find(candidate)?.groupValues?.get(1)
                 ?.also { log.info { "d71a0baa | find reg_num = $it" } }
             if (!result.isNullOrEmpty()) {
                 break
             }
         }
```
#变换后
```
   val result = candidates.asSequence()
    .mapNotNull { candidate ->
        regNumRegexLists.asSequence()
            .firstOrNull { it.matches(candidate) }
            ?.find(candidate)?.groupValues?.get(1)
            ?.also { log.info { "d71a0baa | find reg_num = $it" } }
```
`
```
      //find matched draft basis regulation which match draftBasisRegexes in originalText and return the first group value
        var draftBasisText = ""
        originalText.lines().forEachIndexed {lineIdx,line ->
            draftBasisRegexes.forEachIndexed { index,draftBasisRegex ->
                val matchResult = draftBasisRegex.find(line)
                if (matchResult != null) {
                    draftBasisText = matchResult.groupValues[1]
                    log.info { "4f4380f5 | extract draft basis regulation: $draftBasisText from $line" }
                    return@forEachIndexed // 类似于 break，跳出当前迭代
                }
            }
            if(draftBasisText.isNotEmpty()) return@forEachIndexed
        }


```
优化后
```
 val draftBasisText = originalText.lines().asSequence()
    .mapNotNull { line -> draftBasisRegexes.firstNotNullOfOrNull { it.find(line)?.groupValues?.get(1) } }
    .firstOrNull() ?: return emptyList()

log.info { "4f4380f5 | extract draft basis regulation: $draftBasisText from $originalText" }
这段代码通过正则表达式匹配从文本中提取信息，使用 asSequence() 是为了提高性能。让我们详细分析一下这段代码的每一部分，并解释它的作用：

kotlin
originalText.lines().asSequence()
    .mapNotNull { line -> 
        draftBasisRegexes.firstNotNullOfOrNull { it.find(line)?.groupValues?.get(1) } 
    }
    .firstOrNull() ?: return emptyList()

# 代码解释

## originalText.lines():

将 originalText 按行分割成一个 List<String>，其中每个元素代表原始文本的一行。
## asSequence():

将 List<String> 转换为 Sequence<String>，以便后续操作采用懒计算方式进行。懒计算只有在需要最终结果时才会执行，避免了中间结果的创建和内存开销。
## mapNotNull { line -> ... }:

对每一行 (line) 进行操作，并将结果应用于每一行。
使用 mapNotNull 的原因是，如果操作结果为 null，该行会被过滤掉，不会包含在结果序列中。

## draftBasisRegexes.firstNotNullOfOrNull { it.find(line)?.groupValues?.get(1) }:

对每一行 line，尝试在 draftBasisRegexes 中找到第一个匹配的正则表达式，并提取匹配组中的第一个值（即 groupValues[1]）。
draftBasisRegexes 是一个包含多个正则表达式的集合。
firstNotNullOfOrNull 会遍历 draftBasisRegexes，并返回第一个非 null 的匹配结果，如果没有匹配到则返回 null。

## firstOrNull():

获取序列中的第一个非 null 的值。如果整个序列中没有非 null 的值，则返回 null。
?: return emptyList():

如果 firstOrNull() 返回 null，则返回一个空列表 emptyList()。
这个操作确保了如果没有找到任何匹配结果，函数会直接返回一个空列表，而不是继续执行后续代码。
为什么使用 asSequence()
性能优化: 通过使用 asSequence()，整个操作链采用懒计算方式，只有在调用 firstOrNull() 时才会逐行处理文本。这种方式避免了在中间步骤创建和存储多个中间结果，尤其适合处理大文本或需要进行多次链式操作时。
资源效率: 懒计算减少了内存消耗和垃圾回收的开销，尤其是在处理大数据集时，性能优势更加明显。
示例代码
kotlin
复制代码
fun extractInfo(originalText: String, draftBasisRegexes: List<Regex>): List<String> {
    return originalText.lines().asSequence()
        .mapNotNull { line -> 
            draftBasisRegexes.firstNotNullOfOrNull { it.find(line)?.groupValues?.get(1) } 
        }
        .firstOrNull() ?: emptyList()
}
结论
这段代码通过使用 asSequence() 提高了性能和资源效率，在处理大文本时尤其有效。它结合了正则表达式匹配和懒计算策略，有效地提取了需要的信息，并在未找到任何匹配结果时返回一个空列表。
```
originalText.lines():

将 originalText 按行分割成一个 List<String>，其中每个元素代表原始文本的一行。
asSequence():

将 List<String> 转换为 Sequence<String>，以便后续操作采用懒计算方式进行。懒计算只有在需要最终结果时才会执行，避免了中间结果的创建和内存开销。
mapNotNull { line -> ... }:

对每一行 (line) 进行操作，并将结果应用于每一行。
使用 mapNotNull 的原因是，如果操作结果为 null，该行会被过滤掉，不会包含在结果序列中。
draftBasisRegexes.firstNotNullOfOrNull { it.find(line)?.groupValues?.get(1) }:

对每一行 line，尝试在 draftBasisRegexes 中找到第一个匹配的正则表达式，并提取匹配组中的第一个值（即 groupValues[1]）。
draftBasisRegexes 是一个包含多个正则表达式的集合。
firstNotNullOfOrNull 会遍历 draftBasisRegexes，并返回第一个非 null 的匹配结果，如果没有匹配到则返回 null。
firstOrNull():

获取序列中的第一个非 null 的值。如果整个序列中没有非 null 的值，则返回 null。
?: return emptyList():

如果 firstOrNull() 返回 null，则返回一个空列表 emptyList()。
这个操作确保了如果没有找到任何匹配结果，函数会直接返回一个空列表，而不是继续执行后续代码。
为什么使用 asSequence()
性能优化: 通过使用 asSequence()，整个操作链采用懒计算方式，只有在调用 firstOrNull() 时才会逐行处理文本。这种方式避免了在中间步骤创建和存储多个中间结果，尤其适合处理大文本或需要进行多次链式操作时。
资源效率: 懒计算减少了内存消耗和垃圾回收的开销，尤其是在处理大数据集时，性能优势更加明显。





