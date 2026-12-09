# Artificial Intelligence Project Portfolio

**Yasir Akhter** · University of Houston · C. T. Bauer College of Business  
Management Information Systems · Introduction to Artificial Intelligence · Fall 2026

Two course projects demonstrating AI application, business problem-solving, critical thinking and responsible AI.

[Portfolio website](https://yasirakhter17.github.io/Class-Assignments/AI-Project-Portfolio/)

## 01 — UH MIS Career & Course Advisor

**Project type:** Working chatbot prototype  
**Tools and concepts:** Poe · GPT-4o-mini · Prompt engineering · UH MIS course references

### Problem statement
As an MIS student, I experienced uncertainty about choosing advanced electives and deciding which career path to pursue. MIS offers many career directions, but limited elective slots and changing course availability create opportunity costs. Students need a practical way to connect their interests to relevant courses.

### Solution presented
I configured a custom Poe prompt bot powered by GPT-4o-mini. I manually incorporated UH MIS degree-plan and course information and wrote instructions that guide career discovery, distinguish required courses from electives, rank course choices, explain tradeoffs, and suggest ways to address skill gaps. The model was selected to fit Poe's point limits; web search was disabled during the demonstrated configuration.

### Workflow
Student interests → Career discovery → Course mapping → Elective priorities → Tradeoffs

### Results and effectiveness
In my documented test conversation, I expressed interest in data, business problems, and SQL, but less interest in intensive software development. The chatbot suggested Data Analyst, Business Analyst, and Business Intelligence Analyst roles, then compared responsibilities, coding demands, and skills. It recommended Database Management I as a required foundation and suggested advanced electives in visualization, business intelligence, and programming for analytics. The conversation demonstrated the intended workflow, not a measured accuracy rate or proven student outcomes.

| Example | Explanation |
|---|---|
| MIS 3376 — Database Management I | Required foundation: databases and SQL |
| MIS 4397 — Cloud Data Visualization | Elective: data visualization and reporting |
| MIS 4397 — Business Intelligence | Elective: business datasets and data mining |
| MIS 4397 — Programming for Data Analytics | Elective: programming for analytical tasks |

### Limitations
- The model may hallucinate or misinterpret course information despite safeguards.
- Manually incorporated degree and course information can become outdated; actual term availability must be verified.
- Recommendations depend on the student's answers and model limitations.
- The prototype does not replace an academic advisor and should not collect sensitive student information.

### Recommendations and future improvements
A stronger version would use regularly updated official course data, test answers against a verified course reference, evaluate recommendations with diverse student scenarios, and gather usability feedback.

### Skills gained
Prompt engineering · Requirements analysis · LLM configuration · Testing · Hallucination mitigation · Responsible AI

---

## 02 — AI in Hiring: Is Your Resume Being Rejected by an Algorithm?

**Project type:** Research-based business case  
**Tools and concepts:** AI business analysis · NLP concepts · Recruiting workflows · Responsible AI

### Problem statement
Employers may receive large numbers of applications, while recruiters have limited time to review resumes consistently. Automation can reduce administrative work, but inaccurate screening can exclude qualified candidates or introduce unequal outcomes.

### Solution presented
I analyzed a proposed AI-assisted hiring workflow that extracts resume information, compares qualifications with job-related requirements, and presents relevant candidates for human review. I examined potential business value, false positives and negatives, algorithmic bias, accessibility, privacy, and accountability. Not every applicant-tracking system uses AI, and tools vary by employer.

### Workflow
Application → Text extraction → Qualification matching → Recruiter review

### Results and effectiveness
My analysis concluded that automated screening may improve efficiency when criteria are job-related, but speed alone does not establish hiring quality. A hypothetical example illustrates how a rigid keyword filter may recognize one applicant's description more easily even if another describes similar skills differently. These are illustrative examples, not measured results from a commercial screening tool.

| Example | Explanation |
|---|---|
| Candidate A | Built Power BI dashboards and used SQL to analyze sales data. |
| Candidate B | Created interactive business reports and queried company databases. |

### Limitations
- This was a research and presentation project, not a deployed hiring system.
- No proprietary hiring data or measured model performance was available.
- Historical data, proxy variables, and inaccessible assessments may introduce bias.
- The effectiveness of screening depends on implementation, validation, and oversight.

### Recommendations and future improvements
Employers should validate job-related screening criteria, audit errors and potential adverse impact, offer accommodations, protect applicant data, and maintain meaningful human review. Performance should be monitored over time.

### Skills gained
Business process analysis · AI use-case evaluation · NLP concepts · Ethical risk assessment · Governance · Research communication

---

## Course reflection

These projects helped me understand that AI implementation starts with a clearly defined problem, not simply choosing a model. The chatbot taught me to translate a user need into structured instructions and examine whether responses actually address it. The hiring case taught me to evaluate efficiency alongside accuracy, fairness, and human accountability. In both projects, I learned to distinguish a plausible solution from validated evidence and to identify limitations before recommending broader use. As an MIS student, I want to continue developing the technical and analytical skills needed to connect AI capabilities with real business needs.

## References and resources

- [University of Houston — Bauer MIS program resources](https://www.bauer.uh.edu/departments/accy/mis/)
- [Poe platform](https://poe.com/)
- [EEOC — Artificial intelligence and algorithmic fairness](https://www.eeoc.gov/ai)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

*Independent student coursework; not an official UH advising service or a deployed recruitment system.*
