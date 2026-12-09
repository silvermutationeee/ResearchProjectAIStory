**Research question**  
Does showing Qwen all four sentences before the ending help it generate an ending closer in meaning to the human written original than showing it only sentences 3 and 4?

**Hypothesis**  
The average paired BERTScore F1 difference (four sentences minus two sentences) will be positive. The earlier details in the stories will provide more information that leads the stories outcome closer to the original story.

**Conclusion:**

Giving Qwen the first two sentences of a story helped it write endings that were slightly closer to the originals in this dataset. Across 1,000 stories, the average BERTScore rose from **0.8899** with two sentences, up to **0.8925** with four sentences. This does support the hypothesis, but only marginally.

The heatmap suggests that what the setup says may matter more than how long it is. The improvement was weakly linked to words that appeared in both the added setup and the original ending. The length of the setup had little relationship with the improvement of the conclusions.

**Limitations:**

**We used short stories that were concise enough to just be plot points:**
  Longer stories would have been preferred, but the processing time was much longer when testing with other datasets and we ultimately decided to choose a dataset that was easier to work with.

**Manual review was required:**
  Reading all of the original stories, and then the two generated results, is a lot of work. If the stories were larger, we would have needed an entire team to review larger stories.

**The score improvement was small:**
  Adding the full 4 sentences before the conclusion in to the model only improved the BERTScore by about 0.0028 on average. That appears to be rather insignificant, but further testing on different datasets is needed.
