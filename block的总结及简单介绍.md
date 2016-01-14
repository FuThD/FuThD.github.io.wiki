
####block总结与简单代码介绍

#####block简单介绍
代码块本质上是和其他变量类似。不同的是，代码块存储的数据是一个函数体。使用代码块是，你可以像调用其他标准函数一样，传入参数数，并得到返回值。
脱字符（^）是块的语法标记。按照我们熟悉的参数语法规约所定义的返回值以及块的主体（也就是可以执行的代码）。下图是如何把块变量赋值给一个变量的语法讲解：
![]:(http://my.csdn.net/uploads/201208/07/1344323584_7609.png)

按照调用函数的方式调用块对象变量就可以了：
#####1、参数是NSString*的代码块
```
int result = myBlock(4); // result是 28
[cpp] view plaincopy
void (^printBlock)(NSString *x);  
printBlock = ^(NSString* str)  
{  
    NSLog(@"print:%@", str);  
};  
printBlock(@"hello world!");  
运行结果是：print:hello world!
```
#####2、代码用在字符串数组排序
```
[cpp] view plaincopy
NSArray *stringArray = [NSArray arrayWithObjects:@"abc 1", @"abc 21", @"abc 12",@"abc 13",@"abc 05",nil];  
NSComparator sortBlock = ^(id string1, id string2)  
{  
    return [string1 compare:string2];  
};  
NSArray *sortArray = [stringArray sortedArrayUsingComparator:sortBlock];  
NSLog(@"sortArray:%@", sortArray);  
运行结果：sortArray:(
    "abc 05",
    "abc 1",
    "abc 12",
    "abc 13",
    "abc 21"
)
```
#####3、代码块的递归调用
代码块想要递归调用，代码块变量必须是全局变量或者是静态变量，这样在程序启动的时候代码块变量就初始化了，可以递归调用
```
[cpp] view plaincopy
static void (^ const blocks)(int) = ^(int i)  
{  
    if (i > 0) {  
        NSLog(@"num:%d", i);  
        blocks(i - 1);  
    }  
};  
blocks(3);  
运行打印结果：
num:3
num:2
num:1
```
#####4、在代码块中使用局部变量和全局变量
在代码块中可以使用和改变全局变量
```
[cpp] view plaincopy
int global = 1000;  
int main(int argc, const char * argv[])  
{  
    @autoreleasepool {  
        void(^block)(void) = ^(void)  
        {  
            global++;  
            NSLog(@"global:%d", global);  
        };  
        block();  
        NSLog(@"global:%d", global);  
    }  
    return 0;  
}  
运行打印结果：
global:1001
global:1001
```
而局部变量可以使用，但是不能改变。
```
[cpp] view plaincopy
int local = 500;  
void(^block)(void) = ^(void)  
{  
      local++;  
    NSLog(@"local:%d", local);  
};  
block();  
NSLog(@"local:%d", local);  
```
#####在代码块中改变局部变量的方法
在代码块中改变局部变量编译不通过。怎么在代码块中改变局部变量呢？在局部变量前面加上关键字：__block
```
[cpp] view plaincopy
__block int local = 500;  
void(^block)(void) = ^(void)  
{  
    local++;  
    NSLog(@"local:%d", local);  
};  
block();  
NSLog(@"local:%d", local);  
运行结果：local:501
                    local:501
```