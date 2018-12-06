# AWS Certified Solutions Architect -- Associate
## Notes from the Linux Academy Course

### Prerequisites:
AWS recommends a year of AWS experience.
LA recommends:
- AWS account
- Introductory AWS knowledge
- Basic Linux skills

### Instructor:
Wayde Gilchrist

### Orion Papers
Linux Academy's interactive course manual. Heavy on diagrams -- solutions architects produce a lot of design diagrams. OP's diagrams are interactive, click to drill down into details.

#### Main components:
- Account and services layer
- Physical and networking layer
- "Well architected framework" section
- Appendix
- Bottom-right: zoom settings
- Bottom: tabs for sections

### About the Exam
~2 minutes per question, 1 minute recommended
65 questions, 130 minutes, $150
Multiple-choice:
- choose 1 answer of ?
- choose 2 correct answers of 5
Testing center
2 forms of ID
- DL & CC ok
- Empty pockets
- Logged into a PC. Agree to terms
- Pass/Fail at end of exam
Exam follows "Well-Architected Framework" design
- "how to take the exam" in appendix.

### What is a "solutions architect"?
Takes high-level requirements into architectural design that follows best practices (in AWS, "well-architected framework")
Be a resource for deployment and operations best practices
Must
- Design resilient architectures (highly available and/or fault-tolerant in the case of component failures)
- Understand caching, scalability, and elasticity to get performance
- Cost efficiency for compute and storage
- Security of app, data, and network layers
- Operational excellence


### What is the "Well-Architected Framework"?
AWS's best-practice recommendations for designing AWS architecture.
5 Pillars:
- Operational Excellence
- Reliability
- Security
- Performance Efficiency
- Cost Optimization

These are understood as questions you should ask when designing the architecture, for example:
- are there any SPOFs?
- who has access to critical data?
- what kind of security requirements must we meet?

### Course Features and Tools
- Course scheduler -- make a calendar & due dates
- Hands-On Labs
- Practice Exams -- quizzes and final
- Flashcards
- Community -- forums

### We're on a low budget:
Use AWS widget in Billing console to track & predict overage of free-tier. Set up alerts for overages or predicted overages. If you spin up a lot of things at once, you might go over budget before AWS can notify you.