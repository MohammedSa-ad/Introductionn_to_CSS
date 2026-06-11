# Exercise 5: Predict the Output
## Scenario A

1. The color of the text will be Red because it's been styled with the inline styling method which wins in CSS specificity.

2. Yes it is underlined because there were no inline styling for underline so it uses the external CSS styling given to it. So i Was right.

3. It is align center, because there is an inline styling for that which win in CSS specificity.

Hence, i were right with all the three predictions because you can easily predict the outcome of Scenario A, if you understand CSS Specificity.


## Scenario B

1. Per my prediction, Paragraphs will use the font family for the body since, paragraphs exist in a body of a page. But i was wrong, because when there is a paragraph selector in CSS, it ignores the font-family of the Body and implement the one given to them.


2. To be Honest i do not know this one. But as i run the code, i found out they are the same color.


3. Per my prediction, Paragraphs will still use the font family for the body because, the body contains paragraphs and other content. Here, i was right because there is no styling for only Paragraphs so it takes the font-family give to the body selector.


## Scenario C

1. The color h1 end up is hsl(240, 100%, 50%)

2. Both rules target the exact same element (h1) with the same specificity which are element selectors. so the first rule will be ignored and implement the one that comes later.

3. per my prediction i thought it was specificty but i later learnt it is Cascade.