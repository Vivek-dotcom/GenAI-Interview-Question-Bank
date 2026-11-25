# Generative AI Developer – Interview Question Bank

A structured collection of interview questions based on my interview-preparation conversations. The questions are grouped by topic so they can be studied, checked off, and expanded with answers over time.

> **Source note:** The questions from the current chat are captured directly, including short follow-ups such as the “Ayush and Vivek are friends” self-attention example and the vector-indexing questions. The earlier-session list is reconstructed from the conversation context and retained topic notes; the original full transcript is not available here, so its wording is not guaranteed to be verbatim. Related follow-ups have been split into standalone questions to make this useful as a study repository.

## Suggested repository structure

```text
.
├── README.md                 # This question index
├── answers/                  # Add interview-ready answers by topic
├── code/                     # Add Python and ML coding examples
└── notes/                    # Add diagrams, formulas, and architecture notes
```

## 1. Self-introduction and project explanation

1. Tell me about yourself.
2. Explain your Enterprise AI Chatbot project.
3. What business problem does the chatbot solve?
4. Who are the intended users of the application?
5. How does the chatbot help employees access information across enterprise applications?
6. Explain the end-to-end architecture of your chatbot.
7. Why did you choose a RAG-based architecture?
8. Why did you use a multi-agent architecture?
9. What are the responsibilities of the Knowledge Retrieval Agent?
10. What are the responsibilities of the NL2SQL Agent?
11. What are the responsibilities of the Developer Assistance Agent?
12. How does the system decide which agent should handle a user query?
13. What was your role and technical contribution to the project?
14. What were the main technical challenges in the project, and how did you address them?
15. How would you explain the project to a non-technical stakeholder?

## 2. Generative AI and LLM fundamentals

16. What is Generative AI?
17. What is an LLM, and how does it work at a high level?
18. What is the difference between traditional Machine Learning and Generative AI?
19. What is the difference between an ML model and a prompt-only LLM application?
20. What is a token in an LLM?
21. What is a context window?
22. What happens when a prompt and its context exceed the model's context window?
23. What is temperature, and how does it affect an LLM's output?
24. What are hallucinations in LLMs?
25. Why can an LLM give a confident but incorrect answer?
26. What is prompt engineering?
27. What is the difference between a system prompt and a user prompt?
28. What are zero-shot and few-shot prompting?
29. How can you control an LLM's output format and behaviour?
30. What are structured outputs, and when would you use them?

## 3. Transformers, NLP, and attention

31. What is the Transformer architecture?
32. What are the main components of the original Encoder–Decoder Transformer?
33. What is the difference between an Encoder-only, Decoder-only, and Encoder–Decoder Transformer?
34. Which Transformer architecture does GPT use, and why?
35. Which Transformer architecture does BERT use, and why?
36. What is the difference between GPT and BERT?
37. What is positional encoding, and why is it needed?
38. What happens if a Transformer has no positional information?
39. How do positional encoding methods represent token positions?
40. What is self-attention?
41. What are Query, Key, and Value vectors?
42. How are Q, K, and V generated from token embeddings?
43. How is the attention score calculated using Query and Key?
44. Why is the dot product divided by the square root of the key dimension?
45. Why is Softmax applied to attention scores?
46. What would happen if Softmax were not used?
47. Can attention be implemented without Softmax? What alternatives exist?
48. How are attention weights applied to Value vectors?
49. What is masked self-attention, and why does GPT use it?
50. What is multi-head attention, and why is it useful?
51. Explain self-attention using the sentence: “Ayush and Vivek are friends.”
52. For “Ayush and Vivek are friends,” what are the Q, K, and V vectors conceptually, and how would the attention scores be calculated?
53. How does attention help a model understand relationships between words such as pronouns and the words they refer to?
54. What is the difference between RNNs and Transformers?
55. What are embeddings in NLP?
56. What is the difference between an encoder model and an embedding model?
57. What are BERT and RoBERTa, and where might they be used?

## 4. RAG fundamentals and document processing

58. What is Retrieval-Augmented Generation (RAG)?
59. Why would you choose RAG instead of fine-tuning an LLM?
60. Explain the complete end-to-end RAG pipeline.
61. What are the ingestion-time and query-time stages in RAG?
62. How do you load documents from enterprise applications?
63. Which file formats can a document-processing pipeline support?
64. How do you extract text from PDFs, Word documents, spreadsheets, and PowerPoint files?
65. How would you process scanned PDFs or image-based documents?
66. What is OCR, and when is it needed?
67. What is document chunking, and why is it important?
68. What are fixed-size, recursive-character, and semantic chunking strategies?
69. How do you choose an appropriate chunk size?
70. What is chunk overlap, and why might it help?
71. What problems can occur when chunks are too small or too large?
72. Which metadata would you store with each document chunk?
73. How do you generate embeddings for document chunks?
74. Why should the query and document use compatible embedding models?
75. How do you update the vector index when a document is added, changed, or deleted?
76. How do you prevent outdated document chunks from being returned?
77. What is permission-aware RAG?
78. How do you ensure that users retrieve only documents they are authorized to access?

## 5. Vector databases, vector search, and retrieval optimization

79. What is a vector database?
80. How is a vector database different from a relational database?
81. What information is stored in a vector database besides the embedding itself?
82. What is vector indexing, and why is an index needed?
83. What is an indexing strategy, and how do you choose one?
84. How does vector search work internally?
85. Which algorithms are used for nearest-neighbour search in vector databases?
86. What is an exact nearest-neighbour search?
87. What is Approximate Nearest Neighbour (ANN) search, and why is it used?
88. What is a Flat or brute-force index?
89. What is HNSW, and how does its graph-based search work at a high level?
90. What is IVF, and how does clustering help narrow the search?
91. What is Product Quantization (PQ), and why is vector compression useful?
92. What are the trade-offs between Flat, HNSW, IVF, and PQ indexes?
93. What is cosine similarity, and how is it calculated?
94. What is the difference between cosine similarity, dot-product similarity, and Euclidean distance?
95. What is semantic search?
96. How is semantic search different from keyword search?
97. What is hybrid search, and why combine keyword and vector search?
98. What is metadata filtering?
99. Why is metadata filtering useful for relevance, performance, and access control?
100. How do you apply metadata filters before or during vector search?
101. What is top-K retrieval, and how do you choose K?
102. What is reranking?
103. How is reranking different from cosine-similarity retrieval?
104. What is a cross-encoder reranker, and how does it score query–document pairs?
105. What are BGE Reranker and Cohere Rerank?
106. What is contextual compression?
107. How does contextual compression differ from reranking?
108. How would you improve retrieval when the top results are irrelevant?
109. How would you investigate a case where the retrieved chunks are relevant but the generated answer is wrong?
110. What is the difference between retrieval precision and retrieval recall?
111. How do you balance retrieval speed, relevance, and cost?
112. What is the difference between FAISS, Chroma, Pinecone, and Milvus?
113. When would you choose FAISS instead of a managed vector database such as Pinecone?

## 6. Multimodal RAG and image retrieval

114. What is Multimodal RAG, and how is it different from text-only RAG?
115. How can a Multimodal RAG system process both text and images?
116. How would you ingest a PDF that contains paragraphs, tables, charts, and diagrams?
117. How can OCR and vision models be used when processing images?
118. How can image content be represented for retrieval: image embeddings, captions, or extracted text?
119. Suppose you have 1,000 images. How would you retrieve the five images most relevant to a text query?
120. Explain two approaches for retrieving the top five images from a collection of 1,000 images.
121. How does CLIP-based image retrieval work?
122. How does CLIP map text and images into a shared embedding space?
123. How do you generate and store embeddings for 1,000 images?
124. How do you convert a user's text query into a CLIP text embedding?
125. How do you compare the query embedding with image embeddings?
126. How do cosine similarity and top-K ranking help retrieve the five most relevant images?
127. How would a classification-based image retrieval approach work, and how is it different from CLIP retrieval?
128. When would you choose CLIP over a conventional image-classification model for text-to-image search?
129. How would you return the original images after retrieving their vector IDs?

## 7. Agents, Agentic AI, LangChain, LangGraph, and CrewAI

130. What is an AI agent?
131. What is Agentic AI?
132. What is the difference between Generative AI and Agentic AI?
133. What are the main components of an AI agent?
134. How does an agent use an LLM to decide which action to take?
135. What is tool calling or function calling?
136. How does an agent interact with external APIs and databases?
137. What is the difference between a deterministic workflow and an agentic workflow?
138. What is a multi-agent system?
139. When would you use multiple specialized agents instead of one agent?
140. How does a supervisor or router agent coordinate multiple agents?
141. How does the supervisor decide between RAG, NL2SQL, developer assistance, and a normal conversational response?
142. What is LangChain, and what role can it play in a RAG application?
143. What is LangGraph, and how is it different from LangChain?
144. What are nodes, edges, conditional edges, and shared state in LangGraph?
145. How do you pass state between LangGraph nodes?
146. How do you implement routing and conditional transitions in LangGraph?
147. How do you handle retries, errors, and fallback paths in LangGraph?
148. What is a checkpoint in LangGraph, and why is it useful?
149. What is human-in-the-loop in LangGraph?
150. How can `interrupt()` pause a LangGraph workflow for human approval, and how can execution resume?
151. What is CrewAI, and how does it organize agents, tasks, and crews?
152. What is the difference between LangGraph and CrewAI?
153. How would you decide whether to use LangGraph, CrewAI, or a simpler chain?
154. How do you prevent agents from entering an infinite loop or repeatedly calling tools?
155. How do you validate an agent's tool inputs and outputs?
156. How would you design an enterprise multi-agent chatbot for different business functions?

## 8. NL2SQL, APIs, and enterprise integrations

157. What is an NL2SQL agent?
158. How does an NL2SQL agent convert a natural-language question into SQL?
159. How does the agent identify the correct database tables, columns, and relationships?
160. How do you validate generated SQL before execution?
161. How do you prevent SQL injection and unauthorized database operations?
162. Why should an NL2SQL agent normally use read-only database permissions?
163. How does a Python agent connect to a database using SQLAlchemy or a database connector?
164. How can an agent call REST APIs using Python?
165. What is the role of MCP when exposing tools to an AI agent?
166. What is the Model Context Protocol (MCP)?
167. How is MCP different from a one-off custom tool integration?
168. How can an MCP server expose database or enterprise application tools?

## 9. Chatbot testing, evaluation, and reliability

169. How do you test your chatbot application?
170. What is the difference between unit testing, integration testing, and end-to-end testing?
171. How do you test document ingestion, chunking, embedding generation, and retrieval independently?
172. How do you test whether the retrieved chunks actually answer the user's question?
173. How do you evaluate the quality of an LLM-generated answer?
174. What is RAGAS?
175. When would you choose RAGAS for evaluating a RAG application?
176. What are faithfulness, answer relevancy, context precision, and context recall?
177. What test dataset is needed to evaluate a RAG pipeline?
178. What is the difference between test cases and LLM evaluation metrics?
179. How do you measure retrieval quality using Precision@K, Recall@K, or MRR?
180. How do you evaluate hallucination, answer correctness, and groundedness?
181. How would you investigate a chatbot that retrieves relevant content but still gives an incorrect answer?
182. How do you test prompt injection and unauthorized access?
183. How do you conduct load and performance testing for a chatbot?
184. Which metrics would you monitor in production: latency, throughput, errors, token use, and retrieval quality?

## 10. Security, privacy, and guardrails

185. What are guardrails in an LLM application?
186. How do you protect an enterprise chatbot against prompt injection?
187. How do you authenticate and authorize users before retrieving internal information?
188. How do you implement role-based access control in a RAG pipeline?
189. What is PII, and how would you protect it in an enterprise chatbot?
190. At which stages of a RAG pipeline should PII detection or masking happen?
191. How would you handle a request for another employee's or patient's personal information?
192. How do you secure MCP tools and their API access?
193. Why are least-privilege permissions important for agents?
194. How would you add audit logging for agent and tool actions?
195. When should a human approval step be required before an agent performs an action?

## 11. Python programming and fundamentals

196. What are the differences between lists, tuples, sets, and dictionaries?
197. What are Python generators, and how does `yield` work?
198. Why are generators memory-efficient?
199. What is reference counting in Python?
200. How does Python garbage collection work, including cyclic references?
201. What is the Global Interpreter Lock (GIL)?
202. How does the GIL affect multithreading and multiprocessing?
203. What is operator overloading, and which dunder methods are commonly used?
204. How would you count the frequency of each character in a string using a dictionary?
205. How would you sort characters by frequency in descending order?
206. How would you solve character-frequency sorting without `Counter()` or `sorted()`?
207. How would you combine corresponding elements from two lists into tuples?
208. How does Python's `zip()` function work?
209. How would you handle exceptions in a Python backend API?
210. How would you structure a Python FastAPI application?

## 12. Machine Learning and Deep Learning

211. What is Machine Learning?
212. What is the difference between supervised and unsupervised learning?
213. What is the difference between classification and regression?
214. What is the difference between traditional Machine Learning and Deep Learning?
215. What are feature engineering and feature selection?
216. What is data leakage, and how do you prevent it?
217. What is overfitting and underfitting?
218. What is the bias–variance trade-off?
219. Why do we split data into training, validation, and test sets?
220. How do you perform a train–test split, and why use stratification?
221. What is feature scaling?
222. What is the difference between StandardScaler, MinMaxScaler, and RobustScaler?
223. Why should a scaler be fitted only on the training data?
224. Which ML algorithms are sensitive to feature scaling?
225. Do tree-based models generally require feature scaling?
226. What is concept drift, and how do you detect it?
227. How do you monitor a model after deployment?
228. When should a model be retrained?
229. What is the difference between an ANN, CNN, and RNN?
230. What is TensorFlow, and what is Keras?
231. What is PyTorch, and what is autograd?
232. When would you use Scikit-learn, PyTorch, or TensorFlow?

## 13. Pandas and NumPy

233. What is the difference between a Pandas Series and DataFrame?
234. What does `astype()` do in Pandas?
235. How do you handle columns containing mixed data types?
236. What is the purpose of a DataFrame index?
237. What is the difference between `set_index()` and `reset_index()`?
238. What is the difference between `merge()` and `concat()`?
239. How does `groupby()` work, and what useful options does it support?
240. How do you handle missing values in Pandas?
241. How do you improve Pandas performance when processing large datasets?
242. When would you move from Pandas to PySpark, Dask, or another distributed processing tool?
243. What is the difference between a NumPy array and a Python list?
244. What is vectorization in NumPy, and why is it faster than Python loops?
245. What is broadcasting in NumPy?
246. What is the difference between basic slicing and advanced indexing?
247. What is the difference between a NumPy view and a copy?
248. Why can chained indexing cause unexpected results in Pandas?
249. How do data types, broadcasting, and floating-point precision affect NumPy calculations?

## 14. Deployment, scalability, and monitoring

250. How would you deploy a FastAPI-based chatbot to the cloud?
251. How would you deploy an enterprise chatbot on Azure?
252. What roles can Azure App Service, Azure Container Apps, and Azure Container Registry play?
253. How would you store documents and secrets securely in the cloud?
254. How would you use Azure Blob Storage, Key Vault, Entra ID, and Application Insights in this architecture?
255. How would you support around 10,000 employees using the chatbot?
256. How would you scale the backend for high concurrent traffic?
257. Why would you use asynchronous APIs, caching, and load balancing?
258. What would you monitor in production, and how would you investigate failures?
259. What is the ELK Stack, and how do Elasticsearch, Logstash, and Kibana work together?
260. How would you handle API timeouts, retries, rate limits, and LLM provider failures?

---

## Current-chat question checklist

These are the direct prompts from the current conversation, mapped to the sections above. Some are already represented as more detailed questions in the main list.

- [ ] How do you test your chatbot application?
- [ ] What is Multimodal RAG?
- [ ] How do images and text work in Multimodal RAG?
- [ ] With 1,000 images, how can we retrieve the top 5 using two algorithms?
- [ ] How does CLIP-based image retrieval work?
- [ ] Which Transformer architecture does GPT use?
- [ ] Why does GPT use the Decoder-only Transformer?
- [ ] What is positional encoding?
- [ ] What happens if positional encoding is not used?
- [ ] What is a self-attention score?
- [ ] Explain self-attention using “Ayush and Vivek are friends.”
- [ ] Show the Q, K, and V concept for that sentence.
- [ ] Why do we use Softmax?
- [ ] How can attention work without Softmax?
- [ ] What is metadata filtering?
- [ ] Why is metadata filtering helpful?
- [ ] What is a vector database?
- [ ] What is an indexing strategy?
- [ ] Which algorithms are used to store vectors in an index?
- [ ] How does vector search work, and which algorithms does it use?
- [ ] What is reranking?
- [ ] Reranking versus cosine similarity: what is the difference?
- [ ] What is contextual compression?
- [ ] Count and sort characters by occurrence in descending order.
- [ ] Explain the character-frequency sorting code.
- [ ] Solve character-frequency sorting without built-in sorting or Counter functions.
- [ ] Pair elements from two lists using `zip()`.
- [ ] Write the Counter-based frequency sorting solution in two lines.

## How to use this repository

- Add interview-ready spoken answers under `answers/`.
- Add runnable examples under `code/`.
- Add architecture diagrams and formulas under `notes/`.
- Use checkboxes to track questions you can answer confidently.
- Keep answers grounded in what you actually implemented; distinguish project experience from technologies you only studied.
