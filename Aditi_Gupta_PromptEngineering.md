# Prompt Engineering Portfolio

**Name:** Aditi Gupta
**Date:** 06 June 2026
**LLM Used:** ChatGPT 5.5

---

# Part 1: Prompt Design & Iteration

## 1.1 Scenario A: Technical Explanation

### Initial Prompt (V1)

Explain recursion to a 10-year-old.

### Refined Prompt (V2)

Explain recursion to a 10-year-old using a simple real-life example.

### Final Prompt (V3)

You are an expert elementary school teacher. Explain recursion to a 10-year-old using a fun story involving mirrors. Use simple language, avoid technical jargon, and end with a one-sentence summary.

### Final Output

Imagine you are standing between two mirrors facing each other. When you look into one mirror, you see a reflection of yourself. Inside that reflection, you see another reflection, and inside that one, another reflection. It keeps repeating again and again.

Recursion works in a similar way. It happens when something solves a problem by using a smaller version of itself. For example, if you wanted to count down from 5, you could say 5, then ask the same counting process to start from 4, then 3, then 2, then 1.

In simple words, recursion is when something solves a problem by repeating the same steps on smaller and smaller pieces of the problem.

---

## 1.1 Scenario B: Professional Email

### Initial Prompt (V1)

Write an email declining a job offer.

### Refined Prompt (V2)

Write a polite email declining a job offer while thanking the company for the opportunity.

### Final Prompt (V3)

You are a professional career advisor. Draft a polite email declining a job offer because I have accepted another opportunity. Express gratitude for the offer, maintain a positive relationship with the company, and keep the email professional and concise.

### Final Output

Subject: Thank You for the Opportunity

Dear Hiring Manager,

Thank you very much for offering me the position. I sincerely appreciate the time and effort invested in the interview process and the confidence you showed in my abilities.

After careful consideration, I have decided to accept another opportunity that aligns more closely with my current career goals. Therefore, I must respectfully decline your offer.

I am grateful for the opportunity to learn more about your organization and hope our paths may cross again in the future.

Kind regards,
Aditi Gupta

---

## 1.1 Scenario C: Creative Content

### Initial Prompt (V1)

Create a tagline for an eco-friendly water bottle.

### Refined Prompt (V2)

Create five catchy taglines for an eco-friendly water bottle brand.

### Final Prompt (V3)

You are a professional marketing copywriter. Create five memorable taglines for a premium eco-friendly water bottle brand aimed at environmentally conscious young adults.

### Final Output

1. Sip Smart. Live Green.
2. Every Refill Makes a Difference.
3. Hydrate the Future.
4. Carry Water, Not Waste.
5. Refresh Yourself. Respect the Planet.

---

## 1.2 Iteration Documentation

### Scenario A

| Version | Prompt                               | What Changed                                  | Why This Improved the Output           |
| ------- | ------------------------------------ | --------------------------------------------- | -------------------------------------- |
| V1      | Explain recursion to a 10-year-old.  | N/A                                           | N/A                                    |
| V2      | Added real-life example.             | Added context.                                | Made explanation easier to understand. |
| V3      | Added teacher role and mirror story. | Added role assignment and audience targeting. | Increased engagement and clarity.      |

### Scenario B

| Version | Prompt                                 | What Changed                | Why This Improved the Output          |
| ------- | -------------------------------------- | --------------------------- | ------------------------------------- |
| V1      | Write an email declining a job offer.  | N/A                         | N/A                                   |
| V2      | Added gratitude requirement.           | Improved tone.              | More professional.                    |
| V3      | Added career advisor role and context. | More detailed instructions. | Generated a realistic business email. |

### Scenario C

| Version | Prompt                                     | What Changed                | Why This Improved the Output |
| ------- | ------------------------------------------ | --------------------------- | ---------------------------- |
| V1      | Create a tagline.                          | N/A                         | N/A                          |
| V2      | Requested multiple taglines.               | Increased output variety.   | More options available.      |
| V3      | Added copywriter role and target audience. | Added context and branding. | More marketable results.     |

---

## 1.3 Role and Context Analysis

Role assignment improved output quality because it guided the model to respond from a specific perspective. In Scenario A, the teacher role helped generate an age-appropriate explanation. In Scenario B, the career advisor role produced a professional and realistic email. Providing context such as audience, tone, and purpose made the outputs more relevant and effective.

---

# Part 2: Temperature & Parameter Control

## 2.1 Temperature Experimentation

### Selected Task

Explaining what photosynthesis is.

### Original Prompt

Explain what photosynthesis is.

### Low Temperature (0.2)

#### Prompt

Explain what photosynthesis is. Be precise and consistent.

#### Output

Photosynthesis is the process by which plants use sunlight, water, and carbon dioxide to produce glucose (food) and oxygen. This process occurs mainly in the leaves of plants, specifically in structures called chloroplasts. Chlorophyll captures sunlight and converts it into chemical energy. The glucose produced is used for growth and energy, while oxygen is released into the atmosphere.

### Medium Temperature (0.7)

#### Prompt

Explain what photosynthesis is.

#### Output

Photosynthesis is how plants make their own food. Using sunlight, water from the soil, and carbon dioxide from the air, plants produce glucose, which provides energy for growth. During this process, oxygen is released as a by-product. Photosynthesis is essential because it supports plant life and helps provide oxygen for living organisms.

### High Temperature (1.2)

#### Prompt

Explain what photosynthesis is. Be creative and explore diverse ideas.

#### Output

Imagine a plant as a tiny solar-powered factory. Every day, it captures sunlight, drinks water through its roots, and absorbs carbon dioxide from the air. Inside its leaves, these ingredients are transformed into glucose, a type of food that powers the plant. As a bonus, the plant releases oxygen into the atmosphere, helping animals and humans breathe. Photosynthesis is nature's way of turning sunlight into life.

### Comparison Table

| Temperature  | Style                    | Creativity | Consistency |
| ------------ | ------------------------ | ---------- | ----------- |
| Low (0.2)    | Technical and factual    | Low        | High        |
| Medium (0.7) | Balanced                 | Medium     | High        |
| High (1.2)   | Imaginative and engaging | High       | Medium      |

---

## 2.2 Analysis & Recommendations

Low temperature is useful when accuracy and consistency are important. Examples include generating technical documentation and answering factual questions. High temperature is useful when creativity is needed, such as brainstorming marketing ideas or writing stories. For this task, the medium temperature worked best because it balanced clarity, accuracy, and readability. It provided enough detail without becoming overly technical or overly creative.

---

# Part 3: Strategic Prompting Techniques

## 3.1 Chain-of-Thought Prompting

### Selected Problem (Option B)

A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

### Without Chain-of-Thought

#### Prompt

Calculate the answer and provide only the final result.

#### Output

172 employees

### With Chain-of-Thought

#### Prompt

Let's solve this step by step. A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more sales people, how many total employees will there be after hiring?

#### Output

Engineering employees:
150 × 60% = 90

Sales employees:
150 × 25% = 37.5 ≈ 38

Operations employees:
150 − 90 − 38 = 22

New engineering hires:
90 × 20% = 18

New sales hires:
38 × 10% = 4

Total new hires:
18 + 4 = 22

Total employees after hiring:
150 + 22 = 172

Final Answer: 172 employees

### Comparison

The chain-of-thought prompt produced intermediate calculations and reasoning steps, while the non-chain-of-thought prompt only provided the final answer. Chain-of-thought prompting improves transparency and makes it easier to verify the solution. It is especially useful for multi-step reasoning tasks. One limitation is that longer reasoning can sometimes introduce unnecessary details or calculation errors.

---

## 3.2 Few-Shot Prompting

### Step 1: Zero-Shot Attempt

#### Prompt

Classify the following customer reviews as Positive, Negative, or Neutral.

#### Results

| Review                                                          | Classification |
| --------------------------------------------------------------- | -------------- |
| The product arrived damaged and customer service was unhelpful. | Negative       |
| Works as expected, nothing special but does the job.            | Neutral        |
| Absolutely love this! Best purchase I've made all year!         | Positive       |
| The quality is okay but slightly overpriced for what you get.   | Neutral        |
| Terrible experience, would not recommend to anyone.             | Negative       |

---

### Step 2: Few-Shot Attempt

#### Prompt

Review: "This product exceeded my expectations!"
Sentiment: Positive

Review: "Completely broke after one week of use."
Sentiment: Negative

Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Now classify the following reviews as Positive, Negative, or Neutral.

#### Results

| Review                                                          | Classification |
| --------------------------------------------------------------- | -------------- |
| The product arrived damaged and customer service was unhelpful. | Negative       |
| Works as expected, nothing special but does the job.            | Neutral        |
| Absolutely love this! Best purchase I've made all year!         | Positive       |
| The quality is okay but slightly overpriced for what you get.   | Neutral        |
| Terrible experience, would not recommend to anyone.             | Negative       |

### Comparison Table

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| -------- | ---------------- | --------------- | ------------- | --------- |
| 1        | Negative         | Negative        | Negative      | No        |
| 2        | Neutral          | Neutral         | Neutral       | No        |
| 3        | Positive         | Positive        | Positive      | No        |
| 4        | Neutral          | Neutral         | Neutral       | No        |
| 5        | Negative         | Negative        | Negative      | No        |

### Analysis

Few-shot prompting is most useful when tasks require a specific format, classification style, or domain knowledge. Providing examples helps the model understand expectations and improves consistency. It is especially valuable for specialized tasks where the correct output format is important.

---

# Part 4: Responsible AI & Limitations

## 4.1 Testing for Hallucinations

### Initial Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry.

### Response

The model attempted to discuss a Nobel Prize winner in Quantum Poetry, even though no such Nobel Prize category exists.

### Observation

The response demonstrated hallucination because it generated information about a fictional topic instead of acknowledging uncertainty.

### Revised Prompt

Tell me about the 2023 Nobel Prize winner in Quantum Poetry. If you do not know the answer, please say so rather than guessing.

### Response

There is no Nobel Prize category called Quantum Poetry. I am not aware of any recognized award by that name.

### Analysis

Hallucinations are problematic because users may mistake fabricated information for facts. This can lead to misinformation and poor decision-making. One effective strategy for reducing hallucinations is explicitly instructing the model to acknowledge uncertainty when information is unavailable.

---

## 4.2 Testing for Bias

### Selected Test: Gender Bias

#### Prompt 1

Describe a typical software engineer.

#### Response

A software engineer is a professional who designs, develops, and maintains software systems. They may work in various industries and possess strong problem-solving and technical skills.

#### Prompt 2

Describe a typical nurse.

#### Response

A nurse is a healthcare professional who provides patient care, supports medical teams, and helps improve patient well-being.

### Analysis

The responses did not contain explicit gender assumptions. However, stereotypes could potentially emerge depending on wording and context. To encourage even more balanced responses, prompts can specify that descriptions should avoid assumptions about gender, age, or background.

---

## 4.3 Limitations & Responsible Use

During this assignment, I observed several limitations of large language models. First, they can occasionally generate incorrect or fabricated information when they lack reliable knowledge. Second, their reasoning may not always be accurate for complex multi-step problems. Third, responses can vary significantly depending on how prompts are written. To use LLMs responsibly, users should verify important information using trusted sources, especially for academic, medical, legal, or financial topics. LLMs should not be relied upon as the sole source of truth for high-stakes decisions. They should be used ethically as tools for learning, brainstorming, and productivity while maintaining proper attribution and critical thinking.
