# 背景

Text2SQL是自然语言处理（NLP）领域中的一个重要任务，它的目标是将非结构化的自然语言文本转换成结构化的SQL查询语句。

这个任务的核心在于弥合人类用户与数据库系统之间的沟通鸿沟，使得不具备编程背景或不了解SQL语法的普通用户也能通过日常对话式的自然语言表达来查询数据库中的信息。

![img](https://oss-ata.alibaba.com/article/2024/02/b71ef7f8-0164-4af8-8ac5-afcb981774c8.png)

Text-to-SQL示意图



随着大语言模型（如GPT系列、阿里云的Qwen、LLama2等）的兴起和广泛应用，Text2SQL技术得到了显著的提升和发展。大模型具有强大的语言理解和生成能力，能够理解复杂的查询意图，并将其精准地映射为执行特定数据库查询的SQL语句。

为了评判一个Text-to-SQL系统的好坏，现有学术研究过程中已经推出了许多公开的评测数据集，下表[4]展示了多年来公开text2sql数据集的一个大致情况。

![img](https://oss-ata.alibaba.com/article/2024/02/e395c04b-7571-4f93-be2c-e52d94bfc41d.png)Text2SQL测试集概述[4]

相对而言，Spider是之前最复杂的数据集，高质量且包含了复杂查询，涉及了多表和4个复杂的查询分类。

![img](https://oss-ata.alibaba.com/article/2024/02/7d74c37e-571d-4b85-9b00-10d7ad002bf5.png)

WikiSQL与Spider数据集的比较[4]

在ChatGPT面世初期，来自清华的刘等人[2]便使用zero-shot的方式，证明了ChatGPT在12个公开数据集上的效果，甚至部分数据集的效果超过了当下SOTA模型的效果。

而随着大模型的能力不断被挖掘，Sprider[5]数据集被基于GPT-4的方法霸榜，比如DIN-SQL[3]和DAIL-SQL[4]。大语言模型在生成SQL的能力开始崭露头角

![img](https://oss-ata.alibaba.com/article/2024/02/3deaa63c-fb15-4bbe-91b1-8d309dfb06a2.png)

spider榜单[7]（截图于2024年2月20日）

目前，基于GPT4的方法在Spider榜单[7]中达到了91.2%的执行准确率，超过了之前非GPT的SOTA方法足足有11.3%之多。从这个数据来看，目前的大模型已经有能力代替人去写sql了，那是不是大模型真的有能力在真实环境中代替SQL作为数据库接口来实现数据的查询呢？Bird论文[1]给出了答案。

# **Bird数据集**

Bird数据集[1]旨在缩小实验环境与实际应用之间的差距，更好地反映现实生活场景。其文中提到了现有学术研究与现实世界之间的差距，以及最先进的模型在面对大型数据库和含有噪声值的更真实场景时，仍难以进行有效泛化。

![img](https://oss-ata.alibaba.com/article/2024/02/5f9de5b3-b0fa-47a2-9e3d-a66a6c7a3c22.png)

Bird榜单[6]（截图于2024年2月20日）

从上图的Bird榜单[6]中可以看到，在该数据集下，即使是*当前最好*的算法，都和人类的表现相差甚多。而在Spider上达到86.6%执行准确率的DAIL[3]算法，也只能在Bird上达到55.90%的成绩。

所以对于正式生产环境，或者是我们的日常开发中，**想要验证一个Text2SQL算法在真实工业场景的好坏，目前bird是最佳之选**。它的数据集设计，考虑到了诸多显示生活场景中的情况，比如：业务知识、列值枚举描述、脏数据等情况。接下来我会一一介绍它的这些特点。

## **Bird特点**

### **业务知识**

在我们平时的业务数据分析时，往往是无法避免一些领域知识的存在的，比如在dms的逻辑数仓的场景下，我们希望查询来自来源于数据可视化的sql查询，则需要指定query_source='dms-viusalization'。这种和业务知识相关联的sql经常出现在我们的日常使用中，Bird也是考虑到了这种情况，如下图[1]所示，在数据集的每个问题里，若有需要的额外知识，它会以knowledge的形式补充，与问题一一对应。

![img](https://oss-ata.alibaba.com/article/2024/02/d63ca98a-fda8-40f9-87c6-79657ab316c6.png)

### **真实的数据库值与丰富的元数据**

在平时的业务数据里，一个列的数据定义，有可能和我们需要的实际值存在一定的区别。

如下图所示，在salary列里，存储的是以“US$+数字”组合的字符串，而当我们需要分析薪水时，真正有用的是后面的那个数字，所以在SQL中我们需要用substr+cast的形式来获得最后的数字。

![img](https://oss-ata.alibaba.com/article/2024/02/aa4b1377-68b8-46e5-9356-1c11e2d6f46d.png)

在真实业务场景下， 这样的情况其实经常出现，比如在我们任务编排系统中，负责储存任务日志的execution_jobs表中，任务流id的值为'f_10312',而在储存任务流定义的df_dag表中，任务流的id则是以'10312'存储，所以想要查询某个任务流的运行日志，sql得写成

SELECT * FROM execution_jobs as exj, df_dag  as dag where **dag.id = substr(exj.flow_id, 3)**

而在Bird中，它包括了95个数据库，总容量达33.4GB，数据来自收集于真实分析平台（如Kaggle、Relation.vit）上80个开源关系型数据库并修改。且专门策划了另外15个关系型数据库用于test测试集来防止数据泄漏。

![img](https://oss-ata.alibaba.com/article/2024/02/394e9d9e-f3da-4742-8f5d-38e8a7de6d31.png)

在数据丰富且真实的同时，Bird还提供了丰富的元数据，不仅有列的注释，还有列的取值描述，

![img](https://oss-ata.alibaba.com/article/2024/02/c44347f4-57df-4ee6-8388-6e65f06fcf70.png)

### **SQL执行的效率问题**

在生产环境中，SQL语句的执行效率往往直接影响到整个系统的性能与稳定性。虽然一条SQL可以实现预期的数据处理目标，但如果编写不当，可能会导致查询速度极慢，消耗大量数据库资源，如CPU、内存和I/O，这种“慢SQL”在高并发场景下尤其危险，可能引发数据库响应延迟，甚至造成数据库服务崩溃，严重影响业务正常运行。因此，在实际开发与运维过程中，对SQL进行优化以确保其高效执行是非常关键的一环。如下图，Bird数据集考虑到这一因素，提出了VES（Valid Efficiency Score）所生成的sql的效率。

![img](https://oss-ata.alibaba.com/article/2024/02/2e523d8c-8a5b-4181-8725-0aaae21f3876.png)

## **数据介绍**

那bird这么好，该怎么使用它呢？对于我们业务同学而言，我们更加熟悉的是表的建表语句（DDL），而对于大语言模型来说，想要构建一个合适的prompt，表DDL也是相对而言最佳的选择[3]。

以下为一个DDL的示例，它包含了表名列名以及列类型，主键外键索引等：

```
CREATE TABLE IF NOT EXISTS `financial`.`disp` (
	`disp_id` integer COMMENT "unique number of identifying this row of record.",
	`client_id` integer COMMENT "id number of client.",
	`account_id` integer COMMENT "id number of account.",
	`type` text COMMENT "type of disposition. ""OWNER"" : ""USER"" : ""DISPONENT""commonsense evidence:the account can only have the right to issue permanent orders or apply for loans",
	PRIMARY KEY (`disp_id`),
	FOREIGN KEY (`client_id`) REFERENCES `client`(`client_id`),
	FOREIGN KEY (`account_id`) REFERENCES `account`(`account_id`)
);
```

而在Bird数据集中，却没有直接提供表的ddl，它是按照学术研究数据集的既定规范，定义了数据的表结构；

### **Bird数据集构成**

Bird数据集由train、dev、test构成，目前可以在官方网站[6]中下载train与dev数据集，这里以dev数据集为例。

它包括了以下几个部分：

1. 元数据:

   1. 表列schema: dev_tables.json

      ![img](https://oss-ata.alibaba.com/article/2024/02/f64e3722-078a-41a7-a0b3-5cf30c23aa09.png)

   2. 列描述、列值描述

   ![img](https://oss-ata.alibaba.com/article/2024/02/1ee2abae-52bc-40a0-96df-ea08feae0aa8.png)

   

2. 主数据：

   1. db.sqlite文件： sqlite文件，可以直接通过程序查询对应db的数据以及元数据

3. 问题：

   1. dev.sql：对应问题按顺序的sql集合，每行按照 sql   db_id的格式

      ![img](https://oss-ata.alibaba.com/article/2024/02/544eeafa-1d49-4ca1-ae6a-a9e610029da0.png)

   2. dev.json：问题描述以及sql合集，以及对应问题的evidence（可以理解为回答这个问题需要的背景知识）

![img](https://oss-ata.alibaba.com/article/2024/02/5bc4c32b-08f5-4fa2-b3b8-d98c0efe1c0c.png)

## **数据处理**

因为之前的SOTA方法，大多由不同的神经网络构成，整体流程如下图[5]所示：

![img](https://oss-ata.alibaba.com/article/2024/02/39cb2185-2170-45b2-b086-8c65b6a1de8d.png)

所以目前公开数据集的数据库元数据描述，都是采用**结构化好的JSON数组**构成的，这种对于以上模式的算法更加友好。如下是一个简化的实例，我将用这个实例解释json如何表达一个数据库的schema。

```
[
    {
        "db_id": "db",
        "table_names": [
            "table1",
            "table2"
        ],
        "column_names": [
            [
                -1,
                "*"
            ],
            [
                0,
                "col1"
            ],
            [
                0,
                "col2"
            ],
            [
                1,
                "col3"
            ],
            [
                1,
                "col4"
            ]
        ],
        "column_types": [
            "text",
            "number",
            "number",
            "text",
        ],
        "foreign_keys": [
            [
                1,
                3
            ]
        ],
        "primary_keys": [
            1,
            3
        ]
    }
```

在如上的json数组里，每个db为一个子json，table_names里放的是按顺序的表名称，column_names里放的是[table_index, column_name]（其中的index为table_names中的）,column_types则是按照column_names中的顺序放的是对应的类型，而foreign_keys里放的是列表，列表里的第一个index是外键的原始键，后面的index则代表被该列依赖的列。primary_keys则是放的index，代表的是为该index列为主键列。

而目前基于大语言模型的算法，大多数都是以Prompt-Engineering为主，更多要求的是结构化且精简的数据库表达语言。

![img](https://oss-ata.alibaba.com/article/2024/02/15c4e202-bd11-4c1f-ad21-4953a43c5195.png)

基于LLM的Text-to-SQL流程

所以如刚刚的json字段肯定是无法直接使用的，需要将它拼凑成一个对应的DDL建表语句。

### **处理方法**

这里给出我进行拼凑DDL的代码，如下所示：

```
def get_ddl_statements(db_path, table_path):
      """
    生成DDL

    参数：
    db_path：数据库路径，如：dev/dev_databases
    table_path：表路径，如：dev/dev_tables.json

    返回：
    ddl_statements：DDL语句字典，dbName为key，(table_name,ddl)为value
    """
    ddl_statements = {}
    db_table_index = {}
    # 读取json文件
    with open(table_path, 'r') as f:
        db_schema = json.load(f)

    all_column_desc = get_column_desc(db_path)

    # Generate the DDL statement for each table
    for db in db_schema:
        db_id = db['db_id']
        ddl_statements[db_id] = []
        db_table_index[db_id] = {}
        for i in range(len(db['table_names'])):
            cur_table_name = db['table_names_original'][i] if 'table_names_original' in db else db['table_names'][i]
            # Set the index of this table
            db_table_index[db_id][i] = cur_table_name
            # Initialize the DDL statement for this table
            ddl = f"CREATE TABLE IF NOT EXISTS `{db_id}`.`{cur_table_name}` (\n"
            # Generate the DDL statement
            for j in range(len(db['column_names'])):
                if db['column_names'][j][0] == i:
                    table_index = cur_table_name if cur_table_name in all_column_desc[db_id] else db['table_names'][i]
                    if table_index not in all_column_desc[db_id]:
                        table_index = difflib.get_close_matches(table_index, all_column_desc[db_id], n=1)[0]
                    try:
                        comment = all_column_desc[db_id][table_index][db['column_names_original'][j][1]]
                    except:
                        comment = all_column_desc[db_id][table_index][db['column_names'][j][1]]

                    comment = get_sql_str_representation(comment)
                    ddl += f"""\t`{db['column_names_original'][j][1]}` {db['column_types'][j]} COMMENT {comment},\n"""

            # Add primary keys, pk might have list like [1, 4, 8, 10, [19, 20]]
            primary_keys = []
            for pk in db['primary_keys']:
                if not isinstance(pk, list):
                    if db['column_names_original'][pk][0] == i:
                        primary_keys.append(f"`{db['column_names_original'][pk][1]}`")
                else:
                    for e in pk:
                        if db['column_names_original'][e][0] == i:
                            primary_keys.append(f"`{db['column_names_original'][e][1]}`")

            if primary_keys:
                ddl += f"\tPRIMARY KEY ({', '.join(primary_keys)}),\n"

            # Add foreign keys
            foreign_keys = [(db['column_names_original'][j][1], db['column_names_original'][k][0],
                             db['column_names_original'][k][1]) for j, k in
                            db['foreign_keys'] if db['column_names_original'][j][0] == i]
            for fk in foreign_keys:
                ddl += f"\tFOREIGN KEY (`{fk[0]}`) REFERENCES `{db['table_names_original'][fk[1]]}`(`{fk[2]}`),\n"

            # Remove the last comma and close the statement
            ddl = ddl.rstrip(',\n') + '\n);\n'
            ddl_statements[db_id].append(
                (f"{db_id}.{db['table_names_original'][i]}", ddl))
    return ddl_statements
```

通过如上代码，可以把json格式转化为如下模式的ddl：

```
CREATE TABLE IF NOT EXISTS `toxicology`.`bond` (
	`bond_id` text COMMENT "unique id representing bonds. TRxxx_A1_A2:TRXXX refers to which moleculeA1 and A2 refers to which atom",
	`molecule_id` text COMMENT "identifying the molecule in which the bond appears.",
	`bond_type` text COMMENT "type of the bond. commonsense evidence:\x93-\x94: single bond'=': double bond'#': triple bond",
	PRIMARY KEY (`bond_id`),
	FOREIGN KEY (`molecule_id`) REFERENCES `molecule`(`molecule_id`)
);
```

这里面的COMMENT，也是来自于Bird的Csv文件，我将里面的Column Description与Value Description拼在一起，作为列的Comment。

比如如上bond表的bond.csv文件如下

![img](https://oss-ata.alibaba.com/article/2024/02/d8e19541-ef0c-493f-8a35-36392c8bb02c.png)



### **遇到的脏数据问题**

在处理数据时，发现了bird数据集中一些有问题的地方，在处理的时候需要额外注意

#### **表字段定义错误**

dev.json中有两个字段的数据类型错误

表`european_football_2`.`Player`中的height、weight字段应该是real，而不是integer

该问题是我用程序生成DDL后，再把SQLite中的数据读取出来作为INSERT INTO语句，执行这些语句时候发现的。

height和weight都不是整数，但却被定义为了Integer。

解决方式： 手动修改为real



#### **错误的表格名**

![img](https://oss-ata.alibaba.com/article/2024/02/6cfc18ad-cb61-4bc7-9625-e0277fdd9b91.png)

实际表名为set_translations

解决方式：

是在代码里从正确表格名中找到最相似的那个

if table_index not in all_column_desc[db_id]:

  table_index = difflib.get_close_matches(table_index, all_column_desc[db_id], n=1)[0]

#### **错误的列名**

csv文件中 列头可能不一致

如dev/dev_databases/european_football_2/database_description/Country.csv中的column_desription就是一个拼写错误的列头

![img](https://oss-ata.alibaba.com/article/2024/02/ef4623d1-9159-4452-980e-caa333b58c05.png)

解决方式：与错误的表格名类似

#### **表格文件中的特殊字符**

csv文件里特意在列描述中插入了异常符号

如：dev_databases/formula_1/database_description/qualifying.csv中qualifyId 列的value_description

![img](https://oss-ata.alibaba.com/article/2024/02/159622ae-bb93-4ca5-964e-a853760970ca.png)

解决方式：

with open(table_path, "r", encoding='utf-8', errors='ignore') as f

## **数据使用**

为了可以让每个业务都能比较顺滑地使用Bird数据集，最好的方式其实是能构建一个**在线数据库**，这样下游的业务可以通过连接该数据库，直接获取到对应的schema信息与采样，并执行对应的SQL。

所以，在得到了表的DDL之后，为了可以一键构建出来对应的数据库，我将DDL与INSERT SQL合并，构造出了能初始化库的sql文件。

以toxicology库为例，以下为toxicology库的sql文件：

```
CREATE DATABASE  IF NOT EXISTS `toxicology`;
DROP TABLE IF EXISTS `toxicology`.`atom` ;
CREATE TABLE IF NOT EXISTS `toxicology`.`atom` (
	`atom_id` text COMMENT "the unique id of atoms.",
	`molecule_id` text COMMENT "identifying the molecule to which the atom belongs. commonsense evidence:TRXXX_i represents ith atom of molecule TRXXX",
	`element` text COMMENT "the element of the toxicology . \x95 cl: chlorine\x95 c: carbon\x95 h: hydrogen\x95 o: oxygen\x95 s: sulfur\x95 n: nitrogen\x95 p: phosphorus\x95 na: sodium\x95 br: bromine\x95 f: fluorine\x95 i: iodine\x95 sn: Tin\x95 pb: lead\x95 te: tellurium\x95 ca: Calcium",
	PRIMARY KEY (`atom_id`),
	FOREIGN KEY (`molecule_id`) REFERENCES `molecule`(`molecule_id`)
);

DROP TABLE IF EXISTS `toxicology`.`bond` ;
CREATE TABLE IF NOT EXISTS `toxicology`.`bond` (
	`bond_id` text COMMENT "unique id representing bonds. TRxxx_A1_A2:TRXXX refers to which moleculeA1 and A2 refers to which atom",
	`molecule_id` text COMMENT "identifying the molecule in which the bond appears.",
	`bond_type` text COMMENT "type of the bond. commonsense evidence:\x93-\x94: single bond'=': double bond'#': triple bond",
	PRIMARY KEY (`bond_id`),
	FOREIGN KEY (`molecule_id`) REFERENCES `molecule`(`molecule_id`)
);

DROP TABLE IF EXISTS `toxicology`.`connected` ;
CREATE TABLE IF NOT EXISTS `toxicology`.`connected` (
	`atom_id` text COMMENT "id of the first atom.",
	`atom_id2` text COMMENT "id of the second atom.",
	`bond_id` text COMMENT "bond id representing bond between two atoms.",
	PRIMARY KEY (`atom_id`, `atom_id2`),
	FOREIGN KEY (`bond_id`) REFERENCES `bond`(`bond_id`),
	FOREIGN KEY (`atom_id2`) REFERENCES `atom`(`atom_id`),
	FOREIGN KEY (`atom_id`) REFERENCES `atom`(`atom_id`)
);

DROP TABLE IF EXISTS `toxicology`.`molecule` ;
CREATE TABLE IF NOT EXISTS `toxicology`.`molecule` (
	`molecule_id` text COMMENT "unique id of molecule. ""+"" --> this molecule / compound is carcinogenic\'-\' this molecule is not / compound carcinogenic",
	`label` text COMMENT "whether this molecule is carcinogenic or not.",
	PRIMARY KEY (`molecule_id`)
);

INSERT INTO `toxicology`.`atom` (`atom_id`, `molecule_id`, `element`) VALUES ("TR000_1", "TR000", "cl");
INSERT INTO `toxicology`.`atom` (`atom_id`, `molecule_id`, `element`) VALUES ("TR000_2", "TR000", "c");
INSERT INTO `toxicology`.`atom` (`atom_id`, `molecule_id`, `element`) VALUES ("TR000_3", "TR000", "cl");
INSERT INTO `toxicology`.`atom` (`atom_id`, `molecule_id`, `element`) VALUES ("TR000_4", "TR000", "cl");
INSERT INTO `toxicology`.`atom` (`atom_id`, `molecule_id`, `element`) VALUES ("TR000_5", "TR000", "h");
INSERT INTO `toxicology`.`bond` (`bond_id`, `molecule_id`, `bond_type`) VALUES ("TR000_1_2", "TR000", "-");
INSERT INTO `toxicology`.`bond` (`bond_id`, `molecule_id`, `bond_type`) VALUES ("TR000_2_3", "TR000", "-");
INSERT INTO `toxicology`.`bond` (`bond_id`, `molecule_id`, `bond_type`) VALUES ("TR000_2_4", "TR000", "-");
INSERT INTO `toxicology`.`bond` (`bond_id`, `molecule_id`, `bond_type`) VALUES ("TR000_2_5", "TR000", "-");
INSERT INTO `toxicology`.`bond` (`bond_id`, `molecule_id`, `bond_type`) VALUES ("TR001_10_11", "TR001", "=");
INSERT INTO `toxicology`.`connected` (`atom_id`, `atom_id2`, `bond_id`) VALUES ("TR000_1", "TR000_2", "TR000_1_2");
INSERT INTO `toxicology`.`connected` (`atom_id`, `atom_id2`, `bond_id`) VALUES ("TR000_2", "TR000_1", "TR000_1_2");
INSERT INTO `toxicology`.`connected` (`atom_id`, `atom_id2`, `bond_id`) VALUES ("TR000_2", "TR000_3", "TR000_2_3");
INSERT INTO `toxicology`.`connected` (`atom_id`, `atom_id2`, `bond_id`) VALUES ("TR000_3", "TR000_2", "TR000_2_3");
INSERT INTO `toxicology`.`connected` (`atom_id`, `atom_id2`, `bond_id`) VALUES ("TR000_2", "TR000_4", "TR000_2_4");
INSERT INTO `toxicology`.`molecule` (`molecule_id`, `label`) VALUES ("TR000", "+");
INSERT INTO `toxicology`.`molecule` (`molecule_id`, `label`) VALUES ("TR001", "+");
INSERT INTO `toxicology`.`molecule` (`molecule_id`, `label`) VALUES ("TR002", "-");
INSERT INTO `toxicology`.`molecule` (`molecule_id`, `label`) VALUES ("TR004", "-");
INSERT INTO `toxicology`.`molecule` (`molecule_id`, `label`) VALUES ("TR006", "+");
```

这样，通过执行这个sql文件，我们可以直接构造出一个**可执行**的数据库环境。

# **总结**

至此，本文介绍了Text2SQL的相关背景和Bird数据集的特点。

同时对于bird数据集，为了可以向业务同学**开箱即用**的Text-to-sql数据集，我开发了针对bird的处理程序，读取其数据，提供了**标准的MySQL建表语句**（已经用ADB-mysql3.0验证）和与之对应的insert SQL。

基于该sql文件，仅需直接运行，或者是通过dms的批量数据导入功能，便能**一键构造**出bird数据集的真实数据库环境（仅采样5行，需要全数据可以联系有怀，欢迎合作😊）

需要测评Bird的同学可以直接拿来使用，以下为dev数据集的sql文件

[all_sample5.sql](https://oss-ata.alibaba.com/articleFile/2024/03/06a4841c-1d03-42d3-a885-57ea760f17a1.sql?Expires=1712228770&OSSAccessKeyId=LTAI5tMHgGsZrXJ6WkiYuXFN&Signature=be1rAff4jPFdjxUYK6Cfv3HFB8w%3D)

基于该真实环境，不仅可以用来做业务Text2SQL系统的基本验证，也可以通过运行dev集对应的问题，得到自己业务算法在学术领域的大致水位。

# **引用**

1. Li, Jinyang, et al. "Can llm already serve as a database interface? a big bench for large-scale database grounded text-to-sqls." *Advances in Neural Information Processing Systems* 36 (2024).
2. Liu, Aiwei, et al. "A comprehensive evaluation of ChatGPT's zero-shot Text-to-SQL capability." *arXiv preprint arXiv:2303.13547* (2023).
3. Pourreza, Mohammadreza, and Davood Rafiei. "DIN-SQL: decomposed in-context learning of text-to-sql with self-correction. CoRR, abs/2304.11015, 2023. doi: 10.48550." *arXiv preprint arXiv.2304.11015*.
4. Gao, Dawei, et al. "Text-to-sql empowered by large language models: A benchmark evaluation." *arXiv preprint arXiv:2308.15363* (2023).
5. Katsogiannis-Meimarakis, George, and Georgia Koutrika. "A survey on deep learning approaches for text-to-SQL." *The VLDB Journal* (2023): 1-32.
6. Yu, Tao, et al. "Spider: A large-scale human-labeled dataset for complex and cross-domain semantic parsing and text-to-sql task." *arXiv preprint arXiv:1809.08887* (2018).
7. [BIRD-bench](https://bird-bench.github.io/)：https://bird-bench.github.io/
8. [Spider: Yale Semantic Parsing and Text-to-SQL Challenge (yale-lily.github.io)](https://yale-lily.github.io/spider)