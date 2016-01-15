

#VFL
全称是**Visual Format Language**，翻译过来是“**可视化格式语言**”


VFL是苹果公司为了简化**Autolayout**的编码而推出的抽象语言
事例:
H:[cancelButton(72)]-12-[acceptButton(50)] 
canelButton宽72，acceptButton宽50，它们之间间距12 

H:[wideView(>=60@700)] 
wideView宽度大于等于60point，该约束条件优先级为700（优先级最大值为1000，优先级越高的约束越先被满足） 

V:[redBox]-[yellowBox(==redBox)] 
竖直方向上，先有一个redBox，其下方紧接一个高度等于redBox高度的yellowBox

H:|-10-[Find]-[FindNext]-[FindField(>=20)]-| 
水平方向上，Find距离父view左边缘默认间隔宽度，之后是FindNext距离Find间隔默认宽度；再之后是宽度不小于20的FindField，它和FindNext以及父view右边缘的间距都是默认宽度。（竖线“|” 表示superview的边缘）

1)"|"表示superview. 
 
    |-间距-[view1对象名]-(>=20)-[view2对象名]
 
    不写H/V就表示横向，间距可以写固定值也可写>/<。
 
    形象化的理解，"|"是用来确定view上、下、左、右关系的。
 
    想要确定从上到下的关系，就加V:|。那么这个vfl字串就可以描述从上到下的view们的关系。
 
2)看到vfl3里面，方括号表示view，圆括号表示尺寸数值。支持大小等于。或者另一个view　|-[view1(view2)]，v１的宽度等于v２。
 
3)优先级用＠表示。如V:|-50@750-[view(55)]，或者写到metrics里面更好。
 
    具体定义查看UILayoutPriority。有几个固定的数值。1000表示必须支持。
 
4)options，这个要看具体需要。如果是竖排V布局，可以添加NSLayoutFormatAlignAllLeft，让他们对齐。
 
    根据需要也可以添加按位或NSLayoutFormatAlignAllLeft | NSLayoutFormatAlignAllRight。（鬼知道什么需要，自己看经验吧）
 
5)写好以后一般把constraint添加给superview：
```
NSString *vfl1 = @"|-hPadding-[_headerL]-hPadding-|";   
[self.view addConstraints:[NSLayoutConstraint constraintsWithVisualFormat:vfl1 options:0 metrics:metrics views:dict1]]; 
```
 
 
6)还有一个api用于生成单个constant
```
+(id)constraintWithItem:(id)view1 attribute:(NSLayoutAttribute)attr1 relatedBy:(NSLayoutRelation)relation toItem:(id)view2 attribute:(NSLayoutAttribute)attr2 multiplier:(CGFloat)multiplier constant:(CGFloat)c;  
```
对于参数，记得，view1.attr1 = view2.attr2 * multiplier + constant就好。
这个是不用VFL的，好理解，但是不方便。如果用这个写。工作两不会比传统布局少多少。

**参数总结及VFL的使用**


使用VFL来创建约束数组
```
+ (NSArray *)constraintsWithVisualFormat:(NSString *)format options:(NSLayoutFormatOptions)opts metrics:(NSDictionary *)metrics views:(NSDictionary *)views;
format ：VFL语句
```
opts ：约束类型(一般可以传0) 

metrics ：VFL语句中用到的具体数值 

views ：VFL语句中用到的控件 

创建一个字典（**内部包含VFL语句中用到的控件**）的快捷宏定义

NSDictionaryOfVariableBindings(...)