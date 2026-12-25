<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="Getachew Abebe, AI Engineer. Agentic systems, RAG and document intelligence." src="./banner-light.svg" width="100%">
</picture>

I build AI systems that have to be right: assistants that answer from real documentation, agents that call tools within strict limits, and pipelines that show where every extracted fact came from.

Currently an AI Engineer with Relevance Lab, delivering AI solutions for **EthSwitch** in Addis Ababa, Ethiopia. **Open to AI/ML roles and research collaborations.**

**[LinkedIn](https://www.linkedin.com/in/getachewabebea/)** &nbsp;·&nbsp; **[Medium](https://medium.com/@getachewabebe)** &nbsp;·&nbsp; **[CV](https://getachewabebe.github.io/Curriculum_Vitae/)** &nbsp;·&nbsp; **[Email](mailto:gechachin@gmail.com)**

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/results-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/results-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/results-dark.svg">
  <img alt="Key results: about 80% lower vision-model cost, Document Intelligence Refinery. 75% better context precision, Contract Assistant AI. Under 30 seconds transcription latency, Athena. 30+ crop disease categories, BETiN research datasets." src="./assets/results-light.svg" width="100%">
</picture>

## Featured project

<a href="https://github.com/GetachewAbebe/AI_Content_Generation"><img alt="An illustrated Ethiopian grandmother holding a coffee cup, an AI-generated image from the film" src="https://raw.githubusercontent.com/GetachewAbebe/AI_Content_Generation/main/outputs/keyframes/s09_emama_smile.horizontal.png" width="46%" align="right"></a>

### 🎬 [Heritage Short, an AI film pipeline](https://github.com/GetachewAbebe/AI_Content_Generation)
Turns a storyboard into a narrated Amharic short film, using AI-generated images, speech and music.

- Regenerates only what changed
- Recovers from crashes without repeating work
- Logs the cost of every model call

**[Watch the 89-second film](https://github.com/GetachewAbebe/AI_Content_Generation/blob/main/outputs/final/film.horizontal.mp4)**

<sub>Python · Gemini TTS · FLUX.2 · ACE-Step · FFmpeg</sub>

<br clear="both">

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Agentic platform assistant
Answers questions about billing and lending platforms. Combines hybrid RAG over documentation and API specifications with read-only tools for transaction status, biller lookups and dispute tracking.

<sub>LangGraph · Hybrid RAG · Tool calling</sub>

</td>
<td width="50%" valign="top">

### 🛡️ Real-time fraud detection
Shadow-mode deployment of an open-source fraud engine, stress-tested on simulated payment traffic, plus evaluation of LightGBM models exported to ONNX.

<sub>LightGBM · ONNX · Docker</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📄 Document Intelligence Refinery
Extracts facts from complex PDFs and links each one to its place on the page. Uses vision models only when confidence is low, which **cut VLM costs by about 80%**.

<sub>LangGraph · ChromaDB · Vision-language models</sub>

</td>
<td width="50%" valign="top">

### ⚖️ [Contract Assistant AI](https://github.com/GetachewAbebe/Legal_Contract_Advisor_RAG_AI)
Answers questions about legal documents from the retrieved clauses. Query transformation and re-ranking **improved context precision by 75%**.

<sub>LangChain · Pinecone · RAG</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎙️ Athena, autonomous meeting participant
A browser agent that joins meetings, captures audio and returns decisions checked against the transcript, with **latency under 30 seconds**.

<sub>Playwright · Docker · GCP · Pydantic</sub>

</td>
<td width="50%" valign="top">

### 🎥 Video customer support agent
A live video assistant that joins a digital persona and voice synthesis to a grounded RAG knowledge base with sub-second retrieval.

<sub>Tavus · ElevenLabs · RAG</sub>

</td>
</tr>
</table>

### How the Document Intelligence Refinery works
Only uncertain extractions reach a vision model, and that is where the saving comes from.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/refinery-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="./assets/refinery-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/refinery-dark.svg">
  <img alt="How the Document Intelligence Refinery works: a complex PDF goes through fast extraction, then a confidence check. High confidence goes straight to the result. Low confidence goes to a vision model first. Every result is a fact linked to its place on the page." src="./assets/refinery-light.svg" width="100%">
</picture>

## Toolkit

| What I do | Tools I use |
|:--|:--|
| 🤖 **Build AI agents**<br>Assistants that call tools within strict limits and return validated answers | LangGraph, LangChain, Pydantic |
| 🔎 **Ground answers**<br>RAG search over documents, contracts and API specifications | Pinecone, ChromaDB, FAISS |
| 🧠 **Train and test models**<br>Image classification, prediction and fraud scoring | PyTorch, TensorFlow, Keras, scikit-learn, LightGBM, ONNX, OpenCV |
| ⚙️ **Automate workflows**<br>Scheduled jobs, data pipelines and browser automation | n8n, Airflow, Playwright, REST APIs |
| ☁️ **Deploy and store**<br>Containerized services, cloud hosting and databases | Docker, AWS, GCP, PostgreSQL, MySQL |

**Main languages:** Python and SQL. **Also:** Java, C++, C# and R.

---

I'm open to AI/ML roles and research collaborations: **[gechachin@gmail.com](mailto:gechachin@gmail.com)**
