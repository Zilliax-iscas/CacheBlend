# CacheBlend（建设中）：

这是 [CacheBlend: Fast Large Language Model Serving with Cached Knowledge Fusion](https://arxiv.org/pdf/2405.16444) 的代码仓库。当前实现基于 [vLLM](https://github.com/vllm-project/vllm/tree/main)。


### 最新更新会始终发布在 [LMCache](https://github.com/LMCache/LMCache)。敬请关注！！！

## 安装
需要 `Python>=3.9` 和 `CUDA >= 12.1`。推荐使用显存 `>=40 GB` 的 Nvidia GPU。
安装 CacheBlend 依赖：
```
git clone git@github.com:YaoJiayi/CacheBlend.git
cd CacheBlend/vllm_blend
pip install -e .
cd ..
pip install -r requirements.txt
```


## 示例运行
### 使用 CacheBlend 运行 LLM 推理
```
python example/blend.py
```

## 运行 Musique 数据集
### 对比使用 CacheBlend 和普通 prefill 的 LLM 推理
```
python example/blend_musique.py
```
如果要运行 musique 以外的数据集，请在上述命令中将 `musique` 替换为 `samsum` 或 `wikimqa`。
## 参考文献
```
@misc{yao2024cacheblendfastlargelanguage,
      title={CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion}, 
      author={Jiayi Yao and Hanchen Li and Yuhan Liu and Siddhant Ray and Yihua Cheng and Qizheng Zhang and Kuntai Du and Shan Lu and Junchen Jiang},
      year={2024},
      eprint={2405.16444},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2405.16444}, 
}
```
