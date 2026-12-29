---
layout: post
title: "iOS Networking Programming--NSURLProtocol"
date: 2014-05-21 20:15:52 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
published: true
comments: true
categories: [iOS]
keywords: iOS, Networking, NSURLProtocol, URL Loading System, 网络拦截, Mock, NSURLSession
description: "梳理 iOS URL Loading System 体系与 NSURLProtocol 的工作原理，详解自定义子类必须实现的四个核心方法、防止死循环的标记技巧、NSURLSessionConfiguration 注册方式与常见实践场景。"
---

`NSURLProtocol` 是 Apple URL Loading System 中最灵活的扩展点之一。通过继承 `NSURLProtocol`，你可以在不侵入业务网络代码的情况下，**拦截、修改、Mock 或重定向** App 发出的 HTTP/HTTPS 请求（以及自定义协议请求）。

> 提示：本文写于 Objective-C 时代，部分 API（如 `NSURLConnection`、`NSURLDownload`）已在较新 iOS/macOS 中废弃；现代项目通常配合 `NSURLSessionConfiguration.protocolClasses` 使用。

<!-- more -->

## 1. URL Loading System 组成

在理解 `NSURLProtocol` 之前，先看一下它所在的整个网络加载体系：

- **URL Loading**：`NSURLSession`（现代推荐）、`NSURLConnection`（已废弃）、`NSURLRequest` / `NSMutableURLRequest`、`NSURLResponse` / `NSHTTPURLResponse`
- **Authentication and Credentials**：`NSURLProtectionSpace`、`NSURLCredentialStorage`、`NSURLCredential`、`NSURLAuthenticationChallenge`
- **Configuration Management**：`NSURLSessionConfiguration`
- **Protocol Support**：`NSURLProtocol`
- **Cookie Storage**：`NSHTTPCookieStorage`、`NSHTTPCookie`
- **Cache Management**：`NSURLCache`

## 2. NSURLProtocol 工作原理

URL Loading System 原生支持 `http`、`https`、`file`、`ftp`、`data` 等协议。当你创建自定义 `NSURLProtocol` 子类并注册后，每当 `NSURLSession` 或 `NSURLConnection` 发起请求时：

1. 系统会按**注册顺序的逆序**逐个询问各协议类的 `+canInitWithRequest:` 方法。
2. 第一个返回 `YES` 的类将接管该请求。
3. 系统负责创建和释放 `NSURLProtocol` 实例（**应用代码绝不要手动实例化它**），并在初始化时传入遵守 `NSURLProtocolClient` 协议的 `client` 对象。
4. 你的子类在加载过程中通过向 `client` 发送消息来回传响应头、数据片段、重定向、认证或完成/错误事件。
5. 如果需要给请求或响应附加自定义元数据，可通过 `NSURLProtocol` 提供的 `+propertyForKey:inRequest:` / `+setProperty:forKey:inRequest:mutableRequest:` 来读写。

## 3. 子类必须实现的 4 个核心方法

```objective-c
+ (BOOL)canInitWithRequest:(NSURLRequest *)request;

+ (NSURLRequest *)canonicalRequestForRequest:(NSURLRequest *)request;

- (void)startLoading;

- (void)stopLoading;
```

### 最小可用骨架（含防无限循环标记）

拦截请求后如果又在 `startLoading` 里用同一个 URL 发起网络请求，会再次触发 `canInitWithRequest:` 造成**无限递归**。标准解法是给已处理的请求打上自定义标记：

```objective-c
static NSString * const kHandledKey = @"MyCustomProtocolHandled";

+ (BOOL)canInitWithRequest:(NSURLRequest *)request {
    // 已经处理过的请求直接放行，避免死循环
    if ([NSURLProtocol propertyForKey:kHandledKey inRequest:request]) {
        return NO;
    }
    return [request.URL.scheme isEqualToString:@"http"] ||
           [request.URL.scheme isEqualToString:@"https"];
}

+ (NSURLRequest *)canonicalRequestForRequest:(NSURLRequest *)request {
    return request;
}

- (void)startLoading {
    NSMutableURLRequest *mutableRequest = [self.request mutableCopy];
    [NSURLProtocol setProperty:@YES forKey:kHandledKey inRequest:mutableRequest];

    // 这里可以返回 Mock 数据，或者用带自定义配置的 NSURLSession 真正转发请求
    NSURLSession *session = [NSURLSession sessionWithConfiguration:[NSURLSessionConfiguration defaultSessionConfiguration]];
    self.dataTask = [session dataTaskWithRequest:mutableRequest
                               completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
        if (error) {
            [self.client URLProtocol:self didFailWithError:error];
        } else {
            [self.client URLProtocol:self didReceiveResponse:response cacheStoragePolicy:NSURLCacheStorageNotAllowed];
            [self.client URLProtocol:self didLoadData:data];
            [self.client URLProtocolDidFinishLoading:self];
        }
    }];
    [self.dataTask resume];
}

- (void)stopLoading {
    [self.dataTask cancel];
    self.dataTask = nil;
}
```

## 4. 注册方式与常见陷阱

- **全局注册**（对 `sharedSession` 有效）：

  ```objective-c
  [NSURLProtocol registerClass:[MyCustomURLProtocol class]];
  ```

- **针对自定义 `NSURLSession` 注册**（推荐，避免误伤第三方 SDK）：

  ```objective-c
  NSURLSessionConfiguration *config = [NSURLSessionConfiguration defaultSessionConfiguration];
  config.protocolClasses = @[[MyCustomURLProtocol class]];
  NSURLSession *session = [NSURLSession sessionWithConfiguration:config];
  ```

**注意**：

1. 通过 `[NSURLSession sessionWithConfiguration:]` 创建的会话**不会**自动使用 `registerClass:` 注册的协议，必须显式写入 `config.protocolClasses`。
2. 在 `WKWebView` 中，`NSURLProtocol` 默认无法拦截网页内部的网络请求，通常需要改用 `WKURLSchemeHandler` 等机制。
3. 拦截转发 POST 请求时，`HTTPBody` 在某些情况下可能被转成 `HTTPBodyStream`，若要做签名或重放需提前读取缓存。

## 典型应用场景

- 单元测试与联调阶段的 **本地 Mock 数据**
- 统一注入公共请求头、Token 或日志抓包监控
- H5 离线包资源拦截与本地缓存加速（配合 [iOS App Cache](/blog/ios-app-cache.html) 阅读）
