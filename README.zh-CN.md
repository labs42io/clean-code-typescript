# clean-code-typescript [![Tweet](https://img.shields.io/twitter/url/http/shields.io.svg?style=social)](https://twitter.com/intent/tweet?text=Clean%20Code%20Typescript&url=https://github.com/labs42io/clean-code-typescript)

适用于 TypeScript 的干净代码概念。  
灵感来自 [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript)。

## 目录

  1. [简介](#简介)
  2. [变量](#variables)
  3. [函数](#functions)
  4. [对象和数据结构](#objects-and-data-structs)
  5. [课程](#classes)
  6.[固体](#固体)
  7. [测试](#testing)
  8. [并发](#concurrency)
  9. [错误处理](#error-handling)
  10. [格式](#formatting)
  11. [评论](#comments)
  12. [翻译](#translations)

## 简介

！[软件质量评估的幽默形象是计算有多少脏话
你在阅读代码时大喊](https://www.osnews.com/images/comics/wtfm.jpg)

软件工程原理，来自 Robert C. Martin 的书
[*清洁代码*](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882),
适合 TypeScript。这不是风格指南。这是制作指南
[可读、可重用和可重构](https://github.com/ryanmcdermott/3rs-of-software-architecture) TypeScript 中的软件。

并非所有原则都必须严格遵守，甚至更少
得到普遍同意。这些只是指导方针，仅此而已，但它们是
其作者根据多年的集体经验编纂而成
*干净的代码*。

我们的软件工程技术只有 50 多年的历史，而且我们
仍然学到很多东西。当软件架构与架构一样古老时
本身，也许我们就会有更严格的规则要遵循。现在就让这些
指南是评估项目质量的试金石
您和您的团队生成的 TypeScript 代码。

还有一件事：了解这些并不会立即让你成为更好的软件
开发人员，与他们合作多年并不意味着你不会
错误。每一段代码都是从初稿开始的，就像湿粘土一样
塑造成最终的形式。最后，我们把不完美之处凿掉
我们与同行一起审查它。不要因为需要的初稿而自责
改善。而是敲打代码！

**[⬆ 回到顶部](#目录)**

## 变量

### 使用有意义的变量名称

以一种让读者知道差异的方式来区分名称。

**不好：**

````ts
函数 <T>(a1: T, a2: T, a3: T): boolean {
  返回a2 <= a1 && a1 <= a3;
}

````

**好：**

````ts
函数 <T>(值：T，左：T，右：T): boolean {
  返回左 <= 值 && 值 <= 右；
}
````

**[⬆ 回到顶部](#目录)**

### 使用可发音的变量名

如果你发音不出来，你就无法讨论它而不听起来像个白痴。

**不好：**

````ts
类型 DtaRcrd102 = {
  genymdhms：日期；
  modymdhms：日期；
  pszqint：数字；
}
````

**好：**

````ts
输入客户 = {
  GenerationTimestamp：日期；
  修改时间戳：日期；
  记录ID：编号；
}
````

**[⬆ 回到顶部](#目录)**

### 对相同类型的变量使用相同的词汇表

**不好：**

````ts
函数 getUserInfo()：用户；
函数 getUserDetails()：用户；
函数 getUserData()：用户；
````

**好：**

````ts
函数 getUser()：用户；
````

**[⬆ 回到顶部](#目录)**

### 使用可搜索的名称

我们将阅读比我们编写的更多的代码。重要的是，我们编写的代码必须可读且可搜索。通过*不*命名最终对理解我们的程序有意义的变量，我们伤害了我们的读者。让你的名字可以被搜索到。 [ESLint](https://typescript-eslint.io/) 等工具可以帮助识别未命名常量（也称为幻数字符串和幻数）。

**不好：**

````ts
// 86400000 到底是做什么用的？
setTimeout(重新启动, 86400000);
````

**好：**

````ts
// 将它们声明为大写的命名常量。
常量 MILLISECONDS_PER_DAY = 24 * 60 * 60 * 1000； // 86400000

setTimeout（重新启动，MILLISECONDS_PER_DAY）；
````

**[⬆ 回到顶部](#目录)**

### 使用解释变量

**不好：**

````ts
声明 const users: Map<string, User>;

for (const 用户的 keyValue) {
  // 遍历用户映射
}
````

**好：**

````ts
声明 const users: Map<string, User>;

for (const [id, user] of users) {
  // 遍历用户映射
}
````

**[⬆ 回到顶部](#目录)**

### 避免心理映射

显式的比隐式的好。  
*清晰度为王。*

**不好：**

````ts
const u = getUser();
const s = getSubscription();
const t = 电荷(u, s);
````

**好：**

````ts
常量用户 = getUser();
const 订阅 = getSubscription();
const transaction = charge(用户, 订阅);
````

**[⬆ 回到顶部](#目录)**

### 不要添加不需要的上下文

如果您的类/类型/对象名称告诉您一些信息，请不要在变量名称中重复该内容。

**不好：**

````ts
类型汽车 = {
  汽车制造商：字符串；
  汽车型号：字符串；
  汽车颜色：字符串；
}

函数打印（汽车：汽车）：无效{
  console.log(`${car.carMake} ${car.carModel} (${car.carColor})`);
}
````

**好：**

````ts
类型汽车 = {
  制作：字符串；
  模型：字符串；
  颜色: 字符串;
}

函数打印（汽车：汽车）：无效{
  console.log(`${car.make} ${car.model} (${car.color})`);
}
````

**[⬆ 回到顶部](#目录)**

### 使用默认参数而不是短路或条件

默认参数通常比短路更清晰。

**不好：**

````ts
函数 loadPages(count?: number) {
  const loadCount = 计数 !== 未定义？计数：10；
  // ...
}
````

**好：**

````ts
函数loadPages（计数：数量= 10）{
  // ...
}
````

**[⬆ 回到顶部](#目录)**

### 使用枚举来记录意图

枚举可以帮助您记录代码的意图。例如，当我们关心价值观时
不同而不是这些的确切值。

**不好：**

````ts
常量类型 = {
  浪漫：“浪漫”，
  戏剧：“戏剧”，
  喜剧：“喜剧”，
  纪录片：“纪录片”，
}

投影仪.configureFilm(GENRE.COMEDY);

类投影仪{
  // 投影仪的声明
  配置电影（流派）{
    切换（流派）{
      案例类型.浪漫：
        // 一些要执行的逻辑 
    }
  }
}
````

**好：**

````ts
枚举类型{
  浪漫，
  戏剧,
  喜剧，
  纪录片，
}

投影仪.configureFilm(GENRE.COMEDY);

类投影仪{
  // 投影仪的声明
  配置电影（流派）{
    切换（流派）{
      案例类型.浪漫：
        // 一些要执行的逻辑 
    }
  }
}
````

**[⬆ 回到顶部](#目录)**

## 函数

### 函数参数（理想情况下为 2 个或更少）

限制函数参数的数量非常重要，因为它使测试函数变得更加容易。
超过三个会导致组合爆炸，您必须使用每个单独的参数来测试大量不同的情况。  

理想情况是一两个参数，如果可能，应避免三个参数。任何超过这个数的东西都应该被合并。
通常，如果您有两个以上的参数，那么您的函数就会尝试做太多事情。
如果不是，大多数情况下，更高级别的对象就足以作为参数。  

如果您发现自己需要大量参数，请考虑使用对象文字。  

为了清楚地表明函数需要什么属性，您可以使用[解构](https://basarat.gitbook.io/typescript/future-javascript/destructuring)语法。
这有几个优点：

1. 当有人查看函数签名时，立即清楚正在使用哪些属性。

2.可用于模拟命名参数。

3. 解构还会克隆传递给函数的参数对象的指定原始值。这有助于防止副作用。注意：从参数对象解构的对象和数组不会被克隆。

4. TypeScript 会警告您未使用的属性，如果不解构，这是不可能的。

**不好：**

````ts
函数 createMenu(标题：字符串，正文：字符串，按钮文本：字符串，可取消：布尔值) {
  // ...
}

createMenu('Foo', 'Bar', 'Baz', true);
````

**好：**

````ts
函数 createMenu(选项: { 标题: 字符串, 正文: 字符串, 按钮文本: 字符串, 可取消: 布尔值 }) {
  // ...
}

创建菜单（{
  标题：'富'，
  正文：“酒吧”，
  按钮文本：'巴兹'，
  可取消：true
});
````

您可以通过使用[类型别名](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-aliases)进一步提高可读性：

````ts

类型 MenuOptions = { 标题：字符串，正文：字符串，按钮文本：字符串，可取消：布尔值 };

函数createMenu（选项：菜单选项）{
  // ...
}

创建菜单（{
  标题：'富'，
  正文：“酒吧”，
  按钮文本：'巴兹'，
  可取消：true
});
````

**[⬆ 回到顶部](#目录)**

### 函数应该做一件事

这是迄今为止软件工程中最重要的规则。当函数做不止一件事时，它们就更难编写、测试和推理。当您可以将一个函数隔离为一个操作时，就可以轻松重构它，并且您的代码读起来会更清晰。如果您除了本指南之外没有任何其他内容，您将领先于许多开发人员。

**不好：**

````ts
函数 emailActiveClients(客户端: Client[]) {
  client.forEach((客户端) => {
    const clientRecord = database.lookup(client);
    如果 (clientRecord.isActive()) {
      电子邮件（客户）；
    }
  });
}
````

**好：**

````ts
函数 emailActiveClients(客户端: Client[]) {
  client.filter(isActiveClient).forEach(电子邮件);
}

函数 isActiveClient(客户端：客户端) {
  const clientRecord = database.lookup(client);
  返回 clientRecord.isActive();
}
````

**[⬆ 回到顶部](#目录)**

### 函数名称应该说明它们的作用

**不好：**

````ts
函数 addToDate(日期：日期，月份：数字): 日期 {
  // ...
}

常量日期=新日期（）；

// 从函数名很难看出添加了什么
addToDate(日期, 1);
````

**好：**

````ts
函数 addMonthToDate(日期：日期，月份：数字): 日期 {
  // ...
}

常量日期=新日期（）；
addMonthToDate(日期, 1);
````

**[⬆ 回到顶部](#目录)**

### 函数应该只是一层抽象

当你有多个抽象级别时，你的函数通常会做太多事情。拆分功能可以实现可重用性和更容易的测试。

**不好：**

````ts
函数parseCode（代码：字符串）{
  const REGEXES = [ /* ... */ ];
  const 语句 = code.split(' ');
  const 标记 = [];

  REGEXES.forEach((正则表达式) => {
    statements.forEach((语句) => {
      // ...
    });
  });

  常量 ast = [];
  tokens.forEach((令牌) => {
    // 莱克斯...
  });

  ast.forEach((节点) => {
    // 解析...
  });
}
````

**好：**

````ts
const REGEXES = [ /* ... */ ];

函数parseCode（代码：字符串）{
  const 标记 = tokenize(代码);
  const 语法树 = 解析（标记）；

  syntaxTree.forEach((节点) => {
    // 解析...
  });
}

函数 tokenize(代码: 字符串): Token[] {
  const 语句 = code.split(' ');
  const 标记： Token[] = []；

  REGEXES.forEach((正则表达式) => {
    statements.forEach((语句) => {
      tokens.push( /* ... */ );
    });
  });

  返回代币；
}

函数解析（令牌：令牌[]）：语法树{
  const syntaxTree: SyntaxTree[] = [];
  tokens.forEach((令牌) => {
    语法树.push( /* ... */ );
  });

  返回语法树；
}
````

**[⬆ 回到顶部](#目录)**

### 删除重复代码

尽最大努力避免重复代码。
重复的代码是不好的，因为这意味着如果您需要更改某些逻辑，则需要在多个地方进行更改。  

想象一下，如果您经营一家餐厅并跟踪您的库存：所有西红柿、洋葱、大蒜、香料等。
如果您有多个列表，那么当您提供含有西红柿的菜肴时，所有列表都必须更新。
如果您只有一份列表，则只有一处可以更新！
通常，您会出现重复的代码，因为您有两个或多个略有不同的事物，它们有很多共同点，但它们的差异迫使您拥有两个或多个独立的函数来执行许多相同的操作。删除重复代码意味着创建一个抽象，可以仅使用一个函数/模块/类来处理这组不同的事物。  

获得正确的抽象至关重要，这就是为什么您应该遵循 [SOLID](#solid) 原则。糟糕的抽象可能比重复的代码更糟糕，所以要小心！话虽如此，如果你能做出好的抽象，那就去做吧！不要重复自己，否则，当你想改变一件事时，你会发现自己更新了多个地方。

**不好：**

````ts
函数 showDeveloperList(开发人员: Developer[]) {
  开发者.forEach((开发者) => {
    const ExpectedSalary = Developer.calculateExpectedSalary();
    const 经验=developer.getExperience();
    const githubLink = Developer.getGithubLink();

    常量数据 = {
      期望薪资，
      经验,
      github链接
    };

    渲染（数据）；
  });
}

函数 showManagerList(经理: Manager[]) {
  经理.forEach((经理) => {
    const ExpectedSalary = manager.calculateExpectedSalary();
    const experience = manager.getExperience();
    const 投资组合 = manager.getMBAProjects();

    常量数据 = {
      期望薪资，
      经验,
      投资组合
    };

    渲染（数据）；
  });
}
````

**好：**

````ts
类开发人员{
  // ...
  获取额外详细信息（）{
    返回{
      github链接：this.github链接，
    }
  }
}

班级经理{
  // ...
  获取额外详细信息（）{
    返回{
      投资组合：这个.投资组合，
    }
  }
}

function showEmployeeList(员工: (开发人员 | 经理)[]) {
  员工.forEach((员工) => {
    const ExpectedSalary = employee.calculateExpectedSalary();
    const 经验=employee.getExperience();
    const extra = employee.getExtraDetails();

    常量数据 = {
      期望薪资，
      经验,
      额外的，
    };

    渲染（数据）；
  });
}
````

如果适合您的抽象，您还可以考虑添加联合类型或公共父类。
````ts
类开发人员{
  // ...
}

班级经理{
  // ...
}

类型员工 = 开发人员 |经理

函数 showEmployeeList(员工: 员工[]) {
  // ...
  });
}

````

您应该对代码重复持批评态度。有时，需要在重复的代码和引入不必要的抽象而增加的复杂性之间进行权衡。当来自两个不同模块的两个实现看起来相似但存在于不同的域时，重复可能是可以接受的，并且比提取公共代码更受欢迎。在这种情况下，提取的公共代码在两个模块之间引入了间接依赖关系。

**[⬆ 回到顶部](#目录)**

### 使用 Object.assign 或解构设置默认对象

**不好：**

````ts
类型 MenuConfig = { 标题？：字符串，正文？：字符串，按钮文本？：字符串，可取消？：布尔值 };

函数createMenu（配置：MenuConfig）{
  配置.标题=配置.标题|| '富';
  配置.body = 配置.body || '酒吧';
  config.buttonText = config.buttonText || '巴兹';
  config.cancellable = config.cancellable !== 未定义？ config.cancellable : true;

  // ...
}

createMenu({ body: '酒吧' });
````

**好：**

````ts
类型 MenuConfig = { 标题？：字符串，正文？：字符串，按钮文本？：字符串，可取消？：布尔值 };

函数createMenu（配置：MenuConfig）{
  const menuConfig = Object. 分配({
    标题：'富'，
    正文：“酒吧”，
    按钮文本：'巴兹'，
    可取消：true
  }，配置）；

  // ...
}

createMenu({ body: '酒吧' });
````

或者，您可以使用扩展运算符：

````ts
函数createMenu（配置：MenuConfig）{
  常量菜单配置 = {
    标题：'富'，
    正文：“酒吧”，
    按钮文本：'巴兹'，
    可取消：正确，
    ...配置，
  };

  // ...
}
````
扩展运算符和“Object.assign()”非常相似。
主要区别在于展开定义了新属性，而“Object.assign()”设置了它们。更详细的是，差异在[this](https://stackoverflow.com/questions/32925460/object-spread-vs-object-assign)线程中进行了解释。

或者，您可以使用具有默认值的解构：

````ts
类型 MenuConfig = { 标题？：字符串，正文？：字符串，按钮文本？：字符串，可取消？：布尔值 };

函数createMenu（{标题='Foo'，body ='Bar'，buttonText ='Baz'，cancellable = true}：MenuConfig）{
  // ...
}

createMenu({ body: '酒吧' });
````

为了避免通过显式传入“undefined”或“null”值来避免任何副作用和意外行为，您可以告诉 TypeScript 编译器不允许这样做。
请参阅 TypeScript 中的 [`--strictNullChecks`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html#--strictnullchecks) 选项。

**[⬆ 回到顶部](#目录)**

### 不要使用标志作为函数参数

标志告诉你的用户这个函数不止做一件事。
函数应该做一件事。如果函数遵循基于布尔值的不同代码路径，则拆分它们。

**不好：**

````ts
函数createFile（名称：字符串，临时值：布尔值）{
  如果（温度）{
    fs.create(`./temp/${name}`);
  } 否则{
    fs.create(名称);
  }
}
````

**好：**

````ts
函数createTempFile（名称：字符串）{
  createFile(`./temp/${name}`);
}

函数createFile（名称：字符串）{
  fs.create(名称);
}
````

**[⬆ 回到顶部](#目录)**

### 避免副作用（第 1 部分）

如果函数除了接受一个值并返回另一个值或其他值之外执行任何其他操作，则会产生副作用。
副作用可能是写入文件、修改某些全局变量，或者意外地将所有钱转给陌生人。  

现在，您有时确实需要在程序中产生副作用。与前面的示例一样，您可能需要写入文件。
你想要做的就是集中你正在做的事情。没有多个写入特定文件的函数和类。
有一项服务可以做到这一点。唯一的一个。  

要点是避免常见的陷阱，例如在没有任何结构的对象之间共享状态，使用可以由任何内容写入的可变数据类型，以及不集中发生副作用的位置。如果你能做到这一点，你会比绝大多数其他程序员更快乐。

**不好：**

````ts
// 以下函数引用的全局变量。
让 name = '罗伯特·C·马丁';

函数 toBase64() {
  名称 = btoa(名称);
}

toBase64();
// 如果我们有另一个函数使用这个名称，那么它现在将是一个 Base64 值

控制台.log(名称); // 预计会打印“Robert C. Martin”，但会打印“Um9iZXJ0IEMuIE1hcnRpbg==”
````

**好：**

````ts
const name = '罗伯特·C·马丁';

函数 toBase64(文本：字符串): 字符串 {
  返回 btoa(文本);
}

const 编码名称 = toBase64(名称);
控制台.log(名称);
````

**[⬆ 回到顶部](#目录)**

### 避免副作用（第 2 部分）

浏览器和 Node.js 仅处理 JavaScript，因此任何 TypeScript 代码都必须在运行或调试之前进行编译。  在 JavaScript 中，有些值是不可变的（immutable），有些值是可变的（mutable）。对象和数组是两种可变值，因此在将它们作为参数传递给函数时小心处理它们非常重要。 JavaScript 函数可以更改对象的属性或更改数组的内容，这很容易在其他地方引起错误。

假设有一个函数接受表示购物车的数组参数。如果该函数在购物车数组中进行了更改（例如，通过添加要购买的商品），则使用相同“cart”数组的任何其他函数都将受到此添加的影响。这可能很好，但也可能很糟糕。让我们想象一个糟糕的情况：
用户单击“购买”按钮，该按钮调用“购买”函数，该函数生成网络请求并将“购物车”数组发送到服务器。由于网络连接不良，“购买”功能必须不断重试请求。现在，如果用户在网络请求开始之前不小心点击了他们实际上并不想要的商品上的“添加到购物车”按钮，该怎么办？如果发生这种情况并且网络请求开始，则该购买函数将发送意外添加的商品，因为“cart”数组已修改。

一个很好的解决方案是“addItemToCart”函数始终克隆“cart”，编辑它，然后返回克隆。这将确保仍在使用旧购物车的功能不会受到更改的影响。

对于这种方法有两个注意事项：

1. 在某些情况下，您可能确实想要修改输入对象，但是当您采用这种编程实践时，您会发现这些情况非常罕见。大多数事情都可以重构而没有副作用！ （参见[纯函数](https://en.wikipedia.org/wiki/Pure_function)）

2. 克隆大对象在性能方面可能会非常昂贵。幸运的是，这在实践中并不是一个大问题，因为有[很棒的库](https://github.com/immutable-js/immutable-js)可以让这种编程方法变得快速，并且不像手动克隆对象和数组那样占用内存。

**不好：**

````ts
函数 addItemToCart(购物车: CartItem[], item: Item): void {
  cart.push({ item, date: Date.now() });
};
````

**好：**

````ts
函数 addItemToCart(购物车: CartItem[], item: Item): CartItem[] {
  return [...购物车, { 项目, 日期: Date.now() }];
};
````

**[⬆ 回到顶部](#目录)**

### 不要写入全局函数

在 JavaScript 中污染全局变量是一种不好的做法，因为你可能会与另一个库发生冲突，并且 API 的用户在生产中遇到异常之前不会意识到这一点。让我们考虑一个例子：如果你想扩展 JavaScript 的原生 Array 方法以拥有一个可以显示两个数组之间差异的“diff”方法，该怎么办？您可以将新函数写入“Array.prototype”，但它可能会与尝试执行相同操作的另一个库发生冲突。如果另一个库只是使用“diff”来查找数组的第一个和最后一个元素之间的差异怎么办？这就是为什么只使用类并简单地扩展“Array”全局会更好的原因。

**不好：**

````ts
声明全局{
  接口数组<T> {
    diff(其他: T[]): Array<T>;
  }
}

if (!Array.prototype.diff) {
  Array.prototype.diff = function <T>(other: T[]): T[] {
    const hash = new Set(其他);
    return this.filter(elem => !hash.has(elem));
  };
}
````

**好：**

````ts
类 MyArray<T> 扩展 Array<T> {
  差异（其他：T []）：T [] {
    const hash = new Set(其他);
    return this.filter(elem => !hash.has(elem));
  };
}
````

**[⬆ 回到顶部](#目录)**

### 相比命令式编程更喜欢函数式编程

尽可能喜欢这种编程风格。

**不好：**

````ts
常量贡献 = [
  {
    姓名：“鲍比叔叔”，
    代码行数：500
  }, {
    名称：“苏西 Q”，
    代码行数：1500
  }, {
    姓名：“吉米·高斯林”，
    代码行数：150
  }, {
    名称：“格雷西·霍珀”，
    代码行数：1000
  }
];

让总输出= 0；

for (让 i = 0; i < 贡献.length; i++) {
  总输出+=贡献[i].linesOfCode；
}
````

**好：**

````ts
常量贡献 = [
  {
    姓名：“鲍比叔叔”，
    代码行数：500
  }, {
    名称：“苏西 Q”，
    代码行数：1500
  }, {
    姓名：“吉米·高斯林”，
    代码行数：150
  }, {
    名称：“格雷西·霍珀”，
    代码行数：1000
  }
];

const 总输出 = 贡献
  .reduce((totalLines, 输出) => 总行数 + output.linesOfCode, 0);
````

**[⬆ 回到顶部](#目录)**

### 封装条件语句

**不好：**

````ts
if (subscription.isTrial || account.balance > 0) {
  // ...
}
````

**好：**

````ts
函数 canActivateService(订阅：订阅，帐户：帐户) {
  返回订阅.isTrial ||账户余额 > 0;
}

if (canActivateService(订阅, 帐户)) {
  // ...
}
````

**[⬆ 回到顶部](#目录)**

### 避免否定条件

**不好：**

````ts
函数 isEmailNotUsed(电子邮件: 字符串): 布尔值 {
  // ...
}

如果（isEmailNotUsed（电子邮件））{
  // ...
}
````

**好：**

````ts
函数 isEmailUsed(电子邮件: 字符串): 布尔值 {
  // ...
}

if (!isEmailUsed(电子邮件)) {
  // ...
}
````

**[⬆ 回到顶部](#目录)**

### 避免条件语句

这似乎是一项不可能完成的任务。第一次听到这个时，大多数人都会说：“如果没有‘if’语句，我该怎么做呢？”答案是，在许多情况下您可以使用多态性来实现相同的任务。第二个问题通常是：“那很好，但是我为什么要这么做呢？”答案是我们之前学到的干净代码概念：函数应该只做一件事。当您的类和函数包含“if”语句时，您就是在告诉用户您的函数执行的不仅仅是一件事。记住，只做一件事。

**不好：**

````ts
类飞机{
  私有类型：字符串；
  // ...

  获取巡航高度（）{
    开关 (this.type) {
      案例“777”：
        返回 this.getMaxAltitude() - this.getPassengerCount();
      案例“空军一号”：
        返回 this.getMaxAltitude();
      案例“塞斯纳”：
        返回 this.getMaxAltitude() - this.getFuelExpenditure();
      默认：
        throw new Error('未知飞机类型。');
    }
  }

  私有 getMaxAltitude(): 数字 {
    // ...
  }
}
````

**好：**

````ts
抽象类飞机{
  受保护的 getMaxAltitude(): 数字 {
    // 与子类共享逻辑...
  }

  // ...
}

波音777 类扩展飞机 {
  // ...
  获取巡航高度（）{
    返回 this.getMaxAltitude() - this.getPassengerCount();
  }
}

AirForceOne 类扩展了飞机 {
  // ...
  获取巡航高度（）{
    返回 this.getMaxAltitude();
  }
}

塞斯纳级扩展了飞机 {
  // ...
  获取巡航高度（）{
    返回 this.getMaxAltitude() - this.getFuelExpenditure();
  }
}
````

**[⬆ 回到顶部](#目录)**

### 避免类型检查

TypeScript 是 JavaScript 的严格语法超集，并向该语言添加了可选的静态类型检查。
总是更喜欢指定变量、参数和返回值的类型，以充分利用 TypeScript 功能的强大功能。
它使重构更加容易。

**不好：**

````ts
函数travelToTexas（车辆：自行车|汽车）{
  if (自行车的车辆实例) {
    车辆.pedal(currentLocation, new Location('德克萨斯'));
  } else if (汽车实例) {
    车辆.drive(currentLocation, new Location('德克萨斯'));
  }
}
````

**好：**

````ts
类型 车辆 = 自行车 |车;

函数travelToTexas（车辆：车辆）{
  车辆.move(currentLocation, new Location('德克萨斯'));
}
````

**[⬆ 回到顶部](#目录)**

### 不要过度优化

现代浏览器在运行时在底层进行了大量优化。很多时候，如果你正在优化，那么你只是在浪费时间。有很好的[资源](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers)来查看哪里缺乏优化。同时瞄准这些问题，直到它们得到修复（如果可以的话）。

**不好：**

````ts
// 在旧浏览器上，每次使用未缓存的 `list.length` 迭代的成本都会很高
// 由于 `list.length` 重新计算。在现代浏览器中，这是优化的。
for (让 i = 0, len = list.length; i < len; i++) {
  // ...
}
````

**好：**

````ts
for (让 i = 0; i < 列表长度; i++) {
  // ...
}
````

**[⬆ 回到顶部](#目录)**

### 删除死代码

死代码和重复代码一样糟糕。没有理由将其保留在您的代码库中。
如果它没有被调用，就摆脱它！如果您仍然需要它，它仍然会保存在您的版本历史记录中。

**不好：**

````ts
函数 oldRequestModule(url: 字符串) {
  // ...
}

函数 requestModule(url: 字符串) {
  // ...
}

const req = 请求模块；
inventoryTracker('苹果', req, 'www.inventory-awesome.io');
````

**好：**

````ts
函数 requestModule(url: 字符串) {
  // ...
}

const req = 请求模块；
inventoryTracker('苹果', req, 'www.inventory-awesome.io');
````

**[⬆ 回到顶部](#目录)**

### 使用迭代器和生成器

处理像流一样使用的数据集合时，请使用生成器和迭代器。  
有一些很好的理由：

- 将被调用者与生成器实现解耦，从某种意义上说，被调用者决定有多少个
要访问的项目
- 惰性执行，项目按需流式传输
- 内置支持使用“for-of”语法迭代项目
- 可迭代允许实现优化的迭代器模式

**不好：**

````ts
函数斐波那契（n：数字）：数字[] {
  如果（n === 1）返回[0]；
  if (n === 2) 返回 [0, 1];

  const 项：number[] = [0, 1]；
  while (items.length < n) {
    items.push(items[items.length - 2] + items[items.length - 1]);
  }

  退回物品；
}

函数打印（n：数字）{
  fibonacci(n).forEach(fib => console.log(fib));
}

// 打印前 10 个斐波那契数。
打印（10）；
````

**好：**

````ts
// 生成无限的斐波那契数列。
// 生成器不保留所有数字的数组。
函数* fibonacci(): IterableIterator<number> {
  让 [a, b] = [0, 1];

  而（真）{
    产量a；
    [a，b] = [b，a + b]；
  }
}

函数打印（n：数字）{
  让我= 0;
  for (const fib of fibonacci()) {
    if (i++ === n) 中断；  
    控制台.log(fib);
  }  
}

// 打印前 10 个斐波那契数。
打印（10）；
````

有些库允许以与本机数组类似的方式使用可迭代对象，方法是
链接方法，如“map”、“slice”、“forEach”等。请参阅 [itiriri](https://www.npmjs.com/package/itiriri) 了解
使用可迭代对象进行高级操作的示例（或用于操作异步可迭代对象的 [itiriri-async](https://www.npmjs.com/package/itiriri-async)）。

````ts
从 'itiriri' 导入 itiriri；

函数* fibonacci(): IterableIterator<number> {
  让 [a, b] = [0, 1];
 
  而（真）{
    产量a；
    [a，b] = [b，a + b]；
  }
}

itiriri（斐波那契（））
  .采取(10)
  .forEach(fib => console.log(fib));
````

**[⬆ 回到顶部](#目录)**

## 对象和数据结构

### 使用 getter 和 setter

TypeScript 支持 getter/setter 语法。
使用 getter 和 setter 来访问封装行为的对象中的数据可能比简单地查找对象的属性更好。
“为什么？”你可能会问。好吧，这里列出了一些原因：

- 当您想要执行除获取对象属性之外的更多操作时，您不必查找并更改代码库中的每个访问器。
- 使在执行“set”时添加验证变得简单。
- 封装内部表示。
- 在获取和设置时轻松添加日志记录和错误处理。
- 您可以延迟加载对象的属性，比方说从服务器获取它。

**不好：**

````ts
输入银行账户 = {
  余额：数量；
  // ...
}

常量值= 100；
常量账户：BankAccount = {
  余额：0，
  // ...
};

如果（值 < 0）{
  throw new Error('无法设置负余额。');
}

账户余额=价值；
````

**好：**

````ts
银行账户类 {
  私人账户余额: number = 0;

  获取余额（）：数字{
    返回这个.accountBalance;
  }

  设置余额（值：数字）{
    如果（值 < 0）{
      throw new Error('无法设置负余额。');
    }

    this.accountBalance = 值；
  }

  // ...
}

// 现在 `BankAccount` 封装了验证逻辑。
// 如果有一天规范发生变化，我们需要额外的验证规则，
// 我们只需更改 `setter` 实现，
// 保持所有依赖代码不变。
const account = new BankAccount();
账户余额 = 100;
````

**[⬆ 回到顶部](#目录)**

### 使对象拥有私有/受保护的成员

TypeScript 支持类成员上的“public”*（默认）*、“protected”和“private”访问器。  

**不好：**

````ts
类圆{
  半径：数字；
  
  构造函数（半径：数字）{
    this.radius = 半径；
  }

  周长（）{
    return 2 * Math.PI * this.radius;
  }

  表面（）{
    返回Math.PI * this.radius * this.radius;
  }
}
````

**好：**

````ts
类圆{
  构造函数（私有只读半径：数字）{
  }

  周长（）{
    return 2 * Math.PI * this.radius;
  }

  表面（）{
    返回Math.PI * this.radius * this.radius;
  }
}
````

**[⬆ 回到顶部](#目录)**

### 更喜欢不变性

TypeScript 的类型系统允许您将接口/类上的各个属性标记为*只读*。这允许您以功能性的方式工作（意外的突变是不好的）。  
对于更高级的场景，有一个内置类型“Readonly”，它采用类型“T”并使用映射类型将其所有属性标记为只读（请参阅[映射类型](https://www.typescriptlang.org/docs/handbook/advanced-types.html#mapped-types)）。

**不好：**

````ts
接口配置{
  主机：字符串；
  端口：字符串；
  数据库：字符串；
}
````

**好：**

````ts
接口配置{
  只读主机：字符串；
  只读端口：字符串；
  只读数据库：字符串；
}
````

对于数组，您可以使用“ReadonlyArray<T>”创建只读数组。
它不允许进行诸如“push()”和“fill()”之类的更改，但可以使用诸如“concat()”和“slice()”之类的不会更改数组值的功能。

**不好：**

````ts
常量数组：number[] = [ 1, 3, 5 ];
数组=[]； // 错误
数组.push(100); // 数组将被更新
````

**好：**

````ts
const 数组：ReadonlyArray<number> = [ 1, 3, 5 ];
数组=[]； // 错误
数组.push(100); // 错误
````

在 [TypeScript 3.4 中声明只读参数要容易一些](https://github.com/microsoft/TypeScript/wiki/What's-new-in-TypeScript#improvements-for-readonlyarray-and-readonly-tuples)。

````ts
函数hoge（参数：只读字符串[]）{
  args.push(1); // 错误
}
````

对于文字值，首选 [const 断言](https://github.com/microsoft/TypeScript/wiki/What's-new-in-TypeScript#const-assertions)。

**不好：**

````ts
常量配置= {
  你好：“世界”
};
config.hello = '世界'; // 值改变了

常量数组 = [ 1, 3, 5 ];
数组[0] = 10； // 值改变了

// 返回可写对象
函数readonlyData（值：数字）{
  返回{值}；
}

常量结果 = readonlyData(100);
结果.值 = 200; // 值改变了
````

**好：**

````ts
// 只读对象
常量配置= {
  你好：“世界”
作为常量；
config.hello = '世界'; // 错误

// 只读数组
const 数组 = [ 1, 3, 5 ] as const；
数组[0] = 10； // 错误

// 可以返回只读对象
函数readonlyData（值：数字）{
  将 { value } 作为 const 返回；
}

常量结果 = readonlyData(100);
结果.值 = 200; // 错误
````

**[⬆ 回到顶部](#目录)**

### 类型与接口

当您可能需要并集或交集时，请使用类型。当您需要“扩展”或“实现”时，请使用接口。没有严格的规则，但是，使用适合您的规则。  
有关更详细的解释，请参阅有关 TypeScript 中“type”和“interface”之间差异的[答案](https://stackoverflow.com/questions/37233735/typescript-interfaces-vs-types/54101543#54101543)。

**不好：**

````ts
接口电子邮件配置{
  // ...
}

接口 DbConfig {
  // ...
}

接口配置{
  // ...
}

//...

类型形状 = {
  // ...
}
````

**好：**

````ts

输入电子邮件配置 = {
  // ...
}

类型 DbConfig = {
  // ...
}

类型配置 = EmailConfig |数据库配置；

// ...

界面形状{
  // ...
}

类 Circle 实现 Shape {
  // ...
}

Square 类实现 Shape {
  // ...
}
````

**[⬆ 回到顶部](#目录)**

## 课程

### 班级规模应该小

班级的规模是根据其职责来衡量的。遵循“单一职责原则”，班级应该很小。

**不好：**

````ts
类仪表板{
  getLanguage(): string { /* ... */ }
  setLanguage(语言: 字符串): void { /* ... */ }
  showProgress(): void { /* ... */ }
  hideProgress(): void { /* ... */ }
  isDirty(): 布尔值 { /* ... */ }
  禁用(): void { /* ... */ }
  启用（）：无效{ / * ... * / }
  addSubscription(订阅: 订阅): void { /* ... */ }
  删除订阅（订阅：订阅）：void { /* ... */ }
  addUser(用户：用户): void { /* ... */ }
  删除用户（用户：用户）：void { /* ... */ }
  goToHomePage(): void { /* ... */ }
  updateProfile(详细信息：UserDetails): void { /* ... */ }
  getVersion(): string { /* ... */ }
  // ...
}
````

**好：**

````ts
类仪表板{
  禁用(): void { /* ... */ }
  启用（）：无效{ / * ... * / }
  getVersion(): string { /* ... */ }
}

// 通过将剩余的方法移至其他类来分割职责
// ...
````

**[⬆ 回到顶部](#目录)**

### 高内聚低耦合

内聚力定义了班级成员彼此相关的程度。理想情况下，每个方法都应该使用类中的所有字段。
然后我们说这个班级是*最大的凝聚力*。然而，在实践中，这并不总是可能的，甚至也不可取。然而，您应该希望凝聚力较高。  

耦合是指两个类彼此之间的相关或依赖程度。如果其中一个类的更改不影响另一个类，则称这些类是低耦合的。  
  
好的软件设计具有**高内聚**和**低耦合**。

**不好：**

````ts
类用户管理器{
  // 不好：每个私有变量都被一组或另一组方法使用。
  // 它清楚地表明该类承担着多个责任。
  // 如果我只需要创建服务来获取用户的交易，
  // 我仍然被迫传递 `emailSender` 的实例。
  构造函数（
    私有只读数据库：数据库，
    私有只读 emailSender: EmailSender) {
  }

  async getUser(id: number): Promise<User> {
    返回等待 db.users.findOne({ id });
  }

  async getTransactions(userId: number): Promise<Transaction[]> {
    返回等待db.transactions.find({ userId });
  }

  异步 sendGreeting(): Promise<void> {
    等待 emailSender.send('欢迎！');
  }

  异步 sendNotification(text: string): Promise<void> {
    等待 emailSender.send(text);
  }

  异步 sendNewsletter(): Promise<void> {
    // ...
  }
}
````

**好：**

````ts
类用户服务{
  构造函数（私有只读数据库：数据库）{
  }

  async getUser(id: number): Promise<User> {
    返回等待 this.db.users.findOne({ id });
  }

  async getTransactions(userId: number): Promise<Transaction[]> {
    返回等待 this.db.transactions.find({ userId });
  }
}

类 UserNotifier {
  构造函数（私有只读 emailSender：EmailSender）{
  }

  异步 sendGreeting(): Promise<void> {
    wait this.emailSender.send('欢迎！');
  }

  异步 sendNotification(text: string): Promise<void> {
    等待 this.emailSender.send(text);
  }

  异步 sendNewsletter(): Promise<void> {
    // ...
  }
}
````

**[⬆ 回到顶部](#目录)**

### 优先选择组合而不是继承

正如四人帮在[设计模式](https://en.wikipedia.org/wiki/Design_Patterns)中所说的那样，您应该尽可能*选择组合而不是继承*。使用继承有很多充分的理由，使用组合也有很多充分的理由。该格言的要点是，如果您的思想本能地倾向于继承，请尝试思考组合是否可以更好地模拟您的问题。在某些情况下可以。  
  
那么您可能想知道，“我什么时候应该使用继承？”这取决于您手头的问题，但这是一个不错的列表，说明继承何时比组合更有意义：

1. 您的继承代表“is-a”关系，而不是“has-a”关系（人类->动物与用户->用户详细信息）。

2.您可以重用基类中的代码（人类可以像所有动物一样移动）。

3. 您希望通过更改基类来对派生类进行全局更改。 （改变所有动物移动时的热量消耗）。

**不好：**

````ts
员工类{
  构造函数（
    私有只读名称：字符串，
    私人只读电子邮件：字符串）{
  }

  // ...
}

// 不好，因为员工“拥有”税务数据。 EmployeeTaxData 不是 Employee 的类型
类 EmployeeTaxData 扩展 Employee {
  构造函数（
    名称：字符串，
    电子邮件：字符串，
    私有只读 ssn：字符串，
    私人只读工资：数量）{
    超级（姓名，电子邮件）；
  }

  // ...
}
````

**好：**

````ts
员工类{
  私人税务数据：EmployeeTaxData；

  构造函数（
    私有只读名称：字符串，
    私人只读电子邮件：字符串）{
  }

  setTaxData(ssn: 字符串, 工资: 数字): 员工 {
    this.taxData = new EmployeeTaxData(ssn, 工资);
    返回这个；
  }

  // ...
}

类 EmployeeTaxData {
  构造函数（
    公共只读 ssn：字符串，
    公共只读工资：数字）{
  }

  // ...
}
````

**[⬆ 回到顶部](#目录)**

### 使用方法链

这种模式非常有用，并且在许多库中常用。它使您的代码更具表现力，而且不那么冗长。因此，请使用方法链并看看您的代码有多干净。

**不好：**

````ts
类查询生成器{
  私人收藏：字符串；
  私有页码: number = 1;
  私人项目每页：数量= 100；
  私有 orderByFields: string[] = [];

  来自（集合：字符串）：void {
    this.collection = 集合；
  }

  页（数字：数字，itemsPerPage：数字= 100）：无效{
    this.pageNumber = 数字;
    this.itemsPerPage = itemsPerPage;
  }

  orderBy(...字段: string[]): void {
    this.orderByFields = 字段；
  }

  构建（）：查询{
    // ...
  }
}

// ...

const queryBuilder = new QueryBuilder();
queryBuilder.from('用户');
queryBuilder.page(1, 100);
queryBuilder.orderBy('firstName', 'lastName');

const 查询 = queryBuilder.build();
````

**好：**

````ts
类查询生成器{
  私人收藏：字符串；
  私有页码: number = 1;
  私人项目每页：数量= 100；
  私有 orderByFields: string[] = [];

  来自（集合：字符串）：这个{
    this.collection = 集合；
    返回这个；
  }

  页（数字：数字，itemsPerPage：数字= 100）：这个{
    this.pageNumber = 数字;
    this.itemsPerPage = itemsPerPage;
    返回这个；
  }

  orderBy(...字段: string[]): 这个 {
    this.orderByFields = 字段；
    返回这个；
  }

  构建（）：查询{
    // ...
  }
}

// ...

常量查询 = 新的 QueryBuilder()
  .from('用户')
  .page(1, 100)
  .orderBy('名字', '姓氏')
  .build();
````

**[⬆ 回到顶部](#目录)**

## 固体

### 单一职责原则 (SRP)

正如《Clean Code》中所述，“一个类的更改永远不应该有多个原因”。人们很容易塞满一堂具有多种功能的课程，就像您在航班上只能携带一个手提箱一样。这样做的问题是，你的类在概念上不会有凝聚力，这会给它带来很多改变的理由。最大限度地减少更换班级所需的时间很重要。这很重要，因为如果一个类中有太多功能，而您修改了其中的一部分，则可能很难理解这将如何影响代码库中的其他依赖模块。

**不好：**

````ts
类用户设置{
  构造函数（私有只读用户：用户）{
  }

  更改设置（设置：用户设置）{
    如果（this.verifyCredentials（））{
      // ...
    }
  }

  验证凭证（）{
    // ...
  }
}
````

**好：**

````ts
类用户验证{
  构造函数（私有只读用户：用户）{
  }

  验证凭据（）{
    // ...
  }
}


类用户设置{
  私有只读身份验证：UserAuth；

  构造函数（私有只读用户：用户）{
    this.auth = new UserAuth(用户);
  }

  更改设置（设置：用户设置）{
    如果（this.auth.verifyCredentials（））{
      // ...
    }
  }
}
````

**[⬆ 回到顶部](#目录)**

### 开闭原则 (OCP)

正如 Bertrand Meyer 所说，“软件实体（类、模块、函数等）应该对扩展开放，但对修改关闭。”但这意味着什么？该原则基本上指出，您应该允许用户在不更改现有代码的情况下添加新功能。

**不好：**

````ts
类 AjaxAdapter 扩展适配器 {
  构造函数（）{
    超级（）；
  }

  // ...
}

类 NodeAdapter 扩展适配器 {
  构造函数（）{
    超级（）；
  }

  // ...
}

类 HttpRequester {
  构造函数（私有只读适配器：适配器）{
  }

  异步获取 <T>(url: string): Promise<T> {
    if (this.adapter实例的AjaxAdapter) {
      const 响应 = 等待 makeAjaxCall<T>(url);
      // 转换响应并返回
    } else if (this.adapter instanceof NodeAdapter) {
      const 响应 = 等待 makeHttpCall<T>(url);
      // 转换响应并返回
    }
  }
}

函数 makeAjaxCall<T>(url: string): Promise<T> {
  // 请求并返回承诺
}

函数 makeHttpCall<T>(url: string): Promise<T> {
  // 请求并返回承诺
}
````

**好：**

````ts
抽象类适配器{
  抽象异步请求<T>(url: string): Promise<T>;

  // 共享给子类的代码...
}

类 AjaxAdapter 扩展适配器 {
  构造函数（）{
    超级（）；
  }

  异步请求<T>(url: string): Promise<T>{
    // 请求并返回承诺
  }

  // ...
}

类 NodeAdapter 扩展适配器 {
  构造函数（）{
    超级（）；
  }

  异步请求<T>(url: string): Promise<T>{
    // 请求并返回承诺
  }

  // ...
}

类 HttpRequester {
  构造函数（私有只读适配器：适配器）{
  }

  异步获取 <T>(url: string): Promise<T> {
    const 响应 = 等待 this.adapter.request<T>(url);
    // 转换响应并返回
  }
}
````

**[⬆ 回到顶部](#目录)**

### 里氏替换原理 (LSP)

对于一个非常简单的概念来说，这是一个可怕的术语。它的正式定义为“如果 S 是 T 的子类型，则类型 T 的对象可以替换为类型 S 的对象（即类型 S 的对象可以替换类型 T 的对象），而不改变该程序的任何所需属性（正确性、执行的任务等）。”这是一个更可怕的定义。  
  
对此最好的解释是，如果您有一个父类和一个子类，那么父类和子类可以互换使用，而不会得到错误的结果。这可能仍然令人困惑，所以让我们看一下经典的正方形-矩形示例。从数学上讲，正方形是矩形，但如果您通过继承使用“is-a”关系对其进行建模，您很快就会遇到麻烦。

**不好：**

````ts
矩形类 {
  构造函数（
    保护宽度：数量= 0，
    保护高度：数量 = 0) {

  }

  setColor（颜色：字符串）：这个{
    // ...
  }

  渲染（面积：数量）{
    // ...
  }

  setWidth（宽度：数字）：这个{
    this.width = 宽度；
    返回这个；
  }

  setHeight(高度: 数字): 这个 {
    this.height = 高度；
    返回这个；
  }

  getArea(): 数字 {
    返回 this.width * this.height;
  }
}

正方形类扩展了矩形{
  setWidth（宽度：数字）：这个{
    this.width = 宽度；
    this.高度=宽度；
    返回这个；
  }

  setHeight(高度: 数字): 这个 {
    this.宽度=高度；
    this.height = 高度；
    返回这个；
  }
}

函数 renderLargeRectangles(矩形: 矩形[]) {
  矩形.forEach((矩形) => {
    常量面积 = 矩形
      .setWidth(4)
      .setHeight(5)
      .getArea(); // 不好：对于 Square 返回 25。应该是20。
    矩形.渲染（区域）；
  });
}

const 矩形 = [new Rectangle(), new Rectangle(), new Square()];
渲染大矩形（矩形）；
````

**好：**

````ts
抽象类形状{
  setColor（颜色：字符串）：这个{
    // ...
  }

  渲染（面积：数量）{
    // ...
  }

  抽象 getArea(): 数字;
}

类矩形扩展形状{
  构造函数（
    私有只读宽度= 0，
    私有只读高度 = 0) {
    超级（）；
  }

  getArea(): 数字 {
    返回 this.width * this.height;
  }
}

类 Square 扩展 Shape {
  构造函数（私有只读长度：数字）{
    超级（）；
  }

  getArea(): 数字 {
    返回 this.length * this.length;
  }
}

函数 renderLargeShapes(形状: Shape[]) {
  形状.forEach((形状) => {
    const 区域 = shape.getArea();
    形状.渲染（区域）；
  });
}

const 形状 = [新矩形(4, 5), 新矩形(4, 5), 新正方形(5)];
渲染大形状（形状）；
````

**[⬆ 回到顶部](#目录)**

### 接口隔离原则（ISP）

ISP 声明“不应强迫客户端依赖他们不使用的接口”。该原则与单一职责原则密切相关。
它的真正含义是，您应该始终以一种方式设计抽象，使使用公开方法的客户端不会获得整个蛋糕。这还包括让客户承担实施他们实际上不需要的方法的负担。

**不好：**

````ts
接口智能打印机{
  打印（）；
  传真（）;
  扫描（）;
}

类 AllInOnePrinter 实现 SmartPrinter {
  打印（）{
    // ...
  }  
  
  传真() {
    // ...
  }

  扫描（）{
    // ...
  }
}

类 EconomicPrinter 实现 SmartPrinter {
  打印（）{
    // ...
  }  
  
  传真() {
    throw new Error('不支持传真。');
  }

  扫描（）{
    throw new Error('不支持扫描。');
  }
}
````

**好：**

````ts
接口打印机{
  打印（）；
}

接口传真{
  传真();
}

接口扫描仪{
  扫描（）；
}

类 AllInOnePrinter 实现打印机、传真、扫描仪 {
  打印（）{
    // ...
  }  
  
  传真() {
    // ...
  }

  扫描（）{
    // ...
  }
}

类 EconomicPrinter 实现打印机 {
  打印（）{
    // ...
  }
}
````

**[⬆ 回到顶部](#目录)**

### 依赖倒置原则（DIP）

该原则规定了两个基本事项：

1. 高层模块不应该依赖于低层模块。两者都应该依赖于抽象。

2. 抽象不应该依赖于细节。细节应该取决于抽象。

一开始这可能很难理解，但如果您使用过 Angular，您就会看到以依赖注入 (DI) 形式实现这一原则。虽然它们不是相同的概念，但 DIP 使高级模块无法了解其低级模块的详细信息并对其进行设置。它可以通过 DI 来实现这一点。这样做的一个巨大好处是减少了模块之间的耦合。耦合是一种非常糟糕的开发模式，因为它使代码难以重构。  
  
DIP 通常通过使用控制反转 (IoC) 容器来实现。 [InversifyJs](https://www.npmjs.com/package/inversify) 是 TypeScript 的强大 IoC 容器的一个示例

**不好：**

````ts
从 'fs' 导入 { readFile as readFileCb };
从 'util' 导入 { promisify }；

const readFile = promisify(readFileCb);

类型报告数据 = {
  // ..
}

类 XmlFormatter {
  解析<T>（内容：字符串）：T {
    // 将 XML 字符串转换为对象 T
  }
}

类ReportReader {

  // 不好：我们创建了对特定请求实现的依赖。
  // 我们应该让 ReportReader 依赖于解析方法：`parse`
  私有只读格式化程序 = new XmlFormatter();

  异步读取（路径：字符串）：Promise <ReportData> {
    const text = 等待 readFile(path, 'UTF8');
    返回 this.formatter.parse<ReportData>(text);
  }
}

// ...
const reader = new ReportReader();
const report = wait reader.read('report.xml');
````

**好：**

````ts
从 'fs' 导入 { readFile as readFileCb };
从 'util' 导入 { promisify }；

const readFile = promisify(readFileCb);

类型报告数据 = {
  // ..
}

接口格式化程序{
  解析<T>（内容：字符串）：T；
}

类 XmlFormatter 实现 Formatter {
  解析<T>（内容：字符串）：T {
    // 将 XML 字符串转换为对象 T
  }
}


类 JsonFormatter 实现 Formatter {
  解析<T>（内容：字符串）：T {
    // 将 JSON 字符串转换为对象 T
  }
}

类ReportReader {
  构造函数（私有只读格式化程序：格式化程序）{
  }

  异步读取（路径：字符串）：Promise<ReportData> {
    const text = 等待 readFile(path, 'UTF8');
    返回 this.formatter.parse<ReportData>(text);
  }
}

// ...
const reader = new ReportReader(new XmlFormatter());
const report = wait reader.read('report.xml');

// 或者如果我们必须读取 json 报告
const reader = new ReportReader(new JsonFormatter());
const report = wait reader.read('report.json');
````

**[⬆ 回到顶部](#目录)**

## 测试

测试比运输更重要。如果您没有进行测试或测试数量不足，那么每次交付代码时您都无法确定自己没有破坏任何东西。
由您的团队决定什么构成足够的金额，但覆盖率达到 100%（所有报表和分支机构）
这就是您获得高度信心和开发人员安心的方式。这意味着除了拥有一个出色的测试框架之外，您还需要使用一个好的[覆盖工具](https://github.com/gotwarlost/istanbul)。
没有理由不编写测试。有[很多优秀的 JS 测试框架](http://jstherightway.org/#testing-tools) 都支持 TypeScript，因此请找到您的团队更喜欢的一个。当您找到适合您团队的产品时，请始终为您引入的每个新功能/模块编写测试。如果您首选的方法是测试驱动开发 (TDD)，那很好，但要点是在启动任何功能或重构现有功能之前确保达到覆盖率目标。  

### TDD 三大定律

1. 不允许编写任何生产代码，除非是为了通过失败的单元测试。

2. 不允许您编写超过足以失败的单元测试，并且；编译失败就是失败。

3. 您编写的生产代码不得超过足以通过一个失败的单元测试的代码。

**[⬆ 回到顶部](#目录)**

### 第一。规则

清洁测试应遵循以下规则：

- **快速** 测试应该很快，因为我们希望经常运行它们。

- **独立**测试不应相互依赖。无论是独立运行还是以任何顺序一起运行，它们都应该提供相同的输出。

- **可重复**测试应该在任何环境中都是可重复的，并且不应该有任何失败的借口。

- **自我验证**测试应回答“通过”或“失败”。您不需要比较日志文件来回答测试是否通过。

- **及时**单元测试应在生产代码之前编写。如果您在生产代码之后编写测试，您可能会发现编写测试太难了。

**[⬆ 回到顶部](#目录)**

### 每个测试只有一个概念

测试还应遵循*单一责任原则*。每个单元测试仅进行一个断言。

**不好：**

````ts
从“柴”导入{断言}；

描述('AwesomeDate', () => {
  it('处理日期边界', () => {
    让日期：AwesomeDate；

    日期 = new AwesomeDate('1/1/2015');
    assert.equal('1/31/2015', date.addDays(30));

    日期 = new AwesomeDate('2/1/2016');
    assert.equal('2/29/2016', date.addDays(28));

    日期 = new AwesomeDate('2/1/2015');
    assert.equal('3/1/2015', date.addDays(28));
  });
});
````

**好：**

````ts
从“柴”导入{断言}；

描述('AwesomeDate', () => {
  it('处理 30 天的月份', () => {
    const date = new AwesomeDate('1/1/2015');
    assert.equal('1/31/2015', date.addDays(30));
  });

  it('处理闰年', () => {
    const date = new AwesomeDate('2/1/2016');
    assert.equal('2/29/2016', date.addDays(28));
  });

  it('处理非闰年', () => {
    const date = new AwesomeDate('2/1/2015');
    assert.equal('3/1/2015', date.addDays(28));
  });
});
````

**[⬆ 回到顶部](#目录)**

### 测试的名称应该揭示其意图

当测试失败时，它的名称是可能出现问题的第一个指示。

**不好：**

````ts
描述('日历', () => {
  它('2020年2月29日', () => {
    // ...
  });

  它('抛出', () => {
    // ...
  });
});
````

**好：**

````ts
描述('日历', () => {
  it('应该处理闰年', () => {
    // ...
  });

  it('当格式无效时应该抛出', () => {
    // ...
  });
});
````

**[⬆ 回到顶部](#目录)**

## 并发

### 更喜欢承诺而不是回调

回调不干净，并且会导致过多的嵌套*（回调地狱）*。  
有一些实用程序可以使用回调样式将现有函数转换为返回 Promise 的版本
（对于 Node.js，请参阅 [`util.promisify`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_promisify_original)，对于一般用途，请参阅 [pify](https://www.npmjs.com/package/pify)、[es6-promisify](https://www.npmjs.com/package/es6-promisify))

**不好：**

````ts
从“请求”导入{获取}；
从 'fs' 导入 { writeFile }；

函数 downloadPage(url: 字符串, saveTo: 字符串, 回调: (错误: 错误, 内容?: 字符串) => void) {
  获取（网址，（错误，响应）=> {
    如果（错误）{
      回调（错误）；
    } 否则{
      writeFile(saveTo, response.body, (错误) => {
        如果（错误）{
          回调（错误）；
        } 否则{
          回调（null，response.body）；
        }
      });
    }
  });
}

downloadPage('https://en.wikipedia.org/wiki/Robert_Cecil_Martin', 'article.html', (错误, 内容) => {
  如果（错误）{
    控制台.错误（错误）；
  } 否则{
    控制台.log(内容);
  }
});
````

**好：**

````ts
从“请求”导入{获取}；
从 'fs' 导入 { writeFile }；
从 'util' 导入 { promisify }；

const write = promisify(writeFile);

函数 downloadPage(url: string, saveTo: string): Promise<string> {
  返回获取（网址）
    .then（响应=>写入（saveTo，响应））；
}

downloadPage('https://en.wikipedia.org/wiki/Robert_Cecil_Martin', 'article.html')
  .then(内容 => console.log(内容))
  .catch(错误=> console.error(错误));  
````

Promises 支持一些帮助器方法，有助于使代码更加简洁：  

|图案|描述 |  
| ------------------------ | ---------------------------------------------------- |  
| `Promise.resolve(值)` |将值转换为已解决的承诺。   |  
| `Promise.reject(错误)` |将错误转换为被拒绝的承诺。  |  
| `Promise.all(承诺)` |返回一个新的 Promise，该 Promise 通过传递的 Promise 的实现值数组来实现，或者拒绝，并给出第一个 Promise 拒绝的原因。 |
| `Promise.race(承诺)`|返回一个新的 Promise，该 Promise 是通过传递的 Promise 数组中第一个已解决的 Promise 的结果/错误来实现/拒绝的。 |

当需要并行运行任务时，“Promise.all”特别有用。 `Promise.race` 使得实现诸如承诺超时之类的事情变得更加容易。

**[⬆ 回到顶部](#目录)**

### Async/Await 比 Promise 更简洁

使用“async”/“await”语法，您可以编写比链式 Promise 更干净、更容易理解的代码。在以“async”关键字为前缀的函数中，您可以通过一种方法告诉 JavaScript 运行时暂停“await”关键字上的代码执行（当用于 Promise 时）。

**不好：**

````ts
从“请求”导入{获取}；
从 'fs' 导入 { writeFile }；
从 'util' 导入 { promisify }；

const write = util.promisify(writeFile);

函数 downloadPage(url: string, saveTo: string): Promise<string> {
  返回 get(url).then(response => write(saveTo, response));
}

downloadPage('https://en.wikipedia.org/wiki/Robert_Cecil_Martin', 'article.html')
  .then(内容 => console.log(内容))
  .catch(错误=> console.error(错误));  
````

**好：**

````ts
从“请求”导入{获取}；
从 'fs' 导入 { writeFile }；
从 'util' 导入 { promisify }；

const write = promisify(writeFile);

异步函数 downloadPage(url: string): Promise<string> {
  const 响应 = 等待 get(url);
  返回响应；
}

// 异步函数中的某处
尝试{
  const content =等待downloadPage('https://en.wikipedia.org/wiki/Robert_Cecil_Martin');
  等待写入（'article.html'，内容）；
  控制台.log(内容);
} 捕获（错误）{
  控制台.错误（错误）；
}
````

**[⬆ 回到顶部](#目录)**

## 错误处理

抛出错误是一件好事！它们意味着运行时已成功识别出程序中的某些问题，并通过停止函数来通知您
在当前堆栈上执行，终止进程（在 Node 中），并在控制台中通过堆栈跟踪通知您。

### 始终使用 Error 来抛出或拒绝

JavaScript 和 TypeScript 允许你“抛出”任何对象。 Promise 也可以因任何原因对象而被拒绝。  
建议使用带有“Error”类型的“throw”语法。这是因为您的错误可能会被使用“catch”语法的更高级别代码捕获。
在那里捕获字符串消息会非常令人困惑，并且会使
[调试更痛苦](https://basarat.gitbook.io/typescript/type-system/exceptions#always-use-error)。  
出于同样的原因，您应该拒绝带有“Error”类型的承诺。

**不好：**

````ts
函数calculateTotal(items: Item[]): number {
  抛出“未实现”。
}

函数 get(): Promise<Item[]> {
  return Promise.reject('未实现。');
}
````

**好：**

````ts
函数calculateTotal(items: Item[]): number {
  throw new Error('未实现。');
}

函数 get(): Promise<Item[]> {
  return Promise.reject(new Error('未实现。'));
}

// 或等价于：

异步函数 get(): Promise<Item[]> {
  throw new Error('未实现。');
}
````

使用“Error”类型的好处是它受到语法“try/catch/finally”的支持，并且隐式地所有错误都具有“stack”属性
对于调试来说非常强大。  
还有其他选择，不使用“throw”语法，而是始终返回自定义错误对象。 TypeScript 使这变得更加容易。
考虑以下示例：

````ts
类型 Result<R> = { isError: false, value: R };
类型失败<E> = { isError: true, error: E };
类型 Failable<R, E> = 结果<R> |失败<E>；

函数calculateTotal(items: Item[]): Failable<number, 'empty'> {
  if (items.length === 0) {
    返回 { isError: true, error: '空' };
  }

  // ...
  返回 { isError: false, 值: 42 };
}
````

对于这个想法的详细解释请参考[原帖](https://medium.com/@dhruvrajvanshi/making-exceptions-type-safe-in-typescript-c4d200ee78e9)。

**[⬆ 回到顶部](#目录)**

### 不要忽略捕获的错误

对捕获的错误不采取任何措施并不能让您有能力修复或对所述错误做出反应。将错误记录到控制台（`console.log`）也好不了多少，因为它常常会迷失在打印到控制台的大量内容中。如果您将任何代码包装在“try/catch”中，则意味着您认为那里可能会发生错误，因此您应该为错误发生时制定计划或创建代码路径。

**不好：**

````ts
尝试{
  functionThatMightThrow();
} 捕获（错误）{
  控制台.log(错误);
}

// 或者更糟

尝试{
  functionThatMightThrow();
} 捕获（错误）{
  // 忽略错误
}
````

**好：**

````ts
从 './logging' 导入 { logger }

尝试{
  functionThatMightThrow();
} 捕获（错误）{
  记录器.log(错误);
}
````

**[⬆ 回到顶部](#目录)**

### 不要忽视被拒绝的承诺

出于同样的原因，您不应该忽略“try/catch”中捕获的错误。

**不好：**

````ts
获取用户()
  .then((用户：用户) => {
    return sendEmail(user.email, '欢迎！');
  })
  .catch((错误) => {
    控制台.log(错误);
  });
````

**好：**

````ts
从 './logging' 导入 { logger }

获取用户()
  .then((用户：用户) => {
    return sendEmail(user.email, '欢迎！');
  })
  .catch((错误) => {
    记录器.log(错误);
  });

// 或使用 async/await 语法：

尝试{
  const user = 等待 getUser();
  等待 sendEmail(user.email, '欢迎！');
} 捕获（错误）{
  记录器.log(错误);
}
````

**[⬆ 回到顶部](#目录)**

## 格式化

格式是主观的。与本文中的许多规则一样，没有您必须遵守的硬性规定。要点是*不要争论*格式问题。有大量工具可以实现此自动化。用一个吧！对于工程师来说，争论格式化是浪费时间和金钱。要遵循的一般规则是*保持一致的格式规则*。  

对于 TypeScript 有一个强大的工具，称为 [ESLint](https://typescript-eslint.io/)。它是一个静态分析工具，可以帮助您显着提高代码的可读性和可维护性。您可以在项目中引用现成的 ESLint 配置：

- [ESLint 配置 Airbnb](https://www.npmjs.com/package/eslint-config-airbnb-typescript) - Airbnb 风格指南

- [ESLint Base Style Config](https://www.npmjs.com/package/eslint-plugin-base-style-config) - 一组用于 JS、TS 和 React 的基本 ESLint 规则

- [ESLint + Prettier](https://www.npmjs.com/package/eslint-config-prettier) - [Prettier](https://github.com/prettier/prettier) 代码格式化程序的 lint 规则

另请参阅这个很棒的 [TypeScript StyleGuide and Coding Conventions](https://basarat.gitbook.io/typescript/styleguide) 源代码。

### 从 TSLint 迁移到 ESLint

如果您正在寻求从 TSLint 迁移到 ESLint 的帮助，可以查看此项目：<https://github.com/typescript-eslint/tslint-to-eslint-config>

### 使用一致的大小写
大写告诉你很多关于变量、函数等的信息。这些规则是主观的，所以你的团队可以选择他们想要的任何规则。重点是，无论你们选择什么，只要*保持一致*。

**不好：**

````ts
常量 DAYS_IN_WEEK = 7;
常量月份天数 = 30;

const Songs = ['Back In Black', 'Stairway to Heaven', 'Hey Jude'];
const Artists = ['ACDC', '齐柏林飞艇', '披头士乐队'];

函数擦除数据库() {}
函数restore_database() {}

类型动物 = { /* ... */ }
类型容器 = { /* ... */ }
````

**好：**

````ts
常量 DAYS_IN_WEEK = 7;
常量 DAYS_IN_MONTH = 30;

const SONGS = ['黑衣归来', '天堂的阶梯', '嘿裘德'];
const ARTISTS = ['ACDC', '齐柏林飞艇', '披头士乐队'];

const 唱片记录 = getArtistDiscography('ACDC');
const BeatlesSongs = SONGS.filter((歌曲) => isBeatlesSong(歌曲));

函数擦除数据库() {}
函数恢复数据库（）{}

类型动物 = { /* ... */ }
类型容器 = { /* ... */ }
````

更喜欢使用“PascalCase”作为类、接口、类型和命名空间名称。  
更喜欢对变量、函数和类成员使用“camelCase”。
更喜欢使用大写的“SNAKE_CASE”作为常量。

**[⬆ 回到顶部](#目录)**

### 函数调用者和被调用者应该关闭

如果一个函数调用另一个函数，请将这些函数在源文件中垂直靠近。理想情况下，将调用者放在被调用者的正上方。
我们倾向于从上到下阅读代码，就像看报纸一样。因此，请以这种方式阅读您的代码。

**不好：**

````ts
类性能审查{
  构造函数（私有只读员工：员工）{
  }

  私人lookupPeers() {
    return db.lookup(this.employee.id, 'peers');
  }

  私有查找管理器（）{
    return db.lookup(this.employee, '经理');
  }

  私人 getPeerReviews() {
    const Peers = this.lookupPeers();
    // ...
  }

  评论（）{
    this.getPeerReviews();
    this.getManagerReview();
    this.getSelfReview();

    // ...
  }

  私人 getManagerReview() {
    const manager = this.lookupManager();
  }

  私人 getSelfReview() {
    // ...
  }
}

const review = new PerformanceReview(employee);
评论.评论();
````

**好：**

````ts
类性能审查{
  构造函数（私有只读员工：员工）{
  }

  评论（）{
    this.getPeerReviews();
    this.getManagerReview();
    this.getSelfReview();

    // ...
  }

  私人 getPeerReviews() {
    const Peers = this.lookupPeers();
    // ...
  }

  私人lookupPeers() {
    return db.lookup(this.employee.id, 'peers');
  }

  私人 getManagerReview() {
    const manager = this.lookupManager();
  }

  私有查找管理器（）{
    return db.lookup(this.employee, '经理');
  }

  私人 getSelfReview() {
    // ...
  }
}

const review = new PerformanceReview(employee);
评论.评论();
````

**[⬆ 回到顶部](#目录)**

### 组织导入

通过干净且易于阅读的导入语句，您可以快速查看当前代码的依赖关系。确保对“import”语句应用以下良好实践：

- 导入语句应按字母顺序排列并分组。
- 应删除未使用的导入。
- 命名导入必须按字母顺序排列（即“import {A, B, C} from 'foo';”）
- 导入源必须在组内按字母顺序排列，即：`import * as foo from 'a';从 'b' 导入 * 作为条；`
- 仅从文件导入类型时，更喜欢使用“导入类型”而不是“导入”，以避免依赖循环，因为这些导入会在运行时被删除
- 导入组由空行界定。
- 团体必须遵守以下顺序：
  - Polyfills（即`导入'reflect-metadata'；`）
  - 节点内置模块（即`import fs from 'fs';`）
  - 外部模块（即 `import { query } from 'itiriri';`）
  - 内部模块（即 `import { UserService } from 'src/services/userService';`）
  - 来自父目录的模块（即 `import foo from '../foo'; import qux from '../../foo/qux';`）
- 来自相同目录或同级目录的模块（即`从'./bar'导入bar;从'./bar/baz'导入baz';`）

**不好：**

````ts
从 '../types/typeDefinition' 导入 { TypeDefinition }；
从 '../model/attribute' 导入 { AttributeTypes }；
从'../model/types'导入{客户，凭证}；
从 './common/api/authorization' 导入 { ApiCredentials, Adapters };
从 'fs' 导入 fs；
从 './plugins/config/configPlugin' 导入 { ConfigPlugin }；
从 'inversify' 导入 { BindingScopeEnum, Container };
导入“反射元数据”；
````

**好：**

````ts
导入“反射元数据”；

从 'fs' 导入 fs；
从 'inversify' 导入 { BindingScopeEnum, Container };

从 '../model/attribute' 导入 { AttributeTypes }；
从 '../types/typeDefinition' 导入 { TypeDefinition }；
从 '../model/types' 导入类型 { Customer, Credentials };

从 './common/api/authorization' 导入 { ApiCredentials, Adapters };
从 './plugins/config/configPlugin' 导入 { ConfigPlugin }；
````

**[⬆ 回到顶部](#目录)**

### 使用打字稿别名

通过在“tsconfig.json”的compilerOptions部分中定义paths和baseUrl属性来创建更漂亮的导入

这将避免在导入时出现较长的相对路径。

**不好：**

````ts
从 '../../../services/UserService' 导入 { UserService } ；
````

**好：**

````ts
从“@services/UserService”导入{UserService}；
````

````js
// tsconfig.json
...
  “编译器选项”：{
    ...
    “baseUrl”：“src”，
    “路径”：{
      “@services”：[“服务/*”]
    }
    ...
  }
...
````

**[⬆ 回到顶部](#目录)**

## 评论

使用注释表明没有注释就无法表达。代码应该是唯一的事实来源。
  
> 不要评论不好的代码——重写它。  
> — *Brian W. Kernighan 和 P. J. Paugher*

### 更喜欢自解释的代码而不是注释

评论是道歉，而不是要求。好的代码*主要*是文档本身。

**不好：**

````ts
// 检查订阅是否有效。
if (subscription.endDate > Date.now) { }
````

**好：**

````ts
const isSubscriptionActive = subscription.endDate > Date.now;
if (isSubscriptionActive) { /* ... */ }
````

**[⬆ 回到顶部](#目录)**

### 不要在代码库中留下注释掉的代码

版本控制的存在是有原因的。将旧代码留在您的历史记录中。

**不好：**

````ts
输入用户 = {
  名称：字符串；
  电子邮件：字符串；
  // 年龄：数字；
  // 职位：字符串；
}
````

**好：**

````ts
输入用户 = {
  名称：字符串；
  电子邮件：字符串；
}
````

**[⬆ 回到顶部](#目录)**

### 没有期刊评论

请记住，使用版本控制！不需要死代码、注释代码，尤其是期刊注释。使用 `git log` 获取历史记录！

**不好：**

````ts
/**
 * 2016-12-20：删除了 monad，不理解它们（RM）
 * 2016-10-01：使用特殊 monad 进行改进（JP）
 * 2016-02-03：添加类型检查（LI）
 * 2015-03-14：实施联合收割机（JR）
 */
函数组合（a：数字，b：数字）：数字{
  返回a+b；
}
````

**好：**

````ts
函数组合（a：数字，b：数字）：数字{
  返回a+b；
}
````

**[⬆ 回到顶部](#目录)**

### 避免位置标记

它们通常只是增加噪音。让函数和变量名称以及正确的缩进和格式为代码提供视觉结构。  
大多数 IDE 支持代码折叠功能，允许您折叠/展开代码块（请参阅 Visual Studio Code [折叠区域](https://code.visualstudio.com/updates/v1_17#_folding-regions)）。

**不好：**

````ts
///////////////////////////////////////////////////////////////////////////////////////////////////
// 客户端类
///////////////////////////////////////////////////////////////////////////////////////////////////
类客户端{
  id：号码；
  名称：字符串；
  地址：地址；
  联系方式： 联系方式；

  ///////////////////////////////////////////////////////////////////////////////////////////////////
  // 公共方法
  ///////////////////////////////////////////////////////////////////////////////////////////////////
  公共描述（）：字符串{
    // ...
  }

  ///////////////////////////////////////////////////////////////////////////////////////////////////
  // 私有方法
  ///////////////////////////////////////////////////////////////////////////////////////////////////
  私人描述地址（）：字符串{
    // ...
  }

  私人describeContact（）：字符串{
    // ...
  }
};
````

**好：**

````ts
类客户端{
  id：号码；
  名称：字符串；
  地址：地址；
  联系方式： 联系方式；

  公共描述（）：字符串{
    // ...
  }

  私人描述地址（）：字符串{
    // ...
  }

  私人describeContact（）：字符串{
    // ...
  }
};
````

**[⬆ 回到顶部](#目录)**

### TODO 评论

当你发现自己需要在代码中留下注释以便以后进行一些改进时，
使用“// TODO”注释来做到这一点。大多数 IDE 对这些类型的注释有特殊支持，以便
您可以快速浏览整个待办事项列表。  

但请记住，*TODO* 注释并不是错误代码的借口。 

**不好：**

````ts
函数 getActiveSubscriptions(): Promise<订阅[]> {
  // 确保 `dueDate` 被索引。
  return db.subscriptions.find({ dueDate: { $lte: new Date() } });
}
````

**好：**

````ts
函数 getActiveSubscriptions(): Promise<订阅[]> {
  // TODO: 确保 `dueDate` 被索引。
  return db.subscriptions.find({ dueDate: { $lte: new Date() } });
}
````

**[⬆ 回到顶部](#目录)**

## 翻译

这也有其他语言版本：
- ![br](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Brazil.png) **巴西葡萄牙语**：[vitorfreitas/clean-code-typescript](https://github.com/vitorfreitas/clean-code-typescript)
- ![cn](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/China.png) **中文**: 
  - [beginor/clean-code-typescript](https://github.com/beginor/clean-code-typescript)
  - [pipiliang/clean-code-typescript](https://github.com/pipiliang/clean-code-typescript)
- ![fr](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/France.png) **法语**：[ralflorent/clean-code-typescript](https://github.com/ralflorent/clean-code-typescript)
- ![de](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Germany.png) **德语**：[mheob/clean-code-typescript](https://github.com/mheob/clean-code-typescript)
- ![it](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Italy.png) **意大利语**：[Kornil/clean-code-typescript](https://github.com/kornil/clean-code-typescript)
- ![ja](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Japan.png) **日语**：[MSakamaki/clean-code-typescript](https://github.com/MSakamaki/clean-code-typescript)
- ![ko](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/South-Korea.png) **韩语**：[738/clean-code-typescript](https://github.com/738/clean-code-typescript)
- ![ru](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Russia.png) **俄语**：[Real001/clean-code-typescript](https://github.com/Real001/clean-code-typescript)
- ![es](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Spain.png) **西班牙语**：[3xp1o1t/clean-code-typescript](https://github.com/3xp1o1t/clean-code-typescript)
- ![tr](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Turkey.png) **土耳其语**：[ozanhonamlioglu/clean-code-typescript](https://github.com/ozanhonamlioglu/clean-code-typescript)
- ![uk](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Ukraine.png) **乌克兰语**：[KirillPd/clean-code-typescript](https://github.com/KirillPd/clean-code-typescript)
- ![vi](https://raw.githubusercontent.com/gosquared/flags/master/flags/flags/shiny/24/Vietnam.png) **越南语**：[hoangsetup/clean-code-typescript](https://github.com/hoangsetup/clean-code-typescript)

翻译完成后将添加参考文献。  
检查此[讨论](https://github.com/labs42io/clean-code-typescript/issues/15)以获取更多详细信息和进展。
通过将其翻译成您的语言，您可以为*干净代码*社区做出不可或缺的贡献。

**[⬆ 回到顶部](#目录)**