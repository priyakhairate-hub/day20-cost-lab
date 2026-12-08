# Findings for Brightmart

**Recommendation: use the small model for return, refund and warranty questions.**

- Both models gave the correct policy answer at temperature 0.
- Small model: 0.6 s per answer, about ₹17 a month for 10,000 chats.
- Large model: 2.1 s per answer, about ₹452 a month for 10,000 chats.

The small model is about 3x faster and about 26x cheaper with the same answer for these questions.
Keep the large model only for hard or unusual cases, routed by difficulty.
