# Title

Dynamic Topic Model for Gensim.
## Abstract

Dynamic Topic Models [http://www.stat.uchicago.edu/~lafferty/pdf/dtm.pdf,https://en.wikipedia.org/wiki/Dynamic_topic_model] are used to model the evolution of topics in a corpus, over time. The Dynamic Topic Model is part of a class of probabilistic topic models, and unlike the previous models developed [https://www.cs.princeton.edu/~blei/papers/Blei2012.pdf], takes into account time-series data. The idea behind this project proposal is to implement Dynamic Topic Models while taking care of Gensim's philosophy of being memory-independent and robust. There is already an academic implementation available in C++ [https://code.google.com/archive/p/princeton-statistical-learning/downloads], but it is not well-supported and the python wrapper already implemented [https://radimrehurek.com/gensim/models/wrappers/dtmmodel.html] uses this rather flimsy academic implementation. Completing this project would be of great use in the industry, and in academia [e.g http://nlp.stanford.edu/pubs/hall-emnlp08.pdf,http://jmlr.org/proceedings/papers/v28/shalit13.pd] where having a quick implementation of Dynamic Topic Models would do wonders, especially in the Humanities [http://sappingattention.blogspot.in/2013/01/keeping-words-in-topic-models.html] where evolution of topics in literature and sociology is heavily studied. This work can be extended to include Document Influence Models [https://www.cs.princeton.edu/~blei/papers/GerrishBlei2010.pdf], where the influence of certain documents affect topic evolution. My personal interest in this project is motivated by my extensive use of Dynamic Topic Models for my research work on tracking evolution of Computer Science research topics on academic graph data sets, and have a fair amount of experience on working with various topic models [https://github.com/santonus/bigscholarlydata].

## Technical Details

Dynamic Topic Models were first described here [2]. One of the main tenets of the Dynamic Topic Model is that the topics in time `t` have evolved from the topics in time `t-1`. To make this happen, there is a relationship between the hyper parameters associated with each time slice. All of this is a stark difference from your typical LDA implementation, and the challenges/differences in DTM start making themselves clear now.
For starters, we can't sample documents and the topics they've evolved from the way we normally do. In typical language modeling applications, Dirichlet distributions are used to model uncertainty about the distributions over words. However, the Dirichlet is not amenable to sequential modeling. Blei's paper describes the models for drawing your parameters (α, β), and the topics. As described by him - "Our approach is thus to model sequences of compositional random variables by chaining Gaussian distributions in a dynamic model and mapping the emitted values to the simplex." How this works into our code would be a topic of discussion.

We are soon faced with another small problem - "Working with time series over the natural parameters enables the use of Gaussian models for the time dynamics; however, due to the nonconjugacy of the Gaussian and multinomial models, posterior inference is intractable."  He goes on to explain a  variational method for approximate posterior inference. They suggest Kalman Filtering [https://en.wikipedia.org/wiki/Kalman_filter] and Wavelet Regression as ways to go about this. 

Other things to keep in mind while going about this project is Gensim's philosophy of not loading in memory, and addressing the lack of a timed stream functionality. 

## Schedule of Deliverables

### May 25th -  June 7th

**You need to accomplish this to mid-term.**

### June 8th - June 21th

**You need to accomplish this to mid-term.**

### June 22nd - July 5th

### July 6th - July 19th

### July 20th - August 2nd

### August 3rd - August 16th

### August 17th - August 21th 19:00 UTC

**Week to scrub code, write tests, improve documentation, etc.**

## Future works

The project timeline described above does not include an implementation across multiple cores, but an extension to include this can be attempted. Ideas used in Dynamic Topic Model are also used in Document Influence Model, and this could be a direction to go in after Dynamic Topic Model is implemented.

## Open Source Development Experience

My first tryst with Open Source Development was when I was learning it through Code Combat [https://codecombat.com/], a popular game used to learn Python and JavaScript. While playing, I stumbled across an error [https://github.com/differentmatt/filbert/issues/25] in the sorting function. This had me stuck, so I decided to dive in and fix the bug [https://github.com/differentmatt/filbert/pull/42] - it was quite nice to see my contribution in a game I enjoyed playing. Since, I have been largely working on research work in data science and stepped away from open source contribution, but some of this academic work has been made public [https://github.com/bhargavvader/CASApythonPort], and I hope it has helped those who needed help in porting MATLAB to Python and do work in Blind Source Separation. I look forward to getting back to regularly contributing to the Open Source and Machine Learning Community.

## Academic Experience

I am a final year Undergraduate Computer Science student enrolled at BITS Pilani University, India. I have undertaken a variety of Data Science projects and coursework, my most recent in being analyzing growth of topics in Computer Science research areas using the Microsoft Academic Graph [http://research.microsoft.com/en-us/projects/mag/]. I have worked in Machine Learning start-ups [zero.ai] and undertaken research projects on Mining High-Dimensional Datasets with pioneering researchers such as Prof. Ashwin Srinivasan [http://www.bits-pilani.ac.in/goa/ashwin/profile].

## Why this project?

Implementing Dynamic Topic Models came from a rather selfish point of view - I wanted a python implementation of it to use in my undergraduate research project! I have a fair amount of experience in the mathematical theory and implementation of Topic Models because of my use of the same in my final year university project, and in pet projects. I am glad to have a formal platform to implement Dynamic Topic Models and look forward to contributing to Gensim towards this end. It would also be a great joy to be a part of a project which will most definitely be used by a large number of people in industry and academia. 

## Appendix