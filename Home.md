top-k with k = 5:

Now it includes: "the", "a", "an", "this", "that"

The model picks randomly from those 5. (limits the token selection to top k tokens).





Top-p with p = 0.9:

We add the probabilities from the top until the sum reaches 0.9:

"the" (0.35) → total = 0.35

"a" (0.20) → total = 0.55

"an" (0.10) → total = 0.65

"this" (0.08) → total = 0.73

"that" (0.07) → total = 0.80

"his" (0.06) → total = 0.86

"her" (0.05) → total = 0.91 ✅ ← stop here

So, Top-p = 0.9 includes these 7 words:
"the", "a", "an", "this", "that", "his", "her"

Then it randomly chooses from these. [Selects the smallest set of tokens whose combined probability ]





Temperature is for creativity

and tokens define number of tokens
