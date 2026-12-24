(base) PS D:\workspace_py\GraphragTest> conda create  -n rag_test python=3.11
3 channel Terms of Service accepted
(base) PS D:\workspace_py\GraphragTest> conda activate rag_test
(rag_test) PS D:\workspace_py\GraphragTest> pip install -r .\requirements.txt -i https://pypi.doubanio.com/simple

(rag_test) PS D:\workspace_py\GraphragTest\ragtest> python -m graphrag.index --init --root ./
Initializing project at ./
⠋ GraphRAG Indexer 


(rag_test) PS D:\workspace_py\GraphragTest\ragtest> python -m graphrag.prompt_tune --config ./settings.yaml --root ./ --no-entity-types --language Chinese --output ./prompts
INFO: Reading settings from settings.yaml

(rag_test) PS D:\workspace_py\GraphragTest\ragtest> python -m graphrag.index --root ./




(rag_test) PS D:\workspace_py\GraphragTest\ragtest> cd .\utils\
(rag_test) PS D:\workspace_py\GraphragTest\ragtest\utils>  python .\main.py
2026-12-24 11:09:22,757 - __main__ - INFO - 在端口 8012 上启动服务器
INFO:     Started server process [12684]
INFO:     Waiting for application startup.
2026-12-24 11:09:22,803 - __main__ - INFO - 正在初始化搜索引擎和问题生成器...
2026-12-24 11:09:22,803 - __main__ - INFO - 正在设置LLM和嵌入器
2026-12-24 11:09:23,280 - __main__ - INFO - LLM和嵌入器设置完成
2026-12-24 11:09:23,281 - __main__ - INFO - 正在加载上下文数据
[2026-12-24T03:09:23Z WARN  lance::dataset] No existing dataset at D:\workspace_py\GraphragTest\ragtest\inputs\artifacts\lancedb\entity_description_embeddings.lance, it will be created
2026-12-24 11:09:23,736 - __main__ - INFO - 声明记录数: 11
2026-12-24 11:09:23,736 - __main__ - INFO - 上下文数据加载完成
2026-12-24 11:09:23,736 - __main__ - INFO - 正在设置搜索引擎
2026-12-24 11:09:23,737 - __main__ - INFO - 搜索引擎设置完成
2026-12-24 11:09:23,737 - __main__ - INFO - 初始化完成
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8012 (Press CTRL+C to quit)

