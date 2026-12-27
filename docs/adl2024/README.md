# Applied Deep Learning 2024


## 课程说明

- **课程名称**：深度学习之应用 2024 版 (Applied Deep Learning 2024)
- **公开课组织**：台湾大学资讯工程系
- **官网地址**：https://www.csie.ntu.edu.tw/~miulab/f113-adl/
- Youtube 地址：https://www.youtube.com/playlist?list=PLOAQYZPRn2V6kQfY453CIakozNGR_gQdA
- 课程 PPT:
	- [Course Logistics](https://note.cyub.vip/slides/adl2024/240904_Course.pdf)
	- [Introduction](https://note.cyub.vip/slides/adl2024/240904_Introduction.pdf)
	- [**实践**：Dev Infra & Tooling](https://colab.research.google.com/drive/1yoyDg3411OyddX5fPGomtGe3_0Kz77qT?usp=drive_link)
	- [Neural Network Basics](https://note.cyub.vip/slides/adl2024/240904_NNBasics.pdf)
	- [Backpropagation for Optimization](https://note.cyub.vip/slides/adl2024/240904_Backprop.pdf)
	- [Sequence Modeling:Language Modeling & Recurrent Neural Networks](https://note.cyub.vip/slides/adl2024/240911_SeqModel.pdf)
	- [Attention Mechanism](https://note.cyub.vip/slides/adl2024/240911_Attention.pdf)
	- [**实践**： NLPer的一生](https://note.cyub.vip/slides/adl2024/w2-ProjLife.pdf)
	- [Word Embeddings](https://note.cyub.vip/slides/adl2024/220929_WordEmbeddings.pdf)
	- [Transformer](https://note.cyub.vip/slides/adl2024/240911_Transformer.pdf)
	- [Tokenization](https://note.cyub.vip/slides/adl2024/240918_Tokenization.pdf)
	- [BERT:Bidirectional Encoder Representations from Transformers](https://note.cyub.vip/slides/adl2024/240918_BERT.pdf)
	- [BERT Variants](https://note.cyub.vip/slides/adl2024/240918_BERTVariants.pdf)
	- [**实践**: NLPer的底层逻辑](https://note.cyub.vip/slides/adl2024/w3-UnderlyLogic.pdf)
	- [NLG Decoding](https://note.cyub.vip/slides/adl2024/240925_NLG.pdf)
	- [Prompt-Based Learning](https://note.cyub.vip/slides/adl2024/241009_PromptLearning.pdf)
	- [**实践**：Large Language Model Basics and MoE Architecture](https://note.cyub.vip/slides/adl2024/w4-LLMBasicsMOE.pdf)
	- [LLM Adaptation](https://note.cyub.vip/slides/adl2024/241016_Adaptation.pdf)
	- [**实践**：Large Language Model Lora Training](https://note.cyub.vip/slides/adl2024/w5-LoRA.pdf)
	- [Conversational Modeling](https://note.cyub.vip/slides/adl2024/241030_ConvAI.pdf)
	- [Retrieval-Augmented Generation (RAG)](https://note.cyub.vip/slides/adl2024/241120_RAG.pdf)
	- [Beyond Supervised Learning](https://note.cyub.vip/slides/adl2024/241127_BeyondSL.pdf)
	- [**实践**：Large Language Model Inference and Eval](https://note.cyub.vip/slides/adl2024/w6-LLMInferenceEval.pdf)
	- [Language Agents](https://note.cyub.vip/slides/adl2024/241204_LangAgent.pdf)
	- [Issues and Development in PLMs: Fairness, Safety, Alignment, Factuality, Multimodality](https://note.cyub.vip/slides/adl2024/241211_Issues.pdf)

## 如何训练一个模型?

### 训练即寻找一个函数

 所谓训练（training），本质上就是学习一个函数（function）。各种应用都可以映射为 " 输入（input）—输出（output）" 形式的函数关系。无论是语音识别、手写识别、天气预报，还是玩电子游戏（video games），均可提取出相应的输入与期望的输出。

 因此，只要能够收集大量成对的输入与输出数据（pair data），即可借助机器学习的方法，让机器自动学习并找出该函数。这就是机器学习的基本概念。
![](https://static.cyub.vip/images/202508/machine_learning_find_function.png)

### 机器学习总体框架

训练旨在根据观测数据选出最优函数；测试 (testing) 旨在利用所学函数进行标签预测 (predict)。

![](https://static.cyub.vip/images/202508/machine-learning-framework.png)

#### 训练流程

![](https://static.cyub.vip/images/202508/traning-procedure-outline.png)

训练过程是机器学习中最为复杂的环节。训练流程（training procedure）包含若干需要首先考虑的关键要素，可归纳为以下三个步骤。

 ##### 步骤一：模型

 首先要确定模型的形式。所谓模型，即对可能的函数集合（hypothesis function set）的定义。如前所述，若函数定义得非常复杂，则其所能容纳的函数数量就较多——例如设定为 " 五次方以内均可考虑 "，则候选函数的数量会非常庞大；反之，若仅允许线性方程，则候选函数的数量就较少。

 因此，如何设定模型，实际上就是如何设定所包含的函数集合。

 ##### 步骤二：好函数的定义

 第二步较为抽象：什么才是 " 好的函数 "？在训练过程中，目标是寻找一个好的函数，那么就需要回答——怎样才算 " 好 "、好到何种程度？换言之，需要明确 " 好 " 的定义标准。

 在定义了 " 好 " 的准则之后，接下来便是如何选择：哪一个函数是好的（good）？哪一个函数又是其中最优的？

 ##### 步骤三：优化

 第三步通常称为优化（optimization），即最佳化——寻找那个最优的函数。

## 什么是模型？

### 分类问题

分类问题 (Classification Task) 是机器学习中最基本的任务之一，其共同特点是：最终的输出是一个类别。例如情感分析（Sentiment Analysis）需要判断一个句子是正面还是负面；语音识别需要判断一段信号属于哪一个音素（phoneme）；手写数字辨识需要判断图像是哪一个数字（digit）。这些都属于分类问题。

分类问题可进一步分为两类：

- **二分类（binary classification）**：类别只有两个。例如只区分 " 正面/负面 "，即要求输出 yes 或 no。
- **多分类（multi-class classification）**：类别多于两个。例如音素有数百乃至数千种可能，数字有 0 至 9 共十类。此时需要判断输入究竟属于 class A、class B 还是 class C。实际应用中，多分类问题更为常见。

### 输入、输出与标签

对于一个分类任务，目标是要学习一个函数（function）。设输入数据为 $x$，输出标签为 $y$。以物体类别判断为例：输入 $x$ 是物体本身（可以是一张图像或一句话），输出 $y$ 则是其类别（class），又称标签（label）。

$$
f(x) = y \Longrightarrow f:R^n \to R^m
$$

上面公式中假设输入数据 $x$ 是 大小 $n$ 的向量，类别 $y$ 是大小 $m$ 的向量。$f(x)$ 可以看作从 $n$ 维空间到 $m$ 维空间的映射，其中：

- $n$：输入对象的维度；
- $m$：输出对象的维度，即可能的类别数。

### 数据的向量化与 One-Hot 编码

要将数据转化为向量，最直观的方法如下:

- **图像**：以手写数字辨识为例，一幅 $16×16$ 的图像可表示为一个 $256$ 维向量，每个维度对应一个像素：该像素有颜色记为 $1$，否则记为 $0$。于是每一幅图像都可以转化为一个 $256$ 维的输入向量。

- **标签**：由于数字共有 10 种（0–9），标签用 10 维向量表示。若数字为 1，则在表示 1 的那个维度记为 1、其余为 0；若为 2，则在表示 2 的维度记为 1、其余为 0。这种编码方式称为 **one-hot 编码（one-hot encoding）**，即在整条向量中只有一个维度的值为 1（"hot"），其余均为 0。

- **文本**：若输入是一个词（例如 love），可先准备一个词典（dictionary），设词典含 1000 个词，则用 1000 维向量表示。根据 love 在词典中的位置，令对应维度的值为 1、其余为 0，同样是 one-hot 编码，其维度等于词典的大小。

类似地，情感分析若需区分正面、负面与中立（neutral）三类，则标签用三维向量表示，正面时对应维度为 1。

下图分别是手写数字分类向量化过程：

![手写数字分类向量化过程](https://static.cyub.vip/images/202508/vector-represention-example1.png)

下图分别是文本分类向量化过程：

![文本分类向量化过程](https://static.cyub.vip/images/202508/vector-represention-example2.png)

### 单个神经元的模型

单个神经元的架构：神经元接收一个 $n$ 维输入向量，对其进行一次**加权求和（weighted sum）**——即 $x_1·w_1 + x_2·w_2 + \cdots$，再加上偏置（bias）$b$，得到 $z$；随后将 $z$ 送入**激活函数（activation function）**，将其压缩到 $0$ 到 $1$ 之间，输出为 $y$。

因此，一个神经元所完成的工作就是：对输入做加权求和、压缩到 0–1、再输出给下一层。

![](https://static.cyub.vip/images/202508/a-single-neuron.png)

#### 偏置的含义

![](https://static.cyub.vip/images/202508/why-bias.png)

偏置 $b$ 可以理解为权重向量多出来的一个维度——它对应的输入恒为 1，即一个 " 常开 " 的特征（always-on feature）。$b$ 的作用在于提供一个先验（prior）：它决定了输入要产生多大的差异才能使输出 y 超过某个阈值（threshold）。举例来说，如果希望大部分输入的输出都能超过 0.5，那么仅靠加权求和往往难以做到；而若预设 $b$ 约为 0.4 或 0.5，加权求和的结果就很容易超过 0.5。因此偏置相当于为 $z$ 设置了一个初始偏移，模型在学习过程中可以调整这个阈值。

#### 神经元的数学表示

![](https://static.cyub.vip/images/202508/model-param-a-single-neuron.png)

单个神经元的公式为：

$$
y = \sigma(w^Tx + b)
$$

其中 $w$ 为权重向量，$w^T$ 为其转置，$x$ 为输入向量，$b$ 为偏置，$\sigma$ 为激活函数。由于 $x$ 来自上一层，因此只需调整 $w$ 与 $b$ 即可得到不同的输出 $y$，这就是神经元被视作 " 简单函数 " 的原因。

使用单个神经元，我们可以实现判断一个手写数字是不是 $2$ ：

![](https://static.cyub.vip/images/202508/a-single-neuron-2.png)

使用一层神经元可以判断手写数字是什么：

![](https://static.cyub.vip/images/202508/a-layer-neurons.png)

### 单层感知器的局限

![](https://static.cyub.vip/images/202508/a-layer-neurons-perceptron.png)

单层模型中的这些神经元称为**感知器（perceptron）**。单层感知器确实可以完成分类任务，但效果往往不佳，原因在于其表达能力有限。

对于单个神经元而言，它仅对输入特征做一次加权求和、再压缩输出，就要据此判断类别，这本身是困难的。更重要的是，判断 " 是否为 2" 与判断 " 是否为 1" 所依据的信息彼此独立——它们虽然使用相同的 $n$ 维向量，却各自独立地运算，彼此之间不共享任何权重。而实际上，若能共享其他神经元已提取的信息，判断往往可以更准确。例如当模型已高度确信图像是 2 时，" 是否为 7" 的判断就应当相应削弱。

从几何角度看，一个神经元对应一个线性分界面（" 坡面 "）。调整权重 $w$ 可以改变该坡面的位置、方向与陡峭程度；输入点落在坡面的哪一侧，就决定了输出偏正还是偏负。因此单个感知器本质上只能做**线性**划分，表达能力有限。

![](https://static.cyub.vip/images/202508/a-layer-neurons-perceptron2.png)

这一点可以用 XOR（异或）问题直观说明：当数据点（黑点与白点）呈 XOR 分布时，单一直线无法将其分开。OR 与 AND 都可以用一次简单操作实现，但 XOR 无法仅靠一次简单操作完成——通常需要将其分解为 (a AND NOT b) OR (NOT a AND b)，即组合 AND、OR、NOT 多个操作才能实现。这说明：单一感知器只能完成一次简单操作，而复杂的数据分布需要通过组合多个简单操作来拟合。

### 多层感知器与深度模型

![](https://static.cyub.vip/images/202508/multi-layer-perceptron.png)

若能组合多个简单操作，就能拟合复杂的输出，正如生产线上由简单工序组合出复杂产品一样。单层感知器由于没有进行组合，无法拟合复杂情形；因此需要**多层感知器（multi-layer perceptron）**：在完成第一次简单操作之后再进行更多次操作，使前一层神经元的信息在后一层得以融合，从而形成更复杂的表达能力。其中每一层内部的神经元仍然保持简单，这正是 " 由简单函数组合出复杂函数 " 的深度学习基本思想。

这些中间层的神经元称为**隐藏单元（hidden unit）**——它们的输入与输出并不直接暴露在最终的输出中，模型也并未直接指定其应学习的函数形式。

#### 表达能力的几何直觉

从三维几何出发：单个神经元对应一个坡面；将两个坡面反向夹合，可以形成山脊状的 **ridge**；再组合多个 ridge，即可形成凸起的 **bump**。层数越多，能够刻画的黑白点分布就越复杂。这些 bump 的大小、高低、胖瘦均可由权重参数调节。但参数过多也可能带来问题：模型可能去拟合数据中的噪声点，反而降低泛化能力，因此参数过多时也需要更多的数据来约束参数，防止其 " 学偏 "。

总之，层数越多，模型能表示的情境与分布就越复杂，也越能逼近复杂的函数。虽然每一层的函数仍然简单，但叠加的层数越多，整体就越复杂。所谓深度学习，就是叠加了很多层的模型：只要层数超过一层（两层即可），即可称为深度模型；只有一层则是普通的 MLP。在 " 深度学习 " 一词出现之前，人们只能训练出一层网络，超过一层在计算上难以实现。
![](https://static.cyub.vip/images/202508/multi-layer-perceptron2.png)

下图是全连接前馈神经网络：

![深度神经网络-全连接前馈神经网络](https://static.cyub.vip/images/202508/dnn.png)

> [!note] " 深度学习 " 一词的由来
> 一个有趣的历史小故事解释了 " 深度学习 " 这一名称的由来。类神经网络本是机器学习方法中的一种（当时还有 SVM 等方法），但早期由于数据不足、算力有限，其效果一直不及其他方法，导致相关研究者的论文常因 " 看到神经网络就认为效果很差 " 而被直接拒绝。因此，当研究者最终通过堆叠更多层取得了很好的效果时，为了避免评审者因刻板印象而拒绝，他们为这种方法取了新名字——" 深度学习（deep learning）/深度神经网络（deep neural network）"。评审者起初以为是新方法而认真阅读，最终发现其实就是神经网络，但此时良好的效果已不会因刻板印象而被埋没。因此，" 深度学习 " 与 " 类神经网络 " 本质上是同一个意思，两个名称并存只是为扭转 " 神经网络效果不佳 " 这一历史印象。

### 符号约定（Notation）

考虑从第 l−1 层到第 l 层的节点：

- $a$：神经元的输出，即经过激活函数之后的结果。其上标表示层数、下标表示该层内的节点序号。例如 $a_i^l$ 表示第 $l$ 层第 $i$ 个神经元的输出。整层的输出记为一个向量 $a^l$，其维度为 $N_l$（该层神经元个数）。
- $w_{ij}^l$：第 $l−1$ 层到第 $l$ 层之间、从神经元 $j$ 到神经元 $i$ 的权重。整层权重构成一个 $N_{l-1}\times N_{l}$ 的矩阵 $W^l$。
- $b_i^l$：第 $l$ 层第 $i$ 个神经元的偏置；整层偏置构成向量 $b^l$。
- $z_i^l$：第 $l$ 层第 $i$ 个神经元在进入激活函数之前的加权和，即 $z = weighted sum$ 的结果；进入激活函数之后才得到 $a$。整层的 $z$ 记为向量 $z^l$。

![](https://static.cyub.vip/images/202508/notation.png)

![](https://static.cyub.vip/images/202508/notation1.png)

![](https://static.cyub.vip/images/202508/notation2.png)

![](https://static.cyub.vip/images/202508/notation3.png)

#### 层与层之间的关系

由 $a$ 到 $z$ 的变换即加权求和：

$$
z^l = W^l·a^{l-1} + b^l
$$

再由 $z$ 到 $a$ 只需经过激活函数：

$$
a^l = \sigma({z^l})
$$

因此，层与层之间的关系可以概括为：

$$
a^l = \sigma(w^l\cdot a^{l-1} + b^l)
$$

这正是神经网络的一般形式。当网络包含多层时（如 layer 1、layer 2、…），最终的输出 $y$ 实际上是由多个 $W$ 与 $b$ 复合而成：

$$
y = \sigma(W^L\cdot \sigma(W^{L-1}\cdot\ \cdots \sigma(w^1\cdot x + b^1 ) \ \cdots + b^{L-1}) + b^L)
$$

层数越多，被乘入的权重矩阵 $W$ 就越多，模型可拟合的函数就越复杂；相应地，模型的表达能力越强，但需要训练的参数也越多。

![](https://static.cyub.vip/images/202508/layer-relation.png)

![](https://static.cyub.vip/images/202508/layer-relation2.png)

![](https://static.cyub.vip/images/202508/layer-relation3.png)


![](https://static.cyub.vip/images/202508/layer-relation4.png)
#### 神经网络形式化

![](https://static.cyub.vip/images/202508/neural-network-formulation.png)

![](https://static.cyub.vip/images/202508/neural-network-formulation2.png)

#### 激活函数

除了将输出压缩到 0–1 的 sigmoid 之外，还有：

- **tanh（hyperbolic tangent）**：将输出压缩到 −1 到 1 之间；
- **ReLU**：输出大于等于 0 的数值，即对负值置零，避免传出的值过小；
- 此外还有布尔型（输出取 −1 或 1）、线性等不同形式。

选择哪种激活函数会影响模型的性能，但目前并无确定的准则（guideline），通常需要结合任务进行尝试。


![](https://static.cyub.vip/images/202508/activation-function.png)

![](https://static.cyub.vip/images/202508/activation-function2.png)


![](https://static.cyub.vip/images/202508/activation-function3.png)



##### 为何必须使用非线性激活函数


![](https://static.cyub.vip/images/202508/activation-function4.png)

在深度模型中，**非线性（nonlinear）** 这一性质至关重要。原因在于：网络的每一层本质上是"输入乘矩阵 $W$，再经激活函数"。若所有激活函数都是线性的，那么多个线性的矩阵相乘可以合并为单一矩阵——多层的线性变换与单层线性变换等价，多层结构便失去了意义，还会浪费成倍的参数。

因此，只有在层间引入非线性激活函数，深层模型的表达能力才得以真正体现，从而能够拟合 XOR 这类非线性可分的情形；否则模型始终只能进行线性（"切直线"）的划分。由于现实数据的分布往往十分复杂，只有借助非线性赋予模型更强的表达能力，才能以弯曲的边界去划分数据。
## Backpropagation 效率地计算大量参数

### 符号说明

| 符号         | 含义                                              | 说明                                                          |
| ---------- | ----------------------------------------------- | ----------------------------------------------------------- |
| $a_i^l$    | output of a neuron                              | 第 $l$ 层第 $i$ 个神经元的激活输出，是经过激活函数之后的输出，$a$ 是激活 actviation 的首字母 |
| $a^l$      | output vector of a layer                        | 第 $l$ 层所有神经元的输出组成的向量                                        |
| $z_i^l$    | input of activation functiion                   | 第 $l$ 层第 $i$ 个神经元的加权输入（又叫 pre-activation），作为激活函数的输入         |
| $z^l$      | input vector of activation function for a layer | 第 $l$ 层所有神经元的加权值，作为第 $z$ 层激活函数的输入                           |
| $w_{ij}^l$ | a weight                                        | 第 $l-1$ 层的第 $j$ 个神经元到第 $l$ 层 $i$ 个神经元的权重                    |
| $w^l$      | a weight matrix                                 | 第 $l$ 层的所有权重构成的矩阵                                           |
| $b_i^l$    | a bias                                          | 第 $l$ 层第 $i$ 的神经元的偏置                                        |
| $b^l$      | a bias vector                                   | 第 $l$ 层所有神经元的偏置组成的向量                                        |
| $L$ | number of layers | 网络总层数，第$L$层是输出层 |
| $N_l$ | number of neurons in layer $l$ | 第$l$层的神经元数量，$z^l$、$a^l$的长度为$N_l$ |
| $z^L$ | input vector of the output layer | 输出层的加权输入向量，即$l=L$时的$z^l$，长度为$N_L$ |
| $y$ | output of the network | 网络最终输出向量，$y=a^L=\sigma(z^L)$ |
| $\delta_i^l$ | error term of the $i$-th neuron in layer $l$ | 第$l$层第$i$个神经元的误差项，$\delta_i^l=\frac{\partial C}{\partial z_i^l}$，是一个标量 |
| $\delta^l$ | vector of error terms in layer $l$ | 第$l$层所有误差项组成的向量，$\delta^l=[\delta_1^l,\ldots,\delta_{N_l}^l]^T$ |

### 神经元输出

下图是从第 $l-1$层的$a$到第$l$层$z$的关系，其中$l-1$层有$N_{l-1}$个节点 (node)，第$l$层有$n_l$ 个节点：

![](https://static.cyub.vip/images/202508/td_az1.png)

如果将上面得到 $z$放入到激活函数中将会得到从$z$到$a$ 的结果：

![](https://static.cyub.vip/images/202508/td_az2.png)

上面两个输出整合在一起，构成第 $l$ 层神经元输出：

![](https://static.cyub.vip/images/202508/td_az3.png)

### 神经网络表达式

![](https://static.cyub.vip/images/202508/nnf1.png)

$$
\begin{aligned}
& a^1 = \sigma(W^1x + b^1)\\
& a^2 = \sigma(W^2a^1 + b^2)\\
& \cdots\\
&y = a^L = \sigma(W^La^{L-1}  + b^L)\\
\end{aligned}
$$

从上面关系可以看出 $a^1$ 可以计算出$a^2$，最终计算出$a^L$.按照这个顺序依次带入公式中，我们可以得到：

$$
\mathbf{y} = f(\mathbf{x}) = \sigma(W^L\cdots\sigma(W^2\sigma(W^1\mathbf{x} + b^1) + b^2)\cdots + b^L)
$$

上面公式中 $\mathbf{x}$是输入向量，$\mathbf{y}$ 是输出向量。

![](https://static.cyub.vip/images/202508/nnf2.png)

### 损失函数

评估一个拟合函数的好坏，应该是函数预测值极大地近似真实值，即：

$$
f(x;\theta) \sim \hat{y}
$$

其中：

- $\hat{y}$是真实值，注意 MSE 中 $\hat{y}$ 一般表示的是预测值
- $f(x;\theta)$ 表示拟合参数为 $\theta$ 时的预测函数，若是神经网络输出，表示的**输入为 x**、**网络权重和偏置为 θ** 时的预测函数。

将上面表达式转换成数学公式：

$$
\|\hat{y} - f(x;\theta)\|  \approx 0
$$

从而我们可以定一个损失函数：

$$
C(\theta) = \sum_{k}\|\hat{y}_k - f(x_k;\theta)\|
$$

### 神经网络的梯度下降法

![](https://static.cyub.vip/images/202508/nnf3.png)

$$
\mathbf{y} = f(\mathbf{x}) = \sigma(W^L\cdots\sigma(W^2\sigma(W^1\mathbf{x} + b^1) + b^2)\cdots + b^L)
$$

$$
\theta = \{W^1, b^1, W^2, b^2, \cdots,W^L, b^L\}
$$

$$
W^l = \begin{bmatrix} w_{11}^l & w_{12}^l & \cdots  \\ w_{21}^l & w_{22}^l & \cdots \\ \vdots & \vdots & \ddots &  \\ w_{{N_l}1}^l & w_{{N_l}2}^l & \cdots  \\ \end{bmatrix}\quad
b^l = \begin{bmatrix}  \vdots \\ b_{i}^l  \\ \vdots \end{bmatrix}\quad(第i层有N_i个节点)
$$

$$
\nabla C(\theta) = \begin{bmatrix}  \vdots \\ \frac{\partial C(\theta)}{\partial w_{ij}^l}  \\ \vdots \\ \frac{\partial C(\theta)}{\partial b_i^j} \end{bmatrix}
$$

#### 链式法则

```mermaid
graph LR
    w((w)) -->|f| x((x)) -->|f| y((y))-->|f| z((z))
```

考虑上面的神经网络网络，$w$神经元的微小变动 $\Delta w$，经过激活函数$f$后，会影响$x$神经元的输入 (带来了变动$\Delta x$)，依次传递，最终影响$z$ 的结果。这个变动带来级联反应可以如下表示：

$$
\Delta w \to \Delta x \to \Delta y \to \Delta z
$$

这个其实就是链式法则。我们可以 $w$想象成带有旋钮的机器，我们调整旋钮时候可以改变$w$的输出，当我们扭动旋钮时候，$w$ 机器输出变化了$\Delta w$，依次...,具体描述参见[[链式法则#如何理解链式法则？]]

让我们来计算 $z$关于$w$ 的偏微分，根据链式法则有：

$$
\begin{aligned}
\frac{\partial z}{\partial w} 
&= \frac{\partial z}{\partial y}\frac{\partial y}{\partial x}\frac{\partial x}{\partial w}\\\\
&= f'(y)f'(x)f'(w)\\\\
&= f'(f(f(w)))f'(f(w))f'(w)
\end{aligned}
$$

当我们计算 $z$关于$w$的偏微分时候，可以看到我们先计算出$z$关于$y$的偏微分，再接着计算出$y$关于$x$ 的偏移$\cdots$,最后得出结果。这个计算过程跟变量输入传递过程相反，这就是反向传播（back propagation)。

![](https://static.cyub.vip/images/202508/nnf4.png)

#### 损失函数关于某个权重的偏导

让我们来计算损失函数 $C(\theta)$关于第$l-1$层第$j$个神经元到第$l$层第$i$个神经元的权重$w_{ij}^l$的偏导。由于难以直接计算出这个偏导，但考虑到$w_{ij}^l$变动会影响$z_i^l$ 的变动，根据上面介绍的链式法则，我们得出下面公式：

$$
\frac{\partial(\theta)}{\partial w_{ij}^l} = \frac{\partial C(\theta)}{\partial z_i^l}{\frac{\partial z_i^l}{\partial w_{ij}^l}}
$$

![](https://static.cyub.vip/images/202508/bp1.png)

##### z 对 w 的偏微分

接下来我们先来计算 $z$对$w$的偏微分$\frac{\partial z_i^l}{\partial w_{ij}^l}$，先考虑$l>1$（即上一层$l-i$ 不是输入层）的情况：

![](https://static.cyub.vip/images/202508/bp2.png)

$$
\begin{aligned}
&Z^l = W^lA^{l-i} + B^l \quad{（此时为向量形式，用大写符号表示更直观)}\\ 
&\Downarrow \\
& z_i^l = \sum_jw_{ij}^laj^{l-1} + b_i^j\\
&\Downarrow \\
&\frac{\partial z_i^l}{\partial w_{ij}^l} = a_j^{l-1}
\end{aligned}
$$

接下来考虑 $l=1$时情况，此时$l-1$ 层是输入层：

![](https://static.cyub.vip/images/202508/bp3.png)

那么最终 $z$对$w$ 的偏微分：
![](https://static.cyub.vip/images/202508/bp4.png)

$$
\frac{\partial z_i^l}{\partial w_{ij}^l} = 
\begin{cases}
a_j^{l-1}, \quad l > 1 \\
x_j, \quad l = 1
\end{cases}
$$

##### 计算误差项 $\delta i$

$$
\frac{\partial(\theta)}{\partial w_{ij}^l} = \boxed{\frac{\partial C(\theta)}{\partial z_i^l}}{\frac{\partial z_i^l}{\partial w_{ij}^l}}
$$

接下来我们计算剩余的 $\frac{\partial C(\theta)}{\partial z_i^l}$,这里我们引入符号$\delta i^l$来表示这个偏微分，也就是说它表示的是损失函数$C(\theta)$对第$l$层第$i$层神经元的加权输入$z_i^l$ 的偏微分,也叫做误差项。

$$
\delta i^l = \frac{\partial C(\theta)}{\partial z_i^l}
$$

计算 $\delta ^l$($\delta ^l$是第$l$所有误差项组成的向量，包含$\delta_i^l$) 时，我们可以从$\delta^L$ 到$\delta^l$,一层一层的反方向计算出来,这样计算更高效。

![](https://static.cyub.vip/images/202508/delta_i1.jpeg)

计算思路：

1. 先计算 $\delta^L$。

计算 $\delta^L$：

由于：

$$
\delta_i^L = \frac{\partial C}{\partial z_i^L}\quad \quad \Delta z_i^L \to \Delta a_i^L = \Delta y_i \to \Delta C 
$$

所以：

$$
\begin{aligned}
&\delta_i^L = \frac{\partial C}{\partial z_i^L} \\
&= \frac{\partial C}{\partial y_i}\frac{\partial y_i}{\partial z_i^l} \quad{(依据上面的链式法则)}\\
&= \boxed{\frac{\partial C}{\partial y_i}}\frac{\partial y_i}{\partial z_i^l} \quad{(圈中部分依赖损失函数定义)}\\
&= \frac{\partial C}{\partial y_i}\frac{\partial \boxed{y_i = a_i^L = \sigma(z_i^L)}} {\partial z_i^l}\\
&= \frac{\partial C}{\partial y_i}\sigma'(z_i^L)\\
&=\Delta C(y)\sigma'(z_i^L)
\end{aligned}
$$

上面是单个误差项，整个 $L$ 的误差项是：

![](https://static.cyub.vip/images/202508/delta_i2.jpeg)

$$
\delta ^L = \sigma'(z^L)\odot \nabla C(y)
$$

现在基于 $\delta^{l+1}$ 来计算$\delta ^l$:

考虑到 $z_i^l$的微小变化会影响$a_i^l$，而$a_i^l$会影响第$l+1$层的$z$,进而影响$l+1$的$a$，进而影响第$l+2$ 层，依次下去最终影响到$C$。依赖传递关系如下：

$$
\Delta z_i^l \to \Delta a_i^l \to Z^{l+1} \to A^{l+1} \to \cdots \to \Delta C\quad{(Z、A是向量)}
$$

![](https://static.cyub.vip/images/202508/bp5.png)

$$
\begin{aligned}
\delta i^l &= \frac{\partial C(\theta)}{\partial z_i^l} \\
&=\sum_k(\frac{\partial C}{\partial z_k^{l+1}}\frac{\partial z_k^{l+1}}{\partial a_i^l}\frac{\partial a_i^l}{\partial z_i^l})\\
&= \frac{\partial a_i^l}{\partial z_i^l}\sum_k (\frac{\partial C}{\partial z_k^{l+1}}\frac{\partial z_k^{l+1}}{\partial a_i^l}) \quad{(提取出与k无关的公共部分)}\\
&= \frac{\partial a_i^l}{\partial z_i^l}\sum_k (\boxed{\frac{\partial C}{\partial z_k^{l+1}}}\frac{\partial z_k^{l+1}}{\partial a_i^l}) \quad{(\frac{\partial C}{\partial z_k^{l+1}} 即为\delta_k^{l+1})}\\
&= \frac{\partial a_i^l}{\partial z_i^l}\sum_k (\frac{\partial z_k^{l+1}}{\partial a_i^l}\delta_k^{l+1}) \\
&= \boxed{\frac{\partial a_i^l}{\partial z_i^l} = \frac{\partial \sigma(z_i^l)}{\partial z_i^l}}\sum_k (\frac{\partial z_k^{l+1}}{\partial a_i^l}\delta_k^{l+1}) \\
&= \sigma'(z_i)\sum_k (\frac{\partial z_k^{l+1}}{\partial a_i^l}\delta_k^{l+1}) \\
&= \sigma'(z_i)\sum_k (\frac{\partial \boxed{z_k^{l+1} = \sum_i{w_{ki}^{l+1}a_i^l + b_k^{l+1}}}}{\partial a_i^l}\delta_k^{l+1}) \\
&= \sigma'(z_i)\sum_k (\frac{\partial \boxed{z_k^{l+1} = \sum_i{w_{ki}^{l+1}a_i^l + b_k^{l+1}}}}{\partial a_i^l}\delta_k^{l+1}) \\
&= \sigma'(z_i)\sum_k (w_{ki}^{l+1}\delta_k^{l+1}) 
\end{aligned}
$$

最终我们得到：

$$
\delta_i^l = \sigma'(z_i)\sum_k (w_{ki}^{l+1}\delta_k^{l+1}) 
$$

从上面式子中，我们可以发现 $\delta_i^l$相当于第$l+1$层的$\delta$ 分别乘以对应边上的权重后计算出它们的和，再乘以$\sigma'(z_i)$，这么一个反向过程得到。如下图所示：
![](https://static.cyub.vip/images/202508/bp6.jpeg)

对于第 $l$ 层整一层的$\Delta^l$,计算方式如下：
![](https://static.cyub.vip/images/202508/bp6.jpeg)

$$
\begin{aligned}
&\delta_i^l = \sigma'(z_i)\sum_k (w_{ki}^{l+1}\delta_k^{l+1}) \\
&\sigma'(z^l) = \begin{bmatrix}  \sigma'(z_1^l) \\ \sigma'(z_2^l) \\ \vdots \\ \sigma'(z_i^l) \\ \vdots \end{bmatrix}\\
&\delta^l = \sigma'(z^l) \odot (W^{l+1})^T\delta^{l+1}
\end{aligned}
$$

结合上面计算得到的 $\delta^L$，以及$\delta^l$ 公式，我们就可以反向计算出所有层的$\delta$:

$$
\begin{aligned}
&\delta^L = \sigma'(z^L) \odot \nabla C(y)\\\\
&\delta^l = \sigma'(z^l) \odot (W^{l+1})^T\delta^{l+1}\\
\end{aligned}
$$

![](https://static.cyub.vip/images/202508/bp8.png)

##### 完整过程

计算损失函数关于权重的偏导 $\frac{\partial C(\theta)}{\partial w_{ij}^l}$，分两步走。

第一步正向传播 (Forward Pass) 计算出所有 $z$、$a$ 值：

![](https://static.cyub.vip/images/202508/bp9.jpeg)

第二步反向传播，根据第一步计算出来的值，计算出所有误差：
![](https://static.cyub.vip/images/202508/bp10.jpeg)

最后一步：

![](https://static.cyub.vip/images/202508/bp11.jpeg)

根据这个过程计算出所有的权重值的偏导，然后利用梯度下降法可以不停的更新整个权重。