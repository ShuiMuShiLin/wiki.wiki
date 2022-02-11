
[[_TOC_]]

分流模型概述
----------
### 传统流量视角的分流模式

> 
>  App -> Scene -> Layer -> Flight -> Version
> 

```mermaid
graph LR

App --> Scene["Scene1(场景/scenario)"] ;
App --> Scene2 ;
App --> Scene3 ;
App --> SceneN ;

Scene --> Layer["Layer1分层1"] ;
Scene --> Layer2 ;
Scene --> Layer3 ;
Scene --> LayerN ;

Scene -.-> Triage["分流策略:"] ;

Triage -.-> t_deviceid["DeviceId分流"] ;
Triage -.-> t_uid["用户Uid"] ;
Triage -.-> t_reqid["RequestId分流"] ;

Layer --> |filters过滤条件| Flight["flight1"] ;
Layer --> Flight2["flight2"] ;
Layer --> Flight3["flight3"] ;
Layer --> FlightN[flightN] ;

Flight --> cfg1[v1--config1]
Flight --> cfg2[v2--config2]
Flight --> cfg3[v3--config3]
Flight --> cfgN[vN--configN]

subgraph section_triage
  Triage
  t_deviceid
  t_uid
  t_reqid
end

subgraph section_flight
  Flight 
  cfg1
  cfg2
  cfg3
  cfgN
end

style App fill:#f9f,stroke:#333,stroke-width:px
style Layer fill:#ffff4d, stroke:#f9f, stroke-width:px
style section_triage fill:#bbf,stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5

```



### 核心名词

| 名词 | 解释 |
| ------ | ------ |
| App | 应用，可以是xmly，极速版, 也可以是广告等虚拟App流量集合 |
| Scene | 功能模块(有的公司叫Product/Token)或者说是  场景，比App的粒度更细。功能模块之间相互独立， 一个Scene通常对应一个业务方，一个Scene下面理论上可以有任意多Layer, 业务对接人可以自主申请Scene | 
| Layer | 实验层， 每个实验层最大100%流量可用于开实验，除了特殊实验层外，同一个功能模块及分流方式下的实验层 - 应该是等价的。Scene管理员可以自主新建Layer |
| Triage | 分流策略， 实验层的分流Hash策略，deviceid , uid request_id等，广告还有广告主和广告计划 |
| 实验流量 | 一个实验占用的线上流量 ， 精度0.1%, 最小流量0.1%, 最大100% | 
| Filter | 实验过滤条件 , 对流量进行筛选, 满足条件的流量才命中实验， 通常用于定向圈定部分用户 |
| Version | 实验组， 每个实验最少一个version， 每个实验组都包含一个json or其他格式的配置， 代表要做实验的策略;  version一般大于2个，ab或者aabb实验，从统计实践来看，一般为4个 |
| Config| 实验组参数， 通常为json格式或者&分割的url param格式 , 或者为空| 


### 广告视角的分流diff

#### 阶段映射
按照流量端的分流模式，是纵向分割流量，但是广告技术侧更多的是横向分割， 所以Scene可以直接映射为广告的不同服务阶段

```mermaid
graph TB;

subgraph "流量侧视角"
App1 --> Scene1;
App1 --> Scene2;
App1 --> Scene3;

App2 --> Scene4;
App3 --> Scene5;
App3 --> Scene6;
end

subgraph "广告视角"
SDK --> Adx;
Adx --> Ad-SE;
Adx --> Ad-SE-Brand;
Ad-SE-Brand -.-> brand-as;
brand-as -.-> brand-es;
Adx --> Ad-Mission;
end
```

#### 后置分流
普通的广告用户实验是流量侧的分流实验，当一个用户流量来到系统时，根据用户属性实时进行分流，可以满足绝大部分场景，但是我们在广告场景下，可能期望对广告计划/广告主/DSP等进行分流，比如冷启动策略对计划过冷启动的效果，可以开启计划分流策略。

区别:
1. 不能在用户请求的时候做实时分流
 * 用户请求刚进入系统，无法知道命中哪个计划
 * 很多层不能获得相关信息，不能做流量过滤
2. 广告实验的AA波动
 * AA波动很大程度取决于样本量， 流量侧用户样本很大，而广告计划量级相对小很多，因此广告实验有很大AA波动
 * 尽量做流量侧实验

普通流量侧实验是在请求来的时候再实时请求分流服务进行分流，广告计划实验可以先离线分批请求构建实验id和参数，并同步在EngineModel中，实验id可以在后续拼接

-----

分流服务实现的几种方式和性能要求
---------------------------

| 分类 | 简述 | 
| ------ | ------ |
| 远程RPC服务 | 网络通信 | 
| 本地SDK | 业务方依赖SDK | 
| 本地Agent | 部署在docker或者物理机， 与业务instance1:1伴生，使用进程间通信，适合高qps场景(10w+ qps) |

基本要求性能 本地服务 p99 < 1ms


-----

分流过程
-------

### Request
```json
{
   "scene": "asdf",
   "app_id": 9999,
   "app_name": "xmly-blitz",
   "uid": 123,
   "uid_type": 1,
   "device_id": "asdf123rsdakljfasdjlkf",
   "xxx":"xxx" //其他用于流量过滤的key，不同业务方key可以不同
}
```
### Response

version_name: 命中实验组id

parameters: 命中的实验组配置，json格式or其他

### 哈希算法选择

雅虎之前采用FNV系列算法，单层实验时没有问题，分层实验则分布不均匀

微软bing采用SpookyHash, 在某些场景下性能更好，分布比murmur更少的极端情况

Google内部采用cityhash

目前业界常用murmur hash3

[Hash对比@2016](https://aras-p.info/blog/2016/08/09/More-Hash-Function-Tests/)

### 分流流程

1. 进入SCENE
1. 测试用户检查
1. 流量分桶
1. 流量过滤
1. 计算分组
1. 配置合并

分流服务2次Hash过程图 //TBD



#### 进入scene层  (WIP)

//TBD

#### 测试用户检查  (WIP)

//TBD

#### 流量分桶 (WIP)

//TBD

#### 流量过滤 (WIP)

//TBD

#### 计算分组 (WIP)

//TBD

#### 配置合并 (WIP)

//TBD

##### 层间优先级说明

1. 测试用户
1. Premier层实验
1. 普通层实验
1. Launch层实验


特殊分流
-------

### 测试用户

背景： 实验通常会选择几名内部用户进入测试， 观察实验是否能够正常获取数据，实验配置是否正常生效或者客户端是否有bug。这些被称为测试用户， 需要将其deviceid或者uid登记到对应的实验组上

测试用户回跳过流量分桶和计算分组过程， 直达实验组，如果开启【测试用户过filter功能】， 会进行流量过滤， 通常用于检查filter是否写正确

> Q: 使用测试用户，会不会一个层上同时命中两个实验组
> 
> A：测试用户优先， 
> 
> 1. 同一个uid写到两个不同实验组，会触发实验平台校验不通过
> 
> 2. uid写到实验A，deviceid写到实验B， 则随机选择一个命中

### 用户分群

提前圈出一批用户， 类似DMP， 比如红点推送实验， 过滤长尾用户等

### 父子实验

背景: 已有一个实验， 当中包含策略A， 想要同时验证第二个策略B和策略A的组合效果

父子实验室一种打破实验层正交关系的特殊实验，实验者选择某个正在运行的实验作为**父实验**， 从中选择某一组流量，并将新的AB实验（**子实验**）开设在这组流量中，这样的实验即为**父子实验**

请求必须同时命中父实验和子实验才被认为命中

### 反转实验

背景： 产品迭代非常频繁， 一旦发现正向收益就会立即关闭实验并上线策略。但是从长期看，实验可能产生负面影响，在此时，为了长期观察新策略的表现，我们需要开启一个反转实验。

流程:
* 实验组指标胜出，要上线新策略
* 从第一次AB实验的对照组中抽取流量开启反转实验
* 长期观察反转实验的两组的核心指标变化

反转实验是一类特殊的父子实验：
* 父实验关闭
* 子实验配置与父实验配置保持一致

### 全局反转实验

背景: 大产品线上每天都运行若干实验，其中很多都是局部最优而对大盘效果为负。我们需要划分出一部分流量（1%），除部分“特殊实验”外，默认不落入任何实验组， 并观察该组与大盘指标的差异。

特殊实验: 开在高优层，开在launch层，100%流量单实验组，用户登记的

百度之前广告分流服务宕机，但是大盘反而收入上涨明显。以douyin为例，线上所有在活实验综合效果对大盘是有损的，cost -0.1%, 广告主价值 -7.7%


### 特殊分层

1. Launch
1. Premier
1. Share (共享对照组)
1. Global Product(支持一个实验策略覆盖某些scene流量)

### 全scene实验

广告投放ad_engine这个scene应该绑定几十个有广告流量的scene

### 广告主/广告计划实验
普通实验通常是根据uid/did等进行分流，通常称为流量侧实验，但是广告侧一般是有按照ad_id / advertiser_id / customer_id 分流的需求. 因此分流系统需要加入参数平滑生效的功能

### 实验组动态流量比例实验
实验成本最小化， 比如早期发现某几组效果明显较差，平台需要自动将剩余流量少分一些给它们，最大限度降低实验成本，使得指标收益最优

已实现的有字节 Traxex 动态流量实验工具 

论文: [A Contextual-Bandit Approach to Personalized News Article Recommendation](https://arxiv.org/abs/1003.0146)

约束: 评估目标需要是单一目标（或者多个指标的权衡可以简单公式化为单一指标，eg: ctr) 并且目标在流量重新分配时可以很好的被测量

### 自动调参实验

用于推荐广告场景下的算法模型参数调优

------


服务化
-----

**模拟分流工具**, 用户获得命中的ab参数和实验id

**分流log** ， 小时级or近实时的hive / ck表 - 存储raw request和命中的实验id等，用于构建ABLog产出指标，case查询，数据治理: 命中查询工具，请求参数分布，分流debug工具等

**参数分布**: 用于获取filter某些参数的分布情况，比如city分布 北京占比3.28% 上海 2.97%等等