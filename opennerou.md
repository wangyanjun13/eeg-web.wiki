### 数据：

pip install openneuro-py

要获得对 Jupyter Lab、Jupyter Notebook、IPython 交互式会话和 VS Code 的交互式 Jupyter 界面的基本支持，您还需要安装 `ipywidgets`：

```
pip install ipywidgets
```

下载整个数据集：

```
openneuro-py download --dataset=ds000246
```

指定下载目录：

```
openneuro-py download --dataset=ds000246 \
                      --target-dir=data/bids
```

从下载中排除目录

```
openneuro-py download --dataset=ds000246
    --exclude=sub-emptyroom
```

仅下载单个文件：

```
openneuro-py download --dataset=ds000246
    --include=sub-0001/meg/sub-0001_coordsystem.json
```

***请注意，总是**会另外下载一些必要的 BIDS 文件*

下载或者排除多个文件：

```
openneuro-py download --dataset=ds000246
    --include=sub-0001/meg/sub-0001_coordsystem.json
    --include=sub-0001/meg/sub-0001_acq-LPA_photo.jpg
```

api令牌登录：

```
openneuro-py login
```

基本用法接口：

```python
import openneuro as on
on.download(dataset='ds000246', target-dir='data/bids')
```
