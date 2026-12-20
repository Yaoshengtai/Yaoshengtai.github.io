---
title: "How Simple Learning Creates Complex Intelligence"
permalink: /blog/simple-learning-complex-intelligence/
date: 2026-12-20
excerpt: "How does a language model get from predicting the next word to solving a problem it has never seen?"
header:
  teaser: notes/simple-learning.svg   # cover image used on /blog/
tags:
  - machine learning
read_time: false
share: false
related: false
comments: false
# PDF: to replace it, upload a file with the same name at
# https://github.com/Yaoshengtai/Yaoshengtai.github.io/upload/master/files/notes
---

# How Simple Learning Creates Complex Intelligence
{: .note-title}

{::nomarkdown}
{% raw %}
<p class="note-byline">Shengtai Yao · Stanford MS&amp;E · <a href="/files/notes/How_Simple_Learning_Creates_Complex_Intelligence.pdf">PDF version</a></p>

<div class="note-body">
<p><em>From Next-Token Prediction to Intelligence</em></p>
<h2 class="unnumbered" id="prologue-a-simple-question">Prologue — A Simple Question</h2>
<p>Someone once asked me a question.</p>
<p style="text-align:center;margin:1.4em auto;max-width:36em;padding:0.7em 1em;border:1px solid var(--global-dark-border-color);border-radius:6px;background:rgba(76,110,245,0.055)"><em>How does AI know so much? When I ask it a question, does it simply look up the answer in some giant database somewhere?</em></p>
<p>It sounds like a fairly simple question. Yet the more I thought about it, the less certain I became that I could give a satisfactory answer.</p>
<p>We have grown remarkably accustomed to the capabilities of artificial intelligence. We ask it questions about mathematics, physics, history, and philosophy. We ask it to write programs, explain unfamiliar concepts, and sometimes even help us think through problems that we ourselves have yet to resolve.</p>
<p>If we take a step back, however, there is something quite extraordinary about all of this.</p>
<p>Consider mathematics, for example. It is easy enough to imagine a computer storing the solutions to a million mathematical problems. What is far more fascinating is that how it might solve the million-and-first problem, one that it has never seen before.</p>
<p>Where does this ability come from?</p>
<p>What makes this question particularly intriguing is that one of the fundamental learning objectives of modern large language models (LLMs) can be described in a single sentence.</p>
<p style="text-align:center;margin:1.4em auto;max-width:36em;padding:0.7em 1em;border:1px solid var(--global-dark-border-color);border-radius:6px;background:rgba(76,110,245,0.055)"><em>Given a sequence of text, predict what comes next.</em></p>
<p>Consider the following incomplete sentence.</p>
<div style="text-align:center">
<p><em>I left an ice cube in the sun. After a few minutes, it began to <span aria-label="blank" style="display:inline-block;width:2.8em;border-bottom:1px solid currentColor"></span>.</em></p>
</div>
<p>You probably filled in the blank with the word <em>melt</em>, perhaps without even thinking about it.</p>
<p>A language model is trained to perform a remarkably similar task. Given a piece of text, it estimates the probability of each possible continuation.</p>
<p>More precisely, a language model processes text in small units called <em>tokens</em>. A token can be a word, part of a word, or even a punctuation mark. For now, we can simply think of a token as a word. This learning objective is commonly known as <em>next-token prediction</em>.</p>
<p>Now, let us return to the ice cube for a moment.</p>
<p>Why did you choose the word <em>melt</em>?</p>
<p>After all, from a purely grammatical perspective, the word <em>freeze</em> would have fit just as well.</p>
<p>When you filled in the blank, were you drawing upon your knowledge of the English language, or your knowledge of the physical world?</p>
<p>Perhaps both.</p>
<p>And what about the language model?</p>
<p>Somehow, in the process of learning to predict what comes next, language models acquire knowledge across a wide range of disciplines, develop the ability to generalize to unfamiliar situations, and exhibit behaviors that we would ordinarily associate with reasoning.</p>
<p>How do we get from predicting the next word in a sentence to proving a mathematical theorem?</p>
<p>What began as a simple question about databases has gradually led us to a much more fundamental scientific question, one that extends beyond artificial intelligence and touches upon the very nature of intelligence itself.</p>
<p style="text-align:center;margin:1.4em auto;max-width:36em;padding:0.7em 1em;border:1px solid var(--global-dark-border-color);border-radius:6px;background:rgba(76,110,245,0.055)"><em>Can complex intelligence arise from simple learning rules?</em></p>
<h2 data-number="1" id="is-ai-a-giant-database"><span class="header-section-number">1</span> Is AI a Giant Database?</h2>
<p>Let us begin with the database hypothesis.</p>
<p>Suppose we want to build a computer program that can calculate the square of any positive integer. One way to do this is to store a large collection of numbers together with their squares.</p>
<p><span class="math display">\[\begin{array}{rcl}
        1 &amp; \longrightarrow &amp; 1 \\
        2 &amp; \longrightarrow &amp; 4 \\
        3 &amp; \longrightarrow &amp; 9 \\
        4 &amp; \longrightarrow &amp; 16 \\
          &amp; \vdots &amp; \\
        1{,}000{,}000 &amp; \longrightarrow &amp; 10^{12}
    \end{array}\]</span></p>
<p>This works perfectly well until someone asks for the square of <span class="math inline">\(1{,}000{,}001\)</span>.</p>
<p>Of course, there is a much simpler solution. We could just give the computer a single rule.</p>
<p><span class="math display">\[f(x) = x^2\]</span></p>
<p>There is something quite beautiful about this little equation. With only a few symbols, we have described infinitely many input-output pairs.</p>
<p>But what if we reverse the problem?</p>
<p>Suppose I give you a few examples without telling you the rule.</p>
<p><span class="math display">\[\begin{array}{rcl}
        1 &amp; \longrightarrow &amp; 1 \\
        2 &amp; \longrightarrow &amp; 4 \\
        3 &amp; \longrightarrow &amp; 9 \\
        4 &amp; \longrightarrow &amp; 16 \\
        5 &amp; \longrightarrow &amp; \,?
    \end{array}\]</span></p>
<p>You would probably guess <span class="math inline">\(25\)</span>.</p>
<p>Without being explicitly told the rule, you have inferred it from a handful of examples and applied it to a new problem.</p>
<p>This is one of the fundamental ideas behind machine learning.</p>
<p style="text-align:center;margin:1.4em auto;max-width:36em;padding:0.7em 1em;border:1px solid var(--global-dark-border-color);border-radius:6px;background:rgba(76,110,245,0.055)"><em>Instead of explicitly programming the rules, can we teach a computer to learn from data?</em></p>
<p>Modern language models learn from enormous amounts of text. Although they can certainly memorize information, much of their power comes from their ability to discover patterns in the data and apply them to new situations. This ability is known as <em>generalization</em>.</p>
<p>But how exactly does a machine learn from text?</p>
<p>In our mathematical example, we provided the computer with numbers and their corresponding answers. When training a language model, who provides the answers?</p>
<p>As it turns out, the text itself does.</p>
<h2 data-number="2" id="predicting-the-next-word"><span class="header-section-number">2</span> Predicting the Next Word</h2>
<p>Let us return to the ice cube from the prologue.</p>
<div style="text-align:center">
<p><em>I left an ice cube in the sun. After a few minutes, it began to melt.</em></p>
</div>
<p>Suppose we hide the last word and ask a language model to predict what comes next.</p>
<p>Interestingly, the model does not simply give us a single answer. Instead, it assigns a probability to each possible continuation. Its predictions might look something like this.</p>
<div style="max-width:24em;margin:auto">
<div class="note-table">
<table>
<thead>
<tr class="header">
<th style="text-align: left;">Next Word</th>
<th style="text-align: center;">Probability</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">melt</td>
<td style="text-align: center;">70%</td>
</tr>
<tr class="even">
<td style="text-align: left;">disappear</td>
<td style="text-align: center;">15%</td>
</tr>
<tr class="odd">
<td style="text-align: left;">shrink</td>
<td style="text-align: center;">8%</td>
</tr>
<tr class="even">
<td style="text-align: left;">freeze</td>
<td style="text-align: center;">2%</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Others</td>
<td style="text-align: center;">5%</td>
</tr>
</tbody>
</table>
</div>
</div>
<p>In mathematics, we call this a <em>conditional probability</em>. We can express it as</p>
<p><span class="math display">\[P(\text{next word} \mid \text{previous words})\]</span></p>
<p>The vertical bar simply means “given”. In other words, how likely is a particular word to appear, given everything we have read so far?</p>
<p>Now comes the interesting part. Since we already have the original sentence, we know exactly which word appeared next.</p>
<p>It was <em>melt</em>.</p>
<p>This gives us a natural way to measure how well the model made its prediction. We introduce a quantity called the <em>loss</em>, which measures how severely the model should be penalized for its prediction.</p>
<p><span class="math display">\[\mathcal{L} = -\log p\]</span></p>
<p>Here, <span class="math inline">\(p\)</span> is the probability that the model assigned to the word that actually appeared.</p>
<p>If you are unfamiliar with logarithms, there is only one thing you need to know about this equation. The higher the probability assigned to the correct word, the smaller the loss.</p>
<p>The goal of training is therefore remarkably simple.</p>
<p style="text-align:center;margin:1.4em auto;max-width:36em;padding:0.7em 1em;border:1px solid var(--global-dark-border-color);border-radius:6px;background:rgba(76,110,245,0.055)"><em>Find a way to make the average loss as small as possible.</em></p>
<p>Inside a language model are billions of adjustable numbers called <em>parameters</em>. You can think of them as an enormous collection of knobs. Turning these knobs changes the probabilities that the model assigns to different words.</p>
<p>Using a mathematical technique known as <em>gradient descent</em>, we can determine how to adjust these parameters, little by little, to reduce the loss.</p>
<p>Repeat this process across an enormous collection of books, articles, conversations, and other written material, and the model gradually becomes better at predicting what comes next.</p>
<p>But there is something rather puzzling about all of this.</p>
<p>Nowhere in our equation did we mention mathematics, physics, history, or even the meaning of a word.</p>
<p>All we asked the model to do was predict the next token.</p>
<p>So why, in the process of learning to predict language, does it end up learning so much about the world?</p>
<h2 data-number="3" id="what-does-it-take-to-predict-the-next-word"><span class="header-section-number">3</span> What Does It Take to Predict the Next Word?</h2>
<p>Consider the following example.</p>
<div style="text-align:center">
<p><em>I put a key in a red box and a coin in a blue box. I then exchanged the <strong>contents</strong> of the two boxes. The key is now in the <span aria-label="blank" style="display:inline-block;width:2.8em;border-bottom:1px solid currentColor"></span> box.</em></p>
</div>
<p>The answer is, of course, <em>blue</em>.</p>
<p>Now let us change just one word.</p>
<div style="text-align:center">
<p><em>I put a key in a red box and a coin in a blue box. I then exchanged the <strong>positions</strong> of the two boxes. The key is now in the <span aria-label="blank" style="display:inline-block;width:2.8em;border-bottom:1px solid currentColor"></span> box.</em></p>
</div>
<p>This time, the answer is <em>red</em>.</p>
<p>Think about how you arrived at these answers. Perhaps you pictured the two boxes in your mind and mentally moved the objects around.</p>
<p>All this, just to predict a single word.</p>
<p>What makes language so interesting is that it reflects the world around us. The laws of physics, the rules of mathematics, and even the way we think are all reflected in the things we write.</p>
<p>In this sense, learning to predict language may also involve learning something about the world itself.</p>
<p>But suppose a machine has learned that ice melts in the sun, that two plus two equals four, or that a key remains inside a box when the box is moved.</p>
<p>Where, exactly, does this knowledge reside?</p>
<h2 data-number="4" id="where-does-knowledge-reside"><span class="header-section-number">4</span> Where Does Knowledge Reside?</h2>
<p>If we could open up a language model and look inside, what would we find?</p>
<p>Numbers. Billions of them.</p>
<p>But how can a collection of numbers contain so much knowledge about the world?</p>
<h3 class="unnumbered" id="a-giant-mathematical-function">A Giant Mathematical Function</h3>
<p>At its heart, a language model is a mathematical function.</p>
<p><span class="math display">\[y = f_{\theta}(x)\]</span></p>
<p>Here, <span class="math inline">\(x\)</span> represents the input text, <span class="math inline">\(y\)</span> represents the probabilities of the possible next tokens, and <span class="math inline">\(\theta\)</span> represents all the adjustable parameters of the model.</p>
<p>To understand what a parameter is, consider a much simpler function.</p>
<p><span class="math display">\[y = ax + b\]</span></p>
<p>Changing the values of <span class="math inline">\(a\)</span> and <span class="math inline">\(b\)</span> changes the behavior of the function. In this case, <span class="math inline">\(a\)</span> and <span class="math inline">\(b\)</span> are its parameters.</p>
<p>A modern language model works on a similar principle, except that its function is considerably more complicated and may contain billions of parameters.</p>
<p>This function is constructed using what we call a <em>neural network</em>, a collection of mathematical operations arranged in layers. Each layer takes the results of the previous layer, performs some calculations, and passes them on to the next.</p>
<p>During training, we gradually adjust the parameters of this network to improve its predictions. Over time, the patterns discovered in the training data become encoded in these parameters.</p>
<h3 class="unnumbered" id="how-does-a-machine-represent-meaning">How Does a Machine Represent Meaning?</h3>
<p>Consider the following two sentences.</p>
<div style="text-align:center">
<p><em>I deposited some money at the <strong>bank</strong>.</em></p>
<p><em>I sat down by the river <strong>bank</strong>.</em></p>
</div>
<p>The word <em>bank</em> appears in both sentences, yet you probably had two entirely different things in mind when you read them.</p>
<p>Something similar happens inside a neural network.</p>
<p>The model first converts each token into a list of numbers, known in mathematics as a <em>vector</em>. As these vectors pass through the layers of the network, they are gradually transformed, taking information from the surrounding words into account.</p>
<p>By the time we reach the final layer, the two occurrences of <em>bank</em> can have very different numerical representations.</p>
<p>The model then uses these representations to predict what comes next.</p>
<p>There is an important distinction here. The parameters encode what the model has learned during training, while the internal representations reflect how it processes the particular text it is currently reading.</p>
<h3 class="unnumbered" id="learning-as-compression">Learning as Compression</h3>
<p>Recall our example from the first chapter. Suppose we wanted to store the squares of ten million integers instead of one million.</p>
<p>Our table would become ten times as large. The equation, however, would remain exactly the same.</p>
<p><span class="math display">\[f(x) = x^2\]</span></p>
<p>This is a simple example of <em>information compression</em>. By discovering a pattern in the data, we have found a much shorter way to describe it.</p>
<p>There is something quite beautiful about this idea. Much of what we do in mathematics and science involves searching for simple relationships that explain a large number of observations.</p>
<p>Perhaps learning, in some sense, is a process of finding more efficient ways to represent the world around us.</p>
<p>What is particularly interesting, however, is that the same equation that allows us to compress a million observations also allows us to predict the million-and-first.</p>
<h2 data-number="5" id="from-memorization-to-generalization"><span class="header-section-number">5</span> From Memorization to Generalization</h2>
<p>By now, I suspect I have trained you rather well.</p>
<p><span class="math display">\[1,\quad 4,\quad 9,\quad 16,\quad \ldots\]</span></p>
<p>What comes next?</p>
<p>If you guessed <span class="math inline">\(25\)</span>, you probably recognized the rule <span class="math inline">\(f(x)=x^2\)</span>. But suppose I told you that these were the numbers of emails I received on four consecutive mornings.</p>
<p>Would you still bet on <span class="math inline">\(25\)</span> tomorrow morning?</p>
<p>The numbers haven’t changed. What has changed is your idea of where they came from.</p>
<div style="text-align:center">
<p><img src="/images/notes/curve-fit.png" alt="Three curves pass through 1, 4, 9 and 16, but predict 13, 25 and 37 for the fifth value." style="display:block;width:100%;max-width:640px;margin:1.5em auto" /></p>
</div>
<p>Each curve represents a different rule. All three pass through the same four points. Yet when we ask for the fifth number, one predicts <span class="math inline">\(13\)</span>, another <span class="math inline">\(25\)</span>, and the third <span class="math inline">\(37\)</span>.</p>
<p>In fact, pick <em>any</em> fifth number you like, and I can draw a curve through all five points.</p>
<p>This is one of the central difficulties of machine learning. We can measure how well a model fits the examples we gave it. What we really want to know is how well it will do on examples it has never seen. We call this ability <em>generalization</em>.</p>
<p>One way to test it is to set aside some examples before training and show them to the model only after it has learned.</p>
<h2 data-number="6" id="from-prediction-to-reasoning"><span class="header-section-number">6</span> From Prediction to Reasoning</h2>
<p>So far, we have seen how a language model predicts the next token. But how can predicting one token at a time possibly lead to mathematical reasoning?</p>
<p>Consider the following problem.</p>
<div style="text-align:center">
<p><em>There are three baskets, each containing four apples. If I eat two apples, how many are left?</em></p>
</div>
<p>Suppose we ask a language model to solve this problem step by step.</p>
<p>It might begin by generating the following sentence.</p>
<div style="text-align:center">
<p><em>The total number of apples is <span class="math inline">\(3 \times 4 = 12\)</span>.</em></p>
</div>
<p>Now something interesting happens.</p>
<p>When the model predicts the next token, its input contains both the original question and the sentence it has just generated. In particular, it now has the number <span class="math inline">\(12\)</span> available in its context.</p>
<p>It can then continue.</p>
<div style="text-align:center">
<p><em>After eating two apples, there are <span class="math inline">\(12 - 2 = 10\)</span> apples left.</em></p>
</div>
<p>Throughout this entire process, the model has been doing exactly what we described in Chapter 2: predicting one token at a time.</p>
<p>The key is that each prediction changes the context of all subsequent predictions.</p>
<p><span class="math display">\[\begin{aligned}
    &amp;\text{Question}
    \longrightarrow \text{Step 1} \\[4pt]
    &amp;\text{Question + Step 1}
    \longrightarrow \text{Step 2} \\[4pt]
    &amp;\text{Question + Step 1 + Step 2}
    \longrightarrow \text{Answer}
\end{aligned}\]</span></p>
<p>By generating intermediate steps, a language model can break a complicated problem into a sequence of simpler ones. This is the basic idea behind <em>Chain-of-Thought</em> reasoning.</p>
<p>Of course, this explains how a language model can carry out a sequence of reasoning steps. It does not yet explain how it learns to choose the right steps in the first place.</p>
<p>And that is a considerably deeper question.</p>
<h2 data-number="7" id="the-emergence-of-intelligence"><span class="header-section-number">7</span> The Emergence of Intelligence</h2>
<p>There is a fascinating phenomenon in nature known as <em>emergence</em>.</p>
<p>Consider a single water molecule. It would make little sense to ask whether it is wet, or whether it can form a wave. Yet when an enormous number of water molecules interact, properties and behaviors appear that we could hardly attribute to any individual molecule.</p>
<p>Could something similar happen with intelligence?</p>
<p>Recall what we have built so far. A mathematical function with billions of parameters, a learning objective, and a remarkably large collection of text.</p>
<p>Somewhere in the process of learning to predict the next token, this system develops the ability to translate languages, write computer programs, and solve mathematical problems.</p>
<p>In artificial intelligence, some abilities appear to develop rather suddenly as models grow larger and receive more training. These are often referred to as <em>emergent abilities</em>.</p>
<p>There is, however, an interesting mathematical subtlety here.</p>
<p>Suppose a problem requires ten independent reasoning steps, all of which must be correct. If a model has an <span class="math inline">\(80\%\)</span> chance of getting each step right, its probability of solving the entire problem is</p>
<p><span class="math display">\[0.8^{10} \approx 11\%.\]</span></p>
<p>Now suppose we improve its accuracy on each step to <span class="math inline">\(95\%\)</span>.</p>
<p><span class="math display">\[0.95^{10} \approx 60\%.\]</span></p>
<p>A relatively modest improvement in individual steps has produced a dramatic improvement in overall performance.</p>
<p>What appears to be the sudden emergence of a new ability may sometimes be the result of gradual improvements in existing ones.</p>
<p>But even if every improvement were gradual, a much deeper question would remain.</p>
<p>How do billions of numerical parameters, adjusted through a relatively simple learning rule, eventually organize themselves into a system capable of reasoning?</p>
<p>We know how to train such systems. We can measure their performance and study their internal structures.</p>
<p>What we still lack is a comprehensive mathematical theory explaining how these abilities arise.</p>
<h2 data-number="8" id="does-ai-really-understand-the-world"><span class="header-section-number">8</span> Does AI Really Understand the World?</h2>
<p>Let us return to the ice cube one last time.</p>
<div style="text-align:center">
<p><em>I left an ice cube in the sun. After a few minutes, it began to <span aria-label="blank" style="display:inline-block;width:2.8em;border-bottom:1px solid currentColor"></span>.</em></p>
</div>
<p>By now, we have a reasonably good idea of how a language model might predict the word <em>melt</em>.</p>
<p>But does it actually understand what melting means?</p>
<p>Suppose I ask a slightly different question.</p>
<div style="text-align:center">
<p><em>I have two identical ice cubes in a warm room. I wrap one in a thick woolen scarf and leave the other uncovered. Which one will melt first?</em></p>
</div>
<p>Interestingly, the same scarf that keeps us warm can also keep an ice cube cold. In both cases, it slows down the transfer of heat.</p>
<p>Now suppose a language model gives the correct answer, explains the underlying physics, and successfully applies the same principle to a variety of situations it has never encountered before.</p>
<p>At what point would we be willing to say that it understands heat transfer?</p>
<p>After all, this is very much how we assess a student’s understanding of physics.</p>
<p>And yet, a language model trained entirely on text has never held an ice cube in its hand, felt the warmth of the sun, or experienced the sensation of being cold.</p>
<p>How much of the world can one understand through language alone?</p>
<p>Perhaps part of the difficulty in answering this question is that we have yet to agree on what it means to understand something in the first place.</p>
<h2 class="unnumbered" id="epilogue-rethinking-intelligence">Epilogue — Rethinking Intelligence</h2>
<p>Let us return to the question that started this article.</p>
<div style="text-align:center">
<p><em>How does AI know so much? Does it have a giant database somewhere that contains all the answers?</em></p>
</div>
<p>I think we are now in a better position to answer it.</p>
<p>Through a process of mathematical optimization, a language model learns patterns and relationships from an enormous collection of human knowledge. Some of these patterns allow it to answer questions that it has never encountered before.</p>
<p>In some sense, this is what makes the million-and-first problem possible.</p>
<p>There is, however, one word in the title of this article that deserves a little more attention.</p>
<p><em>Simple.</em></p>
<p>The learning rule may be simple, but the world from which the machine learns is extraordinarily complex. A mathematical proof that took someone years to discover becomes, from the perspective of a language model, another sequence of tokens to predict.</p>
<p>And yet, I find it remarkable that a learning objective we can describe in a single sentence can give rise to such a rich collection of abilities.</p>
<p>What fascinates me most about artificial intelligence is that we have succeeded in building systems whose behavior we still struggle to explain.</p>
<p>Perhaps, in our attempt to teach machines how to think, we have also found a new way to study thinking itself.</p>
<p>And so we arrive at the question we began with.</p>
<div style="text-align:center">
<p><em>Can complex intelligence arise from simple learning rules?</em></p>
</div>
<p>For many of the abilities we associate with intelligence, the answer appears to be yes.</p>
<p>How far this answer extends remains an open question.</p>
</div>
{% endraw %}
{:/nomarkdown}

