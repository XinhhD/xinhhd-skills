本文主要是对论文[RAFT（检索增强微调）: Adapting Language Model to Domain Specific RAG](https://arxiv.org/abs/2403.10131)的阅读笔记与思考

# **写在前头**

这篇文章主要回答了一个问题：“怎么将预训练的大模型的运用到特定领域中？”



换成人话，*现在我们有了“**通义千问**”（通用大模型），怎么让它可以**更好地完成不同领域的任务**？*





相信这是每个希望通过**大模赋能业务**的同学都需要思考的一个问题。

而对于我们业务同学来说，最常用的方法不过便是RAG（检索增强生成）和sft（有监督微调）了。



现在以DMS场景需要的领域任务“自然语言到SQL”为例子，给大家讲一下这里面的问题与挑战。

比如我想要通过大模型生成一个好的SQL，我有两条路子：

1. 给它检索出来生成这个SQL需要的表结构、相关的业务知识、相关的查询等等，有了这些，大模型生成的SQL会更好，这是RAG。
2. 我通过特定的问题以及正确的相关信息和SQL，对大模型进行微调，从而生成正确的SQL，这是sft（supervised fine-tuning）。

往往第一条路子，更容易去实现。因为对于有监督微调，大多数人都会卡在想要收集一定量级的训练集上。

但是对于RAG，同样存在诸多问题：

1. 相关信息的精确性很重要，不能多而杂，需要**少而准**，即Retrieval的优化。
   1. 比如：
      1. 如何在*海量表*中精确定位生成SQL需要的表结构
      2. 如何找到用户问题需要的*正确的“*业务知识”以及“相似查询”。
   2. 这里与搜索系统一致，涉及到针对用户问题的“召回-》粗排-》精排 -》重排”。
      1. 目前对于大模型Retrieval的部分，主要关注于Recall和Re-rank。
      2. recall的主流是基于embedding的相似度
2. 即使Retrieval的部分足够好了，大模型也不一定能够生成完全正确的SQL，这里涉及到几个场景：
   1. 仍然会检索到不需要的错误信息
   2. 即使所有信息都是相关联且正确，大模型仍然可能“*忽略*”或者“*不理解*”某些信息。

这个时候，RAFT（检索增强微调）便能解决我们的问题。所以接下来让我们看看这篇文章的内容。

# **文章内容**

该文由Berkeley，meta和Microsoft共同发布，虽然基于特定领域去做大模型微调这件事非常的常见，但是本文提供了一个针对RAG的微调思路，供我们参考。

## **摘要**

- 这篇文章介绍了一种名为RAFT的新方法，它是为了改善大型语言模型**在特定领域**的检索增强生成（RAG）而设计的。
- RAFT通过训练模型**识别正确文档**和**忽略不相关**的文档，并结合链式思考风格（CoT）的方式来回答问题。
- 在PubMed、HotpotQA和Gorilla数据集上RAFT方法都一致提高了模型的效果。
- RAFT的代码仓库：[Gorilla: An API store for LLMs (github.com)](https://github.com/ShishirPatil/gorilla/blob/main/raft/README.md)

## **关键架构**

看完摘要，其实对于我们主要要关注的是如何微调这件事上，这里展示一个关键架构图：

![img](https://oss-ata.alibaba.com/article/2024/03/894ded41-d1d1-482e-90ce-81339f49eb13.png)

此图的重点在左上角，我们能看到，RAFT微调的核心就是把“正确以及错误文档一并提供给大模型用作微调”

相比传统的的微调（左下角），它只提供正确文档，无法训练模型从一些列文档中识别出正确文档的能力；

而最后的测试阶段，在相同的数据集下，给定“一系列文档（可能包含相关以及不相关）”，生成最后的答案

## **训练细节**

### 数据集

数据集一共包括如下三个部分: (我加入了官网直达的超链接，感兴趣的可以自己去看看)

- [Natural Questions](https://ai.google.com/research/NaturalQuestions) (NQ)、 [Trivia QA](https://nlp.cs.washington.edu/triviaqa/) 、 [Hotpot QA](https://hotpotqa.github.io/) 这三个数据集都是基于维基百科的开放领域问题集，主要关注一般性知识（例如电影、体育等）。
- HuggingFace、Torch Hub 以及 TensorFlow Hub 这三个都是来自于Gorilla论文中提出的[APIBench基准测试](https://gorilla.cs.berkeley.edu/leaderboard)。这些基准测试主要关注如何根据文档生成正确的函数式API调用。
- [PubMed QA](https://github.com/pubmedqa/pubmedqa/)是专为生物医学研究问题回答定制的问题回答数据集，其主要聚焦于根据给定的一组文档来回答医学和生物学相关的问题。

测试了很多数据集，这里我提取一个和本文特点很相关的一个数据集重点讲述一下：

![img](https://oss-ata.alibaba.com/article/2024/03/d66afa85-72b5-4620-96ed-2d53ba8e9b3e.png)

Hotpot QA样例

如上，HotpotQA数据包括了Context（列表形式）、问题、回答以及正确引用（Context列表里的索引）。

这是唯一一个包含了“**正确引用**的QA数据集”，在引用的文档里，区分了有用的文档以及无用的文档，而文中的训练方法，依赖于这个；

### **训练方法**

#### **核心**

作者定义了两个文档集：

- oracle documents (D*)：即可以推断出问题答案的文档集
- distractor documents (Di)：就是和答案不相关的文档集



然后，整理了一份训练数据（包含两份数据：P%和1-P%）

P%包含了问题、相关问答、不相关文档

1-P%包含了问题、不相关文档。

下图中， A*是最后的答案（CoT风格），Q是问题 。

![img](https://oss-ata.alibaba.com/article/2024/03/31d19133-95f7-473e-8b7e-0de08d6f33e1.png)

#### **举例**

让我们看一个例子会更加清楚：

```
Question: The Oberoi family is part of a hotel company that has a head office in what city?

context: [The Oberoi family is an Indian family that is famous for its involvement in hotels, namely through The Oberoi Group]...[It is located in city center of Jakarta, near Mega Kuningan, adjacent to the sister JW Marriott Hotel. It is operated by The Ritz-Carlton Hotel Company. The complex has two towers that comprises a hotel and the Airlangga Apartment respectively]...[The Oberoi Group is a hotel company with its head office in Delhi.]

Instruction: Given the question, context and answer above, provide a logical reasoning for that answer. Please use the format of: ##Reason: {reason} ##Answer: {answer}.

CoT Answer: ##Reason: The document ##begin_quote## The Oberoi family is an Indian family that is famous for its involvement in hotels, namely through The Oberoi Group. ##end_quote## establishes that the Oberoi family is involved in the Oberoi group, and the document ##begin_quote## The Oberoi Group is a hotel company with its head office in Delhi. ##end_quote## establishes the head office of The Oberoi Group. Therefore, the Oberoi family is part of a hotel company whose head office is in Delhi. ##Answer: Delhi
```

可以看到这里A*（CoT Answer）里面包括了引用哪些需要的文档，以及最后的答案。

#### **超参数影响**

同时，P是一个超参数，下图有具体的影响：

![img](https://oss-ata.alibaba.com/article/2024/03/a047793b-e98b-4eb6-80d8-b55078b32363.png)

上图是p对训练效果的影响，可以看到，在NQ和TQA里，并非P为100时（即全部都给正确答案），FinalAccuracy才最高。

（需要注意的是NQ和TQA并没有提供正确知识的标注，提供的是一整个维基百科的网页或者pdf，从[github](https://github.com/ShishirPatil/gorilla/blob/main/raft/README.md)的代码来看，NQ的做法是把随机的chunk作为无关文档，把longAnswer作为正确文档，把shortAnswer作为评测基准；但是TQA并没有提供longAnswer，这里不清楚TQA如何去调整P的比例，大概率是把GPT-4生成的CoT中的reference作为了正确文档）

![img](https://oss-ata.alibaba.com/article/2024/03/23585971-f723-4372-867f-196d873ad7c3.png)

上图是p对测试效果的影响，可以看到NQ在1:3，HotpotQA在1:1的时候，会在测试集上达到最好的效果。



基于此，这里我们可以有这么一个推断：

 在训练的的时候，添加一定的不相关文档作为输入，可以增强大模型的鲁棒性，从而提高最后的效果

### **结果**

![img](https://oss-ata.alibaba.com/article/2024/03/f7fa9f7c-50d4-450b-9b7e-1689088e4306.png)

第一个是OPEN-AI提供的GPT3.5加上参考文档，作为一个基本水平的参考。

中间的baseline分别是：

- LlaMA2-7B（zero-shot）：开源instruction-tuned模型，具有清晰编写的指令但没有参考文档。
- LlaMA2-7B+RAG：与前一种设置相似，不同之处在于我们添加了参考上下文。在处理特定领域QA任务时，这是最常采用的组合方式。
- 领域特定微调（DSF with zero-shot）：在无上下文文档的情况下执行标准指令微调（sft）。
- 领域特定微调配合RAG（DSF + RAG）：通过RAG为领域特定微调模型配备外部知识。

最后便是RAFT方法，可以看到在这个6个数据集上都有提升，且都比DSF+RAG强。



最后这里再放两个对比：



1. RAFT与DSF的对比：

   ![img](https://oss-ata.alibaba.com/article/2024/03/ffac8e7d-fe62-4178-b0f2-254a5ecb2b5b.png)

2. 是否使用CoT的效果对比：

![img](https://oss-ata.alibaba.com/article/2024/03/fe048168-4520-4992-95a6-ab4c38757993.png)



# **落地与思考**

文章的内容细节不再多赘述了，因为其实RAFT文章的核心其实就是一个训练思路（引入不相关文档作为RAG训练数据），因为它并没有提供基于原有数据集的RAFT数据集，所以开源的相关代码实际上用处不大。

但是思路上，倒是有不少地方与DMS的数据工作站的使用场景比较契合，所以接下来我结合DMS数据工作站，来讲讲怎么用RAFT的思路，提高我们数据工作站的使用效果。

在DMS数据工作站的里，我们提供了取数agent，agent的主要作用是，通过数据回答用户的问题，整体如下图所示：

![img](https://oss-ata.alibaba.com/article/2024/03/a20d8393-7c16-470f-9df8-f7c2d9986925.png)

如上图，DMS数据工作站对于生成准确的SQL上，主要参考了三部分信息：

1. 业务知识
2. 相似SQL
3. Table Meta

这个可以理解为RAG生成过程中的相关文档，这三个部分，我们通过增加知识等级、点赞等额外信息，通过召回以及重排的方式，来获取我们认为相关的文档，这里存在两个痛点：

1. 仍然会存在无关信息
2. 由于agent的context过多，即使信息足够全，agent会存在忽略或者不理解的情况。

在上面两个情况下，会出现“不管怎样，最终agent生成的sql都不会一次性正确”的问题（虽然agent提供了反馈）。



所以根据RAFT提供的“把无关文档加入微调”的RAG训练思路，先说3个和我们业务十分契合的点：

1. 在进行Agent服务时，询问的范围是用户定义好的问题范围，和RAFT基于训练集来进行top-k测试的模式十分一致。
2. DMS在生成SQL时，默认采用CoT的模式，模型输出即是训练数据。
3. Agent提供了测试集的功能，产品化上我们可以做到一个agent与一个业务绑定，一套测试集与一个特定agent绑定，通过用户自定义的测试集（问题+gold sql +  context），自动进行RAFT微调。

![img](https://oss-ata.alibaba.com/article/2024/03/ccfa9ef0-272b-44ba-bb72-487ccc307733.png)     ![img](https://oss-ata.alibaba.com/article/2024/03/cf6be3f5-0d18-4c18-a0cd-58305bf7e17f.png)



通过这个方式，可以构建一套用户自助打标的流水线，实现agent的千人千面与私人定制，且能有效解决final sql无法收敛的问题。



# **引用**

1. [RAFT arxiv](https://arxiv.org/abs/2403.10131)
2. [[2305.15334\] Gorilla: Large Language Model Connected with Massive APIs (arxiv.org)](https://arxiv.org/abs/2305.15334)
3. [RAFT Code](https://github.com/ShishirPatil/gorilla/blob/main/raft/README.md)
4. [RAFT (berkeley.edu)](https://gorilla.cs.berkeley.edu/blogs/9_raft.html)
5. [RAFT (MS blog)](https://techcommunity.microsoft.com/t5/ai-ai-platform-blog/raft-a-new-way-to-teach-llms-to-be-better-at-rag/ba-p/4084674)
6. [HotPoT QA](https://arxiv.org/pdf/1809.09600.pdf)