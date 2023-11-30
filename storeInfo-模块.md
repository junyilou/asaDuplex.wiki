# storeInfo

storeInfo 模块是 Apple Store 零售店类的具体实现，其目的是转换一个给定的零售店信息 JSON 文件 `DEFAULTFILE` 为可以在各 Python 代码中使用的 Apple Store 零售店类 `Store`，它被使用在本库几乎所有的代码中。

> 为了和 `today.py` 中的 `modules.today.Store` 类区分，在 `today.py` 中，此类被称为 `Raw_Store`。

此模块使用了以下特征，要求必须使用 Python 3.12 以上版本，敬请留意：

* Python 3.12: `type` 软关键字定义 TypeAlias

* Python 3.10: `match` 结构匹配工具，联合类型写法 `|`

* Python 3.9: 无需从 `typing` 导入的基本类型标注，适用于字典的合并运算符 `|`，移除前缀和后缀的字符串方法

# 数据文件

在数据文件中，一个零售店的基本字典如下：

```json
"079": {
  "alter": "Tokyo Chuo Chuo-ku 银座",
  "city": "中央区",
  "dates": [
    "2003-11-30",
    "2022-08-30"
  ],
  "flag": "🇯🇵",
  "modified": "31 Aug 2022 13:40:51",
  "name": [
    "銀座",
    "Ginza"
  ],
  "state": "東京都",
  "status": "future",
  "timezone": "Asia/Tokyo",
  "website": "ginza"
}
```

其中，必要参数为 `name`, `flag`, `state` 和 `city`，分别代表零售店名称、国家或地区旗帜 emoji、所在州（对应中国内地的省、日本的都道府县等）和所在城市的名字。

比如，可以通过如下代码创建一个 `Store` 样本实例：

```python
>>> dummy = Store(
  sid = 888, 
  dct = {"name": "Store", 
    "flag": "🇺🇸", 
    "state": "California", 
    "city": "Cupertino"})

>>> dummy
<Store 🇺🇸 Apple Store (R888)>
```

另外的可选参数包括：

* **alter**: 以空格间隔的文字，作为辅助这家门店被搜索到的关键字
* **dates**: 开业日期，单个日期保存为字符串，多个日期保存为字符串数组
* **modified**: 官网零售店图片的最后修改时间（Last-Modified 头）
* **status**: 不存在此项代表常规门店，为 future 代表未开业门店，为 closed 代表已关闭门店，为 internal 代表内部门店
* **timezone**: ISO 时区字符串
* **website**: 零售店在 Apple 官网的 URL，如果为 "-" 表示直接使用这家门店的名称去掉空格并全部小写推导，否则按照给定的字符串

导入 `storeInfo` 时，将按照宏定义 `DEFAULTPATH` 定义的路径获得全部零售店的字典，并**立刻实例化所有零售店**保存到内存中。如果后续更改了保存的字典文件，可以通过调用 `reloadJSON()` 重新实例化所有零售店。`DEFAULTPATH` 的默认值为 `storeInfo.json`，已经在本库中给出。

# 搜索零售店

* ***func*** `sidify(sid: int | str, *, R: bool = False, fill: bool = True) -> str`

  给定输入文本或数字，尝试将其变为一个符合 Apple Store 店号格式的文本

  ```python
  >>> sidify(1)
  '001'
  ```

  使用 `fill` 参数控制是否在数字前补 0，默认是。使用 `R` 参数控制是否在店号前添加 `R`，仅当 `fill` 同样为真时有效。`R` 和 `fill` 均强制为关键字参数。

  ```python
  >>> sidify("12", R = True, fill = True)
  'R012'
  ```

* ***func*** `getStore(sid: int | str) -> Optional[Store]`

  最简单的获取零售店的方式，如果事先已经知道零售店编号，可以直接尝试取出

  ```python
  >>> getStore(5)
  <Store 🇯🇵 Apple 名古屋栄 (R005)>
  
  >>> getStore("R480")
  <Store 🇨🇳 Apple 解放碑 (R480)>
  ```

  `getStore` 对 `sid` 的处理方法与 `sidify` 完全相同。

* ***func*** `StoreID(sid: int | str, fuzzy: Any = False, regular: Any = False) -> list[Store]`

  仅按照零售店编号搜索，提供的编号可以是数字或字符串类型，可选模糊搜索。

  * 如果 `fuzzy` 为真，将进行模糊搜索，凡包含提供的数字的零售店均会被搜索到，例如：`42` 将包含 R\_42, R42\_；`8` 将包含 R\_\_8, R\_8\_, R8\_\_
  * 如果 `regular` 为真，将使用正则表达式进行匹配，区分大小写

  ```python
  >>> StoreID(42, fuzzy = True)
  [<Store 🇦🇺 Apple Doncaster (R342)>,
   <Store 🇨🇦 Apple Richmond Centre (R421)>,
   <Store 🇨🇦 Apple Upper Canada Mall (R429)>,
   <Store 🇫🇷 Apple Sainte-Catherine (FR) (R424)>,
   <Store 🇫🇷 Apple Val d’Europe (R425)>,
   <Store 🇬🇧 Apple Lakeside (R242)>,
   <Store 🇬🇧 Apple Metrocentre (R423)>,
   <Store 🇭🇰 Apple ifc mall (R428)>,
   <Store 🇮🇹 Apple Via Rizzoli (R427)>,
   <Store 🇮🇹 Apple Via Roma (R442)>,
   <Store 🇺🇸 Apple Annapolis (R142)>,
   <Store 🇺🇸 Apple Knox Street (R042)>,
   <Store 🇺🇸 Apple River Park Square (R420)>]
  ```

* ***func*** `StoreMatch(keyword: str, fuzzy: Any = False, regular: Any = False) -> list[Store]`

  按照零售店名称和其他关键词搜索，不考虑零售店编号，提供的关键字为字符串类型，可选模糊搜索。

  将按照各零售店预先设置的关键词进行搜索，这些关键词包含店名、城市名、州名、国家或地区名（以及对应的旗帜 emoji、中英文名称和别名、英语简称）等

  * 如果 `fuzzy` 为真，将进行模糊搜索，凡任何一个关键词包含搜索的关键字均会被搜索到；
  * 如果 `fuzzy` 为否，输入的文字必须完全与预存关键字相等；
  * 如果 `regular` 为真，将使用正则表达式匹配，区分大小写
  
  无论 `fuzzy` 是否为真，搜索都不分区大小写

  ```python
  >>> StoreMatch("jiang", fuzzy = True)
  [<Store 🇨🇳 Apple 珠江新城 (R639)>,        # Zhujiang New Town 的 Jiang
   <Store 🇨🇳 Apple 南京艾尚天地 (R493)>,    # Jiangsu 的 Jiang
   <Store 🇨🇳 Apple 无锡恒隆广场 (R574)>,
   <Store 🇨🇳 Apple 虹悦城 (R643)>,
   <Store 🇨🇳 Apple 苏州 (R688)>,
   <Store 🇨🇳 Apple 玄武湖 (R703)>,
   <Store 🇨🇳 Apple 西湖 (R471)>,        # Zhejiang 的 Jiang
   <Store 🇨🇳 Apple 天一广场 (R531)>,
   <Store 🇨🇳 Apple 杭州万象城 (R532)>]
  ```

  ```python
  >>> StoreMatch("66", fuzzy = True)
  [<Store 🇨🇳 Apple 天津恒隆广场 (R579)>,
   <Store 🇨🇳 Apple 济南恒隆广场 (R648)>,
   <Store 🇨🇳 Apple 无锡恒隆广场 (R574)>,
   <Store 🇨🇳 Apple 大连恒隆广场 (R609)>]
  ```

  ```python
  >>> StoreMatch("central", fuzzy = True)
  [<Store 🇨🇳 Apple 华贸购物中心 (R479)>,    # China Central Mall 的 Central
   <Store 🇨🇳 Apple 天环广场 (R577)>,        # Parc Central 的 Central
   <Store 🇬🇧 Apple Regent Street (R092)>,    # Central London 的 Central
   <Store 🇬🇧 Apple Covent Garden (R245)>,
   <Store 🇬🇧 Apple Brompton Road (R329)>,
   <Store 🇬🇧 Apple Watch at Selfridges (R659)>,
   <Store 🇭🇰 Apple ifc mall (R428)>,    # 代表中環的 Central
   <Store 🇲🇴 Apple 路氹金光大道 (R697)>,    # 曾用名 Cotai Central 的 Central
   <Store 🇹🇭 Apple Central World (R733)>,
   <Store 🇺🇸 Apple Grand Central (R415)>]
  ```

  你可以通过 `.keys` 来查询每个零售店支持的搜索关键词，例如

  ```python
  >>> store = getStore(228)
  >>> store.keys
  ['Park Meadows', 'Colorado', 'Lone Tree', '🇺🇸', 'parkmeadows', '美国', 'United States', 'US', 'America', 'U.S.', 'ParkMeadows', 'LoneTree', 'UnitedStates']
  ```

* ***func*** `storeReturn(args: Optional[str | list[str]] = None, *, remove_closed: Any = False, remove_future: Any = False, remove_internal: Any = True, fuzzy: Any = False, regular: Any = False, split: Any = False, sort_by: Literal["", "id", "index"] = "", filter: Optional[FilterType] = None) -> list[Store]:`

  集合了 `StoreID` 和 `StoreMatch` 的通用搜索函数。

  * 如果 `remove_closed` 为真，将移除搜索结果中已经关闭的零售店；
  * 如果 `remove_future` 为真，将移除搜索结果中还未开业的零售店；
  * 如果 `remove_internal` 为真，将移除搜索结果中的内部零售店；
  * 如果 `fuzzy` 为真，将在 `StoreID` 和 `StoreMatch` 中启用模糊搜索；
  * 如果 `regular` 为真，将按照正则表达式进行匹配；
  * 如果 `split` 为真，将按照中英文逗号拆分搜索关键字，例如 `a, b` 将同时搜索 a 和 b 并组合；
  * 如果 `sort_by` 为空，则按照默认方法排序（同一地区门店尽量靠近，然后按照店号排序）；
  * 如果 `sort_by` 为 "id"，则按照店号大小排序，数字越小越前；
  * 如果 `sort_by` 为其他，则按照开店时间排序；
  * 如果给出 `filter` 函数，则按照手动给出的函数对输出进行过滤

  除 `args` 外，其他参数全部强制关键字参数。

  ```python
  >>> storeReturn("east, 66", fuzzy = True, split = True, remove_future = False)
  [<Store 🇦🇺 Apple Brisbane (R466)>,    # 466 中的 66
   <Store 🇨🇳 Apple 南京东路 (R359)>,    # Nanjing East 中的 East
   <Store 🇨🇳 Apple 天津恒隆广场 (R579)>,    # Riverside66 中的 66
   <Store 🇨🇳 Apple 济南恒隆广场 (R648)>,    # Parc66 中的 66
   <Store 🇨🇳 Apple Store in Shenzhen East (R761)>,    # 包含未开业零售店
   <Store 🇨🇳 Apple 无锡恒隆广场 (R574)>,    # Center66 中的 66
   <Store 🇨🇳 Apple 大连恒隆广场 (R609)>,    # Olympia66 中的 66
   <Store 🇩🇪 Apple Alstertal (R366)>,    # 366 中的 66
   <Store 🇫🇷 Apple Marché Saint-Germain (R566)>,    # 566 中的 66
   <Store 🇬🇧 Apple Churchill Square (R244)>,    # East Sussex 中的 East
   <Store 🇮🇹 Apple Piazza Liberty (R667)>,    # 667 中的 66
   <Store 🇸🇬 Apple Orchard Road (R669)>,    # 669 中的 66
   <Store 🇺🇸 Apple Bridge Street (R266)>,    # 266 中的 66
   <Store 🇺🇸 Apple The Fashion Mall at Keystone (R066)>,    #066 中的 66
   <Store 🇺🇸 Apple Eastwood Towne Center (R616)>,    # Eastwood 中的 East
   <Store 🇺🇸 Apple American Dream (R755)>,    # East Rutherford 中的 East
   <Store 🇺🇸 Apple Eastview (R140)>,    # Eastview 中的 East
   <Store 🇺🇸 Apple Upper East Side (R582)>,    # East Side 中的 East
   <Store 🇺🇸 Apple Easton Town Center (R009)>,    # Easton 中的 East
   <Store 🇺🇸 Apple Suburban Square (R166)>]    # 166 中的 66
  ```

  结果切分 east 和 66 两个关键词，按照行政区划进行排序，并满足了给出的模糊搜索要求



# Store 类

* ***func*** `__init__(self, sid: int | str, dct: dict)`

  初始化方法，零售店店号为参数 sid，详细字典为 dct。首先将确认必要参数全部给出，然后产生一般属性。

  * `sid: str`: 零售店编号，例如 "023"、"480"
  * `rid: str`: 带 R 的零售店编号，例如 "R023", "R480"
  * `iid: int`: 数字零售店编号，例如 23、480
  * `flag: str`: 所在国家或地区旗帜 emoji
  * `name: str`: 零售店默认名称
  * `altname: list[str]`: 零售店其他名称，例如曾用名、英语替代名
  * `timezone: str`: 零售店 ISO 时区
  * `dates: list[str]`: 零售店关键日期，包括开业日、搬迁日、关闭日等
  * `nso: str`: 零售店开业日期，即关键日期的第一项
  * `modified: str`: 零售店官网图片最后修改时间
  * `isClosed: bool`: 是否为已关闭零售店
  * `isFuture: bool`: 是否为未来零售店
  * `isIntern: bool`: 是否为内部零售店
  * `isNormal: bool`: 是否为正常零售店
  * `index: tuple[datetime, bool, str]`: 用于多个零售店之间按照开业时间排序的参考字
  * `state: str`: 零售店所在州
  * `city: str`: 零售店所在城市
  * `region: dict`: 零售店对应的国家或地区的详细信息
  * `slug: str`: 实际使用的零售店 URL 名称
  * `url: str`: 零售店官网完整 URL
  * `detail_url: str`: 零售店信息接口 URL
  * `keys: list[str]`: 可以匹配到这家门店的全部关键词内容
  * `sortkey: tuple[str, str, str]`: 用于多个零售店之间按照地区排序时的参考字
  * `raw: dict`: 原始数据信息，等同于传递的 dct 字典

  对于在 dct 中没有给出的参数，则该实例**不拥有**对应的属性，可通过 `hasattr` 进行相关判断

* ***func*** `telename(self, bold: bool = False, flag: bool = False, sid: bool = True) -> str`

  产生门店的字符串表达形式，用于各种输出。

  * 如果 `bold` 为真，零售店名称部分将用 `*` 包裹以在 Markdown 中加粗；
  * 如果 `flag` 为真，将在零售店名称前包含所在国家或地区的旗帜 emoji；
  * 如果 `sid` 为真，将在零售店名称后包含带 R 的零售店编号

  此方法被用在魔术方法 `__repr__()` 中，调用 `telename(flag = True)`；也被用在魔术方法 `__str__()` 中，调用 `telename(sid = False)`。

  ```python
  >>> store = getStore(480)
  >>> store.telename(bold = True, flag = True, sid = True)
  '🇨🇳 *Apple 解放碑* (R480)'
  >>> store # repr
  <Store 🇨🇳 Apple 解放碑 (R480)>
  >>> print(store) # string
  Apple 解放碑
  ```

* ***func*** `nsoString(self, userLang: bool = True) -> str`

  产生门店的关键日期字符串表达形式，支持中文和英语。

  ```python
  >>> store = getStore(8)
  >>> store.nsoString()
  '首次开幕于 2001 年 8 月 3 日\n结束营业于 2019 年 4 月 12 日'
  ```

* ***coroutine*** `detail(self, mode: Optional[Literal["dict", "hours", "raw"]] = None, session: Optional[aiohttp.ClientSession] = None) -> dict[str, Any]`

  从 Apple 官网获取零售店详细信息的协程。

  * 如果 `mode` 为 "hours"，只给出零售店的 NSO 状态、正常营业时间和特别营业时间；
  * 如果 `mode` 为 "dict"，给出包括联系电话、地址、时区、坐标和营业时间信息；
  * 如果 `mode` 为 "raw"，直接返回 Apple 官网 API 返回的全部信息；

  当请求失败时，将返回空字典 `{}`，不会抛出异常

  ```python
  >>> store = getStore(448)
  >>> await store.detail(mode = "hours")
  {'isnso': False,
   'regular': [ # 省略部分结果
     {'name': 'Saturday',
     'openTime': '10:00',
     'closeTime': '22:00',
     'closed': False}],
   'special': [ # 省略部分结果
     {'name': 'Tuesday',
     'openTime': '00:00',
     'closeTime': '00:00',
     'closed': True,
     'date': '2022-11-29'}]}
  ```

* ***coroutine*** `header(self, session: Optional[aiohttp.ClientSession] = None) -> str`

  从 Apple 官网获取零售店图片的最后修改时间。


# 美化输出

* ***func*** `nameReplace(rstores: list[Store], bold: bool = False, number: bool = True, 
  final: str = "name", userLang: Optional[bool | list[Optional[bool]]] = [None]) -> list[str]`

  对于给定的一个零售店 `Store` 实例数组，将相近的零售店尽可能收缩，得到一个简短的结果。

  * 如果 `bold` 为真，店名将用 `*` 包裹以在 Markdown 中加粗；
  * 如果 `number` 为真，经过收缩的关键词会表示出其代表了几家零售店；
  * 如果 `userLang` 为 `None`，按照国家或地区收缩的零售店会显示为一个旗帜 emoji；
  * 如果 `userLang` 为 `True` 或 `False`，按照国家或地区收缩的零售店会显示为中文或者英文的地区名称；
  * 如果 `userLang` 为一个包含 `None`, `True`, `False` 的数组，将按照上方的结果取空格合并；

  对于无法被收缩的零售店，按照 `final` 的取值进行显示，默认直接取店名

  ```python
  >>> stores = [getStore(502), getStore(486), getStore(531), getStore(119), getStore(580)]
  
  >>> stores
  [<Store 🇨🇳 Apple 成都万象城 (R502)>,
   <Store 🇧🇪 Apple Brussels (R486)>,
   <Store 🇨🇳 Apple 天一广场 (R531)>,
   <Store 🇯🇵 Apple 渋谷 (R119)>,
   <Store 🇨🇳 Apple 成都太古里 (R580)>]
  
  >>> nameReplace(stores, bold = True, number = True, final = "name", userLang = [None, False])
  ['*🇧🇪 Belgium* (1)', '*四川* (2)', '*宁波* (1)', '渋谷']
  ```

  其中，比利时唯一一家门店按照 `userLang` 要求收缩为 "🇧🇪" 和 "Belgium"、两家成都门店被收缩为 "四川"（由于四川只有成都市门店，尽可能按照高等级收缩）、一家宁波市门店被收缩为 "宁波"，无法收缩的 Apple 渋谷 按照 `final` 要求显示为店名 "渋谷"