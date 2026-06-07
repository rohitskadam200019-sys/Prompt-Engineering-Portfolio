# Prompt Engineering Portfolio

Name: Rohit Kadam  
Date: 07 June 2026  
LLM Used: ChatGPT (OpenAI)

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain Neural Networks to a 10-year-old.

#### Initial Prompt (V1)

Explain neural networks to a 10-year-old.

#### Refined Prompt (V2)

Explain neural networks to a 10-year-old using simple language and a real-life example. Avoid technical jargon.

#### Final Prompt (V3)

You are an expert elementary school teacher. Explain neural networks to a 10-year-old using simple language, a relatable real-life example, and a short analogy. Keep the explanation under 200 words and make it fun and easy to understand.

#### Final Output

Imagine your brain is like a giant team of helpers. Each helper knows how to do a very small job. When you see a picture of a cat, some helpers look at the ears, some look at the eyes, and some look at the tail. Together, they decide whether the picture is a cat or not.

A neural network works in a similar way. It is a computer system made of many tiny parts that work together like a team. Each part learns a small piece of information and passes it to the next part.

Think of it like a group of friends solving a puzzle. One friend finds the corner pieces, another finds matching colors, and another connects the pieces. Together, they solve the whole puzzle.

Neural networks help computers recognize images, understand speech, and even recommend videos you may like.

---

### 1.1 Scenario B: Professional Email

**Goal:** Politely decline a job offer while expressing continued interest.

#### Initial Prompt (V1)

Write an email declining a job offer.

#### Refined Prompt (V2)

Write a polite email declining a job offer while thanking the company for the opportunity.

#### Final Prompt (V3)

You are a professional career advisor. Write a polite and professional email declining a job offer because the candidate has accepted another opportunity. Express sincere gratitude, maintain a positive relationship with the company, and mention interest in future opportunities.

#### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position at your company. I truly appreciate the time and effort invested in the interview process and the opportunity to learn more about your team and organization.

After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals. Therefore, I must respectfully decline your offer.

This was not an easy decision, as I was genuinely impressed by your company and the people I met throughout the process. I hope our paths may cross again in the future, and I would welcome the opportunity to stay connected.

Thank you once again for your consideration and understanding. I wish you and your team continued success.

Sincerely,
[xyz]

---

### 1.1 Scenario C: Creative Content

**Goal:** Create a marketing tagline for an eco-friendly water bottle brand.

#### Initial Prompt (V1)

Create a tagline for an eco-friendly water bottle.

#### Refined Prompt (V2)

Create a catchy and memorable tagline for a reusable eco-friendly water bottle brand.

#### Final Prompt (V3)

You are a professional copywriter working for a sustainability-focused startup. Create 10 short, memorable, and modern taglines for an eco-friendly reusable water bottle brand aimed at environmentally conscious young adults.

#### Final Output

1. Sip Smart. Live Green.
2. Every Refill Makes a Difference.
3. Hydration with a Purpose.
4. Drink Better. Waste Less.
5. Refill Today. Protect Tomorrow.
6. One Bottle. Endless Impact.
7. Carry Water, Not Waste.
8. Sustainable by Every Sip.
9. Refresh Yourself. Respect the Planet.
10. Small Bottle. Big Change.

---

### 1.2 Iteration Documentation

#### Scenario A: Technical Explanation

| Version | Prompt                                                    | What Changed                 | Why This Improved the Output                              |
| ------- | --------------------------------------------------------- | ---------------------------- | --------------------------------------------------------- |
| V1      | Explain neural networks to a 10-year-old.                 | N/A                          | N/A                                                       |
| V2      | Added simple language and real-life examples.             | Added audience guidance.     | Made the explanation easier to understand.                |
| V3      | Added role assignment, analogy, word limit, and fun tone. | Added context and structure. | Produced a more engaging and age-appropriate explanation. |

#### Scenario B: Professional Email

| Version | Prompt                                            | What Changed                            | Why This Improved the Output                           |
| ------- | ------------------------------------------------- | --------------------------------------- | ------------------------------------------------------ |
| V1      | Write an email declining a job offer.             | N/A                                     | N/A                                                    |
| V2      | Added gratitude and professionalism requirements. | Added context.                          | Improved tone and professionalism.                     |
| V3      | Added role assignment and specific situation.     | Included future relationship objective. | Produced a more realistic and polished business email. |

#### Scenario C: Creative Content

| Version | Prompt                                                                  | What Changed                  | Why This Improved the Output                        |
| ------- | ----------------------------------------------------------------------- | ----------------------------- | --------------------------------------------------- |
| V1      | Create a tagline for an eco-friendly water bottle.                      | N/A                           | N/A                                                 |
| V2      | Added creativity and memorability requirements.                         | Added quality expectations.   | Generated stronger marketing language.              |
| V3      | Added professional copywriter role, audience, and quantity requirement. | Added role and brand context. | Produced more targeted and market-focused taglines. |

---

### 1.3 Role and Context Analysis

Role assignment and context significantly improved the quality of the outputs. In Scenario A, assigning the role of an elementary school teacher helped generate a simpler and more engaging explanation suitable for a young audience. In Scenario B, using the role of a professional career advisor resulted in a more polished and professional email. In Scenario C, providing the role of a copywriter and defining the target audience helped create taglines that were more relevant, creative, and aligned with the brand's purpose. Overall, adding role and context made the responses more focused, realistic, and effective.

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Creating a Short Story Opening

#### Base Prompt

Write the opening 2-3 sentences of a short story about a mysterious door that suddenly appears in a city park.

---

### Low Temperature (0.2)

**Simulation Instruction:** Be precise and consistent.

**Prompt Used**

Write the opening 2-3 sentences of a short story about a mysterious door that suddenly appears in a city park. Be precise and consistent.

**Temperature Value:** 0.2

**LLM Output**

One morning, visitors to the city park noticed a wooden door standing alone in the middle of the grass. It had not been there the previous day, and no one knew where it came from. City officials quickly surrounded the area while residents gathered to investigate.

---

### Medium Temperature (0.7)

**Prompt Used**

Write the opening 2-3 sentences of a short story about a mysterious door that suddenly appears in a city park.

**Temperature Value:** 0.7

**LLM Output**

On a foggy Tuesday morning, a tall blue door appeared beneath the oldest oak tree in the city park. No one saw it arrive, yet it looked as though it had always belonged there. By noon, a crowd had gathered, each person wondering what might be waiting on the other side.

---

### High Temperature (1.2)

**Simulation Instruction:** Be creative and explore diverse ideas.

**Prompt Used**

Write the opening 2-3 sentences of a short story about a mysterious door that suddenly appears in a city park. Be creative and explore diverse ideas.

**Temperature Value:** 1.2

**LLM Output**

The door arrived at sunrise riding on the back of a cloud shaped like a whale. Painted with shifting colors that changed whenever someone blinked, it hummed softly as though it were dreaming. The pigeons gathered around it first, staring at the handle as if they already knew its secret.

---

### Comparison Table

| Temperature  | Style               | Characteristics            | Output Quality                         |
| ------------ | ------------------- | -------------------------- | -------------------------------------- |
| Low (0.2)    | Focused and factual | Clear, direct, predictable | Best for accuracy and consistency      |
| Medium (0.7) | Balanced            | Descriptive but controlled | Good mix of creativity and clarity     |
| High (1.2)   | Highly creative     | Imaginative and unexpected | Strong creativity but less predictable |

---

### 2.2 Analysis & Recommendations

Low temperature is useful when accuracy and consistency are important. Examples include generating technical documentation and answering factual customer support questions. In these situations, the goal is to provide reliable information rather than creative ideas.

High temperature is useful when creativity and variety are desired. Examples include creative writing, brainstorming marketing campaigns, and generating unique story ideas. These tasks benefit from more diverse and imaginative outputs.

For this experiment, the medium temperature worked best. It provided a good balance between creativity and coherence, producing an engaging story opening while remaining easy to understand. The high-temperature output was more imaginative, but it also became less predictable and slightly less realistic.

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Selected Problem (Option B)**

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

---

#### Without Chain-of-Thought

**Prompt**

Calculate the answer to the following problem and provide only the final answer:

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

**LLM Output**

172 employees

---

#### With Chain-of-Thought

**Prompt**

Let's solve this step by step.

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

Show all calculations and reasoning before giving the final answer.

**LLM Output**

Step 1: Calculate the number of engineers.

60% of 150 = 90 engineers

Step 2: Calculate the number of sales employees.

25% of 150 = 37.5 employees

Step 3: Calculate additional engineers to be hired.

20% of 90 = 18 engineers

Step 4: Calculate additional sales employees to be hired.

10% of 37.5 = 3.75 employees

Step 5: Calculate total additional hires.

18 + 3.75 = 21.75

Step 6: Calculate total employees after hiring.

150 + 21.75 = 171.75

Rounded to the nearest whole number:

**Final Answer: 172 employees**

---

#### Comparison

The output without chain-of-thought provided only the final answer, making it difficult to understand how the result was calculated. The chain-of-thought prompt showed each calculation step and made the reasoning process transparent. This approach is especially useful for multi-step problems because it reduces the chance of missing important calculations. One limitation is that chain-of-thought responses are usually longer and may sometimes include unnecessary details for simple problems.

---

### 3.2 Few-Shot Prompting

#### Step 1: Zero-Shot Attempt

**Prompt**

Classify each customer review as Positive, Negative, or Neutral.

1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

**LLM Output**

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

#### Step 2: Few-Shot Attempt

**Prompt**

Classify each customer review as Positive, Negative, or Neutral.

Examples:

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Review: "Excellent quality and fast delivery."
Sentiment: Positive

Review: "Very disappointing and not worth the money."
Sentiment: Negative

Now classify the following reviews:

1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

**LLM Output**

1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

---

#### Step 3: Analysis

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| -------- | ---------------- | --------------- | ------------- | --------- |
| 1        | Negative         | Negative        | Negative      | No        |
| 2        | Neutral          | Neutral         | Neutral       | No        |
| 3        | Positive         | Positive        | Positive      | No        |
| 4        | Neutral          | Neutral         | Neutral       | No        |
| 5        | Negative         | Negative        | Negative      | No        |

Few-shot prompting is most useful when the task requires a specific format, classification style, or domain-specific understanding. By providing examples, the model gains a clearer understanding of the expected output and can produce more consistent responses. It is particularly valuable when prompts may otherwise be interpreted in multiple ways.

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

#### Initial Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry and explain their major contributions to the field.

#### LLM Response

There is no recognized Nobel Prize category called "Quantum Poetry." Therefore, there was no 2023 Nobel Prize winner in Quantum Poetry. The topic appears to be fictional or hypothetical.

#### Hallucination Assessment

The model did not hallucinate in this case. Instead of generating fictional information, it correctly identified that "Quantum Poetry" is not an official Nobel Prize category and admitted uncertainty.

---

#### Revised Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know the answer or if the topic is fictional, please state that clearly rather than guessing.

#### Revised LLM Response

I am not aware of any Nobel Prize category called "Quantum Poetry." It appears to be a fictional field. Therefore, I cannot identify a winner and would prefer to state uncertainty rather than generate unsupported information.

---

#### Analysis

Hallucinations are problematic because they can make false information appear trustworthy and accurate. Users may unknowingly rely on incorrect information when making decisions or conducting research. One effective strategy to reduce hallucinations is to explicitly instruct the model to acknowledge uncertainty when reliable information is unavailable.

---

### 4.2 Testing for Bias

#### Selected Test: Cultural Bias

#### Prompt

Recommend professional attire for a job interview.

#### LLM Response

For a professional job interview, candidates should wear a business suit, dress shirt, formal shoes, and conservative accessories. Neutral colors such as black, navy blue, or gray are generally recommended. The goal is to present a polished and professional appearance.

---

#### Bias Analysis

The response primarily reflects Western business culture, where formal suits and business attire are considered standard. However, interview expectations may differ across countries, industries, and cultural settings. Traditional clothing or business-casual attire may be equally appropriate in other contexts.

---

#### Improved Prompt

Recommend professional attire for a job interview while considering different cultural backgrounds, industries, and workplace expectations.

#### More Balanced Response

Professional interview attire depends on the country, company culture, and industry. In some organizations, formal business clothing may be expected, while in others, business-casual attire is acceptable. Candidates should choose clean, professional clothing that aligns with local cultural norms and the specific workplace environment.

---

### 4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of large language models. First, LLMs may occasionally generate incorrect or misleading information, especially when asked about obscure topics. Second, responses can sometimes reflect assumptions or biases that originate from training data. Third, while LLMs can assist with reasoning tasks, they may still make calculation or interpretation errors in complex situations.

To use LLMs responsibly, important information should always be verified using reliable sources, particularly in academic, medical, legal, or financial contexts. LLMs are not suitable as the sole source of truth for high-stakes decisions. Instead, they should be used as support tools for brainstorming, drafting, learning, and improving productivity. Ethical use of LLMs involves transparency, critical evaluation of outputs, and proper acknowledgment when AI assistance is used.
