# DeepCoTF
The code of model DeepCoTF
## 各代码文件作用
# bed2data
将bed文件（以及蛋白质序列.fasta文件）合并处理为模型训练文件，并以K折交叉验证（K=5）的方式划分训练集和测试集。
# CNN_model
模型的主体内容，并最终绘图训练结果的正确率、损失、精确率、召回率、F1值
# CNN_model_evaluation
模型可解释性分析，使用DeepLIFT计算碱基贡献度并反过来寻找原始序列中的高贡献度区域
# simulate_data
生成模拟数据

如果需要交流请发邮件2467365627@qq.com