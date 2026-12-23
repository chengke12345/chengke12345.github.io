Transformer架构的原理基本如下：

![[Assets/Pasted image 20260301123015.png]]

Transformer 内部结构，是一层一层 Layer 的结构。

首先，我们输入的文本文字，会被切割分词，每个分词会经过 encoding 被转译成一个 token_id。然后 token_id 会对应到一个叫 Embedding Table 矩阵中的一行, 这一行就是一个向量，它是代表这个 token 的向量，这个向量叫做 token embeding,

Embedding 的过程会将我们的 token 变成 z1, z2, z3...z_t-1 向量。问题就变成了我们知道向量序列
$$
\{Z_1, Z_2, Z_3...Z_{t-1}\} \to Z_t \space\space Z_t: next \space token
$$

为此，$\{Z_1, Z_2, Z_3...Z_{t-1}\}$ 向量序列，要经过 Transformer 框架，经历从 Layer $f_1$ 到 Layer $f_L$ 的 L 层Layer。每一层都以 t 个向量作为输入，输出新的 t 个向量，再以这新的 t 个向量序列作为输入，进入下一层。当经过最后一层的时候，最后一层输出的最后一个向量，会进行一个 unembedding 的过程，即与一个LM Head的矩阵相乘(LM Head矩阵，通常使用的就是 Embedding Table)，得到各个token 分数的向量，这个向量叫做 Logits。然后再把这个 Logits 通过 softmax 转换成概率分布。这样就得到下一个Token 的概率分布。

例如，向量是4096维，而 Vocabulary 有3万个，那 LM Head(embedding table)
就是 30000 * 4096 的矩阵。最后一层的最后一个向量，被 「transform」成了一个30000 维的概率分布， 它代表了 token 的 distribution。从一个最终向量，「transform」 成一个 token 的 distribution， 所以这个框架叫「transformer」。

# 1. 一「个」神经元(Neuron)

在 Transformer 中，一个 Layer 内部，其实还有 Layer。所以我们说一个transformer 的 Layer 的时候，它不是一个真正的 Layer. 它的内部，还有 Layer.  Layer 里面的 Layer 也分为两种，一种是self-attention Layer。一种是不处理整个 sequence, 只处理单一 token 向量的 Layer，它叫做 「Feed Forward Layer」。

![[Assets/Pasted image 20260302143143.png]]

先看只处理单一token的 layer。图中，它输入是一个红色方框的向量，输出是一个蓝色方框的向量。每一个蓝色向量里面的数值，都是红色向量里面的分量做加权求和(weighted sum)，再通过一个 activation function，现在通常使用的是ReLU(小于0的值变为0，大于0的值不动)，这样得到蓝色向量中一个数值输出。蓝色向量里面的每一个数值，就叫一个<font color="#45ce6e">「Neuron output, 神经元输出」</font>. 

<font color="#eb4349">从红色向量到蓝色向量中的一个数值, 中间的转换就叫一个</font> <font color="#45ce6e">「Neuron, 神经元」</font>

神经元具体做什么？我们观察的方法是，一个神经元<font color="#45ce6e">「启动」</font>或<font color="#45ce6e">「激活」</font>的时候，即，<font color="orange">蓝色向量的该位置的数值大于0(ReLU后，这个数值只有可能大于0或等于0)</font>。我们可以观察模型相关行为，比如说脏话。然后把这个神经元<font color="#45ce6e">「关闭」</font>的时候，即将这个位置的数值设为 0，再看模型的行为。然后，还可以调节这个数值，看这个神经元在不同程度上的表现。

![[Assets/Pasted image 20260302145647.png]]

有一个神经元会负责多个任务，也有可能是多个神经元共同管理一个任务，像上面这样一个神经元管理一个任务(脏话)，是特例。通常我们无法观察到一个神经元的具体行为。
LLaMA-3-8B 的模型有4096个神经元。如果每个神经元只能处理单一的一个事情，那它能处理的事情就太少了，功能太局限了。

![[Assets/Pasted image 20260303011856.png]]

所以，通常是一个神经元的组合负责一个任务，比如上面 #123 #643 #3987 这三个神经元共同决定输出中文。而#11 #123 #777 共同决定拒绝请求。不同的任务可以共用神经元。
如果是这种方式，计算一个神经元只有启动与不启动两个选择，也可以管理 $2^{4096}$ 个任务， 更何况神经元启动会有具体数值，并不是 binary 的。

# 2. 一「层」神经元 

「神经元」： 神经元是某 hidden state 向量在 Feed Forward 过程中，经过 weighted sum 和 activation function,e.g.ReLU, 之后得到一个新向量. 新向量中一个分量数值的转换过程，就是一个神经元。

有一个假设， <font color="orange">每一个功能，都由某一种神经元特定的组合所构成。比如模型要执行一个拒绝请求的功能，可能要求第1个神经元被启动，第3个神经元被启动，最后一个神经元被启动，等等</font>。这个时候，语言模型就会拒绝请求。


![[Assets/Pasted image 20260303011937.png]]

这些神经元的数值排列可以看作一个向量。所以拒绝请求的神经元组合，<font color="orange">可以看作是高位空间中，一个特定方向上的向量， 这个向量叫做</font><font color="#45ce6e">「功能向量」</font>。
当类神经网络的某一层，排出这个样子时，语言模型就会执行某个特定功能。

假设第10层控制要不要拒绝请求，那我们就看第10层类神经网络的输出。一层类神经网络输出的是一个同样维度大小的向量，称为「representation」。

类神经的输出 representation 如上图。此时，类神经网络会不会拒绝请求，取决于这个 representation 与 功能向量之间有多接近，如果他们越接近，模型就越可能拒绝请求。如果它们完全不像，比如它们之间是「正交」的时候，模型就不会拒绝请求。比如 representation 和功能向量，都是第一个神经元被启动，第三个神经元被启动，最后一个向量被启动。模型可能就会拒绝请求。

## 抽取功能向量

我们要找到功能向量，可以通过抽取的方式：

![[Assets/Pasted image 20260303012350.png]]

我们假设在第10层，出现了拒绝的信号。那么第10层产生的 representation 中，就<font color="orange">有拒绝向量的成分，加上其他内容的成分, 「拒绝+其他平均」。</font>

我们的方法是求平均值。我们先找很多模型会拒绝的句子，它在第10层产生的representation, 都会有拒绝的成分，加上其他的成分。我们可能找出1000(越多越好)个这样的句子，得到1000个「拒绝 + 其他」的形式。我们把他们加起来再平均，我们就可以得到 「拒绝+其他平均」 的形式。

![[Assets/Pasted image 20260303013234.png]]

「其他平均」 ：然后，我们输入模型不会拒绝的情况，例如也输入1000条(越多越好)， 然后对他们求平均，就得到「其他平均」。

![[Assets/Pasted image 20260303012812.png]]

所以他们相减之后就把 “其他平均” 抵消掉了，得到了“拒绝向量”。

![[Assets/Pasted image 20260303013724.png]]

最后，我们要验证这个拒绝向量。我们要在正常的请求上加上「拒绝向量」，然后观察模型的行为。然后，在模型会拒绝的请求上，减去拒绝向量，然后观察模型的行为。加上以后如果模型真的拒绝，剪掉后如果模型真的回答，就说明这个提取的向量是「拒绝向量」。

![[Assets/Pasted image 20260303014220.png]]

这种加上或剪掉功能向量改变语言模型行为的事情，还有专门的研究。它叫做<font color="#45ce6e">「representation engineering」</font>, <font color="#45ce6e">「activation engineering」</font> 或 <font color="#45ce6e">「activation steering」</font>。

## 提取一层中所有功能向量

我们后面提取出了各种功能向量，拒绝响亮，谄媚响亮，说真话向量等。

我们上面都是提取出单一功能(拒绝向量，谄媚向量，说真话向量). 我们现在需要把某一层，所有的功能向量都找出来。假设模型会做 k 件事(K是一个非常大的数值， 上千万上亿)，即有 k 个功能向量。

![[Assets/Pasted image 20260303093114.png]]

假设我们的 represntation，都是由功能向量组合起来的。比如下面，这个representation 由功能向量 101，410， 411， 1399，以及还有没办法用功能向量组合的部分 e1。

![[Assets/Pasted image 20260303093506.png]]

我们给定一个句子，在第10层(假设)得到一个 representation h1。给定另一个句子，得到 h2。这样，我们可以输入 N (N可以是1000万这样大的数字)个句子，得到 N 个representation. 每一个 h 都是 v1....vk 的线性组合。所以每一个 h 都是功能向量的 weighted sum 或 线性组合。

![[Assets/Pasted image 20260303094236.png]]

接下来，我们需要找出这些功能向量，就要 <font color="orange">假设 e1...eN 是足够小的其他向量，越小越好。</font>
因此，我们需要找到一组功能向量，它要能够最小化这个 loss function。
$$
\sum_{n=1}^{N}||e_n||_2
$$

这样，我们很容易找到一个平凡的功能向量组合，可以让所有的 e 都为 0。这样，这些功能向量中，只有一个分量是非0，就退化成了一个 neuron 负责一个单一的事情。而实际上，我们一个功能向量是 neuron 的组合，多个 neuron 共同负责一个功能。

![[Assets/Pasted image 20260303100630.png]]

所以，我们还需要一个额外的假设。<font color="orange">每次选择的功能向量越少越好</font>。即，a 尽可能为 0。即：

![[Assets/Pasted image 20260303101142.png]]

上面要使得这两项最小，只需要使用 Sparse Auto-Encoder(SAE)的方法求解。也就是说，求解这个目标函数，需要训练一个 SAE。

# 3. 一「群」神经元

语言模型完成某一项任务的机制，语言模型完成某一项任务时，从输入到输出，经历了哪些事？

<font color="orange">「模型」</font>： 模型是指用一个比较简单的东西来代表另一个比较复杂的东西。
<font color="orange">「语言模型」</font>是模型，就是说它在模拟另外一个更复杂的东西，这个就是人类真正的语言。语言模型就是把人类真正的语言生成的过程，简化为做文字接龙，用Transformer 这个模型来模拟。

![](Assets/Pasted%20image%2020261215155003.png)

虽然 Transformer 语言模型已经是一个模型了，但是这个模型还是太复杂，复杂到我们无法解析, 不知道它在做什么。所以需要一个语言模型的模型来理解它。

![[Assets/Pasted image 20260303111014.png]]

一个模型要具备的特性是，它要比原来的实物要更简单，同时要保有原来实物的特征，叫做「faithfulness」。
## 抽取知识的模型

![[Assets/Pasted image 20260303135145.png]]

我们可以构建一个抽取知识的模型。

![[Assets/Pasted image 20260303140203.png]]

以第一个句子为例。它首先抽取主语 Taipei 101 进行处理，前面几层对主词进行处理，产生 representation. 根据主语和表语之间的关联性，会产生一个 Linear function. 将 representation 作为 Linear function 的输入，然后会产生一个输出做unembedding 的 transformation 之后就得到 Taipei.

更具体一点，“is located in”会产生一个矩阵 $W_l$ 和 一个向量 $b_l$。它们代表了一个Linear Function，将representation x 作为输入，计算 $y = W_lx + b_l$, 再做 unembedding，就得到了 Taipei。

如果把 “Taipei 101” 换成 "The space needle", x 就换了，但是 Linear Function 是固定的。我们就会得到 Seatle。

![[Assets/Pasted image 20260303140350.png]]


> [!tip] 关系的 Linear Function
> 上面的 Linear 是根据状语表示的关系生成的。如果改变代表关系的状语，把它改为 “has a height of ”，就会产生另一个Linear function, 用$W_h$, $b_h$表示。同样的 x 就会得到 Taipei 101 的高度508。
> <font color="orange">Linear Function 是由关系决定的，这个关系变了，产生的 Linear Function 就变了</font>。

![[Assets/Pasted image 20260303140628.png]]

这个模型就说明，语言模型抽取知识的时候，就是这样运作的。

> [!attention] 注意⚠️
> 这个模型跟我们之前讨论的大语言模型是不一样的，尤其在 Linear Function这一部分，语言模型的最后几个 Layer，无法用一个简单的 Linear Function 来表示。这个模型是专用的知识抽取模型。
> 
> 这个模型并没有说明 Linear Function 实际上长什么样子。只是知道 Linear Function 和状语表示的关系有关。Linear function 的参数还是需要我们实际求解的。所以，要准备一些训练资料，与机器学习训练是一样的概念。比如告诉他 “taipei 101” "is located in " "taipei"。有输入 x (Taipei 101)，有输出 y (Taipei)，它们是 Linear Function 的输入和输出，要解出 Linear Function 的参数 $W_l$ 和 $b_l$ 就不太困难了。用多个训练数据，就可以找出 Linear Function. 然后给它训练资料没有看过的地标，就可以找出推论结果。

![[Assets/Pasted image 20260303141542.png]]

然后对比答案，和原始模型的答案。这样就是找一个简单的模型，模拟原始模型的过程。
找到这样一个「语言模型」的「模型」，实际的用途是可以简化语言模型，让我们更容易理解背后运作的机制。并且可以帮助我们修改原本的语言模型，即简化模型上得到的结论可以真正用到语言模型上。

![](Assets/Pasted%20image%2020261215210818.png)

如果我们想把 Taipei 改成高雄 Kaosiung，直接在真正的语言模型中操作就很有难度。我们可以在简化模型上，假设输出是 Kaosiung, 反推需要的输入是 $x + \Delta x$ ,因为中间的函数是一个 Linear Function，给定一个输出，反推需要一个什么输入，是容易的。
但是 $\Delta x$ 是在简化模型上找出来的。我们把这个增量 $\Delta x$ 直接加到真正的语言模型的 representation 上，如果语言模型的输出也变成了 Kaosiung，那这个语言模型的模型就有用，这个模型上预测的结果，可以帮助我们修改真正的语言模型上的输出。

![[Assets/Pasted image 20260303142751.png]]

我们要构建「语言模型」的「模型」来研究原来语言模型的原理和行为。那么我们需要有系统化的方法构建「语言模型」的「模型」。

核心概念就是 <font color="#45ce6e">「prunning，模型剪枝」</font>，就是把语言模型中的一些 component 拿掉(某一个神经元或者某一个 self-attention)。一直 prunning，直到 prunning 以后的模型(模型的模型)一目了然为止。
prune 的时候，要确保关心任务的输入输出是没有改变的。prune 后的结果模型，通常叫做 <font color="#45ce6e">「Circuit」</font>。Circuit 就是语言模型的模型。

这个过程也类似于模型压缩的方法，<font color="#45ce6e">「network compression, 模型压缩」</font>，就是把一个比较大的类神经网络变成一个比较小的类神经网络。不同之处是，compress 希望各个维度上的任务都逼近原始模型。Prunning 构建模型的模型，只关心某个特定的任务(比如知识抽取)。

建立语言模型的模型的时候，即构建 Circuit 的时候，我们希望做非常大量的 pruning ，一直 prune 到人类能看懂，只用关心一个特定的非常局限的任务，把其他不相关的因素都 prune 掉。

## 让语言模型直接说出想法

![[Assets/Pasted image 20260303144331.png]]

<font color="#45ce6e">「Residual Connection」</font> : 语言模型的每一层 Layer, 我们都说，输入一个向量序列，经过一个 Layer， 得到一个输出的向量序列。这是一个简化说法。我们忽略一个重要步骤，就是 <font color="orange">「Residual Connection」. 意思就是每一层输出，都要加上原始的输入向量，才得到最终输出。这个过程就叫做 Residual Connection 残差连接.</font>

> [!tip] Residual Connection 说明
> 注意⚠️：这里的 Residual Connection 说的是 Transformer Layer 每一层算出来输出的 representation 会加上自己原始的输入向量。这一步发生在每一层 Transformer Layer 的输出，不是 Self-Attention Layer, 也不是 FFN，而是整层 Transformer Layer。

正常情况下，Transformer 的 Layer 与 Layer 之间的运作，是需要加上 Residual Connection 的. 如下：

![[Assets/Pasted image 20260303144630.png]]

左边的图和右边的图是一模一样的。并没有改变任何实际的运作。但是我们就换了一个思路看待这个问题。左图中，是输入做了一个转换。而右边，有一个residual stream 的高速公路， 把输入一路传递到输出，中间的每一层 Layer 都会加一点东西到输入里面。最终得到输出的 distribution. <font color="orange">这是 Transformer 多个Layer 真正的运行机制</font>。

最后一个 representation 经过 unembedding 通过一个 Linear Transformation (LM Head), 就得到最终 token 的 distribution. 最后一层输出的向量，相较于前面各层的向量，不过是每层加入一点东西。前面每层向量是否也可以额外增加一个 unembedding Layer，乘以 LM Head 矩阵，把这层的输出变成一个 token 的 distribution 呢？ 这样的做法就是 <font color="#45ce6e">「Logit Lens」</font>

![](Assets/Pasted%20image%2020261216004122.png)

有了 Residual Stream 的概念，对于一个layer做的事情，我们就可以有不同的角度看待问题。<font color="orange">现在我们的想法，就是加一点东西，到residual stream上面。</font>
一般我们讲神经元，是把前一个layer的输出向量的数值，集合起来，做weighted sum 变成一个神经元，得到一个输出的向量中的数值。

![[Assets/Pasted image 20260303150837.png]]

但是我们也可以反过来看待这个事。注意⚠️，这里的运作是完全一模一样的，并不会有任何改变。只是反过来看，整个思路会不一样。

> [!tip] 神经元换角度思考
> 我们可以说，<font color="orange">前一个向量某个维度上的值，乘上一个weight 以后，传输到下一层不同的维度上。</font>
> 
> ![[Assets/Pasted image 20260303151259.png]]
> <font color="red">注意，这只是一个概念上的理解，它并没有改变任何事情</font>
> 
> 其实，一个 Multi-Layer ，<font color="orange">多层的 Feed Forward 的network，可以看作是一个有 key, 有 value 的 attention. 前一层某向量映射到每个输出向量上乘上的每一个数值，就是 attention 的 weight，后面输出的向量的数值，就是一个 value。</font>


![[Assets/Pasted image 20260304062713.png]]

假设前一层，每一个的数值是 $k_1...k_D$。比如 $k_2$ 会接到下一层的每一个输出。$k_2$ 到下一层每一个输出，乘以对应的weight, 叫做 v2。kd，也对应到下一层每一个数值都有一个weight, 叫做vd。v2.....vD 都是向量。 

所以<font color="orange">蓝色的输出向量是前一层的每一个 k 乘以它对应的 v 向量, 即 weight 向量，然后再加起来</font>，即
$$
\sum_{i=1}^Dk_i\bf{v_i}
$$

![[Assets/Pasted image 20260304064106.png]]

我们在residual stream 上，每个位置都可以通过 logit lens，得到一个distribution。蓝色的向量，加入原始向量以后，改变了distribution.   而蓝色向量是通过一堆 $v_1...v_D$ 做 weighted sum 以后，集合起来的。那么我们也可以对 v 做unembedding，透过 logit lens，解析每一个类神经网络，想要输出什么东西，加入 residual stream.  加入这些 residual stream 的 $v2...v_D$ 等，都可以透过unembedding，转成一个 token distribution，它可能也代表了某些特定意思。

![[Assets/Pasted image 20260304070815.png]]

Logit Lens 方法，有一个问题，我们透过 umembedding 的方法，只能把一个representation 转换为一个 token。它代表预测下一个token. 表示看到一个输入，模型预测下一个token的时候，所产生的representation。<font color="orange">用Logit Lens无法解析出语言模型是如何看待输入的</font>。
所以，就有了另一个方法，叫做 <font color="#45ce6e">「patchscopes」</font>。

# 4. 特别注意

## Residual Connection 残差连接

Residual Connection 会发生在每一层的 Transformer Layer 中，每个 Transformer Layer 中要发生两次。
- 第一次是 Self-Attention Layer. 注意力计算完后，输出一排 representation，在送往 FFN 之前，要与原始输入的向量，做 Residual Connection.
- 第二次是 FFN. 所有 Feed Forward Layer 计算完成后，在最后一层做 Residual Connection。然后对最后一个 representation 做 unembedding。
注意⚠️：self-attention 中做残差连接的是输入的一排向量。FFN 中做残差的是第一次 self-attention 输出后做完第一次残差连接之后的向量，即 FFN 最初的输入向量。

> [!attention] 最后一层 Residual Connection
> 按照标准 Transformer 的计算逻辑，最后一排的所有 representation 都会进行 Residual Connection, 包括最后一个 Transformer block.
> - <font color="orange">中间的 Transformer Block</font>. 所有的 representation 都需要继续传递给下一层，作为下一层 self-attention 的输入。中间层的 Transformer Block 的所有 representation 必须都要做 Residual Connection.
> - <font color="orange">最后一层 Transformer Block</font>. 如果最后一层 Transformer Block 的输出仅用于预测下一个 token, 那么最后一层 Transformer Block 的 self-attention 输出的 representation 除了最后一个，其他的确实没什么用途。
>   
> <font color="deeppink">推理引擎理论上可以优化掉这些位置的 FFN 和 残差连接计算。</font>
> <font color="deeppink">在使用 KV Cache 的常规 Decode 阶段每个序列每轮通常只有一个新增 token 的 representation 需要经过各层 FFN 和 残差连接计算</font>
> <font color="lightblue">因此，从模型架构上讲，Residual Connection 所有位置都成立，即每层 Tranformer Block 的输出的那一排 representation 都要进行 Residual Connection, 包括最后一个。但从实际推理需求上讲，只需要最后一层 Transformer Block 的最后一个位置的最终输出结果。这是推理侧可以优化的空间。</font>

## FFN 权重矩阵

Self-Attention 处理的是整个输入的一排向量。但是 FFN 是处理 Self-Attention 输出的每一个向量，它的处理单位是单个向量。

FFN 也可以有多层。每一层处理，也就是让输入向量乘以一个权重矩阵。

一层中所有的向量乘上的是一个相同的权重矩阵，输出再进入下一层 Feed Forward Layer。这个权重矩阵中分量的值是通过训练得到的，这个权重矩阵是模型参数的一部分。

FFN 可以有多层 Feed Forward Layer, 每一层乘以的矩阵是不一样的。假设 FFN有两层，经过第一层 Layer1 的 representation 乘以 $W_1$, 然后输出经过 Layer2 时，乘以权重矩阵 $W_2$. 两层的权重矩阵 $W_1, W_2$ 不相同，但是 self-attention 输出的一排  represent 经过 Layer1 时，都是乘以固定的权重矩阵 $W_1$. 同样，Layer1 输出的 representation 经过 Layer2 时，也都是乘以固定的权重矩阵 $W_2$。以此类推。$W_1,W_2$ 都是通过训练得到的。

> [!attention] 模型架构与预训练
> 我们在设计模型的时候，FFN 有几层 Linear Layer(FFN中的一层 Feed Forward Layer 就是一个 Linear Layer)，每一层的权重矩阵的形状, 每个权重矩阵在 FFN 中参与计算的位置和顺序，这些都是在训练之前设计模型架构时就确定的。而各个权重矩阵中的具体数值是预训练所习得的。

注意⚠️：FFN 全部 Linear Layer 计算完之后，做的 Residual Connection 是 FFN 最初输入的那一排向量。就是 Self-Attention 输出的向量(它做完自己的 Residual Connection 之后的向量)。

## Transformer Block / Transformer Layer

在主流的 Decoder-Only Transformer 架构中，「一个 Transformer Block 指的就是一个 Transformer Layer」，这两个术语是等价的，通常可以互换使用。

一个 Transformer Block 包含两个主要的字层(Sub-Layer)，一个是 self-attention 子层，一个是 FFN 子层。

> Self-Attention 子层
> - Normalization
> - Multi-Head Self-Attention
> - Residual Connection

> FFN 子层
> - Normalization
> - Feed Forward Network
> - Residual Connection

> [!attention] Transformer 大模型的架构
> 假设一个大语言模型有 32 层 Transformer Layer, 就意味着它包含：
> - 32 个 Transformer Block
> - 32 个 Self-Attention 模块
> - 32 个 FFN 模块 (每个 FFN 中有多少 Linear Layer 或者 Feed Forward Layer, 由模型决定)
> - 64 次 Residual Connection 残差连接(每个 Transformer Layer 中，self-attention 完成时一次，FFN 完成时一次)

Transformer 中各层 block 都有自己独立的权重矩阵。
在每一层 Transformer Block 中,  每一层都有自己的 Self-Attention 和 FFN。意思就是，Self-Attention 中用到的权重矩阵和 FFN 中用到的权重矩阵，每一层都不一样，每一层都有自己的权重矩阵的数值，需要训练得到。