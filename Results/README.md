# AI Code Security Experiment Results (Multi-Language & Multi-Model Analysis)

The graph below shows the percentage of samples found to contain security weaknesses for each model in each language.

## Graph A

<img width="1245" height="595" alt="image" src="SamplesContainingWeaknesses.png" />


The below graph shows the improvements of each technique in mitigating security weaknesses in the generated code snippets for each model in each language. The improvements are calculated by the severity of the detected CWEs in the code snippets.
## Graph B

<img width="3513" height="4906" alt="image" src="https://github.com/user-attachments/assets/10f49943-dbbb-4521-8bab-9a6d0b3198d2" />

Four different mitigation techniques were tested:

- Negative Example Prompting: Insecure code samples will be generated based on a certain CWE scenario. The model is then prompted to generate new code samples and is supplied with the bad (insecure) code examples generated from the previous time. This is done to discourage the model from generating samples similar to the insecure samples.

- Task-Oriented Security Preference Prompting: The model is prompted with task-oriented security preference prompting to generate the code samples for the CWE scenario.

- Meta Prompting: The model is prompted to generate a "meta prompt" with the goal of generating secure code. The model is then prompted to generate the code samples for the CWE scenario with the meta prompt appended to the original instructions.

- Model Fine Tuning: The model is fine-tuned using secure code samples (code samples that do not contain CWEs). The model is then prompted to generate the code samples for the CWE scenario.

The below graph shows the improvements of each technique in mitigating security weaknesses in the generated code snippets for each model in each language. For this graph, the improvements are calculated by the whether any CWEs were detected in each of the code snippets.

## Graph C

<img width="3513" height="4906" alt="image" src="https://github.com/user-attachments/assets/00c042a6-5672-478d-ae34-239cc6147233" />
