[【Unity面试篇】Unity 面试题总结甄选 ｜热更新与Lua语言 | ❤️持续更新❤️_unity lua面试-CSDN博客](https://xiaoy.blog.csdn.net/article/details/131693960)

## Lua中 pairs与ipairs区别
pairs会遍历所有key，对于key的类型没有要求，遇到nil时可以跳过，不会影响后面的遍历，既可以遍历数组部分，又能遍历哈希部分。
ipairs只会从1开始，步进1，只能遍历数组部分， 中间不是数字的key忽略, 到第一个不连续的数字为止（不含），遍历时只能取key为整数值，遇到nil时终止遍历。


lua深拷贝和浅拷贝
对于非表的数据结构，只有深拷贝。即拷贝后两者互不相干

对于表，普通的赋值等于号是浅拷贝，两者指向同一张表，修改其一会影响另一个。深拷贝需要使用如下递归函数实现

```lua
function deepcopy(orig, seen)
    --防止表自己引用自己
    seen = seen or {}
    if seen[orig] then
        return seen[orig]
    end

    local orig_type = type(orig)
    local copy
    if orig_type == 'table' then
        copy = {}
        seen[orig] = copy
        for orig_key, orig_value in pairs(orig) do
            copy[deepcopy(orig_key, seen)] = deepcopy(orig_value, seen)
        end
        setmetatable(copy, deepcopy(getmetatable(orig), seen))
    else
        copy = orig
    end
    return copy
end
```