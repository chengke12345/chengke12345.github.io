<font color="#b48ff4">「AI Agent」</font>: 人类不提供明确的行为，或步骤指示，人类只给AI 目标。AI 自己想办法去达成目标。通常需要多步骤，跟环境做很复杂的互动，还要能够根据状况灵活调整计划。

<font color="#b48ff4">「Alpha Go」</font> : Alpha Go 就是一个AI Agent. 它的 goal 就是赢棋，observation 就是棋局，Action 就是选择一个棋盘位置放棋。这个 Action 会改变对手的输出，对手会落下另外一子。然后环境发生了变化，它看到的 observation 发生了变化。它会根据 observation 再次执行 Action。

<font color="#b48ff4">「RL: Reinforcement Learning」</font> : 这样的方式与强化学习(RL)类似。

传统的 AI Agent 是以强化学习为基础，将一个AI Agent 训练成特别擅长某项任务，意思就是说，这种方式我们需要为每一个任务用 RL 训练一个模型。比如 Alpha Go 的 agent， 通过强化学习，能够下围棋，但是它干不了别的。下围棋的 AI Agent 和 下象棋的 AI Agent 是两个完全不同参数的模型。

但是现在，LLM 本身能力暴涨，<font color="orange">我们就以 LLM 本身就作为一个 Agent 使用，</font>它的输出可能性无穷无尽。

> [!attention] AI Agent 定义
> LLM 本身具备自主规划，达成某种目标的能力，它就是一个 AI Agent。这是更广义的 Agent 定义。
> 而现在，<font color="orange">AI Agent 指的是连接模型的客户端软件.它通过与模型交互, 执行模型发送过来的命令，以完成操作本地资源等行为。</font> 但是，这种端侧软件连接后台模型，执行模型指令的方式，只是 AI Agent 的一种常见的架构形式。
> 
> AI 模型如 LLM, 本身就可以当作 AI Agent 运行，它不一定非得操作本地资源。有些目标不需要操作端侧，重点是它能自主达成目标.
>只要能自主决策，并自主达成目标，它就是一个 Agent。更准确的说， <font color="#eb4349">「Agent 是能感知环境并采取行动的实体」</font>。谁在决策才是重点，是否需要本机接口，浏览器或其他执行工具，那是根据情况而定的，不是定义 Agent 的重点。


![[Assets/Pasted image 20260207224136.png]]
![[Assets/Pasted image 20260207223849.png]]

例如，一个编程的 Agent，传统 AI agent 在出现 compile error 的时候，只会调整 reward 值，然后去反向的强化训练。现在用LLM，语言模型可以根据 Log 自己对程序进行修改。

<font color="orange">用 AI 训练另一个模型</font> ： 我们还可以用一个 AI 训练另外一个 AI。

我们给 LLM 的目标就是要通过 Strong Baseline. 然后我们提供给LLM训练数据，LLM 写一个程序，用这些训练数据来训练模型。然后它可以得到模型的正确率，然后再重新写一个程序，得到新的正确率。以此迭代进行下去。

有一些知名的用 AI 来训练模型的框架，比如 AIDE，AutoKaggle。它们就是把 AI 当做一个 Agent, 来训练出另一个 AI。 

目前我们采用的 AI Agent 互动方式局限在「回合制」。但是在更真实的情形下，这个互动需要及时互动的。因为外在环境不断在改变。

![[Assets/Pasted image 20260207230157.png]]

语音对话是一个例子。还有可能我们做一个游戏AI，它需要根据场上即时的情况，做出决策。

# 1. Agent‘s Memory 根据经验调整行为

 <font color="#b48ff4">「Agent's memory」</font>
 
AI Agent会根据返回的信息，重新调整行为(比如： 让它写一段程序，但是编译错误，把错误的Log再发给他，它就能根据错误修改，最终写对)。如果我们把过去所有行为都存起来，改变语言模型的行为，让它更准确的输出。那语言模型每次决策都要“回顾它的一生”。这样处理的数据就太多了。

我们的处理方式是，给这些 AI Agent 配备 Memory。就像人类的长期记忆一样，发生过的事情，就存到 memory 里面。

 <font color="#b48ff4">「Read」</font>
当LLM要进行下一个决策的时候，它不是根据所有的历史信息，而是有一个 read 模组，他会在memory里面选择跟现在的任务相关的经验，再做文字接龙。

Agent 的 memory 就是资料库，read 模组就是一个retrieval system 检索系统。
![[Assets/Pasted image 20260207232524.png]]

模型看到的第 10000个 obs, 就是一个问题 query. AI Agent的memory就是一个长期记忆，就是一个资料库。

整个技术，就是「RAG」。对于传统意义上的 RAG，可能资料库是整个网络，retrieval system 就是一个搜索引擎。而 Agent 的 RAG，就是它自己的 memory。

<font color="#b48ff4">「write」</font>
为了让 memory 不至于过于冗长，我们应该有一个 write 模块，决定什么样的信息可以写入memory。这个 write 模块本身可以是一个语言模型，还可能是 AI Agent 自己(AI Agent自己就是一个LLM)，它产生一个回馈之后，就问自己“这件事足够重要到需要记录下来到memory吗？”。

  <font color="#b48ff4">「Reflection」</font>
除了read 和 write 之外，另外还有一个模组，reflection，可以对 memory 中的内容进行整理和提炼，让 read 模组可以更高效跟准确的找到相关联的信息。这个 reflection 可能也是一个模型或 AI Agent 自己。

![[Assets/Pasted image 20260207234347.png]]

我们除了整理和提炼以前的经验之外，还可以为以前的经验，建立经验与经验之间的关系。建立 knowlege graph, 再让 read 的model, 根据 knowlege graph来找相关的信息。在 RAG 领域，现在使用 knowlege graph 也是一个常用的手法。

![[Assets/Pasted image 20260207234908.png]]

# 2. AI 如何使用工具 Tool Use

语言模型如何使用工具 ：
<font color="#b48ff4">「工具」</font> ： 只需要知道怎么使用，不需要知道内部工作原理。现在模型可以使用的工具，包括 搜索引擎，python 编程语言，甚至是其他 AI 大模型。
<font color="#b48ff4">「Function 函数」</font> ： 这些工具，对语言模型来说都是 function 函数。使用工具，本质上就是调用函数。它只需要怎么输入，会给什么输出，内部工作原理对它而言，不重要。所以，<font color="#eb4349">使用工具也叫做 function call</font>。

![[Assets/Pasted image 20260225122400.png]]

![[Assets/Pasted image 20260225122532.png]]

<font color="#b48ff4">「模型自己制造工具」</font> ： 由于工具就是函数，而大语言模型自己可以写代码，所以可以根据需要，语言模型自己打造工具。放在工具库中，供工具调用模块使用。工具调用模块和工具库，与知识库和检索的原理一样，就是一个RAG。

![[Assets/Pasted image 20260225123759.png]]

工具有可能犯错，现在的语言模型都有一些自己的判断。

![[Assets/Pasted image 20260225124354.png]]

 当模型从外部获取的知识和自己本身的知识存在冲突时，他会有一个角力和平衡，即最终决定相信谁的知识。即语言模型要在自己训练的知识和 RAG 之间，进行角力和平衡。

![[Assets/Pasted image 20260225124525.png]]

结论：① 外部知识和模型本身的信念差距越大，模型倾向于选择模型的内部知识。如果差距不大，它更愿意选择给它的外部知识。② 如果给它两个文章，结论是相反的，而一个文章是 AI 写的，一个文章是人类写的。它更倾向于相信AI写的文章，也就是说，它更倾向于相信同类。

<font color="orange">就算工具使用的答案和运行都是对的，也不能保证语言模型一定是对的，语言模型就只是语言模型。</font>

# 3. AI Agent 的规划能力

AI 具备一定的规划能力。我们给它一个目标，它就会一步一步推理出如何达到这个目标。但是实际上，如果每执行一步，就会造成环境 observation 的变化，环境变化以后，之前的规划可能就不成立了。

## 强化 AI Agent 规划能力

比起让 AI 直接进行规划，更好的效果是 AI Agent 在规划时，让 AI 实际先跟环境互动，如下：

![](Assets/Pasted%20image%2020261206100119.png)

在一个 observation 的时候，是 state1。这时它有三个可以执行的行为，1-1，1-2，1-3。哪个行为更好呢？统统都去试一下。
1-1 试一下，得到 state 2-1。1-2 试一下，得到 state 2-2. 1-3 试一下得到 state 2-3。  state 2-1 后面有两个可选行为，state 2-2 后面有一个可选行为，state 2-3 后面后也有两个行为。然后得到接下来的状态。然后看看有没有成功的路径，暴力搜索以后，发现有成功的路径，所以选择 action 1-3 --> action 2-3-1。
<font color="#eb4349">简单来说，就是让语言模型和实际环境互动一下，暴力搜索出一条最好的路径</font>。

## Tree Search

显然暴力搜索显然要花费非常庞大的算力，每次下决策前都爆搜所有的可能性，虽然可能找到最好结果，但是是不切实际的想法。

![](Assets/Pasted%20image%2020261206101640.png)

一个优化的想法是，把一些看起来没希望的路径，直接砍掉。比如走到某个状态，语言模型可以自问自答，自己问自己还有成功的机会吗？如果没有，这条路径就不用尝试下去，如果有，才接着往下探索，这样就可以减少无谓的搜寻。

这个方法叫做 <font color="#45ce6e">「Tree Search for Language Model Agents」</font>. 有各种 Tree Search 的 Algo 可以采用。

## Reason

先和实际环境互动来探索的方式有问题是，有些动作，做完以后，没办法回溯。处理这个问题的方法就是，让刚才一切的尝试都发生在 “梦境” 中，发生在脑内剧场中。

![](Assets/Pasted%20image%2020261206103051.png)

这些互动，都不是现实中的真实发生的事情，是模型脑内的模拟。它想象执行了 action 1-1, 想象接下来会看到 state 2-1 ....等等.

但是，还有一个问题。从 action 1-1 到接下来看到的环境变化 state 2-1, 这中间的过程，不是模型决定的，而是由环境决定的。如何知道接下来环境发生什么变化呢？所以，需要一个 World Model， 它模拟环境可能会有的变化， AI 可以自问自答，自己扮演这个 World Model。 可以通过想象执行某步，然后想象出环境会有什么改变，然后再进行选择。

脑内小剧场，从 Agent 角度看就是 Reasoning， 就是说模型具备「思考」和 「推演」的能力。如果把这些具备 Reasoning 能力的模型，拿来做 AI Agnet, 它的脑内小剧场，就是在做规划：

![](Assets/Pasted%20image%2020261206104542.png)
 
