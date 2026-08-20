什么是 JSON 文件？

JSON 文件是一种以标准方式组织数据的文件。简而言之，JSON 是一种存储数据的方式。仅此而已，它不是一种编程语言。

JSON 由各种括号、逗号和双引号组成。大多数情况下，JSON 结构会以键值对（类似字典）的形式呈现数据。例如：

```json
{
  "key": "value"
}
```

当数据用花括号括起来时，你就有了一个对象（object）。上面例子中，外层花括号包裹了整个对象，确保所有数据组合在一起。左边的文本字符串，即“键”（key），只是一个名称，可以使用任何有效的名称。键必须用双引号括起来。

---

数据类型

JSON 在定义值时支持多种数据类型：对象（object）、数组（array）、字符串（string）、数字（number）、布尔值（boolean）和空值（null）。

```json
{
  "string": "一些文本",
  "number": 5.67,
  "boolean": true,
  "empty": null
}
```

· 字符串：一组字符，即文本。
· 数字：直接的数值，不带双引号。
· 布尔值：只能是 true 或 false，全部小写且不带双引号。
· 空值：表示空值。当值尚未确定，但对象可能需要包含某个特定键以保持所有对象键名一致时，这会很有用。

另外请注意每个值后面的逗号，它告诉 JSON 接下来还有下一个值。这很重要，因为 JSON 文件可以被压缩以节省磁盘空间，压缩时通常会移除所有换行和空格，因此让 JSON 知道下一个值的位置非常关键。

---

数组（Arrays）

数组（或称列表）是一种非常有用的数据类型，用于按顺序保存一组数据。数组由方括号 [ 和 ] 组成，可以在其中放入任何值，并用逗号分隔。例如：

```json
{
  "name": "John Doe",
  "grades": [5, 6, 5.5, 1, 7, 7.5],
  "passed": true
}
```

请注意，数组元素可以是任何类型，包括对象甚至其他数组：

```json
{
  "name": "John Johnsson",
  "studentNumber": "09846115",
  "classes": [
    {
      "name": "Agriculture",
      "points": 4,
      "year": 2021
    },
    {
      "name": "Computer science",
      "points": 4,
      "year": 2021
    }
  ]
}
```

---

对象（Objects）

我们可以在 JSON 对象内部像之前那样继续定义 JSON 对象，这称为嵌套（nesting）。

```json
{
  "name": "John Doh",
  "course": {
    "name": "Information Technologies",
    "points": 4,
    "year": 2020,
    "retake": false
  }
}
```

这里我们创建了一个名字相似的学生对象。该学生修读一门课程，这门课程本身也是一个对象，其中包含更多的键值对。

注意我们在对象内部使用花括号来创建嵌套对象。

---

总结

JSON 是一种在 .json 文件中存储数据的方式。它比 CSV 或 Excel 表格更强大、更高级。它的语法可能上手稍难，但一旦掌握，就永远不会忘记。

参考来源：JSON in plain English