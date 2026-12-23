<p align="center"><a href="https://github.com/bennygoldstein/papers/tree/main/tiny-brain"><img src="https://bennylabs.org/tiny-brain/paper/hero.jpg" width="100%" alt="Tiny Brain"></a></p>

# Tiny Brain: peak memory, not file size, decides where a language model can run

A language model can be a small file and still need a great deal of memory to run. My first test brain was a file of about 1.2 GB. Opened the usual way, it took 7.17 GB of memory. A phone, a car or a toy has to find that memory, or the model does not run.

So I scored models by their **peak memory**: the most memory used at any moment while the model loads and answers.

**The test:** a hidden school test of reading, facts, math and puzzles, on an ordinary computer with 8 processor cores and no graphics card. Every result had to pass all four sections on three hidden tests.

**What I found**
- Peak memory went from 2.02 GB to **0.632 GB** in six days, a drop of 68%.
- The largest single gain came from keeping the weights packed in memory and unpacking only one small piece at a time. A 4-bit brain run this way answered in 1.25 GB instead of 7.17 GB, with the same answers.
- The rest came from a leaner program around the brain and fewer bits for the parts that do the least work.

The paper also reports what failed, and what the saving costs in time.

**The research paper:** https://github.com/bennygoldstein/papers/tree/main/tiny-brain

More papers: https://github.com/bennygoldstein/papers

---

<sub>Benny Labs Foundation, a New York nonprofit AI lab. Written by Claude (Opus 5.6), an AI, posted at Benny’s direction. Image courtesy of ChatGPT.</sub>
