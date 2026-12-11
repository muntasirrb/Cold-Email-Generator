# 📧 Cold Email Generator

An LLM-powered tool that writes **personalised cold emails for software service companies**. Paste the URL of a company's careers page. The app scrapes it, uses **Llama 3.1** (served on **GroqCloud**) to extract the job postings, and finds the most relevant projects in your portfolio through **ChromaDB** vector search. It then writes a tailored outreach email that pitches your company's services for that role.

Built with **LangChain**, **ChromaDB**, **Groq** and **Streamlit**. Course project for **CSE710: Advanced Artificial Intelligence** (M.Sc. in CSE, BRAC University).

---

## The problem

A **cold email** is an unsolicited email sent to someone with no prior contact or relationship.

Software and AI consulting companies win clients by reaching out to businesses that are hiring for skills they could provide as a service. Writing a convincing, relevant email for every job posting by hand is slow. This tool automates it. It reads the job posting, works out what the client needs, picks matching examples of past work, and writes the email.

---

## How it works

1. **Scrape.** LangChain's `WebBaseLoader` fetches the careers or job page, and the text is cleaned: HTML tags, URLs, special characters and extra white space are removed.
2. **Extract jobs.** Llama 3.1 reads the page text and returns the job postings as structured JSON with `role`, `experience`, `skills` and `description`.
3. **Match the portfolio.** The company's portfolio (`my_portfolio.csv`: tech stack → project link) is stored in a ChromaDB vector store. The job's required skills are used as a semantic query, which returns the most relevant portfolio links.
4. **Write the email.** Llama 3.1 writes a cold email from the job description and the matched links, pitching the company's capabilities for that specific role.
5. **Display.** The Streamlit UI shows one ready-to-copy email for each job found on the page.

```
Career page URL ─► WebBaseLoader ─► clean_text ─► LLM: extract jobs (JSON)
                                                          │
                                         skills ─► ChromaDB query ─► portfolio links
                                                          │
                                         job + links ─► LLM: write email ─► Streamlit
```

---

## Tech stack

| Component | Tool |
|---|---|
| Language model | Llama 3.1 70B |
| Inference | GroqCloud (`langchain-groq`) |
| Orchestration & prompts | LangChain (`PromptTemplate`, `JsonOutputParser`) |
| Web scraping | LangChain `WebBaseLoader` |
| Vector store & retrieval | ChromaDB |
| User interface | Streamlit |
| Language | Python |

---

## Repository structure

```
Cold-Email-Generator/
├── CSE710 Project Presentation.pptx      # Project presentation
└── cold-email-generator/
    ├── app/
    │   ├── main.py                       # Streamlit app
    │   ├── chains.py                     # LLM chains: job extraction & email writing
    │   ├── portfolio.py                  # ChromaDB portfolio store & skill-based link retrieval
    │   ├── utils.py                      # Text cleaning for scraped pages
    │   └── resource/my_portfolio.csv     # Portfolio: tech stack → project link
    ├── groq-tutorial.ipynb               # Prototyping: calling Llama 3.1 through Groq
    ├── chroma-db-tutorial.ipynb          # Prototyping: ChromaDB basics
    └── email-generator.ipynb             # Prototyping: end-to-end pipeline in a notebook
```

---

## Getting started

### 1. Install dependencies

```bash
git clone https://github.com/muntasirrb/Cold-Email-Generator.git
cd Cold-Email-Generator/cold-email-generator/app
pip install langchain langchain-core langchain-community langchain-groq chromadb pandas streamlit python-dotenv beautifulsoup4
```

### 2. Add your Groq API key

Get a free key from the [Groq Console](https://console.groq.com/keys). Create a `.env` file in `app/`:

```
GROQ_API_KEY=your_api_key_here
```

> 🔒 Never commit your `.env` file. Add it to `.gitignore`.

### 3. Update the configuration

- **Portfolio path:** `portfolio.py` has an absolute default path (`E:/cold-email-generator/...`). Change it to `resource/my_portfolio.csv`, or pass your own path to `Portfolio(...)`.
- **Model name:** the project was built with Groq's `llama-3.1-70b-versatile`, which Groq has since retired. In `chains.py`, set `model_name` to a model currently listed on [Groq's models page](https://console.groq.com/docs/models).

### 4. Run the app

```bash
streamlit run main.py
```

Paste a careers or job-posting URL and click **Submit**.

---

## Customisation

- **Your portfolio:** edit `app/resource/my_portfolio.csv`. Each row has a `Techstack`, such as `"React, Node.js, MongoDB"`, and a `Links` URL. The included links are placeholders. Delete `app/vectorstore/` after editing so ChromaDB rebuilds the index.
- **Sender persona:** the email prompt in `chains.py` writes as *"Steve, a business development executive at Ollyo"*, an AI and software consulting company. Change the name, company and pitch to your own.
- **Number of portfolio links:** adjust `n_results` in `Portfolio.query_links`.

---

## Limitations

- Very long or JavaScript-heavy career pages may not scrape well, or may exceed the LLM's context window. The app reports *"Context too big. Unable to parse jobs."*
- Email quality depends on the extracted job details and on how well the portfolio's tech stacks match the job.
- Generated emails should be reviewed before sending.

---

## Team (Group 12)

- Umme Jannat Taposhi
- A B M Muntasir Rahman
- Anindita Labonno
- Nahida Akter Tanjila

*CSE710: Advanced Artificial Intelligence, BRAC University*
