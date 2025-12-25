# How the Regret-o-Meter Scoring Works

The Regret-o-Meter isn’t just throwing numbers around—it combines AI and simple heuristics to rate your daily chaos. Here’s a breakdown of what happens **behind the scenes**:

---

## **1. Sentiment Analysis**

* Each line of text you paste is analyzed using a pretrained **Hugging Face sentiment model**.
* **Negative sentiment** = +30 points.

  * Example: `"I forgot my assignment 😩"` → negative vibes → adds to your score.
* Positive sentiment usually adds 0 points (because happy chaos isn’t regretful).

---

## **2. Regret Trigger Words**

* Certain words/phrases indicate self-blame or regret. These include:
  `"oops"`, `"shouldn't"`, `"why"`, `"ugh"`, `"forgot"`
* Each match adds **+20 points** to the line’s score.
* This captures everyday mistakes that AI sentiment might miss.

---

## **3. Sarcasm Detection**

* Lines with sarcasm get extra points for chaotic vibes.
* Phrases like `"great idea"`, `"sure"`, `"yeah right"`, `"totally"`, `"amazing 🙃"`, `"of course 🙄"` trigger **+25 points**.
* Example: `"Sure, I’ll start my assignment tomorrow 🙄"` → sarcasm recognized → boosts score.

---

## **4. Self-Blame Words**

* Lines with words like `"stupid"`, `"idiot"`, `"never again"`, `"fool"`, `"dumb"` add **+20 points**.
* Example: `"I’m such an idiot for forgetting my wallet"` → score goes up.

---

## **5. Emoji Scoring**

* Emojis carry emotional weight, so they adjust the score:

  * 😢 → +10
  * 😭 → +15
  * 🙄 → +10
  * 😩 → +10
  * 😂 → -5 (sometimes chaos is funny, reduces regret slightly)
* The AI counts **all matching emojis in a line** and adjusts the score accordingly.

---

## **6. Aggregating Scores**

1. Each line gets its **individual score** based on the above rules.
2. **Average score** across all lines → your **Regret Score (0–100)**.
3. The **line with the highest score** → highlighted as your **Top Regret**.
4. Based on the average score, the app chooses a **cheeky comment**:

   * 0–30 → “Smooth operator, zero regrets.”
   * 31–60 → “Mildly questionable choices today.”
   * 61–100 → “Legendary chaos detected.”

---

## **Summary**

Your Regret-o-Meter score = **Negative sentiment + Regret triggers + Sarcasm + Self-blame + Emoji impact**, averaged over all lines.

This clever mix makes the meter both **funny** and surprisingly **accurate at detecting everyday chaos**.

