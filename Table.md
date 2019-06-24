### Lua表（table）

表示lua独有的一种数据结构，地位就像字典之于C#。不同的是，lua出来string、number这些基本类型之外，只有一个table表数据结构，而它丰富的自由度，也能任意扩展跟模拟一些其他语言的数据结构

#### 表的创建

1. myTable = {}  创建一个张空表

2. myTable = {key1 = value1, key2 = value2}

   这种情况下有多种方式可以创建，却决于你需要用的是那种形式的数据格式，比如：

   - 数组型：myTable = {[1] = "小A", [2] = "小B", [3] = "小C", [4] = "小D"} 或者myTable = {1, 2, 3, 4}
   - 字典型：myTable = {["name1"] = "小A",  ["name1"] = "小B"}，或者直接myTable = {name1 = "小A"，name2 = "小B"}
   - 混合型：myTable = { {[1] = {["name"] = "小A";  "age" = 5}},   {[2] = {["name"] = "小B";  "age" = 5}}}
   - 自由组合型：myTable = {['name'] = "小A",  ['age'] = 10; ['favor'] = {}; GetAge = function() return 10 end }

数组型的表以数组下标来进行读取。

- 赋值直接根据下标读取然后修改值：myTable[1] = "小F"，可直接修改元素。
- 删除元素则直接将对应的值赋值为nil即可：myTable[1] = nil
- lua中数组是无序的，只是下标对应了值，因此能根据下标进行取值/赋值操作

字典型，跟C#的Dictionary一样，一个key对应一个value值，key可以是任意类型，而value则不定，但是为了保持数据一致性，通常key是同类型，value也都是同类型，否则容易出现一些数据类型错误。当然如果自信能够任意掌控，则没有这么多限制

- 取值跟赋值的时候，直接根据key进行操作：myTable["name1"] = "小C"
- 删除元素，直接将value赋值为nil表示删除元素：myTable["name1"] = nil
- 

需要注意的是，一旦删除元素，也就是将元素的值设置为nil，字典型的是没有什么问题的。但是数组型的就需要谨慎了，如果将数组中间的值赋值为nil，则在以ipairs进行遍历的时候，以nil之后的都将遍历不出来，也就是说，ipairs遍历到值为nil的时候，直接中断了循环。但是不影响直接以下标读取nil后面的值，这点比较容易坑到自己。而以pairs进行遍历则没有这个问题，pairs遍历数组时遇到中间删除的它会输出nil，pairs遍历字典型的则会直接跳过nil值的。具体原理在于table的存储方式跟两种遍历之间的差别，后面再说。

混合型跟自由组合型是字典的扩展类型，纯属个人归纳，操作都跟字典差不多，只是在细节上有些区别，更自由一些

#### 表的操作

##### 插入元素

- 数组型插入

  lua内置了数组型table的增删方法。数组型table的插入使用的是 table.insert(t, pos, value)，t为需要插入的表，pos为需要的下标，如果不填pos的话，则默认插入数组的尾部，value为需要插入的值。例如：myTable = {1, 2, 3, 5}, 在下标4的位置插入4：table.insert(myTable, 4, 4)。如果不写pos：table.insert(myTable, 4)则表示将值4填入下标为5的位置（因为数组长度为4），插入的话，目标位置前的不变化，目标位置之后的顺位移动一位。

- 字典型插入

  字典型由于没有下标一说，因此想要插入一个值，直接添加相应的key跟value即可：t = {[1001] = "小A"，[1002] = "小B"}，插入一个1003，则 t[1003] = "小C" 就可以了。如果字典的key是string格式的，则也可以用“table.key”的方式进行插入，

- 混合型/自由型插入

  自有型的可以使用字典型的插入方式进行插入，也可以直接以“table.key”的方式进行加入，比如 t ={ name = "小A"， age = 10 }，那么加入我们需要在t中插入小A的爱好，那么就可以写为：t.favor = "斗地主"，这样会方便一点，就是看上去随意了些

#### 删除元素

- 数组型删除

  同样使用内置的方法进行删除元素，table.remove(t, pos)。t 是需要删除的表，pos是需要删除的位置：myTable[1] = nil

- 字典型删除

  字典型的table删除则直接赋值为nil即可：myTable[1001] = nil  删除key为1001的元素，或者使用”table.key"进行方式删除： t ={ name = "小A"， age = 10 },  t.age = nil，同样可以达到效果

- 混合型/自由型删除 

  跟字典型一样，直接赋值为nil即可，例如有一个表为 t ={ name = "小A"， age = 10 }，我们需要删除t的age：t ["age"] = nil，当然，也可以使用”table.key"进行删除：t.age = nil，两种删除方式都可以

#### 排序元素

- 数组型

  数组型的排序使用的是内置的table.sort(t, comp)，t是需要排序的数组table，comp是排序函数。comp排序函数可以不传递，默认采用 '<' 排序。传入排序函数则表示使用自定义排序方式。例如：

  ``` 
  t = {3,5,1,6,2} 
  print(table.concat(t, "_"))  -- 输出：3_5_1_6_2
  table.sort(t) 
  print(table.concat(t, "_"))  -- 输出：1_2_3_5_6
  ```

- 非数组型无法排序

#### 迭代器

lua迭代器分为无状态迭代器，多状态迭代器。无状态迭代器不保存任何迭代状态，多状态的迭代器保存迭代状态。两者的区别在于是否会在迭代函数内部创建并返回闭包。两者各有优劣，无状态的避免了创建闭包，有状态则可以遍历非数组table；

lua中的迭代器典型的为ipairs跟pairs，ipairs是无状态迭代器；迭代器调用时，返回下一个元素的值跟对应的下标，比如调用 t[1] 时，返回的为 t[2], 2，如果下个元素为nil，则结束循环

- ipairs 

  模拟lua的ipairs，迭代函数为iterator，传入表t 跟下标index，每次index加1，然后根据index去表中取值，取到则返回对应的下标跟值，没取到则结束循环

  ```
  function iterator(t, index)
      index = index + 1
      if t[index] then
          return index, t[index]
      end
  end
  
  function cIpairs(t)
      return iterator, t, 0
  end
  
  t3 = {2, 1, 4, 5, 6}
  for i, v in cIpairs(t3) do
      print(i,v)
  end
  ```

- pairs 

  pairs 是非数组型表的遍历，当然也可以遍历数组型，为多状态迭代器。每次循环返回一个闭包函数，在闭包函数里面计算并返回对应的key的值或者nil，如果返回值是nil则结束循环。

  ```
  function iterator(t)
      local index = 0
      return function()
          index = index + 1
          if index <= #t then
              return index, t[index]
          end
      end
  end
  
  function iterator2(t)
      local index = 0
      return function()
          index = index + 1
          return next(t, index)
      end
  end
  
  t3 = {2, 1, 4, 5, 6}
  for i, v in iterator2(t3) do
      print(i, v)
  end
  ```

  iterator跟iterator2都包含一个闭包函数，里面计算下一个元素是否是nil。pairs是根据next的返回值判断是否还有下一个元素，相当于iterator2。区别在于我们使用的table隔了一层，无法直接取到key进行判断，所以只能遍历数组tabl

需要注意的是，数组的插入跟删除不建议使用直接赋值为nil的方式，因为这样一来，势必导致数组的长度出现诡异的问题，而导致无法遍历到需要的内容，比如一个表中间的下标对应的值被赋值为nil，那么，有可能这个下标之后的所有元素都无法正常遍历到，因为ipairs遍历到第一个元素为nil时就结束循环了。

还可能引起数组排序遇到问题，即传入的元素为nil，会直接导致排序出错

正确的方式应该是使用table.insert 跟 table.remove 进行增删操作。

