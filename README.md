# AES-ECB-PKCS7

![iOS](https://img.shields.io/badge/iOS-Objective--C-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

`AES-ECB-PKCS7` 是一个针对 iOS (Objective-C) 项目封装的轻量级 AES 加解密工具库。支持 **AES-128** 加密算法、**ECB** 模式以及 **PKCS7** 填充方式，并集成了 Base64 编解码与 JSON 格式自动解析功能。

---

## 🌟 功能特性

- **标准 AES-128 加解密**：基于 Apple 官方 `CommonCrypto` 框架实现底层 AES-128-ECB-PKCS7 加解密，高效且稳定。
- **内置 Base64 编解码**：结合 `GTMBase64`（Google Toolbox for Mac），无缝实现密文的 Base64 转码。
- **极简高层 API**：提供 `AESenAndDe` 工具类，支持一行代码完成字符串/Data/字典（JSON）的加密与解密。
- **自动 JSON 解析**：支持将解密后的 JSON 格式数据直接转换为 `NSDictionary` 字典对象。

---

## 📁 目录结构

```text
AES-ECB-PKCS7/
├── README.md
└── ThreeDESTestDemo/            # Xcode Demo 示例项目
    ├── AESenAndDe.h / .m        # 高级封装类 (AES + Base64 + JSON)
    ├── FBEncryptorAES.h / .m    # 底层 CommonCrypto AES-128-ECB-PKCS7 实现
    ├── GTMBase64.h / .m / Defines.h # Base64 编解码工具类
    └── ThreeDESTestDemo/        # iOS Demo 视图控制器与测试代码
```

---

## 🧰 系统要求

- iOS：Demo 工程部署目标 iOS 7.1，支持 iPhone / iPad；库本身仅依赖系统 `Security.framework` 与 `CommonCrypto`，无第三方依赖
- Xcode：Demo 工程最后以 Xcode 5.1 时代工具链保存，现代 Xcode 打开会提示升级工程设置
- 集成方式：直接拖入源码文件，无 CocoaPods / Swift Package Manager 支持

---

## 🚀 快速集成

将以下文件直接拖入你的 iOS 项目中：
1. `AESenAndDe.h` 与 `AESenAndDe.m`
2. `FBEncryptorAES.h` 与 `FBEncryptorAES.m`
3. `GTMBase64.h`、`GTMBase64.m` 与 `GTMDefines.h`

> **提示**：项目依赖 iOS SDK 原生的 `Security.framework` 与 `CommonCrypto` 库。

---

## 📖 API 一览

高层 API（`AESenAndDe`，密钥取 `AESenAndDe.m` 里的 `#define kKey`，方法本身无 key 参数）：

| 方法 | 输入 → 输出 | 说明 |
|---|---|---|
| `+ (NSString *)En_AESandBase64EnToString:(NSString *)str;` | NSString → Base64 密文 NSString | 字符串加密 |
| `+ (NSData *)En_AESandBase64ToData:(NSString *)str;` | NSString → Base64 密文 NSData | 字符串加密，密文为 Data |
| `+ (NSString *)De_Base64andAESDeToString:(NSString *)str;` | Base64 密文 NSString → 明文 NSString | 解密为字符串 |
| `+ (NSData *)De_Base64andAESToData:(NSString *)str;` | Base64 密文 NSString → 明文 NSData | 解密为 Data |
| `+ (NSDictionary *)De_Base64andAESToDictionary:(NSString *)str;` | Base64 密文 NSString → NSDictionary（解密后为 JSON 时） | 解密并解析 JSON |

底层 API（`FBEncryptorAES`，自带 key 参数，AES-128-ECB-PKCS7）：

| 方法 | 输入 → 输出 |
|---|---|
| `+ (NSData *)encryptData:(NSData *)data key:(NSData *)key;` | 明文 NSData + 16 字节 key → 密文 NSData |
| `+ (NSData *)decryptData:(NSData *)data key:(NSData *)key;` | 密文 NSData + 16 字节 key → 明文 NSData |

---

## 💡 使用说明

### 1. 配置密钥 (Key)

在使用前，请务必将 `AESenAndDe.m` 中定义的默认 `kKey` 替换为你自己的密钥（AES-128 密钥长度为 16 字节）：

```objc
// AESenAndDe.m
#warning 注意修改每个项目不同的 key 值
#define kKey @"<your-16-byte-key>" // 务必替换为你自己的加密密钥
```

### 2. 引入头文件

在需要使用的 Class 中导入头文件：

```objc
#import "AESenAndDe.h"
```

### 3. 加密示例 (Encryption)

#### 字符串加密为 Base64 字符串
```objc
NSString *plainText = @"Hello World! 天气不错";
NSString *cipherText = [AESenAndDe En_AESandBase64EnToString:plainText];
NSLog(@"加密后的 Base64 字符串: %@", cipherText);
```

#### 字符串加密为 Base64 NSData
```objc
NSData *cipherData = [AESenAndDe En_AESandBase64ToData:plainText];
```

#### 字典加密（先转 JSON 字符串再加密）
`AESenAndDe` 没有直接加密 `NSDictionary` 的方法，字典先转 JSON 字符串再加密，解密时一步回字典：

```objc
// 字典先转 JSON 字符串，再加密
NSDictionary *payload = @{@"user": @"xiaodong", @"score": @100};
NSData *jsonData = [NSJSONSerialization dataWithJSONObject:payload options:0 error:nil];
NSString *jsonString = [[NSString alloc] initWithData:jsonData encoding:NSUTF8StringEncoding];
NSString *cipherText = [AESenAndDe En_AESandBase64EnToString:jsonString];
// 解密时一步回字典
NSDictionary *dict = [AESenAndDe De_Base64andAESToDictionary:cipherText];
```

### 4. 解密示例 (Decryption)

#### Base64 密文解密为普通字符串
```objc
NSString *base64String = @"CJ/fHKg0hxU+vXtNBd+3AWfRpkLn2iWUOl+INMKC+bIVc/RPil//genA4HpgE8ET";
NSString *decryptedText = [AESenAndDe De_Base64andAESDeToString:base64String];
NSLog(@"解密后的原文: %@", decryptedText);
```

#### Base64 密文解密为 NSData
```objc
NSData *decryptedData = [AESenAndDe De_Base64andAESToData:base64String];
```

#### Base64 密文直接解密并解析为 JSON 字典 (NSDictionary)
如果密文解密后是 JSON 格式字符串，可以直接一步解析为字典：

```objc
NSDictionary *dict = [AESenAndDe De_Base64andAESToDictionary:base64String];
if (dict) {
    NSLog(@"解密后的 JSON 字典: %@", dict);
}
```

---

## 🔒 深入底层使用 (`FBEncryptorAES`)

如果你只需要最底层的 `NSData` 到 `NSData` 加解密，不需要 `AESenAndDe` 的 Base64 转换，可以直接使用 `FBEncryptorAES`：

```objc
#import "FBEncryptorAES.h"

NSData *keyData = [@"1234567890123456" dataUsingEncoding:NSUTF8StringEncoding];
NSData *plainData = [@"Hello AES" dataUsingEncoding:NSUTF8StringEncoding];

// 加密
NSData *encryptedData = [FBEncryptorAES encryptData:plainData key:keyData];

// 解密
NSData *decryptedData = [FBEncryptorAES decryptData:encryptedData key:keyData];
```

---

## ⚠️ 注意事项

1. **密钥长度**：AES-128 要求密钥长度为 16 字节 (128 比特)。建议确保 `kKey` 的字节数满足要求。
2. **修改默认 Key**：部署生产环境前，请务必修改 `AESenAndDe.m` 中定义的默认 `kKey`。
3. **安全性说明**：ECB 模式（电子密码本模式）不需要初始化向量 (IV)，相同明文块会生成相同密文块。在对安全性要求极高的场合，建议评估是否需要使用 CBC / GCM 模式。

---

## 📄 开源协议

本项目基于 MIT 协议开源，详情请参阅源码文件头说明。捆绑的 GTMBase64 遵循 Apache License 2.0。
