# Adset CocoaPods 规格源

```ruby
source 'https://github.com/OSETSDK/AdsetSpecs.git'
platform :ios, '13.0'
use_frameworks! :linkage => :static

target 'YourApp' do
  pod 'Adset', '>= 8.0.0.0'
end
```

运行 `pod install --repo-update`。可选渠道和聚合适配器见 [Adset 接入说明](https://github.com/OSETSDK/Adset/blob/main/SDK.md)。厂商依赖沿用对应发行版本的下载地址。
