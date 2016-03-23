今天在为一个app做软件引导页需要判断用户是否进入app时遇到的一些关于BOOL的问题，在这里发表一下我的见解：

## 如何判断app是否第一次登录（大概思路） ##
判断用户是否第一次登录app，通常的做法是用一个BOOL来记录用户“登录“的这一个行为，所以话在AppDelegate中会设定一个BOOL值（此处叫isFirstLaunch),让isFirstLaunch一开始为YES，当用户进入app并展示完引导页后，isFirstLaunch设置为NO，并把isFirstLaunch存储到UserDefault中。当用户下次进入app时，isFirstLaunch为NO，那么就不会加载引导页。从而通过这个BOOL来判断是否第一次登录。因为这个BOOL，所以问题来了。

## BOOL那点事 ##
此处先要普及一下，Objective-C的BOOL值默认为NO，这里就有点耐人寻味了，整篇文章其实就是因为这个原因而展开的。
在网上查阅了挺多关于iOS如何判断app第一次启动的代码，此处举例一个（作者就不列了）：

```
if(![[NSUserDefaults standardUserDefaults] boolForKey:@"firstStart"]){
        [[NSUserDefaults standardUserDefaults] setBool:YES forKey:@"firstStart"];
        NSLog(@"第一次启动");
    }else{
        NSLog(@"不是第一次启动");
    }
```

可以看到，这份代码作者一开始先通过[[NSUserDefaults standardUserDefaults] boolForKey:@"firstStart"]（因为并没有进行赋值，所以默认为NO）取反来判断用户第一次启动app，然后在将其设为YES，下次进入的时候就会跑else块的代码了。

相信都看出来了吧，逻辑没错，但是可读性缺并不好。都是这个BOOL的锅，默认为YES不就好了？

## 如何让BOOL更有可读性？ ##
当时涌进脑海的第一个想法是用一个enum来存储两个值 isFirstLaunch，isDefaultLaunch，然后通过枚举转nsnumber来做启动判断，但是后来发现这样会写的很臃肿而且后面要用到这个判断的api调用时也会很麻烦，所以放弃了这个想法（是我想太多）。BOOL的简单有时真的不能被其他东西代替。
于是再想了一下，写了一个即简单又有可读性的code：

```
    _isFirstLaunch = ![[NSUserDefaults standardUserDefaults] objectForKey:@"AppIsDefaultLaunch"];
    
    if (_isFirstLaunch) {
        [[NSUserDefaults standardUserDefaults] setBool:YES forKey:@"AppIsDefaultLaunch"];
    }else {
        NSLog(@"default launch");
    }
```

这样看上去会让人更加容易理解，虽然不涉及什么算法和优化，但是可读性真的提升了不少（自我安慰）。

看法到这里就讲的差不多了，纯粹分享和记录下来。如果有大牛看到并且有更好的想法跪求快快告知，求知的欲望是强烈的，前路是漫长的，加油！