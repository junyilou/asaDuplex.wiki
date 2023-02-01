# today

本文介绍的是 `modules/today.py` 模块，提供了几种 Today at Apple 类。

此模块使用了以下特征，对 Python 版本有不向下兼容的较高要求，敬请留意：

* Python 3.11: `asyncio.TaskGroup()` 任务组

* Python 3.10: `match` 结构匹配工具，联合类型写法 `|`

* Python 3.9: `ZoneInfo` IANA 时区支持，适用于字典的合并运算符 `|`，移除前缀和后缀的字符串方法

* Python 3.8: 赋值(海象)表达式 `:=` 

# 快速上手

### 识别 URL 以实例化类

代码中已经设计了一个自动识别  Today at Apple URL 并返回对应的课程、排课或系列类的方法 `parseURL`。

* ***func*** | ***coroutine*** `parseURL(url: str, coro: bool = False)`

  给出 URL，将尝试解析 URL 是否为一个 Today at Apple 课程、排课或系列。

  如果 `coro` 为假，将返回一个包含类别和各参数信息，以及重新生成的清理后 URL 的字典：

  ```python
  >>> parseURL("apple.com/jp/today/event/exclusive-hidehito-aoki-120822/7000703921149083904/?sn=R718&share_from=twitter")
  {'type': 'schedule',
   'rootPath': '/jp',
   'slug': 'exclusive-hidehito-aoki-120822',
   'scheduleId': '7000703921149083904',
   'sid': 'R718',
   'url': 'https://www.apple.com/jp/today/event/exclusive-hidehito-aoki-120822/7000703921149083904/?sn=R718'}
  ```

  如果 `coro` 为真，则会返回一个 `Awaitable`，用于实例化类。
  
  `parseURL` 作为一个协程函数，应该被等待，然后返回 `Collection`、`Course` 或者 `Schedule` 实例：

  ```python
  >>> await parseURL("https://www.apple.com/jp/today/event/exclusive-hidehito-aoki-120822/7000703921149083904/?sn=R718", coro = True)
  <Schedule 7000703921149083904 of 7000703921149083904, 12/8 18:30-19:30 @ Online>
  ```

  要快速从 URL 获得类，应该设置 `coro` 为 `True`，然后通过 `await` 等待

### 快速获取实例

为了尽可能的保留信息，如果你通过下方描述的「快速获取方法」实例化类，或者经由本代码内部实例化的类，均会被保存到一个全局字典  `savedToday` 中，从而稍后可以直接利用已经在之前实例化的类。

例如，如果你已经实例化了排课 `7000703921149083904`，那么在稍后可以通过：

```python
>>> await getSchedule(7000703921149083904)
<Schedule 7000703921149083904 of 7000703921149083904, 12/8 18:30-19:30 @ Online>
```

来直接获得保存的类。本代码中设计了 `getStore()`、`getCourse()`、`getSchedule()` 和 `getCollection()`。

# 类的实现

## Store 类

> 请注意，如无特殊说明，本章中的 `Store` 类指 `modules.today.Store`，而非 `storeInfo.Store`

### 实例化

每个 Apple Store 零售店为一个 `Store` 实例，要初始化一个 `Store` 实例，你应当给出以下任一：

* 指定 `sid` 参数（建议）：这将尝试按给出的零售店编号搜索零售店，获得第一个符合提供的零售店的 `storeInfo.Store` 实例并从中获得相关内容，你可在 [Wiki](https://github.com/junyilou/asaduplex/wiki/storeInfo-模块#store-类) 中参考 `storeInfo` 里 `Store` 类的更多细节
* 指定 `store` 参数（如果可以）：如果已经有 `storeInfo.Store` 实例，可以直接作为参数给出
* 指定 `raw` 参数（不建议），即来自 Today at Apple 官网 API 的字典

下面的属性和方法展示将以此实例为例。

```python
>>> store = Store(sid = 755)
<Store "American Dream" (R755), "americandream", "">
```

### 属性

* `name: str`: 零售店名称

* `sid: str`: 带 R 的零售店编号，请注意，这与 `storeInfo.Store` 中的 `rid` 而非 `sid` 相同

  ```python
  >>> store.sid
  'R755'
  >>> assert store.sid == store.raw_store.rid
  ```

* `raw_store: Raw_Store`: 此 `modules.today.Store` 对应的 `storeInfo.Store` 实例，在本代码中又被称为 `Raw_Store` 实例

  ```python
  >>> s.raw_store
  <Store 🇺🇸 Apple American Dream (R755)>
  ```

* `slug: str`: 零售店 URL 名称，这将作为 Today at Apple 官网 API 的唯一标识符之一

* `rootPath: str`: 零售店所在区域代码，这将作为 Today at Apple 官网 API 的唯一标识符之一

* `timezone: str`: 零售店 ISO 时区

* `flag: str`: 所在国家或地区旗帜 emoji

* `url: str`: 零售店官网完整 URL

* `coord: Optional[list[float]]`: 零售店经纬度坐标

* `today: str`: 零售店 Today at Apple 页面 URL

* `calendar: str`: 零售店 Today at Apple 日历页面 URL

* `serial: dict[str, str]`: 该 `Store` 实例的序列化信息

### 方法

* ***func*** `__lt__(self, other)`

  将比较两个实例的 `raw_store` 属性中的 `sortkey` 属性，参见 `storeInfo.Store` 类的 Wiki。

  类似的函数还有 `__gt__` 和 `__eq__`

* ***coroutine*** `getCourses(self, ensure: bool = True) -> list[Course]`

  获得这家零售店的全部课程。

  如果 `ensure` 为假，将同时获得包含 Apple 认为这家零售店附近的全部零售店的所有课程

  ```python
  >>> await store.getCourses()
  [<Course 6716859444112491109 "Skills: Getting Started with iPad", "skills-getting-started-with-ipad">,
   <Course 6455123986703286881 "Art Lab for Kids: Make Your Own Emoji", "art-lab-kids-drawing-emoji">,
   <Course 6716852117049278813 "Skills: Getting Started with iPhone", "skills-getting-started-with-iphone">,
   <Course 6716854827433689485 "Skills: Personalizing Your Apple Watch", "skills-personalizing-your-apple-watch">,
   <Course 6716861058294579581 "Skills: Getting Started with Mac", "skills-getting-started-with-mac">,
   <Course 6978470336413925785 "Coding Lab for Kids: Code Your First App", "coding-lab-code-your-first-app">,
   <Course 6444981287350272389 "Photo Skills: Editing on iPhone", "photo-skills-editing-techniques">,
   <Course 6443626861192643469 "Photo Skills: Photography on iPhone", "photo-skills-photography-iphone">]
  ```

* ***coroutine*** `getSchedules(self, ensure: bool = True) -> list[Schedule]`

  获得这家零售店的全部排课。

  如果 `ensure` 为假，将同时获得包含 Apple 认为这家零售店附近的全部零售店的所有排课

  无论 `ensure` 是否为假，都将包含全部在线课程（因为相当于他们在全部零售店提供）

  ```python
  >>> await store.getSchedules()
  [<Schedule 6999375137330298368 of 6716852117049278813, 12/3 13:00-14:00 @ R755>,
   <Schedule 6999375598368191744 of 6455123986703286881, 12/3 15:00-16:00 @ R755>,
   <Schedule 6999376393792776704 of 6716861058294579581, 12/3 18:00-19:00 @ R755>,
   <Schedule 6999376981255380224 of 6444981287350272389, 12/5 13:00-14:00 @ R755>,
   <Schedule 6999377608446438656 of 6443626861192643469, 12/5 19:00-20:00 @ R755>,
   <Schedule 6999378145447377152 of 6716854827433689485, 12/6 11:30-12:00 @ R755>,
   <Schedule 6999378398678481664 of 6716854827433689485, 12/6 14:00-14:30 @ R755>,
   <Schedule 6999380308160515072 of 6978470336413925785, 12/6 17:00-18:00 @ R755>,
   <Schedule 6999381034249063424 of 6443626861192643469, 12/7 11:30-12:30 @ R755>,
   <Schedule 6999381161583961344 of 6716859444112491109, 12/7 14:00-15:00 @ R755>,
   <Schedule 6999381367742370304 of 6716852117049278813, 12/7 17:30-18:30 @ R755>,
   <Schedule 6999381916634180352 of 6716852117049278813, 12/8 11:30-12:30 @ R755>,
   <Schedule 6999382058917558272 of 6716861058294579581, 12/8 13:00-14:00 @ R755>,
   <Schedule 6999382391077075968 of 6455123986703286881, 12/8 19:00-20:00 @ R755>,
   <Schedule 6999382525726789376 of 6444981287350272389, 12/9 11:30-12:30 @ R755>,
   <Schedule 6999382693222125568 of 6716852117049278813, 12/9 14:00-15:00 @ R755>,
   <Schedule 6999382997078479872 of 6443626861192643469, 12/9 16:00-17:00 @ R755>]
  ```

* ***coroutine*** `getCoord(self) -> list[float]`

  获得这家零售店的坐标值。如果 `Store` 实例是通过给出 `sid` 或者 `store` 实例化的，默认 `coord` 属性为 `None`，通过此方法可从 Apple 官网请求数据。如果 `Store` 实例是通过给出 `raw` 实例化的，则通常已经有坐标值信息。

  ```python
  >>> assert store.coord == None # 实例还没有坐标初始值
  >>> await store.getCoord()
  [40.80916, -74.06739]
  >>> store.coord # 获得坐标后将同时进行赋值
  [40.80916, -74.06739]
  ```

## Talent 类

表示一个 Today at Apple 课程的嘉宾，其只具备一些属性，没有操作方法。Today at Apple 的课程嘉宾和 Today at Apple 系列活动的合作伙伴会被保存为 Talent 实例。

### 属性

* `name: str`: 嘉宾的名称
* `title: str`: 嘉宾的副标题，例如职业、身份等，此项目可能为 `None`
* `description: str`: 嘉宾的详细介绍
* `image: str`: 嘉宾的配图，此项目可能为 `None`
* `links: dict[str, str]`: 嘉宾的链接，这包括他的网站链接或社交媒体链接，字典键为链接类型

## Course 类

### 实例化

每个课程为一个 `Course` 实例，**强烈推荐**使用本文已介绍的 `parseURL` 实例化 `Course` 类。要手动初始化一个 `Course` 实例，你必须给出 `slug` 和 `rootPath`，分别表示课程的 URL 号和所在区域代码。请参考下面的 Today at Apple 排课 URL：

```
https://www.apple.com/jp/today/event/exclusive-hidehito-aoki-120822/7000703921149083904/?sn=R718
```

* 在 Apple 官网的区域识别码中，`'/jp'` 为日本的 `rootPath`

  请注意，中国内地的 `rootPath` 为 `'/cn'` 而非 `'.cn'`，美国的 `rootPath` 为空白字符串 `''` 而非 `'/'`

* 在课程 URL 中，`exclusive-hidehito-aoki-120822` 为 `slug`

  请注意，后续的 `7000703921149083904` 为排课编号，而不是课程编号（两者可能相同），排课编号可以不存在，不存在时，Apple 官网将给出「课程不可用」提示，但该提示可以忽略

**极不推荐**通过手动给出 `raw`，`moreAbout` 和 `talents` 以手动实例化课程类，你应该始终优先通过给出 `slug` 和 `rootPath` 让代码实例化课程类。

下面的属性和方法展示将以此实例为例。

```python
>>> course = await parseURL("https://www.apple.com.cn/today/event/photo-lab-directing-portrait", coro = True)
<Course 6635235077318869345 "光影实验室：执导拍摄人像", "photo-lab-directing-portrait">
```

### 属性

* `rootPath: str`: 该课程所在区域代码

* `flag: str`: 所在国家或地区旗帜 emoji

* `courseId: str`: 课程编号，这是 Today at Apple 课程的唯一标识符之一，同一个课程内容在全球不同国家和不同地区以不同语言提供时，通常使用完全相同的 `courseId`

* `name: str`: 课程完整名称

* `title: str`: 课程标题，与课程名称的区别是通常会去掉部分前缀

* `slug: str`: 课程 URL 号，这是 Today at Apple 课程的唯一标识符之一，同一个课程内容在全球不同国家和不同地区以不同语言提供时，通常使用完全相同的 `slug`

* `serial: dict[str, str]`: 该 `Course` 实例的序列化信息

* `collection: str | Collection`: 该课程对应的系列，尽可能为一个 `Collection` 实例，否则为一个系列的名称字符串；如果课程不属于任何系列，则该项为 `None`

* `description: dict[str, str]`: 课程介绍信息，将包含 "long", "medium" 和 "short" 三种长度的版本

  ```python
  >>> course.description
  {'long': '学习创作风格鲜明的黑白人像照的技术，尝试各种拍照姿势，并进一步学习如何在 iPhone 上甄选你的照片。你将跟着 Apple Creative 培训师的一系列指引，从不同的角度，聚焦不同的姿势，捕捉你的拍摄类的个性。然后，探索一张精彩照片所需具备的要素，并将你的最佳作品和他人分享。带上你的 iPhone，或由我们提供。',
   'medium': '学习创作风格鲜明的黑白人像照的技术，尝试各种拍照姿势，并进一步学习如何在 iPhone 上甄选你的照片。你将跟着 Apple Creative 培训师的一系列指引，从不同的角度，聚焦不同的姿势，捕捉你的拍摄类的个性。然后，探索一张精彩照片所需具备的要素，并将你的最佳作品和他人分享。带上你的 iPhone，或由我们提供。',
   'short': '在 iPhone 上创作风格鲜明的黑白摄影作品，探寻有格调的拍照姿势，并进一步学习如何甄选你的照片。'}
  ```

* `intro: dict[str, str | list[str]]`: 课程介绍视频，如果课程没有介绍视频，则该项为 `{}`

  ```python
  >>> course.intro
  {'poster': 'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_16x9.jpg',
   'video': ['https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_1920x1080l.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_1280x720h.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_640x360l.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_416x234h.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_416x234m.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_960x540.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_1280x720l.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_1920x1080h.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_416x234l.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_640x360h.mp4',
    'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_848x480.mp4']}
  ```

* `images: dict[str, str]`: 课程配图，将包含 "portrait" 和 "landscape" 两种比例的版本

  ```python
  >>> course.images
  {'portrait': 'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/29a29970-2a6c-49e3-9fb4-8b146f3df6f8__4x5.jpg',
   'landscape': 'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/09bc55d1-0a62-4eed-8cd5-3f4511e857ab__16x9.jpg'}
  ```

* `videos: dict[str, dict[str, str | list[str]]]`: 课程配视频，将包含 "portrait" 和 "landscape" 两种比例的版本，分别包含视频的封面图片和全部分辨率的 URL；如果课程没有配视频，则该项为 `{}`

  ```python
  >>> course.videos
  {'portrait': {'poster': 'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_4x5.jpg',
    'videos': ['https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_950x1188.mp4',
     'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_475x594.mp4']},
   'landscape': {'poster': 'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_16x9.jpg',
    'videos': ['https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_2880x1620.mp4',
     'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_1444x812.mp4',
     'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_1088x612.mp4',
     'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_768x432.mp4']}}
  ```

* `virtual: bool`: 是否为线上课程

* `special: bool`: 是否为特别课程

* `talents: list[Talent]`: 课程嘉宾的 `Talent` 类组；如果课程没有嘉宾，则该项为 `[]`

* `url: str`: 课程 URL

### 方法

* ***func*** `__lt__(self, other)`

  当两个实例的 `courseId` 相同时，比较 `rootPath` 的大小，否则比较 `courseId` 的大小

  类似的函数还有 `__gt__` 和 `__eq__`

* ***func*** `elements(self, accept: Optional[list[str]] = None) -> list[str]`

  获得课程中的媒体信息，其中 `accept` 参数为接受的文件扩展名列表。

  如果 `accept` 为 `None`，使用默认接受扩展名列表，为宏定义 `_ACCEPT`

  ```python
  >>> course.elements(accept = ["jpg"])
  ['https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_16x9.jpg',
   'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-ambient/2020-04/photo-lab-directing-portrait-ambient-us-4082020_4x5.jpg',
   'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/09bc55d1-0a62-4eed-8cd5-3f4511e857ab__16x9.jpg',
   'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/29a29970-2a6c-49e3-9fb4-8b146f3df6f8__4x5.jpg',
   'https://digitalassets-taa.cdn-apple.com/prod/video/photo-lab-directing-portrait-trailer2/2020-04/photo-lab-directing-portrait-trailer2-tpl-cn-3102020_16x9.jpg']
  ```

  按照 `accept` 要求，只获得了找到 `jpg` 扩展名的链接

* ***coroutine*** `getSchedules(self, store: Store, ensure: bool = True, 
  semaphore: Optional[asyncio.Semaphore] = None) -> list[Schedule]`

  获得这门课程的排课，需要给出要查询的零售店的 `Store` 实例 `store`。

  如果 `ensure` 为假，将同时获得包含 Apple 认为这家零售店附近的全部零售店的所有排课

  如果 `semaphore` 不为 `None`，则认为 `semaphore` 是一个 `asyncio.Semaphore` 信号量，将等待

  ```python
  >>> await course.getSchedules(Store(sid = 633), ensure = False)
  [<Schedule 6996293822628339609 of 6635235077318869345, 12/3 10:30-11:30 @ R669>,
   <Schedule 6996366744684438353 of 6635235077318869345, 12/3 18:30-19:30 @ R736>,
   <Schedule 6996311553293527705 of 6635235077318869345, 12/4 12:30-13:30 @ R633>,
   <Schedule 6998835770111148032 of 6635235077318869345, 12/5 12:30-13:30 @ R633>,
   <Schedule 6998830020215288832 of 6635235077318869345, 12/5 15:00-16:00 @ R736>,
   <Schedule 6998828034849876736 of 6635235077318869345, 12/6 16:00-17:00 @ R669>,
   <Schedule 7001404832246779648 of 6635235077318869345, 12/13 17:30-18:30 @ R669>]
  ```

  在上面的示例中，`course` 是一个中国内地的课程实例，但是，仍然可以获得他在一家新加坡的门店 `Store(sid = 633)` 的排课，这是因为不同国家或地区相同的课程使用相同的 `slug` 和 `courseId`

  由于同时还指定了 `ensure = False`，除了获得请求的 `Store(sid = 633)` 的排课，还获得了新加坡另外两家门店相同课程的排课；默认情况下并不包括附近零售店的排课

* ***coroutine*** `getRootSchedules(self, rootPath: Optional[str] = None) -> list[Schedule]`

  获得这门课程在某个国家或地区的全部排课。

  如果 `rootPath` 为 `None`，则默认获得该实例课程所在国家或地区的全部排课，否则按照给出的 `rootPath` 请求

  > 请注意，此函数曾经返回的类型是 `list[list[Schedule]]`，目前已经调整

  ```python
  >>> await course.getRootSchedules(rootPath = "/sg")
  [<Schedule 6996293822628339609 of 6635235077318869345, 12/3 10:30-11:30 @ R669>,
   <Schedule 6996366744684438353 of 6635235077318869345, 12/3 18:30-19:30 @ R736>,
   <Schedule 6996311553293527705 of 6635235077318869345, 12/4 12:30-13:30 @ R633>,
   <Schedule 6998835770111148032 of 6635235077318869345, 12/5 12:30-13:30 @ R633>,
   <Schedule 6998830020215288832 of 6635235077318869345, 12/5 15:00-16:00 @ R736>,
   <Schedule 6998828034849876736 of 6635235077318869345, 12/6 16:00-17:00 @ R669>,
   <Schedule 7001404832246779648 of 6635235077318869345, 12/13 17:30-18:30 @ R669>]
  ```

  在上面的示例中，手动给出了 `rootPath = "/sg"`，则虽然 `course` 是一个中国内地的课程实例，但将查询该课程在新加坡的全部排课。返回一个包含三个 `Schedule` 数组的数组

## Schedule 类

### 实例化

每个排课为一个 `Schedule` 实例，**强烈推荐**使用本文已介绍的 `parseURL` 实例化 `Schedule` 类。要手动初始化一个 `Schedule` 实例，你必须给出 `slug`,  `rootPath` 和 `scheduleId`，分别表示课程的 URL 号、所在区域代码和课程数字编号。请参考下面的 Today at Apple 排课 URL：

```
https://www.apple.com/jp/today/event/exclusive-hidehito-aoki-120822/7000703921149083904/?sn=R718
```

* 在 Apple 官网的区域识别码中，`'/jp'` 为日本的 `rootPath`
* 在课程 URL 中，`exclusive-hidehito-aoki-120822` 为 `slug`
* 在课程 URL 中，`7000703921149083904` 为 `scheduleId`

**极不推荐**通过手动给出 `raw`，`store` 和 `course` 以手动实例化排课类，你应该始终优先通过给出 `slug`, `rootPath` 和 `scheduleId` 让代码实例化课程类。

下面的属性和方法展示将以此实例为例。

```python
>>> schedule = await parseURL("https://www.apple.com/kr/today/event/virtual-studio-the-edit-120122/6988766410462103225/?sn=R738", coro = True)
<Schedule 6988766410462103225 of 6988766410462103225, 12/1 20:00-21:30 @ Online>
```

### 属性

每个 `Schedule` 均一定会有一个对应关联的 `Course` 和 `Store` 类，代表其排课对应的课程和其举办的零售店。

`Schedule` 类不是 `Course` 类的子类，实际上，他依然是 `asyncObject` 的子类，但为了方便属性访问，在 `Schedule` 类初始化时，将会继承其对应的 `Course` 的全部属性。

除了 `Course` 类拥有的属性，`Schedule` 类还拥有：

* `store: Store`: 对应的 `Store` 实例

  请留意，如果课程为线上课程，Apple 仍然会指配一家零售店给课程，因此，与零售店相关的参数将使用对应的零售店，而且与请求时给出的任何零售店都无关

* `raw_store: Raw_Store`: 对应的 `Raw_Store` 实例

* `course: Course`: 对应的 `Course` 实例

  你可以通过 `course` 直接访问对应的 `Course` 实例，因此，你可以很轻松的跨店查询排课，例如

  ```python
  >>> await schedule.course.getSchedule(Store(sid = 824))
  ```

* `rootPath: str`: 由于从 `Course` 请求排课时，可能导致 `rootPath` 变更，将重复赋值

* `flag: str`: 由于从 `Course` 请求排课时，可能导致 `flag` 变更，将重复赋值

* `serial: dict[str, str]`: 该 `Schedule` 实例的序列化信息

* `timezone: str`: 课程开始结束时间的 ISO 时区

* `tzinfo: Optional[zoneinfo.ZoneInfo]`: 课程时区的 ZoneInfo 实例，这要求使用 Python 3.9 及以上

* `timeStart: Optional[datetime.datetime]`: 带有时区信息的课程开始时间的 datetime 实例，如果 `tzinfo` 属性不正确，为 `None`

* `timeEnd: Optional[datetime.datetime]`: 带有时区信息的课程结束时间的 datetime 实例，如果 `tzinfo` 属性不正确，为 `None`

* `rawStart: datetime.datetime`: 没有时区信息的课程开始时间的 datetime 实例

* `rawEnd: datetime.datetime`: 没有时区信息的课程结束时间的 datetime 实例

* `status: bool`: 该排课是否还可以预约

* `url: str`: 排课 URL

### 方法

* ***func*** `__lt__(self, other)`

  当两个实例的 `rawStart` 相同时，比较 `scheduleId` 的大小，否则比较 `rawStart` 的大小

  即，在美国 1 月 1 日下午 1 时进行的活动和中国 1 月 1 日下午 1 时进行的活动（即使他们的时区并不相同，发生的时刻并不相同），会按照 `scheduleId` 的大小进行比较

  类似的函数还有 `__gt__` 和 `__eq__`

* ***func*** `datetimeStart(self, form: str = "%-m 月 %-d 日 %-H:%M") -> str`

  格式化课程开始时间为指定的格式。

  ```python
  >>> schedule.datetimeStart()
  '12 月 1 日 20:00'
  >>> schedule.datetimeStart("%a %B %-d, %Y %-I:%M %p %Z")
  'Thu December 1, 2022 8:00 PM KST'
  ```

* ***func*** `datetimeEnd(self, form: str = "%-H:%M") -> str`

  格式化课程结束时间为指定的格式。由于一般不希望重复写出日期，默认格式不再包含日期。

## Collection 类

### 实例化

每个系列为一个 `Collection` 实例，**强烈推荐**使用本文已介绍的 `parseURL` 实例化 `Collection` 类。要手动初始化一个 `Collection` 实例，你必须给出 `slug` 和  `rootPath`，分别表示排课的 URL 号和所在区域代码。请参考下面的 Today at Apple 系列 URL：

```
https://www.apple.com/jp/today/collection/kids-code-with-apple
```

* 在 Apple 官网的区域识别码中，`'/jp'` 为日本的 `rootPath`
* 在课程 URL 中，`kids-code-with-apple` 为 `slug`

下面的属性和方法展示将以此实例为例。

```python
>>> collection = await parseURL("https://www.apple.com/sg/today/collection/rediscover-iconic-singapore/", coro = True)
<Collection "Explore Iconic Singapore", "rediscover-iconic-singapore", "/sg">
```

### 属性

* `slug: str`: 排课 URL 号，这是 Today at Apple 系列的唯一标识符之一，同一个系列在全球不同国家和不同地区以不同语言提供时，通常使用完全相同的 `slug`

* `rootPath: str`: 该系列所在区域代码

* `flag: str:`: 所在国家或地区旗帜 emoji

* `url: str`: 系列 URL

* `serial: dict[str, str]`: 该 `Collection` 实例的序列化信息

* `name: str`: 系列名称

* `description: dict[str, str]`: 课程介绍信息，将包含 "long", "medium" 和 "short" 三种长度的版本

* `images: dict[str, str]`: 系列配图，将包含 "portrait" 和 "landscape" 两种比例的版本

* `videos: dict[str, dict[str, str | list[str]]]`: 系列配视频，将包含 "portrait" 和 "landscape" 两种比例的版本，分别包含视频的封面图片和全部分辨率的 URL；如果系列没有配视频，则该项为 `{}`

  ```python
  >>> collection.videos
  {'portrait': {'poster': 'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_4x5.jpg',
    'videos': ['https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_950x1188.mp4',
     'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_475x594.mp4']},
   'landscape': {'poster': 'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_16x9.jpg',
    'videos': ['https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_2880x1620.mp4',
     'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_1444x812.mp4',
     'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_1088x612.mp4',
     'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_768x432.mp4']}}
  ```

* `collaborations: list[Talent]`: 系列合作伙伴；如果系列没有合作伙伴，则该项为 `[]`

  ```python
  >>> collection.collaborations
  [<Talent "Singapore Tourism Board">]
  >>> collection.collaborations[0].description
  'The Singapore Tourism Board (STB) works in partnership to differentiate Singapore and bring the Passion Made Possible brand to life, by inspiring people to share and deepen their passions.'
  ```

### 方法

* ***func*** `__eq__(self, other)`

  相等比较方法。

  当且仅当两个实例的 `slug` 和 `rootPath` 均相同时才返回相等

* ***func*** `elements(self, accept: Optional[list[str]] = None) -> list[str]`

  获得系列中的媒体信息，其中 `accept` 参数为接受的文件扩展名列表。

  如果 `accept` 为 `None`，使用默认接受扩展名列表，为宏定义 `_ACCEPT`

  ```python
  >>> collection.elements()
  ['https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_16x9.jpg',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_4x5.jpg',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_2880x1620.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_1444x812.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_950x1188.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_1088x612.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_768x432.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-sg-20220119_475x594.mp4',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-wwrediscover-iconic-singapore-wwrediscover-iconic-singapore-en-sg_16x9.jpg',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-wwrediscover-iconic-singapore-wwrediscover-iconic-singapore-en-sg_4x5.jpg',
   'https://digitalassets-taa.cdn-apple.com/en/sg/explore-iconic-singapore-talent-6841178128145646285-wwexplore-iconic-singapore-talent-6841178128145646285-wwavatar.png']
  ```

* ***coroutine*** `getSchedules(self, store: Store, ensure: bool = True, semaphore: Optional[asyncio.Semaphore] = None) -> list[Schedule]`

  获得这个系列的排课，需要给出要查询的零售店的 `Store` 实例 `store`。

* ***coroutine*** `getRootSchedules(self, rootPath: Optional[str] = None) -> list[Schedule]`

  获得这个系列在某个国家或地区的全部排课。

  > 请注意，此函数曾经返回的类型是 `list[list[Schedule]]`，目前已经调整

  如果 `rootPath` 为 `None`，则默认获得该实例课程所在国家或地区的全部排课，否则按照给出的 `rootPath` 请求

* ***coroutine*** `def getCourses(self, rootPath: Optional[str] = None) -> list[Course]`

  获取请个系列所包含的课程。请留意，即使这样的需求似乎非常合理：Apple 官方并没有提供查询一个系列所包含的课程的方法，故此函数实际上是通过调用 `getRootSchedules()` 然后提取所有排课的 `Course` 实例得出。

  如果 `rootPath` 为 `None`，则默认获得该实例课程所在国家或地区的全部排课，否则按照给出的 `rootPath` 请求

# 其他工具

## TodayEncoder 类

`TodayEncoder` 是 `json.JSONEncoder` 的子类，使得你可以将 `Store`、`Course`、`Schedule`、`Collection` 和 `Talent` 实例 JSON 序列化。

这些类均定义了一个属性 `raw`，通常是来自 Apple 官网的元数据（或者元数据的较重要的一部分），包含了 Apple 官网给出的全部信息（有一些并没有包括在对象的属性中）。当使用 `TodayEncoder` 类对 `Store`、`Course`、`Schedule`、`Collection` 和 `Talent` 实例进行编码时，将直接使用他们的 `raw` 属性。另外，`storeInfo.Store` 类（在本代码中，称为 `Raw_Store` 类），也具有 `raw` 属性。

TodayEncoder 默认设置了 `ensure_ascii` 为假，这是因为这些类中经常包含非 ASCII 字符。

```python
>>> store = Store(sid = 718)
>>> json.dumps(store, cls = TodayEncoder)
'{"raw_store": {"alter": "Tokyo Chiyoda Chiyoda-ku", "city": "千代田区", "dates": "2019-09-07", "flag": "🇯🇵", "modified": "07 Jan 2022 08:59:08", "name": ["Marunouchi"], "state": "東京都", "timezone": "Asia/Tokyo", "website": "marunouchi"}, "sid": "R718", "name": "丸の内", "slug": "marunouchi", "rootPath": "/jp", "timezone": "Asia/Tokyo", "flag": "🇯🇵", "url": "https://www.apple.com/jp/retail/marunouchi", "coord": null, "today": "https://www.apple.com/jp/today/marunouchi", "calendar": "https://www.apple.com/jp/today/calendar/marunouchi", "serial": {"sid": "R718"}}'
```

## Sitemap 类

Sitemap 顾名思义就是网站地图。为了方便搜索引擎能够缓存到新的 Today at Apple 活动，Apple 为每个国家和地区，甚至每个零售店都提供了 Today at Apple 的 XML 网站地图，这可以通过 URL 直接访问：

```
https://www.apple.com/today/sitemap.xml
```

比较有意思的是，Sitemap 有时候会包含一些还没有任何排课的未来活动，这甚至可能包括未来一个月以上将会开展的活动，有时候还会包含一些计划开展但是最终又没有开展的看似是一些草稿的活动。为了能够捕捉到这些有意思的未来活动，设计了 Sitemap 类。

`Sitemap` 设计了两种工作模式：

* 只寻找未来将要开展的**特别活动**，称为 `Match by Valid` 模式。

  Today at Apple 的特别活动通常在 `slug` 当中会包含一个日期字符串，类似于 `083122`，表示这场活动将在 2022 年 8 月 31 日开展。年、月、日的顺序是不固定的，且年可能写为 22 也可能写为 2022

  `Match by Valid` 模式将会读取 Sitemap 当中的全部 URL，并且找出 `slug` 中含有这种日期的 URL，并进行一个日期计算。日期计算设计为，如果日期字符串可能表示的日期在运行之日的过去 7 天以内，或者在运行时间后（但是不得在未来一年以上），则认为是一种可行的日期

  假设当前时间为 2022 年 11 月 20 日，并且获得了一个字符串为 "111222"，这可能会代表以下四种日期：

  * 2022 年 11 月 12 日（已经超过现在 7 天以上）
  * 2022 年 12 月 11 日（接受）
  * 2011 年 22 月 12 日（不合法，并且通常认为不会按照年、日、月这样的顺序来编写日期）
  * 2011 年 12 月 22 日（已经超过现在 7 天以上）

  只要有一种日期接受，就认为该活动是可以包含的

* 寻找所有**非特别**的活动，称为 `Match by Assure` 模式。

  使用这种模式，必须要给出一个文件路径 `ASSURED_JSON`，在这之中，定义哪些课程属于已知的常规活动，并且不应该被认为是特别活动，否则其他的一切活动均视为可以包含的活动

  这样的模式不会限制活动 `slug` 必须包含一个日期，因此，对于某些特别的但是又会常规开展的而不是只开展一次的独特活动，也可以被这种模式匹配到

工作模式是**自动判定**的，在导入 `modules.today` 时，将判断宏定义 `ASSURED_JSON` 的路径文件是否存在并且合法，如果存在且合法，将判断是否已经存在定义好的常规活动列表。只要上述条件不满足，将使用 Match by Valid 模式，否则使用 Match by Assure 模式。

`ASSURED_JSON` 默认为 `Retail/savedEvent.json`，已经在本库中提供。

### 实例化

要实例化 `Sitemap` 类，你只需要给出想要查询哪个国家或地区的 Sitemap，可以通过给出 `rootPath` 或者 `flag` 来实例化。例如：

```python
>>> sitemap = Sitemap(slug = "/kr")
<Sitemap "/kr">
>>> sitemap = Sitemap(flag = "🇯🇵")
<Sitemap "/jp">
```

### 方法

* ***func*** `__eq__(self, other)`

  相等比较方法。两个实例所代表的国家或地区相同时相等。

* ***coroutine*** `getObjects(self) -> list[Course | Schedule]`

  获得 Sitemap 中符合工作模式的全部类。

  ```python
  >>> await sitemap.getObjects()
  [<Schedule 7000703921149083904 of 7000703921149083904, 12/8 18:30-19:30 @ Online>,
   <Course 6946051534032306650 "ミュージックスキル：ケイティ・ペリーをリミックスしよう", "music-skills-remix-katy-perry">,
   <Course 6986651284846052045 "Exclusive：板坂諭に学ぶビジネスに活かせるデザインコンセプト", "exclusive-satoshi-itasaka-111522", Collection <ビジネスに創造性を>>,
   <Course 6970101691631632757 "スキル：Pagesでオリジナリティあふれるドキュメントを作成しよう", "skills-create-personalized-documents-in-pages", Collection <ビジネスに創造性を>>,
   <Course 6986666560853541833 "バーチャルスタジオ：秋山かおりに学ぶ色と素材の魅力", "virtual-session-kaori-akiyama-112922", Collection <ビジネスに創造性を>>,
   <Course 6980273148110143945 "スキル：Keynoteでパワフルなプレゼンテーションを作成しよう", "skills-create-powerful-presentations-keynote-2", Collection <ビジネスに創造性を>>,
   <Course 6980220449524122013 "バーチャルセッション：Keynoteでパワフルなプレゼンテーションを作成しよう", "virtual-session-create-powerful-presentations-keynote-2", Collection <ビジネスに創造性を>>,
   <Course 6948185456904077689 "デザインラボ：『ラック～幸運を探す旅～』のARキャラクターと一緒にメッセージを作ろう", "design-lab-luck">,
   <Course 6587430270160175497 "デザインラボ：『スヌーピー 宇宙への道』で活躍する宇宙飛行士を描こう", "design-lab-draw-your-astronaut">,
   <Course 6978470336413925785 "コーディングラボ - 子ども向け：コーディングで初めてのアプリをつくろう", "coding-lab-code-your-first-app">,
   <Course 6970100737184203193 "スキル：Numbersでインパクトのあるスプレッドシートを作成しよう", "skills-create-impactful-spreadsheets-in-numbers", Collection <ビジネスに創造性を>>]
  ```

  如果在 Sitemap 找到相同的 `slug` 有多个 URL，例如，有 10 家不同门店的排课 URL，也有只是课程不包含排课的课程 URL，将首先对这些 URL 进行排序。

  由于排课 URL 比课程 URL 要多排课编号等信息，Python 会认为课程 URL 比排课 URL 要小，会将课程 URL 排到第一项；而对于一个课程的多个排课 URL，将根据排课编号进行排序。

  因此，如果找到同一个课程即有课程 URL，又有排课 URL，将尽量选择排课编号最小的一个排课，而不是课程（因为排课相较于课程具有更丰富的属性）。很遗憾的是，排课编号越小并不一定代表该排课越早进行，因此，这样获得的排课只能作为一个参考排课，而不一定是最早开始的一个排课。

  在上面的示例中，可以看到结果中既有 `Course` 实例，也有 `Schedule` 实例：

  * `<Schedule 7000703921149083904 of 7000703921149083904, 12/8 18:30-19:30 @ Online>` 是一个在运行时仍然开放预约的排课，故返回了排课实例，而不是课程实例
  * `<Course 6986666560853541833 "バーチャルスタジオ：秋山かおりに学ぶ色と素材の魅力", "virtual-session-kaori-akiyama-112922", Collection <ビジネスに創造性を>>` 是一个在 11 月 29 日开展的课程，但是运行时已经超过了 11 月 29 日，Apple 官网不再提供排课，故只能保留一个课程实例
  * `<Course 6946051534032306650 "ミュージックスキル：ケイティ・ペリーをリミックスしよう", "music-skills-remix-katy-perry">` 运行本示例时使用的是 `Match by Assure` 模式，这个活动并不被认为是常规活动，因此依然得到了保留，但同时，他的 URL 中也并不包含日期，因此不会尝试选择使用排课（在太多的排课中，无法给出一个有实际意义的排课，故选择保留为一个课程实例）

  `Sitemap` 类没有提供其他的属性和方法。



## teleinfo 函数

***func*** `teleinfo(course, schedules, collection, mode, userLang, prior) -> tuple[str, str, list[list[list[str]]]]`

此方法设计为将 `Course`，`Schedule` 和 `Collection` 输出为一个漂亮的 Telegram 消息。

### 参数

* `course: Optional[Course] = None`: 要输出的课程 `Course` 实例
* `schedules: list[Schedule] = []`: 要输出的课程所包含的全部排课数组
* `collection: Optional[Collection] = None`: 要输出的系列 `Collection` 实例，请注意，`course` 和 `collection` 参数应该且只应该给出一个
* `mode: str = "new"`: 如果为 "new"，表示是「新」课程，新课程不会展示排课的可预约状态
* `userLang: bool = True`: 为真时输出中文，否则输出使用英语
* `prior: Optional[list[str]] = None`: 给出一个由国家或地区旗帜 emoji 组成的数组，从而可以在多个 `Schedule` 实例中，优先按照给定的国家或地区顺序选择一个作为输出参考

### 返回值

* `text: str`: 输出文本，已经经过 MarkDown escape 处理
* `image: str`: 输出使用的图片 URL
* `keyboard: list[list[list[str]]]`: 输出一行超链接按钮

### 结果示例

一个课程和给出的几个排课的综合输出

```python
>>> course = await parseURL("https://www.apple.com/hk/today/event/photo-lab-directing-portrait", coro = True)
>>> schedules = await course.getRootSchedules()
>>> text, image, keyboard = teleinfo(course = course, schedules = schedules, mode = "")

>>> text
'\\#TodayatApple 课程\n\n*攝影實驗室：指導拍攝人像照*\n\n🗺️ 🇭🇰 \\(6 家\\)\n🕘 2 月 5 日 13:00 – 14:00 起\n\n*课程简介*\n學習各種技巧，拍攝出眾的黑白相片，探索不同的拍照姿勢，並在 iPhone 上精心挑選你的相片。你會按照 Apple Creative 給予的一系列指示，嘗試不同角度和姿勢，來捕捉拍攝對象的個性。然後，你會了解精彩相片具備哪些元素，讓你可以挑選出最佳相片與人分享。歡迎你帶同 iPhone 前來參加，又或者使用我們提供的最新型號裝置。\n\n*可预约状态*\n✅ 13 场中的 11 场可预'

>>> image
'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/09bc55d1-0a62-4eed-8cd5-3f4511e857ab__16x9.jpg?output-format=jpg&output-quality=80&resize=1280:*'

>>> keyboard
[[['预约课程',
   'https://www.apple.com/hk/today/event/photo-lab-directing-portrait/7015511429742961920/?sn=R499'],
  ['下载图片',
   'https://digitalassets-taa.cdn-apple.com/prod/image/photo-lab-directing-portrait-ww/2020-03/09bc55d1-0a62-4eed-8cd5-3f4511e857ab__16x9.jpg']]]
```

一个课程系列的综合输出，设置语言为英语

```python
>>> collection = await parseURL("https://www.apple.com/sg/today/collection/rediscover-iconic-singapore/", coro = True)
>>> text, image, keyboard = teleinfo(collection = collection, userLang = False)

>>> text
'\\#TodayatApple Collection\n\n*Explore Iconic Singapore*\n\n*Description*\nCapture iconic Singapore through a fresh lens using iPhone\\. Join us on photo tours as we head out to explore timeless Emerald Hill, the modern cityscape of Marina Bay, magical Jewel Changi Airport and more\\. To get ready, sign up for Skills sessions to brush up on the basics\\.\n\n*In collaboration with*\n[Singapore Tourism Board](https://www.visitsingapore.com/)'

>>> image
https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-wwrediscover-iconic-singapore-wwrediscover-iconic-singapore-en-sg_16x9.jpg?output-format=jpg&output-quality=80&resize=1280:*

>>> keyboard
[[['Learn More',
   'https://www.apple.com/sg/today/collection/rediscover-iconic-singapore/'],
  ['Poster',
   'https://digitalassets-taa.cdn-apple.com/en/sg/rediscover-iconic-singapore-wwrediscover-iconic-singapore-wwrediscover-iconic-singapore-en-sg_16x9.jpg']]]
```

# 底层常量和工具函数

大多数以单下划线开头。

## 常量

* `API: dict`: 全部 API 终端地址格式字符串

* `API_ROOT: str`: API 公有地址头

* `_RETRYNUM = 5`: 请求重试次数

* `_SEMAPHORE_LIMIT = 25`: 最大并发数量

* `_TIMEOUT = 5`: 请求超时时间

* `_ACCEPT = ["jpg", "png", "mp4", "mov", "pages", "key", "pdf"]`: 默认的可接受文件扩展名

* `_ASSURED_JSON = Retail/savedEvent.json`: 默认的保存常规活动列表的文件路径

* `_VALIDDATES = r"(-([0-9]{6,8}))"`: 可接受的日期字符串匹配规则

## 低层函数

* ***func*** `clean(loop = None)`

  在程序结束时关闭线程的函数。

  `today.py` 定义的课程 `Course` 类、排课 `Schedule` 类、系列 `Collection` 类均为一个异步类，即，它们的初始化函数被设计为一个**异步**函数，这是为了允许通过传递必要参数手动实例化类，例如：

  ```python
  >>> await Course(slug = "art-skills-getting-started-procreate", rootPath = "/cn")
  <Course 6443617454119551373 "艺术技巧：Procreate 使用入门", "art-skills-getting-started-procreate">
  ```

  ```python
  >>> await Schedule(scheduleId = "7000703921149083904", slug = "exclusive-hidehito-aoki-120822", rootPath = "/jp")
  <Schedule 7000703921149083904 of 7000703921149083904, 12/8 18:30-19:30 @ Online>
  ```

  ```python
  >>> await Collection(slug = "kids-code-with-apple", rootPath = "/sg")
  <Collection "Kids Code with Apple", "kids-code-with-apple", "/sg">
  ```

  为了实现这一特征，定义了 `asyncObject` 类，其目的是在实例化类时，等待协程 `__new__(cls)`，在 `__new__` 中等待 `__init__`，从而实现异步实例化。

  请注意，此模块中的网络请求使用了一个以 `asyncio` 的事件循环来识别的 `aiohttp.ClientSession()` 线程实现，进行网络请求时无需（也不能）再给出其他网络请求线程。此线程使用 `atexit.register()` 在程序结束时自动关闭，关闭函数 `clean()` 需要保留一个运行中的 `asyncio` 事件循环执行关闭函数，故使用 `asyncio.run()` 运行包含本模块的代码可能导致 `RuntimeError`，建议手动建立 `asyncio` 事件循环，然后 `run_until_complete`，例如:

  ```python
  loop = asyncio.new_event_loop()
  asyncio.set_event_loop(loop)
  loop.run_until_complete(coro())
  ```

* ***func*** `_resolution(vids: list[str], direction: Optional[str] = None) -> list[str]`

  给出一个包含多个视频分辨率的 URL 字符串列表，返回其中分辨率最高的一个。

  可以指定只返回其中一种方向的视频，传入 `direction = "p"` 为纵向，`direction = l` 为横向

* ***func*** `_separate(text: str) -> str`

  翻译 0 宽 Unicode 字符并统一空白字符，保证用户输入和远程数据正确相等，使用 `str.translate` 方法实现。

* ***func*** `_validDates(ex: str, runtime: datetime) -> list[datetime]`

  给出一个日期字符串文本和参考时间，返回对应该文本合理的日期数组。