# Foundations: neural nets, the Transformer, and framing

Sources 1-6. Read 2026-12-20; full-read pass 2026-12-20 (see Not read for what is still partial). `[unverified]` marks background knowledge not checked against the source.

## Contents
- 1. Karpathy, Neural Networks: Zero to Hero
- 2. 3Blue1Brown, neural networks and transformers series
- 3. Vaswani et al., Attention Is All You Need
- 4. Alammar, The Illustrated Transformer
- 5. Sutton, The Bitter Lesson
- 6. Sutskever's reading list
- Suggested order
- Not read

## 1. Karpathy, Neural Networks: Zero to Hero

- https://karpathy.ai/zero-to-hero.html, https://github.com/karpathy/nn-zero-to-hero. Ongoing video course; 8 lectures, about 14 h of video, 30-50 h with exercises. Needs solid Python and intro calculus.
- Lectures: micrograd (scalar autograd, 2h25m); makemore 1 bigram LM and NLL; makemore 2 MLP, splits, LR tuning; makemore 3 activation and gradient statistics, BatchNorm; makemore 4 "Backprop Ninja", manual tensor-level backprop (do it as an exercise); makemore 5 WaveNet-style CNN and `torch.nn` internals; Let's build GPT; Let's build the GPT tokenizer (BPE).
- Core ideas: backprop is the chain rule on a graph, built on scalars then tensors. The LM frame (model, train, sample, NLL) stays fixed while the model grows from bigram to Transformer. Check deep-net health with activation and gradient statistics. Tokenization is its own stage and explains many odd behaviours (character counting, arithmetic, non-English text, whitespace).
- Misreadings: not an LLM product course (no RLHF, serving, RAG, agents). "Zero" assumes real Python fluency.
- Stale: the page lists Adam and residual connections as todos. Stops at GPT-2-era pretraining.
- Repo READMEs read. The course README lists exactly the 8 lectures above; the GPT-2 reproduction is a separate video, "Let's reproduce GPT-2 (124M)" (youtu.be/l8pRSuU81PU), with repo https://github.com/karpathy/build-nanogpt (clean step-by-step commits, errata list). Its README: GPT-2 124M reproduction "~1hr and ~$10" on a cloud GPU box (llm.c's later figure is 90 min / $20 on 8×A100); pretraining only, no chat finetuning ("SFT is just about swapping out the dataset"). Points to litGPT and TinyLlama for production-grade runs.
- makemore repo (README): one hackable file, char-level LM from bigram, MLP (Bengio 2003), CNN (WaveNet, "in progress"), RNN, LSTM, GRU to Transformer; default is a ~200K-param Transformer on `names.txt` (32K names, test logprob about 1.92). Lecture 5 (backprop ninja) "is not super intended to be simply watched": do the Colab exercise.
- Lecture 8 blurb: tokenizers are a separate stage with their own training set and algorithm (BPE); many odd LLM behaviours trace to tokenization and he hopes someone deletes the stage.
- Pair: 3Blue1Brown first for intuition; read lecture 7 next to Vaswani and Alammar.

## 2. 3Blue1Brown, neural networks and transformers series

- https://www.3blue1brown.com/topics/neural-networks. Ch. 1-4 basics and backprop; ch. 5 Transformers (Apr 2024), ch. 6 Attention (Apr 2024), ch. 7 How LLMs might store facts (Aug 2024). A few hours. Visual, no code.
- Ch. 1-4 (text read in part): MNIST net 784-16-16-10 with 13,002 weights and biases; cost is sum of squared errors; backprop gives the gradient (sensitivity of cost to each weight), and the "neurons that fire together wire together" analogy is flagged as imperfect. Ch. 4 does the chain rule on a one-neuron-per-layer network.
- GPT-3 arithmetic used in ch. 5: vocab 50,257 × d 12,288 = 617,558,016 embedding weights; unembedding the same size; just under 28,000 matrices of 8 types; 2,048-token context.
- Ch. 6 (attention, read in full): query and key matrices map 12,288-dim embeddings to a 128-dim space (1,572,864 params each); value map is factored into down (to 128) and up (back to 12,288) matrices, a low-rank map, so one head has about 6.3M params; 96 heads is about 600M per block; 96 layers give just under 58B attention params, about a third of 175B. Scores QKᵀ/√d_k, softmax per column, masking sets later-to-earlier entries to -inf before softmax so every position is a training example. The attention pattern is context-size squared. The "output matrix" in papers is all heads' up-projections stapled together. The lesson's notation (keys and queries as columns) is transposed relative to Vaswani. Cross-attention: keys and queries from different sequences, usually no mask.
- Ch. 7 (MLP, read in full): up-projection to 4×d (just under 50,000 rows, about 604M params), nonlinearity (ReLU for teaching; real models use GELU), down-projection; each position processed independently, result added to the residual stream. 96 MLPs are about 116B params, about two thirds of GPT-3; norm layers about 49,000 params. The lesson itself says individual neurons rarely hold one clean feature and introduces superposition: nearly-orthogonal directions grow exponentially with dimension (Johnson-Lindenstrauss), so a model can store far more features than dimensions; pointer to sparse autoencoders. The video's 10,000-vectors-in-100-dims demo was erroneous; the text corrects it and cites Nick Yoder's estimates (85° tolerance, 12,288 dims holds over 40 billion vectors).
- Core ideas: generation is predict, sample, append. Attention moves information between positions; MLPs process each position independently and hold most parameters. Temperature T flattens softmax; T→0 is argmax. Training uses every position's prediction at once, which is why it is efficient.
- Misreadings: the "Michael Jordan plays basketball" fact-storage story is an illustrative toy, not a verified circuit; the lesson says so itself (DeepMind Dec 2023 work gave only partial results). The nouns-and-adjectives head is likewise made up. King-queen vector arithmetic is a heuristic.
- Stale: dense GPT-3 numbers and original attention; no RoPE, GQA or MoE.

## 3. Vaswani et al., Attention Is All You Need

- https://arxiv.org/abs/1706.03762 (Jun 2017; v7 Aug 2023 fixes metadata only). Google Brain. 2-4 h.
- Architecture: encoder and decoder of N=6 layers; d_model 512, d_ff 2048, h=8, d_k=d_v=64, about 65M params (base). Big: d_model 1024, d_ff 4096, h=16, 213M, dropout 0.3.
- Attention(Q,K,V) = softmax(QKᵀ/√d_k)V. The √d_k keeps dot-product variance from pushing softmax into tiny-gradient regions. Multi-head costs about the same as one full-width head; one head is 0.9 BLEU worse.
- Post-norm: LayerNorm(x + Sublayer(x)). Sinusoidal positions; learned positions gave nearly identical results. Shared input, output and pre-softmax embeddings.
- Complexity per layer: self-attention O(n²·d) with O(1) sequential steps; RNN O(n·d²) with O(n).
- Training: 8 P100s; base 100k steps (12 h), big 300k steps (3.5 days). Adam β2 0.98, warmup 4,000 then inverse-sqrt decay; label smoothing 0.1 (hurts perplexity, helps BLEU).
- Results: EN-DE 28.4 BLEU (big). EN-FR 41.8 in the abstract and Table 2 but 41.0 in the body text, an inconsistency in the paper. Big model training cost 2.3e19 FLOPs.
- Misreadings: it did not invent attention (Bahdanau 2014 did); it removed recurrence. FFNs, residuals and norms matter too. GPT models are decoder-only, not this encoder-decoder. Attention maps are not explanations.
- Stale: sinusoidal positions largely replaced by RoPE (Alammar confirms). Pre-norm and gated activations as the modern default remain `[unverified]`; decoder-only is the norm (Karpathy in llm.c #481: Llama 3 is GPT-2 plus a different MLP nonlinearity and RoPE).

## 4. Alammar, The Illustrated Transformer

- https://jalammar.github.io/illustrated-transformer/ (Jun 2018; Jul 2020 positional-encoding fix; 2025 note pointing to a free course and Chapter 3 of the book at llm-book.com). 30-45 min.
- Walks the encoder-decoder model: Q, K, V of dim 64 from 512-dim embeddings; divide scores by 8 (√64); 8 heads concatenated then W^O; residual plus layer norm; masked decoder self-attention; encoder-decoder attention with Q from decoder and K, V from encoder; logits, softmax, greedy vs beam search.
- Use: the best shape-by-shape onboarding. Links Harvard's Annotated Transformer as code.
- Misreadings: describes the 2017 translation model, not decoder-only LLMs. Q/K/V are thinking aids, not literal retrieval.
- Stale: the author points to newer material for multi-query attention and RoPE. No KV cache, FlashAttention, MoE or GQA.

## 5. Sutton, The Bitter Lesson

- http://www.incompleteideas.net/IncIdeas/BitterLesson.html (13 Mar 2019). 5 minutes.
- Thesis: general methods that leverage computation win "by a large margin", because cost per unit of compute keeps falling. Human-knowledge methods help short-term and plateau.
- Cases: chess (Deep Blue 1997, search), Go (search plus self-play learning), speech (statistical HMMs, then deep learning, beat knowledge-based systems), vision (SIFT and hand features replaced by convolution).
- Search and learning are the two methods that "seem to scale arbitrarily". Build meta-methods that discover, not the contents of minds.
- Engineer's reading: prefer approaches that get better with more data, compute or test-time search; expect hand-built scaffolds to be absorbed by later models.
- Misreadings: it does not say never use domain knowledge, or that compute alone suffices. It predates GPT-3 and says nothing about LLMs. It is about research direction, not shipping this quarter.

## 6. Sutskever's reading list

- Reconstruction read: https://aman.ai/primers/ai/top-30-papers/ (links an arc.net folder, not fetchable). Cross-checked against https://punkx.org/jackdoe/30.html, https://30papers.com/ and https://tensorlabbet.com/2024/09/24/ai-reading-list/. Provenance: Carmack recalled about 40 papers received around 2020 with "you'll know 90% of what matters today"; the email was lost; the surviving 27 items trace to an arc.net folder shared on X in May 2024. Sutskever has never confirmed any version.
- The circulating list has 27 items (punkx, 30papers, tensorlabbet); the aman.ai page says "Top 30" but reconstructs 26 and omits The Annotated Transformer (Harvard NLP). Its later Meta, HuggingFace, Stanford and Misc sections are the page author's additions, not Sutskever's; PaperTrace's "top 30" adds multi-token prediction, DPR, RAG and Zephyr, also not original.
- The 27 (aman.ai's 26 plus The Annotated Transformer, which punkx lists first): First Law of Complexodynamics; Unreasonable Effectiveness of RNNs; Understanding LSTM Networks; RNN Regularization; Keeping Neural Networks Simple (MDL of weights); Pointer Networks; AlexNet; Order Matters (seq2seq for sets); GPipe; ResNet; Dilated Convolutions; Neural Message Passing for Quantum Chemistry; Attention Is All You Need; Bahdanau attention; Identity Mappings in ResNets; Relational Reasoning module; Variational Lossy Autoencoder; Relational RNNs; Coffee Automaton; Neural Turing Machines; Deep Speech 2; Kaplan Scaling Laws; MDL tutorial; Legg, Machine Super Intelligence; Kolmogorov Complexity and Algorithmic Randomness (from p. 434); CS231n. Dates 1993-2020. Sutskever co-authored AlexNet, RNN Regularization and Variational Lossy Autoencoder. Only 7 of 27 concern compression/MDL/Kolmogorov.
- Themes: sequence models, residual vision nets, attention, memory and relational architectures, scaling, and learning as compression (MDL, Kolmogorov).
- Caution: the page's summaries look machine-written and partly wrong (the Hinton/van Camp summary borrows from the dropout paper). Read the primary papers.
- Gaps: nothing on RLHF, value functions or continual learning, instruction tuning, diffusion, RAG, agents or inference. Kaplan's allocation was revised by Chinchilla.
- Order: don't read in list order. RNN post, LSTM, AlexNet, ResNet, Bahdanau, Attention, Scaling Laws; information-theory items last or skip.

## Suggested order

3Blue1Brown ch. 1-7 → Alammar → Vaswani → Zero to Hero (lecture 7 next to the paper, then lecture 8) → Sutskever highlights → Bitter Lesson as framing.

## Not read

- Karpathy: YouTube videos (no transcript reachable) and the lecture notebooks and repo code (only READMEs read). nanoGPT repo is covered in scaling-and-systems.
- 3Blue1Brown ch. 1-4: first roughly 10,000 characters of each lesson only; ch. 5 not re-read this pass; ch. 6-7 read in full. Videos not watched.
- Sutskever list: the arc.net folder (not fetchable) and every primary paper on it (only titles and secondary summaries seen; no abstracts read).
