# 萝卜丝·在线客服开发文档

## 引入头文件

- #import <bytedesk-core/bdcore.h>
- #import <bytedesk-ui/bdui.h>

## AppDelegate.m 中调用登录接口

- 获取appkey：登录后台->所有设置->应用管理->APP->appkey列
- 获取subDomain，也即企业号：登录后台->所有设置->客服账号->企业号

> 登录接口，默认用户名登录，系统自动生成一串数字作为用户名，其中appkey和企业号需要替换为真实值

```c++
// 访客登录
[BDCoreApis visitorLoginWithAppkey:@"appkey" withSubdomain:@"企业号" resultSuccess:^(NSDictionary *dict) {
        // 登录成功
        NSLog(@"%s, %@", __PRETTY_FUNCTION__, dict);
    } resultFailed:^(NSError *error) {
        // 登录失败
        NSLog(@"%s, %@", __PRETTY_FUNCTION__, error);
    }];
```

## 开始会话

- 获取uId: 登录后台->所有设置->客服账号->超级管理员用户的：唯一ID(uId)
- 获取wId: 登录后台->所有设置->技能组->超级管理员用户的：唯一ID(wId)

两种打开窗口方式，

- push方式
- present方式

> push方式打开会话窗口，参数：uId代表管理员uId, wId代表技能组wId，会话窗口导航继承自第一个参数

```c++
[BDUIApis visitorPushChat:self.navigationController uId:@"" wId:@"" withTitle:@"默认标题"];
```

> present方式打开会话窗口，参数：uId代表管理员uId, wId代表技能组wId，会话窗口导航继承自第一个参数

```c++
[BDUIApis visitorPresentChat:self.navigationController uId:@"" wId:@"" withTitle:@"默认标题"];
```

## 用户信息接口 (可选)

总共有三个相关接口：

- 获取用户信息接口：获取用户昵称，以及key/value信息对
- 设置用户昵称接口：设置用户昵称，可在客服端显示
- 设置用户任意信息接口：自定义key/value设置用户信息，可在客服端显示查看

> 获取用户信息

```c++
[BDCoreApis visitorGetUserinfoWithUid:[BDSettings getUid] resultSuccess:^(NSDictionary *dict) {
    NSLog(@"%s, %@, %@", __PRETTY_FUNCTION__, dict, dict[@"data"][@"nickname"]);
    NSString *nickname = dict[@"data"][@"nickname"];
    NSMutableArray *fingerPrints = dict[@"data"][@"fingerPrints"];
    for (NSDictionary *fingerPrint in fingerPrints) {
        // NSLog(@"%@ %@", fingerPrint[@"key"], fingerPrint[@"value"]);
        if ([fingerPrint[@"key"] isEqualToString:self.mTagkey]) {
            self.mTagvalue = fingerPrint[@"value"];
        }
    }
} resultFailed:^(NSError *error) {
    NSLog(@"%@", error);
}];
```

> 设置用户昵称接口 (可选)

```c++
[BDCoreApis visitorSetNickname:self.mNickname resultSuccess:^(NSDictionary *dict) {
    //
} resultFailed:^(NSError *error) {
    NSLog(@"%s %@", __PRETTY_FUNCTION__, error);
}];
```

> 设置用户任意信息接口 (可选)

```c++
[BDCoreApis visitorSetUserinfo:@"自定义标签" withKey:self.mTagkey withValue:self.mTagvalue resultSuccess:^(NSDictionary *dict) {
    //
} resultFailed:^(NSError *error) {
    NSLog(@"%s %@", __PRETTY_FUNCTION__, error);
}];
```

## 在线状态接口 (可选)

提供两个接口：

- 查询某个技能组id的在线状态
- 查询某个客服uId的在线状态（获取uId: 登录后台->所有设置->客服账号->客服：唯一ID(uId)）

> 获取某个技能组的在线状态：1代表在线，注意需要替换真实参数

```c++
// 查询技能组在线状态
[BDCoreApis visitorGetWorkGroupStatus:@"201807171659201" resultSuccess:^(NSDictionary *dict) { 
    NSString *wId = dict[@"data"][@"wid"];
    NSString *status = dict[@"data"][@"status"];
    NSLog(@"wid: %@, status:%@", wId, status);
    // self.mWorkgroupStatus = status;
    //
} resultFailed:^(NSError *error) {
    NSLog(@"%@", error);
}];
```

> 获取某个客服uId的在线状态：注意需要替换真实参数

```c++
// 查询客服账号在线状态
[BDCoreApis visitorGetAgentStatus:@"201808221551193" resultSuccess:^(NSDictionary *dict) {
    //
    NSString *uId = dict[@"data"][@"uid"];
    NSString *status = dict[@"data"][@"status"];
    NSLog(@"uid: %@, status:%@", uId, status);
    // self.mAgentStatus = status;
    //
} resultFailed:^(NSError *error) {
    NSLog(@"%@", error);
}];
```

## 历史会话接口 (可选)

> 支持获取用户的所有历史会话

```c++
[BDCoreApis visitorGetThreadsPage:0 resultSuccess:^(NSDictionary *dict) {
    //
} resultFailed:^(NSError *error) {
    NSLog(@"%s, %@", __PRETTY_FUNCTION__, error);
}];
```