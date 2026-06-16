# Layers of Reality

### Challenge Description

> Everything started when our friend Koussay Aissaoui, a regular FST student driven by a passion for solving mysteries, woke up on January 31st, 2026 with a strange feeling.At first, everything seemed normal…
But at the same time, it wasn’t. Something was off.
As he looked around, he realized he was no longer in the world he knew. The familiar had become unfamiliar. The rules felt different.
In this other universe, our friend no longer existed as Koussay Aissaoui.He had a new identity, Abdou Dhifi.
Trying to understand this distorted version of reality, he began exploring his faculty — a place that should have felt familiar.That’s when he found an image.At first glance, it looked completely normal.
But in this universe, nothing was truly what it seemed.
Hidden DEEP INSIDE the image were secrets waiting to be uncovered.



The challenge provides a **normal-looking PNG image**.

---

- Initial steganography attempts using **zsteg** did not reveal anything useful.

- Carefully reading the challenge description highlights the phrase **“HIDDEN DEEP INSIDE the image”**, notably the **only sentence written in all caps**.

- This wording strongly hints at **embedded data**, which naturally leads to using **binwalk**.

---

### Solution Paths

#### Method 1 — Manual (Longer)

1. Extract embedded files from the image:

    `binwalk -e Logo.png`

2. Navigate into the extracted directory.

3. Read `sa7it.txt`, which hints at deeper layers.

4. Notice the presence of `layer2.png`, indicating a **multi-layer embedding mechanism**.

5. Run `binwalk` again on `layer2.png`.

6. Repeat the same process once more for the third layer.

7. Finally, read `flag.txt`:

    `CyberQuest{r3cursiv3_binw4lk_m4st33r}`

---

#### Method 2 — Recursive (Best)

- Knowing that files may be **embedded recursively**, use binwalk’s recursive extraction option:

    `binwalk -Me fst_logo.png`

- Navigate through the automatically extracted directories.

- Locate `flag.txt` directly and retrieve the same flag.

---

### Key Takeaway

This challenge teaches the importance of **recursive analysis** and reinforces that embedded files may exist **several layers deep**, making `binwalk -M` a powerful and efficient approach.


