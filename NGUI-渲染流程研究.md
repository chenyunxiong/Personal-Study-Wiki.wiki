### NGUI渲染流程

NGUI是以 _depth_ 的参数控制各个 _UIWidget_ 的前后关系的。所有继承自 _UIWidget_ 的包括 _UISprite_ 、 _UILabel_ 等这些继承自 _UIWidget_ 的组件（为方便，下方说到 *UIWidget* 包括UISprite等继承自 *UIWidget* 的类），_UIPanel_ 也有 _depth_，UIPanel是调整整个Panel与Panel之间的层级关系。而UIWidget的depth是调整UIWidget之间的层级关系。首先我们看UIWidget的_depth_的 set 代码：

```
set{
    if (mDepth != value) {
	if (panel != null) panel.RemoveWidget(this);
	mDepth = value;
	if (panel != null){
	    panel.AddWidget(this);
	    if (!Application.isPlaying){
	    panel.SortWidgets();
	    panel.RebuildAllDrawCalls();
	}
    }
#if UNITY_EDITOR
	NGUITools.SetDirty(this);
#endif
}
```

可看出一旦 *UIWidget* 的 *depth* 变化以后，*UIWidget* 所属的 *UIPanel* 会更新保存的 *UIWidget* 列表（先删除后插入），这是因为UIPanel中的UIWiidget顺序影响到渲染先后顺序。关于 *UIPanel* 可参考《UIPanel》。

UIPanel 保存了子节点下的所有UIWidget元素，这里 *depth* 变化以后，进行了删除跟插入操作。而这个删除跟增加UIwidget 也干了一堆事，且看：

1. RemoveWidget()

   ```
   public void RemoveWidget (UIWidget w) {
   	if (widgets.Remove(w) && w.drawCall != null) {
   	    int depth = w.depth;
   	    if (depth == w.drawCall.depthStart || depth == w.drawCall.depthEnd)
   	    mRebuild = true;
   	    w.drawCall.isDirty = true;
   	    w.drawCall = null;
   	}
   }
   ```

   一旦满足条件则将 *mRebuilt* 值设置为 true，在UIPanel的 *LateUpdate()* 方法中，会遍历所有的UIPanel并更新新每个UIPanel的UIWidget跟DrawCall。而一旦 *mRebuild* 为true以后，会重新构建全部的DrawCall

   ```
   if (mRebuild){
   	mRebuild = false;
   	FillAllDrawCalls();
   }
   ```

2. AddWidget()

   ```
   public void AddWidget (UIWidget w) {        
   	... 省略一堆插入代码
   	FindDrawCall(w);
   }
   ```

插入一个新的 *UIWidget* 必然会调用一次 *FindDrawCall()* 方法，根据 *UIWidget* 的 *depth* 将新插入的 *UIWidget* 放入到合适的 DrawCall 中。

3. FindDrawCall()

```
   public UIDrawCall FindDrawCall (UIWidget w){
       .... //省略部分
       for (int i = 0; i < drawCalls.Count; ++i){
           UIDrawCall dc = drawCalls[i];
   	   int dcStart = (i == 0) ? int.MinValue : drawCalls[i - 1].depthEnd + 1;
   	   int dcEnd = (i + 1 == drawCalls.Count) ? int.MaxValue : drawCalls[i + 1].depthStart - 1;
   	   if (dcStart <= depth && dcEnd >= depth) {
   	       if (dc.baseMaterial == mat && dc.shader == shader && dc.mainTexture == tex) {
   	           if (w.isVisible){
   		       w.drawCall = dc;
   		       if (w.hasVertices) dc.isDirty = true;
   		           return dc;
   		   }
   	       }
   	       else mRebuild = true;
   	       return null;
   	   }
     }
     mRebuild = true;
     return null;
}
```

遍历所属 *UIPanel* 所有的 *DrawCall*，如果当前 *UIWidget* 的 *depth* 在其中一个 drawCall的范围之内，则将此DrawCall赋值给当前 *UIWidget*

以上可知：增删 *UIWidget* 以后，UIPanel 保存的 UIDrawCall 跟 widgets list 都会跟着刷新一遍。那么什么情况下会有*UIWidget* 增删操作呢。有两种：

1. 新建 *UIWidget* 

   由于 *UIWidget* 都使用了[ExecuteInEditMode] 特性（在每个类的顶部），这个特性的作用是在Editor模式（编辑模式）下能够运行。因此我们新建 *UIWidget* 的时候，Awake()、 Start()、Update()等这些方法会自动调用

   ```
   protected void Start (){ // 在父类 UIRect.cs 中
   	mStarted = true;
   	OnInit();
   	OnStart();
   }
   protected override void OnInit (){
       ...
       RemoveFromPanel();
       ...
   }
   protected override void OnStart (){
       ...
       CreatePanel();
   }
   public UIPanel CreatePanel (){
       ...
       panel.AddWidget(this);
       ...
   }
   ```

   Start() 方法写在父类 *UIRect.cs* 中, 里面会调用两个方法 *OnInit()*、*OnStart*，最后都有增删操作

2. 更改已有的 *UIWidget* 的 *depth*

   更改 *depth* 的过程就是上面的流程，最终也会有增删操作


UIPanel的静态变量 *list* 保存了当前所有激活状态的UIPanel。在UIPanel的LateUpdate方法中，遍历 *list* 并调用每个UIPanel自己的 *UpdateSelf()* 方法。

```
void UpdateSelf (){
	mHasMoved = cachedTransform.hasChanged;
	UpdateTransformMatrix();
	UpdateLayers();
	UpdateWidgets();
	if (mRebuild){
		mRebuild = false;
		FillAllDrawCalls();
	}
	else
	{  ... } // 省略
}
```

UpdataLayer() 是保证UIPanel下的 *UIWidget* 的Layer都跟UIPanel保持一致。

UpdateWidgets() 是刷新UIPanel下的可见 *UIWidget* 的位置信息，并将数据更新到 *UIWidget* 对应的 *UIGeometry* 中。*UIGeometry* 是 *UIWidget* 的数据类，每个 *UIWidget* 都存在一个对应的 *UIGeometry*，保存了*UIWidget* 的顶点、UV、颜色数据，

```
void UpdateWidgets(){
    for (int i = 0, imax = widgets.Count; i < imax; ++i){
	UIWidget w = widgets[i];
	... 省略
	if (w.UpdateTransform(frame) || mResized || (mHasMoved && !alwaysOnScreen)){
        ... 省略
	}
	if (w.UpdateGeometry(frame)){
	    if (!mRebuild) {
		... 省略
		if (w.drawCall != null) w.drawCall.isDirty = true;
		else FindDrawCall(w);
	    }
	}
	...  省略
}
```

UpdageWigets() 刷新每个 *UIWidget* 的 *Geometry* 的顶点、UV、颜色数据，同时如果mBuild为false， 则更新 *UIWidget* 的DrwaCall。

继而就是 FillAllDrawCalls() 方法，这个方法销毁再重建对应UIPanel下的所有DrawCall，并将每个*UIWidget* 下面的 *Geometry*  数据传入DrawCall 中。

```
void FillAllDrawCalls (){
    for (int i = 0; i < drawCalls.Count; ++i) // 清空所有旧drawcall
		UIDrawCall.Destroy(drawCalls[i]);
	drawCalls.Clear();
	...
	if (mSortWidgets) SortWidgets(); // 按照widget的depth大小重新排序所有widgets
	for (int i = 0; i < widgets.Count; ++i){
	    ...
	    if (dc == null){ // 没有对应的则新增drawcall
                dc = UIDrawCall.Create(this, mat, tex, sdr);
		dc.depthStart = w.depth;
		dc.depthEnd = dc.depthStart;
		...
	    }
	    else{ // 没有对应的drawcall 则更新drawcall的depth范围
                int rd = w.depth;
		if (rd < dc.depthStart) dc.depthStart = rd;
		if (rd > dc.depthEnd) dc.depthEnd = rd;
	    }		
            w.drawCall = dc;
	    ++count; // 当前drawcall的widget个数
	    if (generateNormals) w.WriteToBuffers(dc.verts, dc.uvs, dc.cols, dc.norms, dc.tans, 			generateUV2 ? dc.uv2 : null); // 更新drawcall的顶点、uv等数据
	    else w.WriteToBuffers(dc.verts, dc.uvs, dc.cols, null, null, generateUV2 ? dc.uv2 : null);
	    ...
	}
	// 新增drawcall -> 
	if (dc != null && dc.verts.Count != 0){
            drawCalls.Add(dc);
	    dc.UpdateGeometry(count); // count为当前drawcall的widget个数 更新drawcall的数据，并渲染（包括材质、贴图、shader）
	...
	}
}
```

上面的脚本主要做了几件事：

1. 删除当前UIPanel旧的所有drawcall
2. 排序当前UIPanel的所有子 *UIWidget*
3. 根据 *UIWidget* 的 *depth* 创建和更新 DrawCall
4. 所有DrawCall更新uv、法线、材质 等数据
5. UIDrawCall.OnWillRenderObject () 渲染UIDrawCall

UIDrawCall.UpdateGeometry() 更新了UIDrawCall 的材质、贴图、shader等数据，然后UIDrawCall.OnWillRenderObject ()自动调用渲染


#### 渲染先后关系

##### UIPanel内部

由上面的分析可知，UIPanel内部的 *UIWidget* 的先后顺序是由对应的 *UIDrawCall* 决定的

而 *UIDrawCall* 的最终的渲染却是MeshFilter组件。也就是说，最终决定渲染先后的还是SortingLayerName、SortingOrder、RenderQueue这几个参数。

```
Material RebuildMaterial () {
	...
	// Create a new material
	CreateMaterial();
	mDynamicMat.renderQueue = mRenderQueue;		
	if (mRenderer != null){ // Update the renderer		
		mRenderer.sharedMaterials = new Material[] { mDynamicMat };
		mRenderer.sortingLayerName = mSortingLayerName;
		mRenderer.sortingOrder = mSortingOrder;
	}
	return mDynamicMat;
}
```

UIDrawCall.UpdateGeometry() 中会走到 RebuildMaterial()，将UIDrawCall的SortingLayerName、SortingOrder、RenderQueue赋值给Rederer，而UIDrawCall的这些参数却是在 *UIPanel* 的 *LateUpdate()* 方法中更新的：

```
void LateUpdate (){
    ... 
    int rq = 3000;
    for (int i = 0, imax = list.Count; i < imax; ++i){
        UIPanel p = list[i];
       if (p.renderQueue == RenderQueue.Automatic){       		
        	p.startingRenderQueue = rq;    // 更新起始renderqueue
        	p.UpdateDrawCalls(i);
		rq += p.drawCalls.Count;
       }
       ...
    }
}
```

同样在LateUpdate() 中，遍历了所有的UIPanel，并更新其起始RederQueue(p.startingRenderQueue)，然后在 UIDrawCall.UpdateDrawCalls()中更新了UIDrawCall的SortingLayerName、SortingOrder、RenderQueue

```
void UpdateDrawCalls (int sortOrder){
    ...
    for (int i = 0; i < drawCalls.Count; ++i){
        UIDrawCall dc = drawCalls[i];
        ...
        dc.renderQueue = (renderQueue == RenderQueue.Explicit) ? startingRenderQueue : startingRenderQueue + i;
        dc.sortingOrder = useSortingOrder ? ((mSortingOrder == 0 && renderQueue == RenderQueue.Automatic) ? sortOrder : mSortingOrder) : 0;
	dc.sortingLayerName = useSortingOrder ? mSortingLayerName : null;
	...
    }
}
```

SortingOrder跟SortingLayerName是否起作用取决于 *useSortingOrder* 变量，这个变量在UIPanel的Inspector面板上可以更改。"Advanced Options" 下方的"Sort Order"勾选框，勾选表示使用，反之则弃用。默认是弃用。

弃用的话，材质上的SortingLayerName会被赋值为默认层"Default"，而DrawCall的Rederer

因此在未勾选 *“Sort Order”* 时，同UIPanel下的UI元素，渲染的先后顺序只跟RenderQueue有关。而RenderQueue的大小是根据UIDrawCall的list遍历得来的。再往前推，UIDrawCall的顺序是由 *UIPanel* 中 *UIWidget* 的 *list* 的 *depth* 决定的。

这就是为什么修改 *UIWidget* 的 *depth* 可以调整其前后关系！（此前提到的 *UIWidget* 包括继承的类UILabel、UISprite之类）

##### UIPanel之间

UIPanel也存在一个depth属性，修改depth没有*UIWidget*那么复杂

```
public int depth{
    ...
    set{
        ...
        ist.Sort(CompareFunc);
    }
}

static public int CompareFunc (UIPanel a, UIPanel b){
    if (a != b && a != null && b != null){
	if (a.mDepth < b.mDepth) return -1;
	if (a.mDepth > b.mDepth) return 1;
	    return (a.GetInstanceID() < b.GetInstanceID()) ? -1 : 1;
    }
    return 0;
}
```

一旦UIPanel的 *depth* 改变，则重新排列所有的UIPanel的顺序，这样在 *LateUpdate()* 中遍历时顺序就变了，那么对应的RenderQueue也会变化，其底下的 *DrawCall* 跟 *UIWidget* 的RenderQueue也会跟着变化，这就实现了整个UIPanel下的 *UIWidget* 跟着变得原因

#### 扩展

##### 控制UIDrawCall数量

在新增 *UIWidget* 或者调整 *UIWidget* 的 *depth* 的时候，会刷新UIPanel的UIDrawCall，而是新增一个UIDrawCall 还是 将*UIWidget* 添加到已有的 UIDrawCall 中，是可以控制的

```
void FillAllDrawCalls (){
    ...
    if (mSortWidgets) SortWidgets();
    for (int i = 0; i < widgets.Count; ++i){
        if (mat != mt || tex != tx || sdr != sd){  // 如果跟上一个widget的材质、贴图等不同
            // 添加上一个widget到drawcall中
        }
        if (mat != null || sdr != null || tex != null){
            if (dc == null){
                // 新建一个drawcall
            }
        }
    }
}
```

上图可知，遍历UIPanel的 *UIWidget* 列表，一旦当前 *UIWidget* 的材质（mt / mat）、贴图（tex / tx）、shader（sdr / sd）跟上一个 *UIWidget* 的有所不同，则保存当前UIDrawCall 并 新建一个UIDrawCall 用以保存当前的 *UIWidget*。

因此，创建UI元素时，可采取方法减少不必要的DrawCall数量：

1. 同个图集的*UIWidget* 的 *depth* 尽量连续，所谓连续并不是不断开，而是不插入其他图集的*UIWidget*
2. 不同Shader的两个同样图集，depth也应该尽量不交叉

一旦不同材质、贴图、shader的图集的两个 *UIWidget* 的 *depth* 进行交叉，那么就会以插入的 *depth* 为分界，生成三个DrawCall，这是不必要的

NGUI提供了 DrawCallTool 进行监控每个UIPanel上的DrawCall数量。在每个UIPanel的Inspector的底部有一个 *Show Draw Calls* 按钮，点击可以打开 DrawCallTool 面板。 里面列出了所有DrawCall 的 *UIWidget*，因此我们可以使用这个工具更好的搭建UI页面，在开发前期就控制好DrawCall，免得后期耗费大量人力调整