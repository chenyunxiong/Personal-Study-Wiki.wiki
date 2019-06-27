### UIPanel 面板

UIPanel是用以隔离各个页面的工具，它保存并管理其子节点下面的所有UIWidget跟继承自UIWidget类型的UI元素，各个 UIPanel 之间以 *depth* 参数进行隔离

#### Clipping裁剪

##### 裁剪方式

UIDrawCall中枚举：Clipping：None、TextureMask、SoftClip、ConstrainButDontClip

| Enum                 | value | 说明                                      |
| -------------------- | ----- | ----------------------------------------- |
| None                 | 0     | 无                                        |
| TextureMask          | 1     | 遮罩裁剪                                  |
| SoftClip             | 2     | 矩形裁剪                                  |
| ConstrainButDontClip | 3     | No actual clipping, but does have an area |

在UIIPanel的Inspector面板可以选择裁剪方式，修改以后，会调用UIPanel的 *LateUpdate()* 方法进行刷新。最后会调用UIDrawCall的 *UpdateGeometry()* 方法进行更换当前DrawCall的shader

##### 裁剪范围

- mClipRange（Vector4）裁剪范围
- baseClipRegion(Vector4)  等同于上面的mClipRange，Inspector面板直接修改baseClipRange，并应用到mClipRange上
- clipOffset  裁剪偏移量，用以移动子物体而裁剪框保持位置不变，通常与ScrollView一起使用
- finalClipRegion  最终裁剪范围，如果有裁剪就返回计算后的裁剪值，否则返回相机裁剪框计算后的裁剪值

确定裁剪范围以后，在DrawCall的 *CreateMaterial ()* 中加载裁剪shader

```
void CreateMaterial (){
    ... 省略
    mClipCount = panel.clipCount;
    ... 省略shaderName获取过程
    if (shader == null) 
    	shader = Shader.Find(shaderName + " " + mClipCount);
    ... 省略赋值shader给material
}
```

##### 渲染

在UIDrawCall的渲染方法 *OnWillRenderObject()* 中，会给shader赋值

```
shader:
sampler2D _MainTex;
float4 _ClipRange0 = float4(0.0, 0.0, 1.0, 1.0);
float2 _ClipArgs0 = float2(1000.0, 1000.0);
```

shader有两个参数，一个是裁剪范围(_ClipRange0)，一个是裁剪参数(_ClipArgs0)，在 *SetCliping()* 方法中进行传递，shader根据这两个参数进行裁剪

```
void OnWillRenderObject (){
    ... 省略
    if (mTextureClip){
    	... 省略
    }
    else{
        ... 省略
        SetClipping(i++, cr, currentPanel.clipSoftness, angle);
    }
    ... 省略
}

void SetClipping (int index, Vector4 cr, Vector2 soft, float angle){
    angle *= -Mathf.Deg2Rad;
	Vector2 sharpness = new Vector2(1000.0f, 1000.0f);
	if (soft.x > 0f) sharpness.x = cr.z / soft.x;
	if (soft.y > 0f) sharpness.y = cr.w / soft.y;
	if (index < ClipRange.Length){
		mDynamicMat.SetVector(ClipRange[index], new Vector4(-cr.x / cr.z, -cr.y / cr.w, 1f / cr.z, 1f / cr.w));
		mDynamicMat.SetVector(ClipArgs[index], new Vector4(sharpness.x, sharpness.y, Mathf.Sin(angle), Mathf.Cos(angle)));
	}
}
```



##### 裁剪移动

UIPanel的移动主要靠UIScrollView驱动，UIScrollView滑动的时候（MoveRelative()之类），直接将偏移量赋值给关联的UIPanel的 *clipOffset*，而transform的localPosition的变化值与 *clipOffset* 的绝对值是相同的。也就是说，物体移动的偏移量，由clipOffset进行平衡，这样两者能实现物体移动了，但是裁剪框不动。同时调用onClipMove委托，通知订阅者当前ScrollView正在滑动

#### 深度depth解析

UIPanel 靠 *depth* 属性隔离各个UIPnel。分为两个部分，一为渲染的隔离，二为点击响应的隔离。

##### 渲染的隔离

渲染的隔离意思为，在一个UIPanel下方的 *UIWidget* 元素，不会在其他UIPanel中显示。这种隔离是靠 *depth* 实现的。由《NGUI渲染流程分析》可以知道，UIPanel的渲染是靠自身的DrawCall的RenderQueue决定的。UIPanel的 *depth* 变化以后，对保存所有UIPanel的 *list* 根据 *depth* 大小进行排序，然后更新所有的DrawCall的RenderQueue大小。也就是说：

*depth 越小，对应的UIPenal在 list 越靠前，则其DrawCall的 RenderQueue 越小，则渲染时越先渲染，则会被遮挡；反之，depth越大，则对应UIPanel的 UIWidget 元素越靠后渲染，则遮挡其他 UIWidget 元素*

##### 点击隔离

NGUI的点击隔离也是靠depth来起作用的，大概原理就是：

1. 遍历射线碰撞到的所有 *UIWidget* 并计算 最终的 *depth*，并保存进List中
2. 将这个List根据最终的 depth 进行排序，最顶上的就是最上层的也是应该正确被点击到的那个
3. 遍历这个List，第一个可见的便是点击到的 *UIWidget*
4. 响应这个 *UIWidget* 身上的点击事件

具体代码可以看 *UICamera* 的 *Raycast (Vector3 inPos)* 方法

最终的depth：需要考虑上UIWidget所属的UIPanel的depth上限，如下图：

```
public int raycastDepth{
	get{
		if (panel == null) CreatePanel();
		return (panel != null) ? mDepth + panel.depth * 1000 : mDepth;
	}
}
```

也就是说，两个depth相邻的UIPanel的点击差值是1000，比如depth分别为1，2的两个UIPanel，前者的点击范围为 >= 1000，而后者的为 >= 2000。

并没有上限，一旦前者有一个UIWidget的depth超过1000，那么就有可能出现点击穿透的行为。不过一般情况下是足够使用了