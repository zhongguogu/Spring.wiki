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
```




