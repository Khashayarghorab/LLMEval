# LLMEval · Construction job safety analysis

**Can six specialized AI agents write a better job safety analysis than one agent working alone?** I studied this question with Pouya Zangeneh at the University of Calgary. LLMEval is a Streamlit app for comparing the two systems through blind human review and automated judging.

[Read the ASCE paper](https://doi.org/10.1061/JMENEA.MEENG-7335) · [Published results](#published-results) · [Run the app](#run-the-app) · [Cite the study](CITATION.cff)

## [Watch the research overview · 1 min 21 sec](https://github.com/Khashayarghorab/LLMEval/releases/download/research-video-v1/LLMEval.mp4)

[![Play the narrated LLMEval overview about comparing single-agent and multiagent safety reports](docs/llmeval-video.jpg)](https://github.com/Khashayarghorab/LLMEval/releases/download/research-video-v1/LLMEval.mp4)

The animation follows one example task through both evaluation methods. Watch the reports switch places to see why the judge reads each pair twice. [Download English captions](https://github.com/Khashayarghorab/LLMEval/releases/download/research-video-v1/LLMEval.en.srt)

## Published results

**The judge changed its preference in 55% of comparisons.** A single pass would have hidden those disagreements. We presented the same two reports in opposite orders and counted a win only when the judge selected the same system both times.

| Automated evaluation outcome | Mean share across 10 trials |
| --- | ---: |
| Dragonshield (six agents) won both rounds | 39% |
| JSA Advisor (one agent) won both rounds | 6% |
| The preferred system changed between rounds | 55% |

The automated evaluation covered 30 construction tasks. Percentages summarize Figure 7 of the [published study](https://doi.org/10.1061/JMENEA.MEENG-7335).

In a separate blind review, all four construction safety experts generally preferred the multiagent reports. They highlighted broader hazard coverage and more thorough safety measures. They also recommended treating each report as a draft for site-specific review.

## My contribution

I worked with Pouya Zangeneh to frame the research question. I developed the evaluation methodology, curated the data, analyzed and validated the results, created the figures, and wrote the first manuscript draft. [Author contributions](https://ascelibrary.org/doi/abs/10.1061/JMENEA.MEENG-7335)

## How the comparison works

For the same task, **JSA Advisor** prepares a report with one agent. **Dragonshield** distributes the work across six roles covering project management, safety inspection, risk assessment, feedback, risk management, and reporting.

| Evaluation mode | What happens | Implementation |
| --- | --- | --- |
| Blind human review | The app randomly assigns the reports to A and B. Reviewers can pick either report, call a tie, or reject both. | [Human evaluator](pages/human_evaluator.py) |
| LLM judge | The judge compares task breakdown, hazard coverage, risk estimates, preventive measures, and overall usefulness in both orders. The app summarizes the verdicts and exports results to Excel. | [LLM evaluator](pages/llm_evaluator.py) |

<details>
<summary>View the original project screenshots</summary>

![LLMEval project screenshot](https://github.com/user-attachments/assets/e8277444-715e-436a-bfd1-a7ac112b42e6)

![Dragonshield project screenshot](https://github.com/user-attachments/assets/606bfffe-fec1-4aaa-9a66-810d165a4a1a)

</details>

## Run the app

The application uses Python, Streamlit, AutoGen, and the OpenAI API. Both evaluation pages specify `gpt-4-1106-preview`. Live runs require an API key with access to the configured model. Changing the model creates a new experimental setup.

```bash
git clone https://github.com/Khashayarghorab/LLMEval.git
cd LLMEval
python -m pip install -r requirements.txt
python -m streamlit run Home.py
```

Choose **Human Evaluator** or **LLM Evaluator**, enter your API key, and try a task such as *operating a portable air compressor*. The automated evaluator also accepts multiple tasks.

## Published research

Khashayar Ghorab and Pouya Zangeneh (2026). [LLM-Based Multiagent System for Construction Job Safety Analysis](https://doi.org/10.1061/JMENEA.MEENG-7335). *Journal of Management in Engineering*, 42(5), 04026020. Published online by ASCE on May 25, 2026.

The paper’s data availability statement points to [epmresearch/LLMEval](https://github.com/epmresearch/LLMEval). This repository is Khashayar Ghorab’s personal project page.

[Preferred citation](CITATION.cff) · [MIT license](LICENSE)
