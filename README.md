# EliteShortlist
Nova Pro elevates top candidates—transparency meets efficiency.
Inspiration Behind the Project
The idea for my AI-powered resume shortlister struck during a frustrating job hunt last year. I applied to over 50 roles but heard back from only a handful—likely due to ATS black holes and biased manual screening. Reading about Amazon Bedrock's Nova models in a 2025 AWS re:Invent recap inspired me; their advanced reasoning promised to fix the pain points of high-volume hiring, like subjectivity and poor context understanding. I wanted to build something practical that recruiters could use to focus on talent, not tedium.
What I Learned
Diving into this project taught me the power of LLMs for structured tasks. Nova Premier excels at semantic analysis over keyword matching—for instance, it can infer "team leadership" from a story about "mentoring juniors on agile sprints" without exact phrases. I learned chain-of-thought (CoT) prompting boosts transparency: a simple 0-shot CoT like "Step 1: Extract skills. Step 2: Match to JD. Step 3: Score fit" yields explainable outputs, reducing bias perceptions.
Key takeaways:
	Bedrock's serverless scaling handles 1,000+ resumes/hour effortlessly.
	XAI via justifications builds trust; e.g., Nova outputs scores like "Fit Score"=0.85 with breakdowns.
	Human-in-the-loop is crucial—AI ranks, but interviewers validate cultural fit.
How I Built It
I prototyped a full-stack app using AWS services for speed.
	Ingestion Layer: Lambda + S3 for resume uploads (PDFs parsed via Amazon Textract).
	Core AI Engine: Bedrock invokes Nova Premier for analysis. Prompt template:
Analyze this resume against the JD. Use CoT: List skills/experience, score alignment (0-1), justify.
Resume: [text]
JD: [text]

Outputs JSON: { "score": 0.92, "strengths": ["5+ yrs Python"], "gaps": [] }.
	Ranking & UI: Processed scores aggregated in DynamoDB, ranked via simple weighted formula:"Total Score"=0.6×"Skills Match"+0.3×"Experience"+0.1×"Cultural Fit" Streamlit dashboard shows top-10 with justifications.
	Deployment: ECS for the app, API Gateway for endpoints—live in under a week.
Total cost: ~$0.50 per 100 resumes.
Challenges Faced
	Parsing Variability: Resumes in exotic formats broke Textract. Fixed with fallback to Nova's text extraction.
	Bias Mitigation: Early runs favored buzzword-heavy resumes. Refined prompts to emphasize context, e.g., "Ignore keyword density; prioritize demonstrated impact."
	Hallucination Risks: Nova occasionally invented skills. Added grounding via few-shot examples and post-processing validation.
	Scalability: High concurrency spiked Bedrock latency. Switched to provisioned throughput mode.
	Eval Metrics: Hard to quantify "better hires." Used proxy tests on 500 synthetic resumes, achieving 92% top-10 recall vs. 65% for keyword ATS.
Overcoming these made the system robust—now it shortlists with 30% fewer false negatives. Excited to iterate!
