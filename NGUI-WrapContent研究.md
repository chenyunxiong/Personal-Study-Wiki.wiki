### UIWrapContent

游戏中不免有一些需要长列表的且需要滑动的页面，这也就导致如果不进行item的重复利用，会生成大量的item子节点，导致scrollview的计算量变得非常大，进而导致游戏卡顿等后果。NGUI的UIWrapContent正是用以解决这个问题。

UIWrapContent可以使用大于等于2个的item子物体进行循环利用，具体几个需要看页面情况，保证不穿帮即可。UIWrapContent需要配合UIScrollView，因为需要滑动，而UIScrollView会强制添加UIPanel，也就是说，实现循环机制，这三个组件缺一不可

#### 原理图解

``` sequence
UI界面 -> UI界面: 初始化WrapContent()
note right of UI界面:赋值minIndex
note right of UI界面:赋值maxIndex
note right of UI界面:注册onInitializeItem

Unity -> WrapContent:Start()
note left of WrapContent:排列所有子物体
note left of WrapContent:SortBasedOnScrollMovement()
note left of WrapContent:WrapContent()
note left of WrapContent:绑定Panel的onClipMove委托

ScrollView -> WrapContent:Drag()
note right of WrapContent:当拖拽ScrollView
ScrollView -> UIPanel:onClipMove()
note left of UIPanel:驱动onClipMove

UIPanel -> WrapContent:OnMove()
note right of WrapContent: WrapContent()
WrapContent -> WrapContent:UpdateItem()
note right of WrapContent: 刷新子物体位置
note right of UI界面: 调用onInitializeItem委托
WrapContent -> UI界面:响应onInitializeItem委托
note right of UI界面:刷新item数据跟UI
```

*页面响应 UIWrapContent 的 onInitializeItem 委托的前提是注册了这个委托*

#### 详解

UIWrapContent真正重要的属性有：

- temSize：这是子物体的间距
- minIndex：item总数据的最小值
- maxIndex：item总数据的最大值
- onInitializeItem：item更新委托
- SortBasedOnScrollMovement()：将子物体根据UIScrollView的方向进行排序
- WrapContent()：计算偏移，如果满足一定条件的话，调用UpdateItem()更新子物体
- UpdateItem()：更新子物体

当minIndex等于maxIndex等于0的时候，可以无限滑动。可以看出来，真正重要的是WrapContent()这个方法，那么WrapContent做了什么呢？

1. 计算panel的中心点center

   ``` 
   Vector3[] corners = mPanel.worldCorners;
   for (int i = 0; i < 4; ++i) {
   	Vector3 v = corners[i];
   	v = mTrans.InverseTransformPoint(v);
   	corners[i] = v;
   }
   Vector3 center = Vector3.Lerp(corners[0], corners[2], 0.5f); // panel中心点
   ```
2. 计算子物体覆盖的范围extents（高度或者长度），也就是所谓上/下边界

   ```
   float extents = itemSize * mChildren.Count * 0.5f; // 子物体覆盖的一半，也就是上或者下边界，用以计算偏差
   ```

3. 遍历所有子物体，计算子物体localPosition与panel中心点center的差值，如果差值的绝对值大于边界extents，表明这个子物体已经需要更新

   ```
   for (int i = 0, imax = mChildren.Count; i < imax; ++i) {
   	Transform t = mChildren[i];
   	float distance = t.localPosition.y - center.y;
   	if (distance < -extents) {
   		// 表明需要进行移动更新操作
   	}
   }
   ```

4. 计算子物体的新位置（当前位置+/-边界高度）并重新赋值给当前物体，也就是一旦超出边界则从最顶部移动到最底部，或者从最底部移动到最顶部；计算子物体所对应的数据的下标 realIndex（计算后的位置/itemSize）

   ```
   if (distance < -extents) {
   	Vector3 pos = t.localPosition;
   	pos.y += ext2;
   	distance = pos.y - center.y;
   	int realIndex = Mathf.RoundToInt(pos.y / itemSize);
   	if (minIndex == maxIndex || (minIndex <= realIndex && realIndex <= maxIndex)) {
   		t.localPosition = pos;
   		UpdateItem(t, i); // 更新Item子物体
   	}
   	else allWithinRange = false;
   }
   ```

   

5. 调用 UpdateItem() 刷新子物体

6. 调用 onInitializeItem 委托通知订阅者变化

   ```
   protected virtual void UpdateItem (Transform item, int index) {
   	if (onInitializeItem != null) {
   		int realIndex = (mScroll.movement == UIScrollView.Movement.Vertical) ?
   			Mathf.RoundToInt(item.localPosition.y / itemSize) :
   			Mathf.RoundToInt(item.localPosition.x / itemSize);
   		onInitializeItem(item.gameObject, index, realIndex);
   	}
   }
   ```

#### 使用

##### 准备：

数据一份 whichList，最好以List或者数组最美，一个挂载有UIScrollView根UIPanel的GameObject，这个GameObject包含一个子物体，上面挂载了UIWrapContent；设置WrapContent的itemHeight为合适的大小；一个用于显示的item，上面挂载对应的数据类ItemClass，刷新子物体位置以后，还要将UIScrollView重置到初始位置

##### 初始化：

```
wrapContent.minIndex = -(whichList.Count - 1);	  // 数据下标下限
wrapContent.maxIndex = 0; 						// 数据下标上限
wrapContent.onInitializeItem += OnInitializeItem;   // 订阅 onInitializeItem 委托
wrapContent.SortBasedOnScrollMovement ();		 // 刷新子物体的位置信息
```

或

```
wrapContent.minIndex = 0 					// 数据下标下限
wrapContent.maxIndex = whichList.Count - 1;   // 数据下标上限
wrapContent.onInitializeItem += OnInitializeItem; // 订阅 onInitializeItem 委托
wrapContent.SortBasedOnScrollMovement (); 	  // 刷新子物体的位置信息
```

需要注意的是，SortBasedOnScrollMovement ()是需要在UIWrapContent在场景中显示的情况下才会起作用，方法里面对子物体的显示状态进行了判断，因此，这个方法跟前面的赋值并不一定需要在一起调用，这里只是做个示范。代码如下：

```
mChildren.Clear();
for (int i = 0; i < mTrans.childCount; ++i) {
	Transform t = mTrans.GetChild(i);
	if (hideInactive && !t.gameObject.activeInHierarchy) continue;
		mChildren.Add(t);
}
```

OnInitializeItem方法：第一个参数是对应的子物体的GameObject， 第二个参数wrapIndex是第几个子物体的Index，第三个参数realIndex是计算得出的数据list中的下标

```
public void OnInitializeItem (GameObject itemObj, int wrapIndex, int realIndex) {
	if (-realIndex >= 0 && -realIndex < whichList.Count) {
		ItemClass tmpItem = itemObj.GetComponent<ItemClass> ();
		tmpItem.Data = whichList[-realIndex];
	}
}
```

根据初始化时的minIndex跟maxIndex的区别，这里的条件判断也跟着有所区别。如果minIndex跟maxIndex的范围为[0, whichList.Count - 1]  那么这里的realIndex就都是负值，反之则都是正值。因此判断跟取值的时候需要进行相应的转化。

ItemClass是子物体Item上面挂载的数据类，Data是对应的数据格式。

这些准备好以后，就可以在场景的WrapContent子节点下生成恰当的Item个数，可以用代码生成，也可以在场景中事先放好。区别不大。

如果是代码生成子item，则需要在生成后再调用wrapContent.SortBasedOnScrollMovement () 对子物体进行刷新操作

以上完成以后，就可以正常使用WrapContent了，可能出现的问题：

1. 数据跟index对不上，有可能是初始化时minIndex跟maxIndex错误，也有可能是在wrapContent物体没有激活的情况下就调用了刷新方法 wrapContent.SortBasedOnScrollMovement (); 
2. UI显示的数据重复，可能是使用了错误的index，我们需要使用的应该是realmIndex，而不是wrapIndex
3. 刚开始数据显示错误，有可能是使用了UITable跟UIGrid进行了刷新Item位置，导致位置出现偏差，UIWrapContent不需要跟UITable、UIIGrid一块使用

#### 局限

1. 源码中的UIWrapContent有所局限，只支持一列或者一行item的重复利用，多了就没有办法。如果有需要，可以自己手动添加方法进行扩展，使其支持多行多列。或者将多行多列想办法转换成一行一列
2. 无法支持跳转到中间部分，因为SortBasedOnScrollMovement ()会将所有子物体从0开始进行重置位置并排序

#### 扩展

##### 跳转到任意Item

源码可知，UIWrapContent是使用子物体的localPosition来计算其对应数据在list中的下标Index的。而每次调用SortBasedOnScrollMovement ()必然会将所有子物体从0开始重新计算位置。

而所有UIScrollView下的子物体的位置都是由UIScrollView滑动来计算的，因此只需要控制UIScrollView的位置，并将UIWrapContent 的 SortBasedOnScrollMovement () 换成根据当前位置进行计算的就可以实现跳转到中间的操作。

在UIWrapContent中新增 SetChildPositionAppropriate()方法：

```
 void SetChildPositionAppropriate() {
    float extents = itemSize * mChildren.Count * 0.5f;
    Vector3[] corners = mPanel.worldCorners;
    for (int i = 0; i < 4; ++i){
        Vector3 v = corners[i];
        v = mTrans.InverseTransformPoint(v);
        corners[i] = v;
    }
    Vector3 center = Vector3.Lerp(corners[0], corners[2], 0.5f);
    float halfPanelLength;
    if (mHorizontal) {
        halfPanelLength = Mathf.Abs(center.x - corners[0].x);
    }
    else {
        halfPanelLength = Mathf.Abs(center.y - corners[0].y);
    }
    if (extents < halfPanelLength) { //当用于填充的items不能满足一个屏幕的情况 
        extents = halfPanelLength;
    }
    int skipCount = (int)(Mathf.Abs(mHorizontal? center.x : center.y) - extents) / itemSize;
    if (skipCount < 0) {
        skipCount = 0;
    }
    if (maxIndex != minIndex)//无限循环的情况不考虑列表尾部的处理
    {
        int dataCount = Mathf.Abs(maxIndex - minIndex) + 1;
        if (skipCount + mChildren.Count > dataCount){
            skipCount = dataCount - mChildren.Count;
            if (skipCount < 0){
                skipCount = 0;
            }
        }
    }
    // 更新所有子物体
    for (int i = 0, imax = mChildren.Count; i < imax; ++i) {
        Transform t = mChildren[i];
        t.localPosition = mHorizontal ? new Vector3((i + skipCount) * itemSize, 0f, 0f) : new Vector3(0f, -(i + skipCount) * itemSize, 0f);
        UpdateItem(t, i);
    }
}
```

主要是skipCount，计算方式为：panel的中心点center与边界extent的差值（表示当前UIScrollView移动到了的位置），这个值与间距itemSize的商就是当前已经移动过的item数量，

dataCount，即数据List 长度为 maxIndex 与 minIndex 差的绝对值加1，然后更新子物体的时候，直接从跳过的位置进行计算

需要注意的是，调用这个方法之前，需要调用UIScrollView的MoveRelative(Vector3 pos) 方法，将UIScrollView移动到相应的位置