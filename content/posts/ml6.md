---
title: "机器学习系列记录六"
date: 2022-07-07
tags: ["机器学习", "python"]
---

用bert预训练分类模型

```python

from transformers import BertTokenizer, BertForSequenceClassification
from torch.utils.data import DataLoader, RandomSampler, SequentialSampler
from torch.nn import CrossEntropyLoss
from transformers import AdamW
import torch

# 加载预训练模型和分词器
model = BertForSequenceClassification.from_pretrained('bert-base-chinese', num_labels=3)
tokenizer = BertTokenizer.from_pretrained('bert-base-chinese')

device = torch.device('cuda') if torch.cuda.is_available() else torch.device('cpu')
# 将模型移动到设备上
model.to(device)

# 假设你的训练数据和标签在train_texts和train_labels中
train_texts = ['我很开心', '我很难过', '我感觉还好']  # 这应该是你的实际数据
train_labels = [0, 2, 1]  # 0代表开心，1代表普通，2代表难过，这应该是你的实际数据

# 对文本进行编码
train_encodings = tokenizer(train_texts, truncation=True, padding=True)

# 创建一个PyTorch数据集
class EmotionDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx):
        item = {key: torch.tensor(val[idx]) for key, val in self.encodings.items()}
        item['labels'] = torch.tensor(self.labels[idx])
        return item

    def __len__(self):
        return len(self.labels)

train_dataset = EmotionDataset(train_encodings, train_labels)

# 创建一个数据加载器
train_loader = DataLoader(train_dataset, batch_size=16, shuffle=True)

# 设置优化器
optim = AdamW(model.parameters(), lr=5e-5)

# 开始训练
for epoch in range(3):  # 这里我们只训练3个epoch，实际情况可能需要更多
    for batch in train_loader:
        optim.zero_grad()
        input_ids = batch['input_ids'].to(device)
        attention_mask = batch['attention_mask'].to(device)
        labels = batch['labels'].to(device)
        outputs = model(input_ids, attention_mask=attention_mask, labels=labels)
        loss = outputs[0]
        loss.backward()
        optim.step()

# 假设我们有一些文本需要预测
texts = ['我很开心', '我很难过', '我感觉还好']

# 使用分词器对文本进行编码
encodings = tokenizer(texts, truncation=True, padding=True, return_tensors='pt')

# 将编码移动到设备上
input_ids = encodings['input_ids'].to(device)
attention_mask = encodings['attention_mask'].to(device)

# 使用模型进行预测
with torch.no_grad():
    outputs = model(input_ids, attention_mask=attention_mask)

# 获取预测的类别
predictions = torch.argmax(outputs.logits, dim=-1)

# 打印预测结果
for text, prediction in zip(texts, predictions):
    print(f'Text: "{text}", Emotion: {prediction.item()}')

```
