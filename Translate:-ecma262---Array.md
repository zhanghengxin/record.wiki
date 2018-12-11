ß： from https://tc39.github.io/ecma262/#sec-array
## 22.1.3.26 splice(start, deleteCount, ...items)
[look here: original](https://tc39.github.io/ecma262/#sec-array.prototype.splice)
> note：当使用两个以上的参数调用splice 方法时，会从start 开始，共计deleteCount 个元素被items 替换，被删除的元素会放入一个新的数组返回
### the following steps are token:
~~~js
/**
** parmas - start
** parmas - deleteCount
** parmas - ...items
**/
let O = ToObject(this.value) // null，undefined 抛出错误。
let len = O.length //this.value.length
let relativeStart = ToInteger(start) // 将start转化为整型数字
if(relativeStart < 0) // 这一步是为了避免|start| > len 的尴尬
    let actualStart = max((len+relativeStart), 0) // start为负数，从后往前
else
    let actual = min(relactiveStart, len) // start为0或者正数，取最小的
if(this.arguments.length === 0){
    let insertCount = 0
    let actualDeleteCount = 0
} else if(this.arguments.length === 1){
    let insertCount = 0
    let actual DeleteCount = len -actualStart
} else {
    let insertCount = this.arguments.length - 2
    let dc = ToInteger(deleteCount) // 删除总计数
    let actualDeleteCount = min(max(dc, 0), len - actualStart)
}
if(len + insertCount - actualDeleteCount > 2^53 - 1)
    throw new error(TypeError)
let A = ArraySpeciesCreate(O, actualDeleteCount)
let k = O
while k < actualDeleteCount
    let from = ToString(actualStart + k)
    let fromPresent = HasProperty(O, from)
    if(fromPresent){
        let fromValue = Get(O, from)
        PerForm
    }
~~~
ToObject [规则](https://tc39.github.io/ecma262/#sec-toobject)
