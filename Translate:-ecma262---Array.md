ß： from https://tc39.github.io/ecma262/#sec-array
## 22.1.3.26 splice(start, deleteCount, ...items)
[look here: original](https://tc39.github.io/ecma262/#sec-array.prototype.splice)
> note：当使用两个以上的参数调用splice 方法时，会从start 开始，共计deleteCount 个元素被items 替换，被删除的元素会放入一个新的数组返回
### the following steps are token:
1. 声明O 将this.value转化为对象类型，null，undefined 抛出错误。[规则](https://tc39.github.io/ecma262/#sec-toobject)
2. 
