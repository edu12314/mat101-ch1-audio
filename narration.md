# MAT 101 · Chapter 1 — narration script

97 lines · ~2783 words · est. 22 min

Voice: Leda · Egyptian Arabic, mathematical terms in English.

## §1.1 · Real numbers — الأعداد الحقيقية

**1. Chapter 1 · opening**

- say: أهلاً بيك في Chapter One. الفصل ده اسمه algebraic fundamentals، وهو أساس كل اللي جاي، فخلينا نمشي عليه بالتفصيل، حتة حتة، من غير ما نتخطى خطوة.
- screen: `\text{Chapter 1 · Algebraic fundamentals}`
- animate: Chapter card fades up on the empty board, sits centred; the paper background stays clean.

**2. N · natural numbers**

- say: أول مجموعة في الرياضة: الـ natural numbers، ورمزها N. دي أرقام العدّ: one, two, three، وماشي على طول. مش فيها صفر، ومش فيها سالب.
- screen: `\mathbb{N}=\{1,2,3,\dots\}`
- animate: Card slides up and out. N appears in the same slot with a scale-pop (100% → 104% → 100%) as the word "N" is said.

**3. Z · integers**

- say: لو ضفنا الصفر والسوالب، بقى عندنا الـ integers، Z. يعني minus three، minus two، minus one، zero، one، two، وفي الاتجاهين على طول.
- screen: `\mathbb{Z}=\{\dots,-3,-2,-1,0,1,2,3,\dots\}`
- animate: Z slides in below N and pushes N up slightly; the ellipsis at both ends of Z draws outward left and right.

**4. Q · rational numbers**

- say: بعدهم الـ rational numbers، Q. أي رقم ينفع تكتبه p over q، بشرط إن p و q أعداد صحيحة، و q مش بيساوي zero. نص، تلات ترباع، minus سبعة على تلاتة، كلهم rational.
- screen: `\mathbb{Q}=\left\{\dfrac{p}{q}\;:\;p,q\in\mathbb{Z},\;q\neq 0\right\}`
- animate: Q slides in below Z; the fraction p/q assembles part by part (p, then the bar drawing left-to-right, then q), then the condition q≠0 pops in.

**5. irrational numbers**

- say: لكن فيه أرقام مستحيل تتكتب ككسر، زي root two، و pi. دول الـ irrational numbers. وده مش تقريب، ده إثبات: root two مش كسر أبداً.
- screen: `\sqrt{2}\quad \pi`
- animate: The row widens: √2 fades in on the left, π on the right, and the caption "irrational · not a fraction" fades under them.

**6. R · the real numbers**

- say: نجمع الاتنين مع بعض، الـ rational والـ irrational، يبقى عندنا الـ real numbers، R. وكل رقم بتقابله في المسائل هو real number. وبالترتيب: N جوه Z، و Z جوه Q، و Q جوه R.
- screen: `\mathbb{R}=\mathbb{Q}\;\cup\;(\text{irrationals})\quad \mathbb{N}\subset\mathbb{Z}\subset\mathbb{Q}\subset\mathbb{R}`
- animate: R slides in below Q; then the chain N⊂Z⊂Q⊂R draws its four subset signs one after another, left to right, each with a quick pulse as it lands.

**7. C · complex numbers**

- say: آخر حاجة في الـ section: المعادلة x squared plus one يساوي zero ملهاش حل في R، لأن أي مربع موجب. فعرّفوا رقم جديد، i، بحيث i squared يساوي minus one، وطلعنا منه الـ complex numbers، C. إحنا شغلنا في R، بس اعرف إن C موجودة.
- screen: `i^{2}=-1,\qquad \mathbb{C}=\{a+bi\}`
- animate: Everything above dims to 35% opacity; i²=−1 enters alone and pulses once, then C={a+bi} slides under it.


## §1.2–1.3 · The real line and intervals — خط الأعداد والـ intervals

**8. §1.2 · the real line**

- say: تاني فكرة، ومن أجمل أفكار الرياضة: كل real number ليه نقطة واحدة على الخط، وكل نقطة على الخط ليها real number واحد. واحدة بواحدة، مفيش تكرار ومفيش فراغ.
- screen: `\mathbb{R}\;\text{— the real line}`
- animate: A single horizontal axis draws from left to right across the stage, arrowhead last, tick marks ticking in one by one.

**9. §1.2 · points are numbers**

- say: يعني الخط ده مرايا لـ R. الرقم two مكانه هنا، و minus three مكانه هنا. والمسافة بين أي نقطتين على الخط دي مسافة بين رقمين حقيقيين.
- screen: `x\in\mathbb{R}\;\longleftrightarrow\;\text{one point}`
- animate: Two dots drop onto the axis at 2 and −3 with a small bounce; the sentence "one real number ↔ one point" appears under the axis.

**10. §1.3 · order**

- say: والخط كمان بيرتب الأرقام. a أصغر من b معناها إن فيه مسافة موجبة بينهم: b يساوي a plus d، و d أكبر من zero.
- screen: `a<b\iff b=a+d,\quad d>0`
- animate: The axis stays; the caption under it swaps to a<b ⟺ b=a+d, d>0, entering with a fade-up.

**11. §1.3 · notation**

- say: ونفس الفكرة بأربع طرق كتابة: a أصغر من b، أو b أكبر من a، أو a أصغر من أو يساوي b، أو b أكبر من أو يساوي a. الأربعة كلهم نفس المعنى بالظبط.
- screen: `a<b\qquad b>a\qquad a\le b\qquad b\ge a`
- animate: The caption morphs in place into the four notations, laid out in one row with equal spacing; each of the four pulses in turn as it is named.

**12. ]a,b[ · open interval**

- say: دلوقتي الـ intervals. القوس المفتوح معناه الطرف مش داخل. a و b بين قوسين مفتوحين يعني x أكبر من a وأصغر من b، من غير ما يشمل a ولا b. ده الـ open interval.
- screen: `]a,b[\;=\;\{x:\;a<x<b\}`
- animate: A teal segment grows from a to b above the axis, stopping short at both ends with two open circles; the caption becomes ]a,b[.

**13. [a,b] · closed interval**

- say: لو القوسين مقفولين، الطرفين داخلين: a أصغر من أو يساوي x، و x أصغر من أو يساوي b. ده الـ closed interval، وبنكتبه أقواس مربعة.
- screen: `[a,b]\;=\;\{x:\;a\le x\le b\}`
- animate: The two open circles animate into solid end-bars (the caps snap shut), so the same segment now reads [a,b].

**14. half-open intervals**

- say: وفيه النص مقفول والنص مفتوح، زي a مقفول و b مفتوح، أو العكس. الفرق كله في القوس، وهو اللي بيحدد هل النقطة في الحل ولا لأ.
- screen: `[a,b[\quad\text{and}\quad ]a,b]`
- animate: The segment splits into two half-open examples, one on each side of the axis, each with one cap shut and one open circle.

**15. infinite intervals**

- say: ولو الطرف infinity، بنكتب من a لـ infinity، أو من minus infinity لـ b. و infinity مش رقم، ده رمز إننا مكملين لحد ما نخلص، فمينفعش أبداً أقفل عليه قوس.
- screen: `]a,\infty[\quad\text{and}\quad ]-\infty,b]`
- animate: The segments become two rays: the right ray sweeps out to the arrowhead, the left ray sweeps to the left edge, with the ∞ note under them.


## §1.4 · Exponents — قواعد الأسس

**16. §1.4 · exponents**

- say: بعد كده الـ exponents، وقواعدها بتحل مسائل كتير في ثانية. القاعدة كلها مبنية على حاجة واحدة: الأساس ثابت، والأس بيتحرك.
- screen: `a^{m}\cdot a^{n}=a^{m+n}`
- animate: The first law a^m·a^n=a^{m+n} writes itself on the board, superscripts landing last.

**17. multiply · add the powers**

- say: أول قانون: لو بتضرب والأساس واحد، تجمع الأسس. a أس m في a أس n يساوي a أس m plus n. مثال: two cubed في two to the five يساوي two to the eight، لأن three plus five بeight.
- screen: `2^{3}\cdot 2^{5}=2^{8}`
- animate: The numeric example 2³·2⁵=2⁸ slides in under the law; as "three plus five" is said, the two exponents 3 and 5 lift off, travel together and merge into 8 above the equals sign.

**18. power of a power**

- say: تاني قانون: أس فوق أس، تضربهم. a أس m، الكل أس n، يساوي a أس m n. مش تجمع، تضرب.
- screen: `\left(a^{m}\right)^{n}=a^{mn}`
- animate: The law (a^m)^n=a^{mn} drops in from above onto the previous line (which dims); the two exponents slide into each other to form the product mn.

**19. power of a product**

- say: تالت قانون: لو الأساس حاصل ضرب، الأس بيروح للاتنين. a b، الكل أس m، يساوي a أس m في b أس m.
- screen: `(ab)^{m}=a^{m}b^{m}`
- animate: The product law appears: a and b separate out of the brackets and each takes a copy of the exponent m, which flies to both.

**20. zero and negative powers**

- say: ورابع: أي حاجة مش صفر، أسها zero، تساوي one. وليه؟ لأن a أس n على a أس n يساوي a أس zero، وأي حاجة على نفسها one.
- screen: `a^{0}=1\qquad a^{-n}=\frac{1}{a^{n}}`
- animate: a⁰=1 lands with a pulse; the negative-power rule slides in beside it, and the 1/aⁿ fraction builds itself (bar draws, denominator drops in).

**21. rational powers**

- say: وخامس: الأس السالب مش معناه رقم سالب، معناه مقلوب. a أس minus n يساوي one over a أس n. والكسري جذر: a أس one over n يساوي الـ n-th root of a.
- screen: `a^{\frac{1}{n}}=\sqrt[n]{a}\qquad a^{\frac{m}{n}}=\sqrt[n]{a^{m}}`
- animate: The fractional-power law appears and the radical sign draws over a; then the m slides up inside the root as an exponent.


## §1.5 · Algebraic identities — المتطابقات الجبرية

**22. §1.5 · identities**

- say: دلوقتي الـ algebraic identities. خد بالك من الفرق: الـ identity مساواة صحيحة لأي قيمة، مش معادلة بندور على حلّها.
- screen: `\text{true for every value of }a,b`
- animate: Caption "true for every value of a, b" fades in and holds for a beat, distinguishing identity from equation.

**23. square of a sum**

- say: أشهر واحدة: a plus b، الكل squared، يساوي a squared plus two a b plus b squared. الحد اللي في النص، two a b، هو اللي الناس بتنساه.
- screen: `(a+b)^{2}=a^{2}+2ab+b^{2}`
- animate: (a+b)²=a²+2ab+b² writes itself; when the middle term is named, 2ab slides in from the right, drops into the centre of the right-hand side and pulses twice.

**24. square of a difference**

- say: ولو الإشارة سالبة: a minus b، الكل squared، يساوي a squared minus two a b plus b squared. نفس الحكاية، بس الحد اللي في النص سالب.
- screen: `(a-b)^{2}=a^{2}-2ab+b^{2}`
- animate: (a−b)² appears below; the middle term now enters with a red minus sign that spins once before settling.

**25. difference of two squares**

- say: والفرق بين مربعين: a plus b في a minus b يساوي a squared minus b squared. الحدين اللي في النص بيروحوا، وده اللي بيخليها أسرع طريقة في التحليل.
- screen: `(a+b)(a-b)=a^{2}-b^{2}`
- animate: The difference of squares enters; as "the middle terms cancel" is said, the two middle terms appear briefly in the centre and strike through themselves, leaving a²−b².

**26. product of two binomials**

- say: ولو الاتنين x زائد رقم: x plus a في x plus b يساوي x squared، plus a plus b في x، plus a b. بتجمع في الوسط وتضرب في الآخر.
- screen: `(x+a)(x+b)=x^{2}+(a+b)x+ab`
- animate: (x+a)(x+b) appears; the a and b slide down from the brackets into the middle coefficient, and then the a·b slides to the end term.

**27. worked example**

- say: مثال: x plus three y في x plus four y. الوسط: three y plus four y، يبقى seven x y. والآخر: three y في four y، يبقى twelve y squared.
- screen: `\phantom{(x+3y)(x+4y)}=x^{2}+(3y+4y)x+(3y)(4y)\quad (x+3y)(x+4y)=x^{2}+7xy+12y^{2}`
- animate: The worked example appears in two beats: first the unsimplified line with (3y+4y)x+(3y)(4y); then each bracket resolves in place — 3y+4y becomes 7xy, 3y·4y becomes 12y².

**28. caution**

- say: وأهم تحذير في الفصل كله: a plus b، الكل squared، مش يساوي a squared plus b squared. جرّب three و four: three plus four، الكل squared، forty nine. لكن nine plus sixteen، twenty five. فرق أربعة وعشرين، وده اللي بيضيّع درجات.
- screen: `(a+b)^{2}\;\neq\;a^{2}+b^{2}\quad (3+4)^{2}=49\;\neq\;9+16=25`
- animate: All identities dim and slide up; the false statement (a+b)²≠a²+b² lands large, then the numbers 49≠25 strike through in red, with the difference 24 called out under it.


## §1.6 · Linear equations — المعادلات الخطية

**29. §1.6 · definition**

- say: الـ linear equation: أي معادلة تنفع تكتبها a x plus b يساوي zero، و a مش بيساوي zero. لو a صفر، الـ x بتختفي، ومش معادلة من الدرجة الأولى.
- screen: `ax+b=0,\qquad a\neq 0`
- animate: ax+b=0 writes itself; the condition a≠0 slides in under it and pulses (the "why" is spoken here).

**30. solution**

- say: والـ solution هي رقم x zero بيخلي الطرفين متساويين. مثال: two x plus three يساوي zero. الحل x يساوي minus three over two، وحل واحد بس.
- screen: `2x+3=0\;\Longrightarrow\;x_{0}=-\tfrac{3}{2}`
- animate: The example 2x+3=0 appears and the solution x₀=−3/2 slides out of it with an arrow, landing to the right.

**31. add to both sides**

- say: وعلشان أحل، بستخدم خصائص المساواة. الأولى: لو a يساوي b، يبقى a plus c يساوي b plus c. أضيف نفس الرقم على الطرفين، والمساواة بتفضل.
- screen: `a=b\;\Longrightarrow\;a+c=b+c`
- animate: The equality property appears; a "+c" token drops onto both sides simultaneously, mirrored left and right, then both sides settle.

**32. and the converse**

- say: والتاني، وهو الأهم: العكس صحيح كمان. لو a plus c يساوي b plus c، يبقى a يساوي b. يعني أقدر أشيل نفس الحاجة من الطرفين.
- screen: `a+c=b+c\;\Longrightarrow\;a=b`
- animate: The converse arrow draws itself from right to left (visually reversing the previous step), showing the step can be undone.

**33. if and only if**

- say: والاتنين مع بعض بيعملوا if and only if. ده معناه إن الخطوة رايحة جاية، مش اتجاه واحد بس. وعشان كده بنكتب السهم بسهمين.
- screen: `a=b\iff a+c=b+c`
- animate: The two arrows join into one double-headed ⟺ that snaps into place with a pulse.

**34. multiply both sides**

- say: ونفس الحكاية في الضرب: a يساوي b يبقى a c يساوي b c، بشرط إن c مش بيساوي zero.
- screen: `a=b\iff ac=bc\quad(c\neq 0)`
- animate: The multiplication property appears with the condition (c≠0) attached; the condition is highlighted in red and pulses.

**35. why c ≠ 0**

- say: وليه الشرط ده؟ عشان لو c يساوي zero، أي حاجة في zero بتساوي zero. two في zero يساوي five في zero، وده مش معناه إن two يساوي five. المعلومات بتضيع، فممنوع.
- screen: `2\cdot 0=5\cdot 0\;\;\not\Longrightarrow\;\;2=5`
- animate: The counterexample 2·0=5·0 appears, then the implied conclusion 2=5 tries to appear and is struck through in red as the "information is lost" point is made.


## §1.7 · Quadratic equations — المعادلات التربيعية

**36. §1.7 · definition**

- say: الـ quadratic equation: a x squared plus b x plus c يساوي zero، و a مش صفر. وليه الشرط؟ عشان لو a صفر، بتبقى linear، مش quadratic.
- screen: `ax^{2}+bx+c=0,\qquad a\neq 0`
- animate: ax²+bx+c=0 writes itself; a≠0 slides under it and the "a" pulses as the condition is spoken.

**37. three methods**

- say: وفيه تلات طرق للحل، وكلهم بيوصلوا لنفس الحل: التحليل، والقانون، وإكمال المربع. اختار الأسرع في المسألة اللي قدامك.
- screen: `\text{I · factorization}\quad \text{II · formula}\quad \text{III · completing the square}`
- animate: Three boxes slide in side by side (I factorization, II formula, III completing the square), each entering with a slight stagger.

**38. I · factorization**

- say: الطريقة الأولى، factorization: لو قدرت أكتبها x minus alpha في x minus beta يساوي zero، يبقى الحل alpha و beta. لأن حاصل الضرب بيساوي zero يعني واحد منهم على الأقل صفر.
- screen: `ax^{2}+bx+c=(x-\alpha)(x-\beta)=0`
- animate: Box I expands; the factored form (x−α)(x−β)=0 appears and the two roots α, β drop out of the brackets.

**39. II · quadratic formula**

- say: الطريقة التانية، القانون، وهو اللي بيشتغل دايماً: x يساوي minus b plus or minus root of b squared minus four a c، الكل على two a.
- screen: `\alpha,\beta=\frac{-b\pm\sqrt{b^{2}-4ac}}{2a}`
- animate: Box II expands; the formula writes itself, the radical drawing first, then ±b, then the fraction 2a.

**40. III · completing the square**

- say: الطريقة التالتة، completing the square: x squared plus B x plus c، أحوّلها لـ x plus B over two، الكل squared، minus B over two squared، plus c. الفكرة إني أعمل مربع كامل، وبعدين آخد الجذر.
- screen: `x^{2}+Bx+c=\left(x+\tfrac{B}{2}\right)^{2}-\left(\tfrac{B}{2}\right)^{2}+c`
- animate: Box III expands; the completing-square identity assembles — the Bx term splits into two halves that slide into the bracket, and the correction term appears outside.

**41. the discriminant**

- say: واللي جوه الـ root، b squared minus four a c، اسمه discriminant، وهو اللي بيقولك قبل ما تحل: عندك كام حل؟
- screen: `\Delta=b^{2}-4ac`
- animate: Everything clears; Δ=b²−4ac appears alone and pulses as the name "discriminant" is said.

**42. Δ > 0 · two roots**

- say: لو أكبر من zero: جذرين حقيقيين مختلفين، والقطع بيقطع المحور في نقطتين.
- screen: `y=(x+1)(x-2),\quad \Delta>0`
- animate: A parabola rises from the axis with two branches; it cuts the axis at α and β, and the two crossing points pop as they are named.

**43. Δ = 0 · double root**

- say: لو يساوي zero: جذر واحد مكرر، alpha يساوي minus b over two a، والقطع بيلمس المحور في نقطة واحدة.
- screen: `y=(x-1)^{2},\quad \Delta=0`
- animate: The same parabola slides down until it touches the axis at a single point α; the two roots visually merge into one.

**44. Δ < 0 · no real root**

- say: ولو أصغر من zero: مفيش حل حقيقي خالص، والقطع كله فوق المحور.
- screen: `y=x^{2}+1,\quad \Delta<0`
- animate: The parabola lifts clear of the axis entirely, and the missing roots are shown as two hollow rings that fade out.

**45. worked · formula**

- say: مثال بالقانون: two x squared minus three x minus five يساوي zero. الـ discriminant: nine plus forty، يبقى forty nine. الجذر seven. يبقى x يساوي three plus or minus seven على four: خمسة على اتنين، و minus one.
- screen: `2x^{2}-3x-5=0\;\Longrightarrow\;\Delta=9+40=49\quad x=\frac{3\pm 7}{4}\;\Longrightarrow\;x=\tfrac{5}{2}\;\text{or}\;x=-1`
- animate: The formula example builds in two beats: Δ=49 appears, then the two roots 5/2 and −1 drop out of the ± as the split is spoken.

**46. worked · factorization**

- say: ومثال بالتحليل: x squared plus five x plus six يساوي zero. رقمين ضربهم six وجمعهم five: two و three. يبقى x plus two في x plus three، والحل minus two و minus three.
- screen: `x^{2}+5x+6=(x+2)(x+3)=0\quad x=-2\;\text{or}\;x=-3`
- animate: The factorization example builds: the two numbers 2 and 3 fly into the brackets, then the two roots slide out of each bracket.


## §1.8 · Inequalities — المتباينات

**47. §1.8 · what an inequality is**

- say: دلوقتي الـ inequalities، ودي أهم حاجة في الفصل. الـ inequality جملة فيها أصغر من، أو أكبر من، أو أصغر من أو يساوي، أو أكبر من أو يساوي، أو لا يساوي.
- screen: `5<6,\qquad x+7\le y+8,\qquad \frac{1}{x+5}\neq\frac{x+7}{4}`
- animate: Three sample inequalities write themselves in one row and hold.

**48. the solution is a set**

- say: والفرق عن المعادلة إن الحل مش رقم واحد، الحل مجموعة أرقام، interval. وعشان كده آخر خطوة في أي مسألة: تكتب الـ S.S. وترسمها على الخط.
- screen: `S.S.=\text{an interval, not a number}`
- animate: They clear; the words "S.S. = an interval, not a number" appear, and a small interval bracket pair draws around the "interval" word.

**49. adding keeps the sign**

- say: الخصائص: لو a أكبر من أو يساوي b، يبقى a plus c أكبر من أو يساوي b plus c. الجمع والطرح مش بيغيّروا الإشارة أبداً.
- screen: `a\ge b\;\Longrightarrow\;a+c\ge b+c`
- animate: The addition property appears; a "+c" token drops onto both sides at once, mirrored.

**50. × positive · same sign**

- say: ولو ضربت في c موجب: a c أكبر من أو يساوي b c. الإشارة زي ما هي.
- screen: `a\ge b\;\Longrightarrow\;ac\ge bc\quad(c\ge 0)`
- animate: The ×positive rule appears with a green tick beside c≥0, showing the sign is preserved.

**51. × negative · the sign flips**

- say: لكن لو ضربت في c سالب: الإشارة بتتقلب. a c أصغر من أو يساوي b c. أكبر من بقيت أصغر من.
- screen: `a\ge b\;\Longrightarrow\;ac\le bc\quad(c\le 0)`
- animate: The ×negative rule appears; the ≥ sign visibly rotates 180° into ≤ (a real flip, not a swap), and the new sign lands in red.

**52. division flips too**

- say: خلّي بالك: القسمة على سالب هي ضرب في سالب، فبرضه بتقلب. ده تقريباً تسعين في المية من غلطات الطلبة في الامتحان.
- screen: `a\ge b\;\Longrightarrow\;a+c\ge b+c`
- animate: The flip is repeated on the same line as a pulse, with a small red warning badge "÷(−) ⇒ flip" pinned to it.

**53. worked · 3x+1 ≤ 7x−3**

- say: مثال: three x plus one أصغر من أو يساوي seven x minus three. أجمع الحدود: minus four x أصغر من أو يساوي minus four. دلوقتي هقسم على minus four، والإشارة هتقلب.
- screen: `3x+1\le 7x-3\;\Longrightarrow\;-4x\le -4`
- animate: The worked inequality writes itself; the −4x ≤ −4 line appears under it as the terms are collected.

**54. S.S. = [1,∞[**

- say: x أكبر من أو يساوي one، والـ S.S. من one لـ infinity، مقفول عند one. على الخط: نقطة مليانة عند one وسهم لليمين، معناها one نفسها داخلة في الحل.
- screen: `\div(-4)\;\Longrightarrow\;x\ge 1,\qquad S.S.=[1,\infty[`
- animate: The division happens on screen: −4 and −4 shrink away, the sign flips (rotate), and x ≥ 1 lands. Then a number line slides in underneath, a solid dot lands at 1 and a teal arrow sweeps right to the arrowhead.

**55. open vs solid dot**

- say: والنقطة الفاضية معناها النقطة مش داخلة. زي x أصغر من three: دايرة فاضية عند three وسهم لشمال. ومثال تاني سريع: x plus seven أصغر من أو يساوي two x plus eight، يبقى x أكبر من أو يساوي minus one.
- screen: `x+7\le 2x+8\;\Longrightarrow\;x\ge -1`
- animate: The solid dot is contrasted with a hollow one at 3 and a left-pointing arrow; the second example then writes in above the line.


## §1.8 · Compound inequalities — المتباينات المركبة

**56. §1.8 · compound**

- say: الـ compound inequalities: أكتر من متباينة مع بعض، بينهم and أو or. الكلمة الصغيرة دي هي اللي بتحدد شكل الحل كله.
- screen: `x\le 3\ \text{and}\ x\ge 1\;\iff\;1\le x\le 3`
- animate: The words "and" and "or" land large on an otherwise empty board, one from each side.

**57. and = intersection**

- say: and معناها اللي يحقق الاتنين مع بعض، يعني التقاطع. x أصغر من أو يساوي three، و x أكبر من أو يساوي one: الحل من one لـ three، والطرفين داخلين.
- screen: `x\le 3\ \text{and}\ x\ge 1\;\iff\;1\le x\le 3`
- animate: The "and" case writes itself, and a number line slides in below with a segment growing from 1 to 3 and both caps snapping shut (intersection).

**58. or = union**

- say: or معناها اللي يحقق واحد منهم على الأقل، يعني الاتحاد. y أكبر من أو يساوي three، أو أكبر من أو يساوي five: اللي أكبر من five هو أصلاً أكبر من three، فالحل يبقى y أكبر من أو يساوي three.
- screen: `y\ge 3\ \text{or}\ y\ge 5\;\iff\;y\ge 3`
- animate: The "or" case replaces it; the segment becomes a single ray from 3 rightward, and the y≥5 ray shrinks into it (union swallows the smaller).

**59. worked · and**

- say: مثال على and: x plus four أكبر من أو يساوي five، و two x plus five أصغر من أو يساوي three. أحل كل واحدة لوحدها: x أكبر من أو يساوي one، و x أصغر من أو يساوي minus one.
- screen: `x+4\ge 5\ \text{and}\ 2x+5\le 3\quad x\ge 1\ \text{and}\ x\le -1\;\Longrightarrow\;S.S.=\varnothing`
- animate: The worked "and" writes in two lines; the two solution rays are then drawn on the number line pointing away from each other.

**60. no solution · Φ**

- say: مفيش رقم أكبر من واحد وفي نفس الوقت أصغر من minus واحد. فالحل مجموعة خالية، S.S. تساوي phi. وعلى الخط: سهم لليمين من one، وسهم لشمال من minus one، ومفيش تقاطع بينهم.
- screen: `x+4\ge 5\ \text{and}\ 2x+5\le 3`
- animate: The two rays pull apart with a gap between them and a Φ lands in the middle of that gap — the empty set is literally the space between them.

**61. worked · double inequality**

- say: مثال تاني، وهو اللي بييجي في الامتحان كتير: seven أصغر من minus three x plus one، وأصغر من thirteen. أحلها ناحيتين مع بعض: أطرح one من كل حتة.
- screen: `7<-3x+1<13\quad 6<-3x\quad\text{and}\quad -3x<12`
- animate: The double inequality writes itself; the −1 token then travels to all three parts at once (all three sections shift together).

**62. flip both sides**

- say: يبقى six أصغر من minus three x، و minus three x أصغر من twelve. أقسم على minus three، والإشارتين يقلبوا: x أصغر من minus two، و x أكبر من minus four. يعني x محصور بين minus four و minus two، مفتوح من الناحيتين.
- screen: `-2>x\quad\text{and}\quad x>-4\;\iff\;-4<x<-2`
- animate: The ÷(−3) step happens on all three parts simultaneously and both inequality signs flip (rotate 180°); the segment then grows between −4 and −2 with both ends open.


## §1.8 · Nonlinear inequalities — المتباينات غير الخطية

**63. §1.8 · nonlinear**

- say: بعد كده الـ nonlinear inequalities، ودي اللي فيها x squared. هنا مش بقسم على رقم وأخلص، هنا الإشارة بتتغير على حسب المكان على الخط.
- screen: `PQ>0\iff (P>0,\,Q>0)\ \text{or}\ (P<0,\,Q<0)`
- animate: Caption "nonlinear" appears; an x² term floats in and settles, marking the difference from linear.

**64. product positive**

- say: الأساس: لو حاصل ضرب P Q أكبر من zero، يبقى الاتنين موجبين، أو الاتنين سالبين. موجب في موجب موجب، وسالب في سالب موجب.
- screen: `PQ>0\iff (P>0,\,Q>0)\ \text{or}\ (P<0,\,Q<0)`
- animate: The product rule for PQ>0 appears with the two case-brackets drawing themselves, one above the other.

**65. product negative**

- say: ولو P Q أصغر من zero، يبقى واحد موجب والتاني سالب. دي الحالتين بس، مفيش تالتة.
- screen: `PQ<0\iff (P>0,\,Q<0)\ \text{or}\ (P<0,\,Q>0)`
- animate: The PQ<0 rule replaces it, with the signs in the two cases visibly swapped (each sign rotates).

**66. factor first**

- say: فلو قدرت أحلل، أستخدم ده. مثال: x squared plus x minus six أكبر من zero. بتحلل لـ x plus three في x minus two أكبر من zero.
- screen: `x^{2}+x-6>0\iff (x+3)(x-2)>0`
- animate: The worked quadratic appears; the factorization then happens on screen — the middle term splits into 3x−2x and the two brackets assemble around the pieces.

**67. two cases**

- say: يبقى عندي حالتين: يا إما الاتنين موجبين، x أكبر من minus three و x أكبر من two، يعني x أكبر من two. يا إما الاتنين سالبين، x أصغر من minus three و x أصغر من two، يعني x أصغر من minus three.
- screen: `x>2\quad\text{or}\quad x<-3`
- animate: The two cases branch out from the factored form as two columns, each resolving to a single inequality, then collapsing into the two answers.

**68. the solution set**

- say: الحل: x أكبر من two، أو x أصغر من minus three. ولاحظ: minus three و two مش داخلين، لأن الإشارة أكبر من بس، من غير يساوي.
- screen: `S.S.=\,]-\infty,-3[\;\cup\;]2,\infty[`
- animate: The answer line lands; the two boundary points are shown as hollow rings (not filled) because the inequality is strict.

**69. the three-step method**

- say: بس التحليل مش دايماً سهل. ففيه طريقة أسرع وأضمن، اسمها test values، وتلات خطوات: واحد، هات كل الأرقام اللي بتخلي المقدار صفر، وكل الأرقام اللي بتخليه غير معرّف. اتنين، حطهم على الخط. تلاتة، كل interval خد فيه رقم تجربة وعوّض، والإشارة اللي تطلع هي إشارة الـ interval كله.
- screen: `\text{1 · where is it }0\text{ or undefined}\quad \text{2 · plot those points}\quad \text{3 · test one value per interval}`
- animate: The three-step method appears as three numbered boxes in sequence, each ticking in as its step is spoken.

**70. worked · roots**

- say: مثال: x squared minus three x minus forty أصغر من zero. تحلل لـ x plus five في x minus eight، يبقى الجذور minus five و eight. المقدار معرّف في كل حتة، فمفيش أرقام تانية.
- screen: `x^{2}-3x-40<0\iff (x+5)(x-8)<0`
- animate: The second worked example appears and factorizes to (x+5)(x−8), with the two roots dropping onto a fresh number line as hollow rings.

**71. sign chart → ]-5,8[**

- say: دلوقتي الأرقام على الخط: minus five و eight. جرّب minus six: سالب في سالب، موجب. جرّب zero: موجب في سالب، سالب. جرّب nine: موجب في موجب، موجب. يبقى الإشارة: موجب، سالب، موجب. وإحنا عايزين أصغر من zero، يعني الـ interval اللي في النص بس، مفتوح: من minus five لـ eight.
- screen: `S.S.=\,]-5,8[`
- animate: The sign chart builds: test values −6, 0, 9 flash in turn above their intervals, the +, −, + signs land one by one, and then the middle interval is highlighted and becomes the solution ]−5,8[.


## §1.8 · Quadratic inequalities by graph — المتباينات التربيعية بالرسم

**72. §1.8 · the parabola**

- say: لو مش قادر أحلل، أعتمد على الرسم. الـ quadratic دايماً parabola، ولو a موجب بيفتح لفوق. وأول حاجة: أشوف هو بيقطع المحور فين.
- screen: `y=x^{2}-1,\quad a>0\ \text{opens up}`
- animate: A coordinate frame draws its axes; a parabola rises and opens upward, and the "a>0" note pins to it.

**73. Δ > 0 · signs**

- say: لو الـ discriminant أكبر من zero، القطع بيقطع المحور في نقطتين. والإشارة: موجب برّه الجذرين، وسالب بينهم. يعني القطع تحت المحور في النص.
- screen: `a>0:\;\text{positive outside the roots, negative between them}`
- animate: The two roots appear on the axis and the sign pattern + − + writes itself above the curve, with the between-the-roots stretch shaded in red.

**74. Δ = 0 · touches**

- say: لو الـ discriminant يساوي zero، القطع بيلمس المحور في نقطة واحدة، والمقدار موجب في كل حتة ما عدا النقطة دي بالظبط، هناك بيساوي zero.
- screen: `y=(x-1)^{2}`
- animate: The curve slides down until it is tangent to the axis; the two roots merge into one and the sign pattern becomes + 0 +.

**75. Δ < 0 · always positive**

- say: ولو أصغر من zero، القطع كله فوق المحور، المقدار موجب دايماً، ومفيش حل حقيقي للمعادلة. وأي متباينة أصغر من zero في الحالة دي، حلها فاضي.
- screen: `y=x^{2}+1`
- animate: The curve lifts clear of the axis; the sign pattern is all +, and the "no real root" note appears.

**76. worked · 2x²+9x+4 ≥ 0**

- say: مثال: two x squared plus nine x plus four أكبر من أو يساوي zero. a يساوي two، b يساوي nine، c يساوي four.
- screen: `2x^{2}+9x+4\ge 0`
- animate: The worked inequality 2x²+9x+4≥0 writes itself and the previous curve clears.

**77. Δ = 49**

- say: الـ discriminant: واحد وتمانين minus اثنين وتلاتين، يبقى forty nine. أكبر من zero، يبقى جذرين مختلفين.
- screen: `a=2,\;b=9,\;c=4:\quad \Delta=81-32=49>0`
- animate: a, b, c are labelled on the line, then Δ computes on screen: 81−32 → 49, with 49 pulsing as "greater than zero".

**78. roots: −4 and −0.5**

- say: الجذور: minus nine plus or minus seven على four. يعني minus half، و minus four. لاحظ إن الجذر الأصغر هو minus four.
- screen: `\alpha,\beta=\frac{-9\pm 7}{4}=-\tfrac{1}{2},\;-4`
- animate: The two roots −4 and −0.5 drop onto the axis; the real parabola then draws through them, vertex below the axis.

**79. outside the roots**

- say: القطع بيفتح لفوق، وإحنا عايزين أكبر من أو يساوي zero، يعني برّه الجذرين ومعاهم الجذور نفسها: x أصغر من أو يساوي minus four، أو x أكبر من أو يساوي minus half. أو لو حبيت: R ناقص الـ interval المفتوح بين minus four و minus half.
- screen: `x\le -4\quad\text{or}\quad x\ge -\tfrac{1}{2}\quad S.S.=\mathbb{R}-\,]-4,-\tfrac{1}{2}[`
- animate: The outside regions light up on the curve and the answer writes itself; the shaded middle (the rejected part) fades to grey.

**80. same graph, other answer**

- say: وخد بالك من الفرق: لو الإشارة كانت أصغر من أو يساوي، كان الحل بين الجذرين. نفس الرسم بالظبط، والإشارة هي اللي بتعكس الجواب. فمتحفظش، افهم الرسم.
- screen: `a=2,\;b=9,\;c=4:\quad \Delta=81-32=49>0`
- animate: The same curve stays; the answer flips from outside to inside (a mirror wipe across the vertex) to show that ≤ would give the middle.


## §1.8 · Absolute value and distance — القيمة المطلقة

**81. §1.8 · absolute value**

- say: آخر جزء في الفصل: الـ absolute value. الـ absolute value لأي رقم هي المسافة بينه وبين الصفر، والمسافة دايماً موجبة أو صفر. عشان كده مفيش absolute value سالب.
- screen: `|2|=2,\qquad |0|=0,\qquad |-1.375|=1.375`
- animate: The words "absolute value = distance" land, with a distance arrow drawn from 0 to a point.

**82. values**

- say: زي ما بتشوف: two بtwo، صفر بصفر، و minus one point three seven five ب one point three seven five. الموجب زي ما هو، والسالب بنشيل إشارته.
- screen: `|2|=2,\qquad |0|=0,\qquad |-1.375|=1.375`
- animate: The three numeric values write themselves; each one is shown as a distance arrow on a mini number line under it.

**83. definition**

- say: التعريف الرسمي: لو u موجب أو صفر، الـ absolute value زي ما هو. لو u سالب، بنضرب في minus one. يعني بنقلبه موجب.
- screen: `|u|=\begin{cases}\phantom{-}u & u\ge 0\\[2pt] -u & u<0\end{cases}`
- animate: The piecewise definition draws its brace, and the two cases slide in, one above the other.

**84. two cases inside**

- say: ومهم جداً: الـ absolute value مش معناها إن كل حاجة بقت رقم موجب. two x minus three فيها x، فقيمتها بتتغير على حسب x. فبتفتح حالتين على حسب إشارة اللي جوه.
- screen: `|2x-3|=\begin{cases}\phantom{-}2x-3 & x\ge \tfrac{3}{2}\\[2pt] -2x+3 & x<\tfrac{3}{2}\end{cases}`
- animate: The expression |2x−3| appears; a vertical divider drops at x=3/2, splitting the board into a positive zone and a negative zone.

**85. the two forms**

- say: لو x أكبر من أو يساوي three over two، اللي جوه موجب، فبتساوي two x minus three. ولو x أصغر منها، اللي جوه سالب، فبتساوي minus two x plus three.
- screen: `|2x-3|=\begin{cases}\phantom{-}2x-3 & x\ge \tfrac{3}{2}\\[2pt] -2x+3 & x<\tfrac{3}{2}\end{cases}`
- animate: Each zone resolves to its own form of the expression — the sign in front of the second one rotates into a minus as it is said.

**86. distance**

- say: والتفسير التاني، وهو اللي بيفك المسائل: الـ absolute value of a minus b هي المسافة بين a و b على الخط. و absolute value of x هي المسافة من x للصفر.
- screen: `|a-b|=\text{distance between }a\text{ and }b`
- animate: The V-shaped graph of y=|x| draws itself branch by branch from the vertex, with the distance interpretation annotated.

**87. |x| = 3**

- say: يبقى absolute value of x يساوي three معناها: الأرقام اللي بعدها عن الصفر بthree. وفيه اتنين: three، و minus three.
- screen: `|x|=3\iff x=3\ \text{or}\ x=-3`
- animate: |x|=3 appears; two markers land on the axis at ±3, equidistant from 0.

**88. worked · |2x−3|=1**

- say: مثال: absolute value of two x minus three يساوي one. يبقى يا إما two x minus three يساوي one، يا إما يساوي minus one. الحل: x يساوي two، أو x يساوي one.
- screen: `|2x-3|=1\iff 2x-3=1\ \text{or}\ 2x-3=-1\quad x=2\quad\text{or}\quad x=1`
- animate: |2x−3|=1 splits on screen into the two cases (the equation forks), then each case resolves to its own root.

**89. worked · |x−2|=3**

- say: ومثال: absolute value of x minus two يساوي three. يا إما x minus two يساوي three، يبقى x خمسة. يا إما يساوي minus three، يبقى x minus one.
- screen: `|x-2|=3\iff x-2=3\ \text{or}\ x-2=-3\iff x=5\ \text{or}\ x=-1`
- animate: The second example forks the same way; the two roots land on the board.

**90. worked · isolate first**

- say: وآخر مثال، وفيه خطوة زيادة: minus three في absolute value of x minus one، plus two، يساوي minus ten. أعزل الـ absolute value الأول: minus three في الـ absolute value تساوي minus twelve، يبقى الـ absolute value تساوي four. وبعدين أفتح الحالتين: x يساوي five، أو x يساوي minus three.
- screen: `-3|x-1|+2=-10\iff -3|x-1|=-12\iff |x-1|=4\quad x=5\quad\text{or}\quad x=-3`
- animate: The nested equation unwraps in two beats: first the −3 and +2 are stripped away to leave |x−1|=4, then the fork produces x=5 and x=−3.


## §1.9 · Absolute value inequalities — متباينات القيمة المطلقة

**91. §1.9 · two rules**

- say: وآخر section: الـ absolute value inequalities. وفيه قاعدتين بس، ولو فهمتهم مش هتغلط تاني.
- screen: `|u|\le a\iff -a\le u\le a`
- animate: Two empty rules frames sit on the board, waiting to be filled.

**92. |u| ≤ a · between**

- say: القاعدة الأولى: absolute value of u أصغر من أو يساوي a، معناها إن المسافة أقل من a، يعني u محصور بين minus a و a. في النص، بينهم. وبنكتبها متباينة مزدوجة.
- screen: `|u|\le a\iff -a\le u\le a`
- animate: Rule one fills in; a number line slides in below with a closed segment from −a to a, and the region between is shaded — "between".

**93. |u| ≥ a · outside**

- say: والقاعدة التانية: absolute value of u أكبر من أو يساوي a، معناها إن المسافة أكبر من a، يعني u بعيد عن الصفر: يا إما أكبر من أو يساوي a، يا إما أصغر من أو يساوي minus a. برّه، في الناحيتين.
- screen: `|u|\ge a\iff u\le -a\ \text{or}\ u\ge a`
- animate: Rule two fills in; the segment becomes two rays pointing outward, the middle greys out — "outside".

**94. worked · |3x−1| ≤ 5**

- say: مثال على الأولى: absolute value of three x minus one أصغر من أو يساوي five. أشيل الـ absolute value: minus five أصغر من أو يساوي three x minus one، وأصغر من أو يساوي five.
- screen: `|3x-1|\le 5\iff -5\le 3x-1\le 5`
- animate: The worked example writes itself and the ≤ becomes a double inequality spanning all three parts.

**95. S.S. = [−4/3, 2]**

- say: أضيف one لكل حتة: minus four أصغر من أو يساوي three x، وأصغر من أو يساوي six. أقسم على three: minus four over three أصغر من أو يساوي x، وأصغر من أو يساوي two. والـ S.S. من minus four over three لـ two، مقفول من الناحيتين.
- screen: `-4\le 3x\le 6\iff -\tfrac{4}{3}\le x\le 2\quad S.S.=\left[-\tfrac{4}{3},\,2\right]`
- animate: The same operations are applied to all three parts at once (+1, then ÷3), the bounds move inward on the number line, and the final interval lands with both caps shut.

**96. worked · |3x−1| > 5**

- say: ونفس المسألة، بس الإشارة أكبر من: absolute value of three x minus one أكبر من five. هنا مش بين، هنا برّه: يا إما three x minus one أصغر من minus five، يا إما أكبر من five.
- screen: `|3x-1|>5\iff 3x-1<-5\ \text{or}\ 3x-1>5`
- animate: The strict version replaces it; the single double inequality splits into two separate inequalities with an "or" between them.

**97. outside · R − [−4/3, 2]**

- say: يبقى three x أصغر من minus four، أو أكبر من six. يعني x أصغر من minus four over three، أو x أكبر من two. والـ S.S. من minus infinity لـ minus four over three، اتحاد من two لـ infinity. أو باختصار: R ناقص الـ interval المقفول بينهم.
- screen: `x<-\tfrac{4}{3}\quad\text{or}\quad x>2\quad S.S.=\,]-\infty,-\tfrac{4}{3}[\;\cup\;]2,\infty[\;=\;\mathbb{R}-\left[-\tfrac{4}{3},2\right]`
- animate: The two rays sweep outward, the closed interval in the middle greys out and is removed, and S.S. = R − [−4/3, 2] lands with the union symbol drawing itself.
