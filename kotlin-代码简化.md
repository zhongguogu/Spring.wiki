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