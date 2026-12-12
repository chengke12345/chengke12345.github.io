# 1. 输入 prompt 到输出下一个 token(输入到输出)

我们输入prompt后，经过语言模型，会产生下一个 token 的概率分布。语言模型就是一个函数 f, 输入是x ,输出就是f(x)

![[Assets/Pasted image 20260226223612.png]]

## S1: tokenization & token embedding

输入的句子，首先会进行<font color="orange">「tokenization」</font>, 被切成一个一个 token, 每个 token 对应到一个 ID 编号，即 token_id。
然后，我们把这些 token_ id 送进语言模型。第一个要跟这些 token_id 产生互动的，就是<font color="orange">「Embedding table」</font>。

![[Assets/Pasted image 20260226225801.png]]


> [!attention] Embedding Table
> <font color="orange">「Embedding Table」</font> : 是一个矩阵(Matrix)。
> - <font color="#45ce6e">row</font>: 矩阵每行(row)代表一个token。因此，矩阵有 vocabulary size 这么多行。比如 llama 的 vocabulary size 有128000个 token. 它的embedding table 就有128000个 row, 每个 row 对应一个 token。
> - <font color="#45ce6e">column</font>: 列的数目表示每个 token 把它转换为一个向量时，向量的维度(dimension)。column 上的数值就是该向量在在这个维度上的分量。

我们把 token_id 送入模型时，它会首先在 embedding table 中，找到 token_id对应的 row 在 Embedding Table 中的位置。这个 row 就是该 token_id 对应的向量。token 就从一个整数 id 对应到了一个向量。这个向量就叫做<font color="#eb4349">「token embedding」</font>, 或者简称<font color="#eb4349">「embedding」</font>。<font color="orange">每个 token 都会对应到一个自己的 embedding</font>。

Embedding Table 的是一个矩阵，<font color="deeppink">这个矩阵就是模型的参数</font>。我们说模型有数十亿数百亿的参数，每个参数都是一个数字。<font color="orange">这个 Embedding Table 矩阵里面的数字，就是参数的一部分</font>。
通常在一个模型里面，参数会以一个一个矩阵为单位存储起来。每组参数就是一个矩阵。

## S2: Layer 

![[Assets/Pasted image 20260226230739.png]]

「Layer」 : 完成向量化之后，就会进入模型中的第一个 Layer。

每一个 Layer 做的事情，都是把一排输入的向量，变成另外一排输出的向量。输入和输出的长度是一样的(比如输入是7个向量，输出也是7个向量)
每个layer里面有非常多参数，会有好几个矩阵，矩阵中的数值就代表这个 Layer 的参数。

每一个 token 的 embedding, 都会去看在它之前有什么样的输入。这个token embedding 会综合自己和在它之前，所有输入的 embedding，产生一个新的embedding。比如，图中729，就会综合540，123，123，产生一个新的embedding。

我们把直接查表 (Embedding Table) 后得到的 embedding 称为<font color="#45ce6e">「token embedding」</font>, 而把经过了 Layer 之后根据上下文生成的 embedding 叫做<font color="#45ce6e">「contextualized embedding」</font>. 这是考虑上下文以后的 embedding。 
有时候，layer 输出的向量也叫做 <font color="#45ce6e">「representation」</font>, 或者<font color="#45ce6e">「Hidden/Latent representation」</font>. 因为我们通常不会去看到这些 representation，因为通常关心的是最终输出的几率分布，所以这些 representation 是 Hidden/Latent 的。

所以，<font color="orange">Contextualization representation, Hidden representation, Latent representation, 都是同义词，指的都是同一个东西：「每个向量，再考虑它和它之前输入的向量之后，输出的那个向量。」</font>

![[Assets/Pasted image 20260226231922.png]]

模型里面会有很多 Layer。token embedding 通过第一个 Layer 产生一排向量，这排 Layer 会再进入第二个 Layer ，产生另外一排向量。第二个 Layer 里面也是一堆参数，存放在一堆矩阵中。

> [!tip] Layer
> 每个 Layer 做的事就是输入一排向量，然后它会考虑上下文，再输出另外一排长度一模一样的向量。

Layer1 的输出会作为输入给 Layer2， Layer 2 的输出会输入给 Layer3, 这样的过程会反复持续下去，假设模型有 L 层 Layer，就会通过 L 层 Layer 的处理，得到最后一排向量。

![[Assets/Pasted image 20260226231948.png]]


<font color="orange">「deep learning」</font> :  一个模型里，可能有多个layer, embedding要一层一层经过多个 Layer，得到最后一排(一层)的embedding。<font color="#45ce6e">多个 Layer 就叫做「deep learning 深度学习」</font>. deep learning 也就是 <font color="orange">「neural network 神经网络」。</font> 总之，有多个 Layer 就是 Deep Learning, 也就是 Neural Network。

为什么需要多层？简单说，就是像流水线一样，每一层处理一点事情，多个流水线合在一起就能完成很复杂的事情。
## S3： Unembedding

![[Assets/Pasted image 20260226232617.png]]

<font color="orange">「unembedding」</font> ：所有 Layer 跑完之后，我们得到最后的一排向量。我们把这一排向量的最后一个向量 embedding 拿出来,  假设它有 k 维，即 k 个数字。这个 k 维向量会被乘上一个 `V x K`  维的矩阵，得到一个 V 维的向量。V 是 vocabulary size。每一个维，代表一个 token 的分数，代表这个 token 接在输入句子后面的可能性。这个 V x K 的矩阵也是模型的一部分。这个矩阵里面的数字就是模型参数的一部分。这个矩阵叫做 <font color="#eb4346">「LM head」Language Model Head </font>，<font color="orange">因为它出现在整个语言模型的最后面, 所以它是整个语言模型的头</font>。

![[Assets/Pasted image 20260227004222.png]]

因为 k 维的向量中可以是任意数字，LM head 也是任意数字，V 中就可以是任意数字。这些数字可以正，可以是负，也并不一定要在 0～1 之间。所以，V 向量中的数字，不是概率，只是该位置 token 的一个分数。

<font color="#eb4346">V 这个输出向量有一个专门的名词，叫做 [Logit]</font>。

要真的得到几率，我们需要对 Logit 做一个操作，叫做 <font color="#45ce6e">「softmax」</font>.  它可以把Logit 转换为几率，即每一个向量中的分量变为介于0到1之间, 然后向量中所有数字的和是 1。这个操作叫做 <font color="#45ce6e">「归一化」</font>操作。

> [!example] softmax 简化过程说明
> 假设只有s1, s2, s3 三个token,  实际上可能有 128000个, 即 vocabulary size. 
> - 首先它会对 Logit 里面的每个数值，取 exponential 。s1, s2, s3 可能有正有负，取完之后，$e^{s_1}, e^{s_2}, e^{s_3}$就全部都是正的了。
> - 取完后，比较大的数值依然比较大，比较小的数值依然比较小。把他们全部加起来作为 M。用 M 当做分母, $e^{s_1}, e^{s_2}, e^{s_3}$做分子， 这样它们都介于0～1，并且加起来为 1。我们可以把它们当做概率来看。
> - 原则上，原来的数值大，转出来的“概率”就大。
> 
> softmax 出来的结果并不是真正的概率， 我们也没必要把它当作真实的概率。但我们不需要在这上面较真，只要不影响掷骰子就可以。事实上，<font color="orange">softmax不是模型的一部分</font>，模型只输出 Logit，我们完全可以套用一个其他的方法把它转成概率。softmax 只是其中一种归一化方法。
> 
> softmax 的结果不是真正的几率，它只是让接下来掷骰子的时候，方便操作而已。所以，softmax 可以有有各种变形。比如把 Logit 里面的数值，都除以一个 T，Temperature。T 越大，做完 softmax 之后，概率分布就会越平均。T 越小，该率就会越集中。通过控制 T，就可以控制有多少概率可以掷骰子出一些罕见的 token。
![[Assets/Pasted image 20260227005805.png]]

[unembedding] : 很多语言模型，或者类神经网络(比如llama和Gemma)，它的设计是<font color="#45ce6e">「首尾呼应， 以始为终」</font>，意思就是最后做乘法的 LM head 矩阵，都不是一组独立的参数， 他们都是把一开始拿来做 token_id 转换到 embedding 向量的 Embedding Table 矩阵当做 LM head。所以首尾使用的矩阵都是同一个东西，就是 Embedding Table. 现在大多数模型都采用这种方式。 

![[Assets/Pasted image 20260227010544.png]]

所以，语言模型输出的最后一排的向量中，最后一个向量, 跟 Embedding Table中的每一个 Embedding，做点积(dot product)。
<font color="#eb4e6e"> 每个 dot product 的计算结果是一个数值，本质上就是 Embedding Table 中的这个向量，和最后生成的向量之间的相似度</font> 。


> [!attention] unemdedding 的本质
> <font color="lightblue">unembedding 的过程，本质上是计算LLM最终的layer输出的那个embedding 跟每一个embedding table中的每一个token embedding的相似度。这个相似度就是用dot product 来表示的。我们要从vocabulary中选择一个token来接在未完成句子的后面。其实就是假设某个token的embedding，跟大语言模型输出的embedding越接近，这个token就会得到越高的几率。</font>

# 2. 每一层输出是什么


整体来讲，大概就是下面的步骤：
 
![[Assets/Pasted image 20260227145208.png]]


## 观察 representation

<font color="orange">「token embedding」</font> : 同样的 token, 在 Embedding Table 里面就有相同的embedding 向量。而意思相近的 token 就会有数值相近的 token embedding.所以，token embedding 中的数值不是乱给的。

![[Assets/Pasted image 20260227103702.png]]

<font color="orange">「相似度」</font> ：token embedding 之间的相似度，用 token embedding 之间的 「距离」描述。比如 apple, 可能就与 banana 和 orange 比较接近，因为他们都是水果，但是 apple 在另一个方向上，可能和 iPhone 比较接近。但是它可能和其他不相关的token就比较远了。

![[Assets/Pasted image 20260227104646.png]]

首先是在 embedding table 查找 ID 对应 embedding，只考虑 token 本身，即同样的 token 就会对应一模一样的 embedding(不考虑上下文)。

但是通过第一个 layer 以后，这些 token 就变成了考虑上下文的 contextualized embedding。例如， “果” ，在进入第一层 layer 以前，他们的embedding是一模一样的。经过第一层layer1之后，苹果的“果”对应的 embedding，就会开始不一样了，因为现在这个“果”已经不是单一 token, 而是考虑了上下文以后得到的一个Contextualized embedding.

![[Assets/Pasted image 20260227104803.png]]

所以苹果电脑的“苹果”的 embedding 和 可以吃的 “苹果” 的 embedding 在考虑上下文之后，他们的距离就比较远。而苹果电脑 和 苹果笔记本，在考虑上下文之后就会比较接近。

![[Assets/Pasted image 20260227105654.png]]

<font color="orange">「embedding 向量空间」</font> ：embedding 向量空间中的某些特定方向，可能有特定的含义。例如，cold 在某个方向上是"冷"，他们之间有一个距离。hot 在同样方向是是一个“热”， big 在这个方向上有一个 “大”. 这个方向上的的某个距离可能就表示中文的翻译。所以，就可以得到 ：

`Emb(冷) - Emb(cold) + Emb(small) = Emb(小)`

## 修改 representation

<font color="orange">「修改representation」</font> : 我们还可以通过修改 represtation 来研究，看看会发生什么事情。修改 representation 的方法，也叫做<font color="deeppink">「representation Engineering」，或者activation engieering, 或 Activation Steering</font>.

![](Assets/Pasted%20image%2020261210115225.png)

<font color="orange">「语言模型拒绝」 </font>： 语言模型会对某些任务进行拒绝，是因为，输入的文字，某一层 Layer 之后，产生了「导致拒绝请求的<u>成分</u>」假设这个拒绝的成分出现在第10层。

![[Assets/Pasted image 20260227150129.png]]

产生拒绝的成分，意思就是这个 representation 里面有包含产生拒绝的成分，也有其他的内容。

![[Assets/Pasted image 20260227150332.png]]

我们如何提取出导致模型拒绝的成分呢？(即，导致模型拒绝的向量)
我们通过平均值的方式

## 提取拒绝成分

给模型很多不同的请求，这些请求都会导致模型拒绝。然后把产生拒绝成分的第10层 representation 抽取出来。每个请求句子，产生的 10th representation 都有拒绝的成分，还有其他内容。然后把这些 representation 取平均，拒绝的成分平均后还是拒绝，其他的平均就可以得到其他平均。因此我们要把其他的平均部分给过滤掉。

![](Assets/Pasted%20image%2020260227150439.png)

然后，我们再提出一些模型不会拒绝的请求

![[Assets/Pasted image 20260227150929.png]]

同样把第 10 层抽取出来取平均，得到的就是其他的平均。拒绝的情况取得足够多，不拒绝的情况取得足够多，那么两种情况下，其他的平均就基本相等。
然后用拒绝的平均减去其他的平均，就把拒绝的成分提取出来了。拒绝的成分也就是一个表示拒绝的向量。

也就是说，我们会收集一大堆拒绝的状况，收集一大堆没拒绝的状况，然后都把它们的第 10 层拿出来。把拒绝状况的第 10 层全部平均起来，把没拒绝状况的第 10 层平均起来。然后相减，相减之后得到的向量就是拒绝的成分。

![[Assets/Pasted image 20260227151305.png]]

模型的 representation 看到这个向量的时候，它就会拒绝人类的请求。
得到这个拒绝向量，我们就可以操作模型。

![[Assets/Pasted image 20260227151533.png]]

本来让模型教我们机器学习，它不会拒绝，但是在第 10 层加上了拒绝向量，最终的输出就会拒绝我们的请求了。

> [!tip] 哪一层？抽盲盒
> 我们如何知道在哪一层可以抽出向量呢？我们无法知道。真实的做法就是每一层都试，看哪一层的效果最好，就是那一层。

加上拒绝向量，模型就会拒绝请求。而拒绝的情况，减去拒绝向量，模型就会正常工作。

![[Assets/Pasted image 20260227152012.png]]

拒绝成分只是一种。还有一些其他成分，比如：谄媚，严厉，幽默等。Anthropic 就在 claude 中提取出了谄媚的成分。

## Logit Lens 

<font color="orange">「Logit Lens」</font> : 语言模型的最后一层的最后一个向量，会做 unembedding，把它与LM head 相乘，得到 Logit 向量，它的每一维表示一个 token 出现的分数(不是概率)。
其实，我们可以对每一层都做 unembedding。这个做法就叫做 「Logit Lens」. 我们可以看到经过每一层后，LLM心里期待的下一个 Token 是什么。这样，我们就可以通过 Logit Lens 看到语言模型在每一层的思考过程。

![[Assets/Pasted image 20260227153205.png]]
![[Assets/Pasted image 20260227153223.png]]

我们可以看到representation在每一层的变化，这个过程可以想象成<font color="#45ce6e">「窥探语言模型」每一层的「思考过程」</font>。

# 3. 每一层内部如何运作

我们使用的是 <font color="#45ce6e">「Transformer」</font>的神经网络架构。不同神经网络架构里面，一个 Layer 做的事情是不一样的。我们这里看的是 Transformer 架构下，一个 Layer 里面发生了什么事情。

Transformer 架构下，一个 Layer 里面，还有 Layer. 

> [!info] Self-attention 和 FFN (Feed Forward Network) 
> - 在 Transformer 的一个 Layer 里会先有一个 <font color="#45ce6e">「self-attention Layer」</font>。有时候，就直接缩写成<font color="#45ce6e">「attention Layer」</font>。attention Layer, 输入几个向量，也会输出几个向量，输入跟输出的向量长度也是一样的。<font color="orange">一个 Layer 能够考虑上下文，靠的就是 attention layer 的力量</font>。attention layer 输出这一排向量。
> - 然后这排向量，每个向量会通过几个 Feed Forword 的 Layer。最终得到这个整个 Layer 的向量输出。这几个 Feed Forward 的 Layer, 叫做<font color="#45ce6e">「前馈网络，FFN，Feed Forward Network」</font>。
> 
><font color="#eb4349">所以一个 Transformer  Layer 里基本上做两个事，一个是 self-attention layer, 一个是 Forward Feed Network, FFN。</font>


<font color="red"><u>Transformer 的精华，就在 self-attention</u></font>。

## Self-Attention

self-attention 最著名的一篇文章就是2017年的 《attention is all you need》。

![](Assets/Pasted%20image%2020261210133648.png)

但是这篇文章的主题，<font color="red">不是发明 Attention, 而是拿掉 Attention 以外的东西</font>。这边文章是整个 <font color="red"><b>「AI 大模型领域的奠基之作」</b></font>。

![[Assets/Pasted image 20260227161128.png]]

Attention Layer : 先看第一层 Layer 里面的 Attention Layer. 第一层 Layer 会把 token embedding 当作输入, 然后它会根据输入产生另外一排 representation，同样的长度。

![[Assets/Pasted image 20260227161633.png]]

我们以最右边，对应到 “果” 这个 token 的 representation 是如何计算产生的。大方向上有两个步骤：

<font color="orange">STEP 1</font>: 首先寻找输入中，会影响「果」的意思的 Token。在这个例子中，「青」和「苹」，会影响「果」的意思。Attention 做的第一件事就是找出输入里面，哪些 Token 会影响我们现在在考虑的 Token 的意思。

<font color="orange">STEP 2</font>: 然后，把这些 Token 的信息和「果」这个 Token 的信息合在一起，就会得到新的意思，通过了attention 之后，模型就知道，这个「果」不是任何水果，它是苹果，而且是青色的。

#### token 相关度/影响力计算

寻找会影响「果」的 token。模型会把每一个输入的 Token 都拿去计算跟「果」token 之间的相关程度。相关程度是如何计算呢？

首先让「果」的 embedding 乘以一个 $W_q$ 矩阵, 就会得到另外一个向量。经过 $W_q$ 出来的向量，叫做<font color="#45ce6e">「query」</font>, “果” embedding 产生的 query 叫做「果q」。

其他 Token 会乘以一个另外一个矩阵 $W_k$,  分别得到一个 key 向量。每一个 token 都会和 $W_k$ 相乘，得到一个 key 向量。以「青」为例，得到向量「青k」。
然后把「青k」 和 「果q」 做点积 <font color="orange">dot product</font>，计算他们的相似程度。这个相似度，也可以说是 「青k」对 「果q」的影响力分数。

> [!info] 相似度计算说明
> 历史上出现过各式各样计算相似度的方法，甚至有人一度认为这个相似程度要训练另外一个 Neural Network 来计算。后来这些方法都消失在历史洪流中。现在剩下来最主流的方法，是最简单的方法，<font color="#eb4349">就是直接计算它们的 dot product</font>。
> <font color="orange">dot product 的结果是一个数值，这个数值越大，就表明 key 对应的 token 对 query对应的 token, 越有影响力</font>。

![[Assets/Pasted image 20260228101347.png]]

上面是对「青」这个 token 做了和「果」的相似度计算。然后对每一个 toke, 都会做和「果」token 一模一样的相似度计算。

![[Assets/Pasted image 20260228101406.png]]

#### 位置信息 positional embedding

我们生成「果q」和「青k」的时候，其实只考虑了它们的 token embedding，而并没有考虑上下文的问题，也就是没有考虑这两个 token 之间的距离(这里是说物理距离，即这两个 token 之间还隔有几个 token, 它们的位置关系)。

“两颗青苹果” 和 “青山绿水红苹果” 中 “青” 和 “果” 的 「青k」 和「果q」 是一样的。但是显然它们之间的影响是不一样的。所以，应该还要考虑 token 之间的距离或位置关系的。

位置关系的考虑，在类神经网络里有一种方法<font color="orange">「positional embedding」</font>， 它记录了输入的文字的每一个位置对应的一个向量。它也是一个 table，也是语言模型参数的一部分。也就是说，模型参数中，有专门代表位置的向量，第一个位置就有代表第一个位置的向量。第二个位置，就有代表第二位置的向量......这些位置信息的向量组合起来形成一个矩阵。这个矩阵也是模型参数的一部分。

所以每个 token 会加上(求和)代表其所在位置的向量，"两","颗","青","苹","果" 会分别加上代表其位置信息的向量 p1, p2, p3, p4, p5。所以现在，输入 attention 的 embedding 里面不是只包含 token 的意思，还包含了token 在第几个位置的位置信息。

![[Assets/Pasted image 20260228102822.png]]

这里的方法是一个早期的方法，目的是为了说明位置信息是需要被考虑的。现在更主流的处理位置信息的方法是 「RoPE」。


自己跟自己的影响力也会被计算。如果我们计算出来的 dot product 的值比较大，也就是这个 token 对 “果” 这个 token 的影响力比较大，比如 “青”。

> [!attention] attention weight
> 如果影响力分数比较大，我们就说，<font color="#eb4349">「“果” attend to  “青” 」</font>这个 Token ,<font color="#eb4349">「中文可以理解为“果” 这个token 专注于 “青” 这个 Token」</font>。
> dot product 算出的分数，叫做 <font color="#45ce6e">「attention weight, 注意力权重」</font>。

![[Assets/Pasted image 20260228103815.png]]

attention weight 有正有负，通常它会通过softmax，转换成一个近似几率分布，让所有的 attention weight 转化为介于 0～1 之间，然后全部加起来是1。

![[Assets/Pasted image 20260228103834.png]]

接着，每个 token 原来的 token embedding 乘以一个 $W_v$ 的矩阵，分别得到一个 value 向量 V，比如「青v」或 「果v」。
然后，我们让每个 token 归一化(经过 softmax 处理)后的 attention weight 乘该 token 的 V 向量。最后把这些 value向量加起来， 形成一个加权平均，<font color="#45ce6e">「weighted sum」</font> ，这是一个新的向量。（下图中彩色方块）

![[Assets/Pasted image 20260228104518.png]]

然后再把“果”最初的 token embedding 拿来，再加上这个加权平均后的向量weighted sum，这个过程叫做 <font color="#45ce6e">「Residual Connection, 残差连接」</font>, <font color="orange">简单说就是深度神经网络中，把某一层的输入直接加到这一层的输出上</font>。最后得到的向量，就是 attention layer 在 “果” 这个位置上对应输出的向量。

注意⚠️：这是 Transformer 架构中一层 Layer 中的 attention Layer 的输出结果。

#### Multi-Head attention

这是 attention 的一个基本操作。因为「影响」有很多不同面向。「青」对「果」有影响(颜色)。「两」 对「果」有另一个方面的影响(数量)。所以 attention 往往不止一组，有多组，叫做 <font color="#45ce6e">「Multi-head Attention」</font>.

<font color="orange">一组或者一个Attention</font> 指的就是中间使用的 $W_k, W_v, W_q$ 矩阵。这样的一组或一个 Attention 就是一个 head。

![[Assets/Pasted image 20260228105603.png]]

可能会有一组 attention 负责找某个 token 的形容词的(这里的$W_q, W_k$ 负责找「果」的形容词)，所以「两」对过没有什么影响力。但是另一个 attenion，它是专找数量的，那么就有另一组参数 $W_k^2, W_q^2, W_v^2$。经过不同的矩阵，得到的向量不同，所以，最终我们会得到不一样的 dot product 值。

所以，weights 权重矩阵($W_k, W_q, W_v$)不是只有一组。所以计算出来的 attention weights 也不只一组。

![[Assets/Pasted image 20260228110250.png]]

比如上面第一组 attention 算出来的一组 attention weights 说「青」和「苹」对「果」的影响很大(0.33 和0.55)，但是第 2 组 attention 算出来的第二组 attention weights 说明 「两」对「果」的影响才大(0.8)。

每一个或一组 attention，就是一个 head。通常一个self-attention 里面会有好多组 head。每一组 head, 都有一个自己 $W_v$矩阵。上面就是用了second attention 的 $W_k$矩阵，记为 $W_v^2$。然后又会得到另一组 value 向量，记为 value2。对这些value2 的向量再做加权平均，得到 seocond attention 输出的向量。

所以，每一组 attention 都会给我们一个向量。上面例子中，我们两个 head, 或者两个attention，得到两个向量。将这两个向量再和在一起, 再乘上另一个 $W_O$ 矩阵, 得到一个向量, 再和最初 token embedding 加起来(Residual Connection), 这样得到整个 self-attention 在“果” token 上最终输出的 representation.

![[Assets/Pasted image 20260228111211.png]]

整个流程输出的只是一个 token 在 self-attention 上对应一个 representation 的输出。<font color="orange">所以输入越长，运算量越大，所以处理长输入是很困难的</font>。

#### Causal Attention, 因果注意力机制

self-attention 在生成 token 对应的 representation 的时候，只会考虑 token 前面(左边的token)。

![[Assets/Pasted image 20260228111612.png]]

这种只考虑左边，只考虑前面的 attention, 叫做 <font color="#45ce6e">「Causal self-Attention」</font>。

通常，现在的语言模型就是采用 Causal Attention. 或者叫做 <font color="#45ce6e">「Masked self-Attention」</font>。中文翻译叫做 <font color="#eb4349">「因果自注意力机制」</font>
如果是输出Token要考虑整个输入序列中的Token，这就是 <font color="#eb4349">「双向自注意力机制，bidirectional self-attention」</font> 或者叫做 <font color="#eb4349">「完全注意力机制，full self-attention」</font>

> [!tip] Causal Attention 和 Full Attention
> <font color="orange">Full-Attention 可能会效果更好一点，因为一个token 不是只受左边的词汇影响，也可能会受右边词汇的影响，所以考虑完整上下文可能会更好。但是，Causal Attention 因果注意力机制，是兼顾效果与计算方便所产生的一种方式。语言模型生成句子的过程是 auto-regressive 的，auto-regressive 的设计使用 Causal Attention，计算就更加方便。</font>

## FFN, Feed Forward Network

通过了self-attention 之后，我们就需要通过 Feed-Forward Layer

![[Assets/Pasted image 20260228111921.png]]

feed forward layer这里假设两层，(Llama 4B, Llama 3B, Gemma 4B 都是两层)。事实上可以是任意多层，取决于模型架构。

通过 Feed Forward Layer 的意思就是，输入一个向量，让它乘以一个 weights 矩阵，用 W 表示。然后再加上一个向量 bias，用 b 表示，得到的还是一个向量，这个向量再通过一个函数，叫做 <font color="#45ce6e">「Activation Function」</font>。

比较流行的Activation Function 叫做<font color="#45ce6e">「ReLU(Rectified Linear Unit)</font>，它的操作简单，输入向量里小于0的分量设为0，大于0的分量不动。现在可以选择，不一定要使用 ReLU, 还有可能使用其他复杂一点的 Activation Function。

![[Assets/Pasted image 20260228112548.png]]

然后我们得到蓝色方块的向量，它其实是一个中间产物，再经过一个 Feed Forward Layer, 乘上一个矩阵 $W'$, 加上 $b'$, 通过 activation function, 最后得到输出的黄色方块向量。

其实feed forward的过程，本质上就是一个转换。

## 类神经网络

![[Assets/Pasted image 20260228112818.png]]

我们得到最终向量(蓝色方块)的分量 $y_1$ 的过程，就是一个矩阵乘法加上向量再通过一个activation function (ReLU), 得到 $y_1$, 
$$
y_1 = Activation(w_1x_1 + w_2x_2 + w_3x_3+b_1)
$$

这个过程,  从 $x_1, x_2, x_3$ 变到 $y_1$, 把它图像化为上面图片的下半部分，这个图像表达的计算过程，取一个名字叫做<font color="#45ce6e">「神经元(Neuron)」</font>。本质就是矩阵乘法操作。

同样的操作，在整个语言模型中反复出现，就是很多 Neuron 集合起来，就形成一个 <font color="#45ce6e">「neural network, 神经网络」</font>, 其实都只是矩阵运算而已。






