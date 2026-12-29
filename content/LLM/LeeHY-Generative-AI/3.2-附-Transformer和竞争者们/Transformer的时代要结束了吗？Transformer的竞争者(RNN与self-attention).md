每一个类神经网络架构都有存在的理由。

<b><u>▪︎ CNN 简单说明</u></b>
<font color="#45ce6e">「CNN」</font>：它是 Fully Connected 的 Feed Forward Network 的一个特例。我们把原来最 general 的fully connect feed forward network 做 receptive field，拿掉一些不需要的weight。做 parameter sharing, 让一些参数的数值变成一样的。就是 <font color="#45ce6e">「Convolutional Layer」</font>, 就是 <font color="#45ce6e">「CNN」</font>。

![[Assets/Pasted image 20260304111035.png]]

所以，Fully Connected Feed Forward Network 是一个更泛用的 Network 架构。而<font color="#45ce6e">CNN(Convolutional Neural Network )</font>是专门为影相设计的。
<font color="orange">CNN 存在的理由就是根据影像的特性，减少不必要的参数，避免 overfitting(过拟合)。用少量资料就可以训练类神经网络</font>。

<b><u>▪︎ Residual Connection 简单说明</u></b>
<font color="#45ce6e">「Residual Connection」</font> :  它是为了让更深的 Network 可以被训练好。为了让optimization 更加容易。

Transformer是一个比较大的架构，有非常多不同的变形。GPT2 使用的 Transformer 和 Llama 使用的 Transformer，虽然都叫 Transformer, 其实还是有很大差别。

![[Assets/Pasted image 20260304112616.png]]

Transformer Layer 里面其实包含两个神经网络层，一个是 self-attention layer, 一个是 FFN(Feed Forward Network) 或者 Feed Forward Layer。
<font color="deeppink">以下讨论的不是完整的一个 Transformer Layer, 而是讨论 Tranformer Layer 中的 self-attention layer</font>。

<font color="#45ce6e">「self-attention layer」</font> ：Transformer Layer 中的一个 Layer，叫做 Self-Attention Layer. self-attention layer 取代掉了之前的 RNN(LSTM). 之后的 Mamba 也有可能取代 self-attention。  

> [!attention] self-attention 取代 RNN(LSTM)
> 在 Self-Attention Layer 之前，大家比较常用的是 RNN 或 LSTM。下面要讨论 Self-Attention 如何取代 RNN 或 LSTM。之后，就会了解为什么其他架构如 Mamba 在未来也有可能取代 Self-Attention. 
> <font color="deeppink">其实, 目前 RNN 又在逐渐回归，而 Mamba 本质上就是 RNN。后面详细讨论</font>


![[Assets/Pasted image 20260304113201.png]]

不管是RNN，Mamba, 还是 self-attention, 他们要解决的问题，都是要输入一个vector sequence, 要输出另一个 vector sequence。输入一个 vector sequence，Layer 要把输入的向量序列做某种混合，产生另外一个 vector sequence。

<font color="orange">做语言模型的时候，每一个输出，都只能看左边，更之前的输入</font>。所以上面，输出 y1  的时候只考虑 x1，输出 y2 的时候，只考虑 x1, x2， 输出 y3 的时候，只考虑 x1, x2, x3， 以此类推，输出 yt 的时候，考虑 y1....yt。注意⚠️：语言模型会这样，其他应用不一定，可能把整个 input sequence 混合起来再输出 sequence。语言模型，就是每一个 y, 都只能看到左边比它更早出现的 x.

# 1. RNN

RNN 更像是一整群不同架构的代称。所以，我们可以加上一个 style，变成 RNN-style, RNN 流。

<font color="#45ce6e">「RNN-style」 </font>: RNN 就是把目前已经看到的输入 x, 全部混合起来，存放在hidden state 里面。输出的时候，根据 hidden state 就可以决定现在的输出。

![[Assets/Pasted image 20260304114354.png]]

RNN 广义的写法可以写成：
$$
\begin{gather}
H_t = f_A(H_{t-1})+f_B(x_t) \\
y_t = f_c(H_t)
\end{gather}
$$
$H_t$ 是 hidden state, 它可以是一个向量，也可以是一个矩阵。在第 t 个时间点的$H_t$ 是由前一个时间点 t-1 的 Hidden State，$H_{t-1}$ 和 现在输入的序列 $x_t$ 共同决定的。$H_{t-1}$ 通过一个函数 $f_A$,  再加上 $x_t$ 通过 $f_B$, 得到 $H_t$, $H_t$ 再通过 $f_C$ 得到 $y_t$。
这个过程中的 $f_A,f_B,f_C$ 是由我们自己设计的函数，通常里面有一些参数是需要通过训练数据，训练出来的。

![[Assets/Pasted image 20260304121321.png]]

它的过程就是，一开始有一个$H_0$，$x_1$ 通过$f_B$,  再加上$H_0$，得到$H_1$，$H_1$再通过$f_C$得到$y_1$ 。即 $H_1 = f_A(H_0) + f_B(x_t),\space y_1 = f_C(H_1)$。
然后，$x_2$ 通过 $f_B$,  再加上$H_1$，得到$H_2$，$H_2$再通过 $f_C$ 得到 $y_2$，以此类推。由于 $H_2$ 是由 $H_1$ 经过 $f_a$ 加上 $x_2$经过$f_b$得来的，所以生成 $y_2$ 的时候，已经考虑了$x_1$, $x_2$，这就是只关注前面的输入。 

最开始的 $H_0$ 是一个给定的向量，但它不一定是向量，也可以是一个很大的矩阵。所以，<font color="orange">Hidden State 可以是向量，也可以是矩阵</font>。后面的 H 都是生成的。

更泛化的写法，把 $f_A,f_B,f_C$ 加上一个下标 t , 代表$f_A,f_B,f_C$ 这三个函数并不是一成不变的。 这些函数可以随时间变化。 可以让这三个函数，跟输入 x 有关系，可以让 x 决定 $f_A,f_B,f_C$ 长什么样子。(图中输入向量 $x_2$ 决定 $f_{A,2}, f_{B,2}, f_{C,2}$ 长什么样子)。因为每个时间点输入的 x 都不一样，这三个函数就会随着时间变化而不同。

![[Assets/Pasted image 20260304122009.png]]

由于每个时间点输入的 x 都不一样，这三个函数就会随着时间变化而不同。这种跟时间相关的操作，可以让RNN有很好的性质。比如，假设要他遗忘过去，有新的开始，可以设计，假设输入的 x2 是一个换行符号，就让 $f_{A,2}$ 这个函数执行清除行为，把之前存放的数据清除掉。有比如，x2 是一个不重要的输入，可以让 $f_{B,s}$ 执行关闭操作，不让 x2 进入H2里面。

让 $f_A$ , $f_B$ , $f_C$ 跟输入有关，其实这就是 <font color="#45ce6e">「LSTM」</font>。 LSTM 和 GRU，这些有gate的RNN，就是让 $f_A$ , $f_B$ , $f_C$ 跟时间有关, 也就是跟输入有关。最简单的 RNN，其实实用度很低，多数人都是用 LSTM 和 GRU，也就是让 $f_A$ , $f_B$ , $f_C$ 跟 t 有关, t 就是一个 gate。所以 LSTM 中有三个 gate。 一个叫 input gate 对应到 $f_{B,t}$，一个叫 forget gate 对应到 $f_{A,t}$, 会决定模型要不要忘记前面的东西。一个 output gate 决定什么东西要输出，就是 $f_{C,t}$。

RNN-style 的处理，跟 AI Agent Memory 的处理，也有相似。

![[Assets/Pasted image 20260304123016.png]]

AI Agent 的 Memory 中，有三个模组，write, 决定哪些数据被写入记忆。reflection模组，对记忆进行整理分析，read模组决定哪些资讯被读入上下文。

![[Assets/Pasted image 20260304123402.png]]

RNN 的做法，H 就是我们的记忆，$f_B$ 就是书写的模组，$f_C$ 就是读取的模组，$f_a$ 就是 reflection, 决定记忆是否要有变化。

假设 network 已经训练好了，要使用它来 inference 产生一个句子的时候。
注意⚠️，LLM 除了 RNN 还有很多其他部分，比如 NLP Fully Connected Feed Forward Network, 下面只画出了RNN 相关一层。RNN 也不会只有一层，它有多层，图中画的就是把 Tranformer 中的 attention Layer 换成 RNN。

推理时，首先它有一个初始状态，H0， 输入第一个符号，\<BOS\>, Begin of Sentence. 产生 x1 向量, x1 让我们有 H1，H1 让我们有 y1, 然后输出一个字 “大”。然后做 auto-regressive, “大” 作为输入，产生X2，产生 H2，产生 y2,  再产生家。同样的步骤，就可以反复一直进行下去。

![[Assets/Pasted image 20260304131923.png]]

# 2. Self-Attention :  

输入是一个sequence, x1...xt，输入的每一个vector都乘以三个不同的Transform，制造出三个不同的向量，x1 就制造出 v1, k1, q1，x2 制造出 v2, k2, q2, 以此类推。

假设现在要计算 yt 的时候，就在 t 位置的输入 xt 产生的 qt，去跟每一个位置的 k 都算 inner product。用$\alpha_{t, x}$  来表示 qt 与每一个位置 kt 计算内积后的数值。这个 $\alpha$ 叫做 attention 的 weight，<u>注意⚠️，它不是类神经网络的参数</u>。

然后做一个softmax, 归一化操作，让它们的和变成 1，形成一个概率分布。然后再和每个 v 做 weighted sum。最后就得到 y。这就是 self-attention 做的事。
 
![[Assets/Pasted image 20260304134415.png]]

简化以后，我们就可以看到

![[Assets/Pasted image 20260304134713.png]]

<font color="deeppink">这就代表yt对 x1...xt 做 attention, 然后做weighted sum, 最后得到yt</font>。这就是 attention 的过程。

在 inference 的时候，attention的做法如下：

![[Assets/Pasted image 20260304135249.png]]

每一次，都要对前面所有的位置做 attention。

对比 RNN 和 attention，在 inference 时有什么不同。

![[Assets/Pasted image 20260304135616.png]]

对RNN来说，每一步的运算量都是固定的，对attention，输入越长越往后，运算量就越大。
从memory来说， RNN每次产生一个新的输出时，比如上面的 y6，只需要知道前一个时间点的 H 是什么，比如 H5，就能做运算。
而 attention 要产生 y6 时, 要知道前面 x1....x5 的所有信息。所以attention非常耗费内存。所以，input sequence 越长，attention 架构对memory的需求就越大。

## Self-Attention 的并行化优势与 GPU利用

> [!tip] Self-Attention 核心优势 
> <font color="orange">attention机制的真正的好处是，训练的时候，可以更容易并行化。输入的序列可以一次性计算出输出 token，一次性对比多个输出和正确答案的差异。更新模型参数效率极高。</font>

训练的基本步骤为。假设要教会模型输入 $\{z_1,z_2,...zt-1\}\to z_t$, , 
第一步是算出目前的答案，第二步，计算差异，第三步，最后再更新参数。

![[Assets/Pasted image 20260304141303.png]]

所以计算现有答案这件事越快，就可以越有效的更新参数，Transformer的厉害之处就在于它可以快速计算出现有答案。

假设我们要教语言模型一句话 “大家好，我是人工智能”。概念上，我们告诉语言模型，输入起始符号\<BOS\>，要输出“大”。输入起始符哈\<BOS\>跟“大”，要输出“家“.....这是概念上的做法。

![[Assets/Pasted image 20260304142014.png]]

Transformer 有更有效的预算方法。我们教模型的时候，会有一个完整的句子。比如要教模型说“大家好，我是「人工智能」”。实际的操作是把这个句子往右移动一格，最前面放\<BOS\>, 然后一次完整塞给语言模型，语言模型的 Transformer 架构可以并行一次输出所有位置的答案。我们可以一次计算对比所有生成答案和正确答案的差异。可以一次看这么多的差异，去更新参数。

![[Assets/Pasted image 20260304142454.png]]

所以，给它一个完整的句子，它可以平行计算出在每一个时间点(位置)，Transformer 要输出的下一个 Token 是什么。即，\<BOS\>后面输出哪一个token, “大”后面输出哪一个Token，“大家” 后面输出哪一个Token，等等。这一切是可以通过Transformer attention 架构被平行计算出来的。

上面所有的问好处是并行同时被计算出来的，而第一排是正确答案，通过对比差异去更新参数。上面每个位置都是并行处理的，所以一次可以对比这么多的差异去更新参数，这就大大提高了训练效率。

![[Assets/Pasted image 20260304143711.png]]

如上图
如果我们给 self-attention 一个完整的输入，给它一整个 sequence 的输入，不是一个一个token 做 auto-regressive 的情况下。self-attention 的计算步骤是。
输入一个完整 sequence, 里面的每一个token 会变成一个向量 $x_1...x_6$， 这6个向量可以平行产生，它们没有关联。然后做 self-attention, 也可以平行的生成 $y_1...y_6$, 因为 $y_1...y_6$ 的生成过程中没有任何相关性。所以 self-attention 可以平行输出，每一个时间点，要猜下一个符号时，它会输出的下一个Token是什么。

self-attention 真正的好处是，给一个完整输入，可以同时产生语言模型每一个时间点(位置)预测的下一个Token。self-attention 的并行计算(矩阵运算)，是非常 <font color="#45ce6e">「GPU friendly]」</font>的计算。是可以大幅利用 GPU 效能的计算。
Transformer 本质上就是一连串的矩阵运算。

![[Assets/Pasted image 20260304145256.png]]

绿色的是输入的 x1....x6 向量, 每一个 x 乘以一个 transformation, 得到每一个 x 的 query, key, 和value (q, k, v 向量)  
接下来，要计算 attention，要做 inner product 的计算。把 key 向量组成的矩阵(k)做转置，再乘以query(q)组成的矩阵。（如下图）。这样就能得到每个时间点(位置)的 q 和 k 两两之间的 attetention 值了。所以，<font color="orange">向量之间两两做inner product, 就可以看作两个矩阵直接相乘。</font>

由于我们假设只让后面的 token 可以 attend 到前面的 token, 所以有一些 inner product 我们是不需要的，我们可以直接对这些attention 补 0(计算出来的值，也不需要，直接设置为 0)。然后我们对这个矩阵做 softmax, 就可以得到 attention matrix。然后，再把这个attention matrix 乘以 由value vector组成的矩阵。就得到 y 的输出序列了。

![[Assets/Pasted image 20260304150614.png]]


> [!NOTE] Self-Attention 矩阵运算
> 从输入 x 到输出 y，都是矩阵运算。self-attention的运算过程统统都是矩阵运算，这是 GPU 喜欢的计算过程, 可以有效利用 GPU 的效能。

## RNN 无法并行计算

RNN 就没办法在训练的时候，有效利用 GPU 的效能。RNN 的计算过程没法做并行计算，它只能串行一个一个产生。假设训练时，给RNN一个完整输入，进入 RNN 之前的 $x_1...x_6$ 可以并行计算出来，但是 RNN 本身是没办法并行计算的

![](Assets/Pasted%20image%2020261228145920.png)

输入x1 才能产生H1，有了H1才能有 H2， 以此类推。所以要计算H6，必须把前面 H1....H5 都计算出来以后才能计算 H6。这是 GPU 最讨厌这样的状态，它必须要等待前面的状态算完，没有办法发挥并行化的优势。<font color="orange">所有加速GPU的方法，都是想办法减少 GPU 的等待。</font>
如果要让 $y_1...y_6$ 一次产生，就必须把 $H_1....H_6$ 都算出来以后，才能把$y_1...y_6$ 都算出来。而计算 $H_1....H_6$ 是没有办法并行计算的，它是一个串行的步骤。

self-attention 与 RNN 的对比如下：

![[Assets/Pasted image 20260304151838.png]]

在 inference 阶段，使用模型产生序列的时候，self-attention 的计算量和内存需求会随序列长度增加而增加，增加的时间复杂度是$O(n^2)$ ，而 RNN 计算量和内存的需求是固定的。
self-attention 的优势在训练阶段，容易并行化，发挥 GPU 的并行计算能力。

所以， <font color="#eb4349">Self-Attention 对比 RNN 的优势是容易并行化计算，能够充分利用 GPU 能力。而 RNN 的劣势是难以并行化</font>。
所以，<font color="#45ce6e">工业界选择了self-attention, 加快训练速度</font>。

# 3. RNN 到 Linear Attention (数学推导)

self-attention在处理长的输入，在 inference 的时候，就会比较不利。但是今天，我们使用模型，需要处理长的 sequence。今天的语言模型都需要处理非常长的输入，比如做RAG(网络上搜寻资料)， AI Agent(多轮对话)，语音影像等。所以，我们需要有效处理长 sequence 的方法。

所以，现在人们又开始研究 RNN，看看有没有办法对他做并行化。

数学推导过程如下
$$\begin{gather}
H_t = f_{A,t}(H_{t-1}) + f_{B,t}(X_t)\\
y_t = f_{C,t}(H_t)
\end{gather}
$$
我们首先把H1....Ht, 先列出来:

$$\begin{gather}
H_1 = f_{A,1}(H_0) + f_{B,1}(x_1) \\
H_2 = f_{A,2}(H_1) + f_{B,2}(x_2) \\
H_3 = f_{A,3}(H_2) + f_{B,3}(x_3) \\
......\\
H_t = f_{A,t}(H_{t-1}) + f_{B,t}(x_t) \\
\end{gather}
$$

计算 H1 的时候需要H0，计算H2的时候，需要 H1，这样看上去，无法做并行计算。

我们 **假设 $f_{A,1}(H_0) = 0$**, 假设这是一个 0 矩阵。然后我们得到 $H_1 = f_{A,1}(H_0) + f_{B,1}(x_1) = f_{B,1}(x_1)$
然后把$H_2$ 中需要$H_1$的部分，带进去，展开，如下所示：

![[Assets/Pasted image 20260305185945.png]]

我们可以把 $H_1 ... H_n$ 都展开，让他们彼此不要有依赖(dependency)。
但是我们依然无法做并行化，比如到 Ht 的时候，它需要做一连串的函数调用，比如，x1 要经过 $f_{B,1}$，经过 $f_{A,2}$, 经过 $f_{A,3}$.......经过$f_{A,t}$, 这个过程是依赖时间序列的，也就是说，后一个函数调用必须等待前一个函数调用完成才可以进行，所以没法并行化。

但是，这些被连续调用的函数，都是$f_{A,t}$,  既然是它造成的问题，我们是否可以直接拿掉呢？
我们直接把RNN中的$f_{A,t}$拿掉，即把<font color="orange"> reflection的部分拿掉。</font>就变成了下面这样

![[Assets/Pasted image 20260305190850.png]]

所以计算Ht, 就是把 $x_1....x_t$ 过 $f_{b,t}$ 以后，再加起来。

$H_t$可以是任何东西，我们假设$H_t$是一个 d x d 的矩阵。那么 $f_{B,t}(x_t)$也得是一个矩阵，这样他们才能做相加操作，我们把  $f_{B,t}(x_t)$ 用 $D_t$ 来表示。因此上面的式子，就可以简化为下面这样。

![[Assets/Pasted image 20260305192528.png]]

我们再做一下简化，把 $f_{C,t}(H_t) = H_tq_t$  , 也就是假设 $f_{C,t}(H_t)$ 这个函数就是 $H_t$ 和一个向量 $q_t$ 相乘。$q_t$ 是输入$x_t$乘以一个矩阵 $W_Q$得到。可以看成 $x_t$ 乘以一个矩阵 $W_Q$ , 得到向量 $q_t$,  $q_t$再乘以memory里面的东西 $H_t$ 得到最终输出 $y_t$。即：
$y_t = H_tW_Qx_t$ 

![[Assets/Pasted image 20260305192442.png]]

其实，还可以进一步简化：我们可以把 $D_t$ 写成 $v_t$ 乘以 $k_t^T$（转置）。v 和 k 分别是两个向量。v 向量乘以 k 向量的转置，展开就是矩阵。而 $v_t$ 和 $k_t$是和 $x_t$
有关的。$v_t = W_vx_t, k_t = W_kx_t$ , $W_v, W_k$ 与上面的$W_Q$ 一样都是一个矩阵。然后我们把所有的 $D_t$ 都置换掉。

![[Assets/Pasted image 20260305193539.png]]

<font color="red">！！！这个就是 attention ！！！</font>
上面是先做 $v_tk_t^T$ 先算出来，再乘以 $q_t$。我们也可以先算 $k_t^Tq_t$ 再乘以 $v_t$。$k_t^Tq_t$ 中，$k_t$ 和 $q_t$ 都是向量，并且维度相同。因此，$k_t$ 的转置和 $q_t$ 相乘，得到的就是一组标量数值 $\alpha_{t,1}...\alpha_{t,t}$，这就类似于 attention weight。这个式子就变成了对$v_1...v_t$ 的向量做 weighted sum。这就是 attention 计算。

但是，和 self-attention 相比，少了一个过程，就是 <font color="#45ce6e">「softmax」</font>。self-attention 计算时，在计算出 attention weight 的值之后，要做一个归一化的 softmax 操作。然后 softmax 之后的 attention weight 再和 $v_t$ 向量做加权求和。

![[Assets/Pasted image 20260304162814.png]]


> [!attention] Linear Attention
> self-attention 少了softmax ，我们将它称为 <font color="#45ce6e">「Linear Attention」</font>。Linear Attention 就是广义的 RNN 拿掉 Reflection。 
> 注意⚠️：Linear Attention 是在 RNN 上做了两处假设：① $H_0$ 是一个 0 矩阵。② 不考虑 Reflection 的部分，把 $f_{A,t}$ 函数全部拿掉。

![[Assets/Pasted image 20260304163340.png]]

Linear Attention 这样的 RNN，它的好处就是，inference 的时候，它像 RNN (固定计算量，固定内存)。训练的时候，就把它展开，当做 Transformer 来训练。它本质上就是 Transformer 少了softmax，完全可以使用 Transformer 平行化的方法，来直接加速训练的过程。
<font color="#eb4349">「Linear Attention 训练的时候是self-attention, inference 的时候，是RNN」</font>。

![[Assets/Pasted image 20260304164211.png]]

我们再解析一下， $D_t$ 写成 $v_t$ 乘以 $k_t^T$ , 让 $f_{B,t}(x_t) = v_tk_t^T$, 为什么可以这样写，这里进一步解释一下。
做 Linear Attention 时，我们需要算出 q, k, v. 假设 $q_t$, $k_t$ 是 d 维向量，v 是 d‘ 维向量(v 可以不和 k, q 同维, 假设 $q_t$ 是 3 x 1, $k_t$ 是 5 x 1 也不影响计算，$v_tk_t^T$ 就是 3 x 5 )。

![[Assets/Pasted image 20260305200830.png]]

我们在做 $H_t = H_{t-1} + v_tk_t^T$ 的时候，就是在更新 memory, H。  $v_tk_t^T$ 本身是一个矩阵，这个矩阵由 d‘ x 1 的向量 v，与 1 x d 的向量相乘, 结果是 d' x d 的矩阵。矩阵中的每一个列的数值，都是 v 向量的倍数，倍数对应于 k 中的一个数值。比如第一列就是 $k_{t,1}v_t$, 第二列就是 $k_{t,2}v_t$， ..... 其中 $k_{t,d}$ 就是向量 k 中的数值。
注意⚠️：这里描述的是从 $H_{t-1}$ 更新到 $H_t$ , 所以 $v_t$ 是指在 t 位置上的 $x_t$ 产生的 v 向量。
这样来看，相加操作，就像 $v_t$ 代表要写入更新 $H_{t-1}$ 的内容，$k_t$ 代表要写入的位置，即为 0 就表示不写入该列，大于 0 就表示要更新 H 在这一列的内容，$k_t$ 越大代表要更新这个记忆的权重越大。

然后输出 $y_t$: 
![[Assets/Pasted image 20260305202618.png]]

输出就是把 $H_t$ 乘上 $q_t$，得到 $y_t$。$H_t$ 的每一个column代表不同的信息，由 k 来决定把信息 v，加到 $H_t$ 的哪些地方，加上去的权重多大。q 就是把信息，从 column 中取出来， 它决定要取 $H_t$ 中的哪个 column。
这就是 Linear Attention.

# 4. Linear Attention 赢不过 Self-Attention 

![[Assets/Pasted image 20260304165652.png]]

对于 RNN 而言，H 的记忆大小是有限的。但是 Transformer 的 attention, 可以attend 到 最开始的 token, 理论上需要 attend 多长就可以 attend多长，它可以有无限的记忆。

![[Assets/Pasted image 20260304170145.png]]

假设让 $k_1$ 第一个数值为1，后面都为0，就是把 $v_1$ 写到 H 的第一个 column。$k_2$ 是第二个数值为1，就是把 $v_2$ 写到 H 的第 2 个 column, 以此类推。最多可以存放 d 个相互不受干扰，独立的 v。再有更多的 v 就要重叠起来了，也就是这种情况下，k 中有不止一个数值大于0。<font color="orange">这样存放信息就会出现相互干扰</font>。

所以，RNN 能够存储的记忆有限是非常直观的，但其实 Transformer 能存储的信息也是有限的。

![[Assets/Pasted image 20260305214002.png]]

假设q 和 k 的 dimension 用 d 表示。如果我们输入 sequence 不长，即 t <= d 的状态。我们完全可以设计出一组 k, 让 memory 之间不会冲突。如果我们要取出 v2, 即第二个时间点的信息。只要 q 设置成第二维度为1。只跟第二个位置算出来的 attention 是 1， 其他位置的 attention 都是0. 就可以把v2原封不动取出来。
但这是 t <= d 的情况，如果d > t, 比如我们向量的维度是4096，但是我们输入的token 有100万个。

![[Assets/Pasted image 20260305215445.png]]

这种情况下，我们的 qt 跟 k2 是一模一样的，也就是说跟k2计算 inner product 得到的是1。 但是 t > d, 在 xt 序列中，存在某一个 k' ，它跟 qt 做inner product的时候，算出来的值大于0。这时候，我们取出来的信息，就是不同位置的weighted sum. 这时候，记忆就开始错乱了。

所以，Linear Attention 存储的记忆有上限，self-attention 存储的记忆也有上限。它们本质上是一样的东西，他们之间的差距就只是是 softmax 而已。

Linear Attention 的问题是记忆永不改变，$H_t = H_{t-1} + f_{B,t}(x_t)$ 。每次 $x_t$ 通过 $f_{B,t}$ ，输入 $H_{t-1}$ 变成 $H_t$ 之后，就不会改变了。这样就造成模型永远不会遗忘，输入的东西就永远输入了，不会改变。
softmax 就可以可以做到记忆的改变。softmax 的过程，可以根据输入，重要的程度，让记忆的权重发生改变。

> [!example] Softmax
> ![[Assets/Pasted image 20260305220757.png]]
> 例如，一个 sequence 计算出来的 attention weight 值是0.6, 1, 0.4。attention 值是 1 就是很重要的事，所以归一化 Softmax 操作之后，就是 0.45 的概率。但是另一个 sequence, 同样是计算出来的 attention weight 是 1， 但是这个时候出现了 attention weight 是 2 的位置，说明有更重要的事情虽然同样是 1，经过 Softmax 之后，就是 0.17。 
> Softmax 考虑的不是单个 attention weight 的值大小。整个 sequence 中的所有 attention weights 是会被 Softmax 共同考虑的。 所有 attention 之间是会互相影响的，本来有一件很重要的事情，如果出现一个更重要的事情，原本重要的事情就变得不那么重要了。所以一个事情的重要程度是相对于其他事情而言的。
> 这一点，通过 Softmax 就可以处理。但是 Linear Attention 记忆是不会改变的，它没有 Softmax 的过程。

# 5. Retention Network(RetNet)

之前为了并行化，我们把reflection丢掉了，现在把 reflection 的机制加回来。Linear Attention, 我们加上reflection, 可以让它具备逐渐遗忘的功能。


![[Assets/Pasted image 20260305221035.png]]

所以，有一个network，叫做 <font color="#45ce6e">「Retention Network(RetNet)」</font>。它就是在 $H_{t-1}$前面乘上一个常数项 $\gamma$ (0-1), 可以让记忆逐渐被淡忘。 在inference的过程，和Training 的过程，都会有相应的改变.

![[Assets/Pasted image 20260305221446.png]]

但是仅仅加入 $\gamma$ 是不够的，每件事情都会被淡忘，我们希望模型，有些事可以牢记，有些事可以淡忘。 所以有了 RetNet 的更进级的版本，叫做 <font color="#45ce6e">「gated retention」</font>。把$\gamma$ 改为 $\gamma_t$ ,也就是它可以随时间改变。

![[Assets/Pasted image 20260305222014.png]]

$\gamma_t$ 的数值就是把 $x_t$ 乘上一个矩阵 $W_{\gamma}$, 再过一个 sigmoid，让它的输出在 0～1 之间。$W_{\gamma}$ 是神经网络的参数，需要被训练出来。也就是模型决定，什么东西被记得，什么东西被遗忘。

这样训练和推理的时候也要相应改变

![[Assets/Pasted image 20260305222526.png]]

所以 Gated attention 就是在 $H_{t-1}$ 和 $H_t$ 之间，乘以一个 $\gamma_t$, 这个  $\gamma_t$ 是训练出来的，每个 t 都不一样, 让模型来决定什么东西该被记得，什么东西该被遗忘。有可能出现一个“换行符”，就进入一个新的段落， $\gamma_t$ 就趋近于零，就可以把过去的数据清空。

训练时，需要把这个过程展开回 self-attention 的样子。在本来的 q, k, v 之外，还要多计算一个 $\gamma$，如上图所示。所以在某一个 attention 就要考虑之前所有的$\gamma$, 即 $a_{t,i}\gamma_{i+1}\gamma_{i+2}...\gamma_t$. 就是改变了以前 attention weight 的计算，但是也不会影响训练时的并行化过程。

# 6. 其他 Linear Attention 变体设计

RetNet 和 Gated RetNet 的方法添加的 reflection 都太简单了。有个稍微复杂点的方法，设计一个矩阵 $G_t$,  它回和 $H_{t-1}$ 做 element wise 的相乘。这样就可以操作 $H_{t-1}$ 里面的每一个 memory 要被记得还是要被遗忘。

但是，如果 $G_t$ 没有做一些特别的限定的话，就没有办法展开回 attention 了，训练时就有可能遇到无法加速的问题。如果 $G_t$ 可以写成 $G_t=e_ts_t^T$ 的形式，即一个乘以另一个向量得到一个矩阵的形式。这样子的 reflection 就可以写回 self-attention 的样子。后来实操过程中，发现 $e_t$ 直接设置成一个都是 1 的向量就好，不用单独训练。这和单独训练出来的效果没有大的差异。

![](Assets/Pasted%20image%2020261229191212.png)

$G_t=1s_t^T$ 的物理意义如上图右边所示。$G_t$ 矩阵的每一行都是 $s_t^T$ , 每一列的数值都是一样的，某一列数值具体是多少，取决于 $s_t^T$ 中该分量的数值是多少。
当把 $G_t$ 这样的矩阵和 $H_{t-1}$ 做 element wise 的相乘的时候，它代表的意思是，假设 $s_t^T$ 的第一个分量为 0，就代表要把 $H_{t-1}$ 中的第一列的记忆抹去。第二个分量为 1，就代表把 $H_{t-1}$ 中的第二列记忆保留，第三个分量为 0.1 就代表把 $H_{t-1}$ 中的第三列记忆减弱。
所以 $G_t$ 就是把 $H_t$ 里面每一列(就是每个向量) 的信息，决定要「保留」，「抹去」，还是「减弱」。

现在类似的设计，即各种 RNN 变 Linear Attention，然后设计 Reflection 的方式，非常多。下面这些都可以看成的广义的 Recurrent Neural Network(RNN)

![](Assets/Pasted%20image%2020261229192408.png)

这里 $S_t$ 就是我们前面讨论的 $H_t$, 只不过它用了不同的符号，$O_t$ 就是我们前面的 $y_t$ 代表输出。
可以看到所有这些 network 架构的设计都是 Hidden State 前面做的事再加上点什么得到新的 Hidden State, 新的 Hidden State 再做点什么就得到这个位置的输出 $O_t$。
上面红框中的内容，是比较重要的几个架构。注意⚠️：这些都是广义 RNN 下的 Linear Attention 的具体设计。这里就出现了 「Mamba」 和 「Mamba-2」。Mamba 有一些并行化的问题。演进到第二代 Mamba-2 几乎和我们前面讨论的 Gated Retention Network 是一样的.
Mamba 是第一个可以略微跑过 Self-Attention 的 RNN。Linear Attention 架构的设计，最大的目的就是要在 inference 推理时提供加速。Mamba 提供了强劲的加速, 推理吞吐量上 Mamba 好于 Transformer 的，所以它可以在推理的时候提供良好的加速性能。

![](Assets/Pasted%20image%2020261229193733.png)

<font color="#eb4349">DeltaNet 和 Gated DeltaNet(GDN) 是现在比较流行的优化方向</font>。 
# 7. DeltaNet

$$
H_t = H_{t-1}(I - \beta_tk_tk_t^T) + \beta_tv_tk_t^T
$$

注意⚠️：下图中的 $\beta_k$ 写错了，应该是 $\beta_t$. 

原始情况下，$H_t = H_{t-1} + v_tk_t^T$ , DeltaNet 的思想是，要把一些信息加到在 memory 里面，但是 memory 里面本来可能就存放了一些信息，它要做的事情就是先把原来的一些信息去除掉。所以，它根据 $k_t^T$ 看具体要放向量 $v_t$ 到哪些列($k_i^T$ 为 >1 的位置，$v_t$ 就在这个位置一列保留，否则这一列就为 0)，然后把本来存放在 $H_{t-1}$ 中的那些列的信息去除掉。

![](Assets/Pasted%20image%2020261229225313.png)

它先去计算一下，本来 $k_t$ 要去放置的那些列里面存了什么v, 所以 $v_{t,old} = H_{t-1}k_t$ 。 $v_{t,old}$ 就是原来存在 $H_{t-1}$ 里面的向量，如果要用 $k_t$ 写入的话，原来的那个向量长什么样子。
>注意⚠️：这里式子中没有 $k_i$ 没有转置。因为这里需要把 $k_i$ 中为 1 的那一列取出来, 这里要注意一下矩阵计算的技巧。 

然后先减掉 $v_{t,old}$ 然后再把新的信息 $v_t$ 加进去($k_t^T$ 确定的是位置)。所以这个过程就是遗忘的过程，本来要把信息放在 memory 的某个地方，先把 memory 清空，然后再放入新的信息。

然后前后都乘以一个 $\beta$ 表示不是完全清空，根据一定权重决定清空和加入的程度，这个 $\beta$ 也是由模型自己决定的。

然后把 $v_{t,old}$ 用 $H_{t-1}k_t$  替换。把前面两项提取出来 $H_{t-1}$我们就可以得到图上顶部，最开始的式子。

## DeltaNet 看作 Gradient Descent

![](Assets/Pasted%20image%2020261229232830.png)

但是，我们也可以把后面两项合并起来提取共同项，就可以得到：$H_t = H_{t-1} - \beta_t(H_{t-1}k_t-v_t)k_t^T$，有人提出，这是 Gradient Descent ，$H_{t-1}$ 是 memory, 但是这里把它当作参数来看。$H_t$ 是 update 以后的参数，$H_{t-1}$ 是 update 之前的参数，$\beta_t$ 是 learning rate. $\beta_t$ 后面的那部分，就是 gradient。

它是
$$
\begin{aligned}
L_t(H) = \frac12 ||Hk_t-v_t||^2 \\
\nabla Lt(H_{t-1}) 
\end{aligned}
$$
这个 Loss Function 损失函数的 gradient。把 H 当参数，对它算 gradient, 正好就是上面红色底线的式子。这个 Loss Function 的含义是 $Hk_t$ 从 H 中取出 $k_t$ 中的那个向量要和 $v_t$ 越接近越好。所以更新 H 就是用 $k_t$ 抽取向量和 $v_t$ 越接近越好。直观意思就是说，更新后我们 $k_t$ 从 $H_t$ 中可以完整的把 $v_t$ 抽取出来，也就是原来的记忆抹除越干净越好。

这样的思路，原来 Linear Attention 的 $H_t = H_{t-1} + v_tk_t^T$ 也可以看作 Gradient Descent, 只是 $L_t$ 不一样。用这个方法有人就发明了 「Titans」，它的想法是有一个memory, 它相关参数在模型一边做 inference 一边会改变。其他它用的就是 DeltaNet 的概念。



