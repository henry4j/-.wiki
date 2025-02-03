* https://cloud.google.com/blog/products/ai-machine-learning/combine-text-image-power-with-vertex-ai
* https://cloud.google.com/blog/products/ai-machine-learning/master-gemini-sft
* https://cloud.google.com/blog/products/ai-machine-learning/improve-gen-ai-search-with-vertex-ai-embeddings-and-task-types
* https://cloud.google.com/vertex-ai/generative-ai/docs/models/tune-text-models-supervised
* https://cloud.google.com/blog/products/ai-machine-learning/to-tune-or-not-to-tune-a-guide-to-leveraging-your-data-with-llms
* https://cloud.google.com/blog/products/ai-machine-learning/supervised-fine-tuning-for-gemini-llm

Q: Proximal Policy Optimization (PPO, RL-HF), Direct Preference Optimization (DPO)

Model | Parameter Size | Model Size (float32)
--- | --- | ---
text-embedding-3-large (OpenAI) | 500m | 2Gi
text-embedding-002 (Google) | 150m | 600Mi
text-embedding-3-small (OpenAI) | 100m | 400Mi
MPNet (Microsoft) | 110M | 440Mi
MiniLM (Microsoft) | 33M | 120Mi

---

* Fine-tuning LLMs for Utility and Safety https://g.co/gemini/share/ad0bfb1d3fbd
* DPO Training Explained https://g.co/gemini/share/42d366a0c736
* https://github.com/mlabonne/llm-course
* https://lilianweng.github.io/posts/2018-06-24-attention/

---

* 2024-10: Hands-On Large Language Models: Language Understanding and Generation
* 2024-10: LLM Engineer's Handbook: Master the art of engineering large language models from concept to production
* ~~2024-10: Build a Large Language Model (From Scratch)~~
* ~~2024-05: Building LLMs for Production: Enhancing LLM Abilities and Reliability with Prompting, Fine-Tuning, and RAG~~

---

Evaluating Generative Models:
* Word-level metrics: perplexity, ROUGE, BLEU, ...
* Benchmarks: GLUE (general language understanding evaluation), **HumanEval** (for evaluating code on 164 programming problems).
* Automated evaluation: **LLM-as-a-judge** asked to evaluate the quality of the text from another LLM. A third LLM is asked for a pairwise comparison of two other LLMs.
* Human evaluation, e.g., Chatbot arena on crowdsourced votes. But most importantly, we believe that you are the best evaluator.

---

* Human feedback, preference-driven alignment
* Reward?

---

* Vertex AI uses contrastive learning with document-query pairs to fine-tune embeddings. This approach is more aligned with instruction tuning (using conservative pairs) rather than preference tuning (like PPO or DPO). This method is efficient and effective for improving the quality of embeddings in tasks like retrieval, clustering, or semantic search.