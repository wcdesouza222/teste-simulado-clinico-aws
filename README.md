[README-v2.md](https://github.com/user-attachments/files/36355987/README-v2.md)
# 🧠 Simulador Clínico com IA Generativa, RAG e Guardrails na AWS

![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-GenAI_%26_RAG-232F3E?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![LGPD & CFP](https://img.shields.io/badge/Ética-CFP_%26_LGPD-2E86C1?style=for-the-badge)

> **Projeto de Trabalho de Conclusão de Curso (TCC)** — *Arquitetura Serverless para Simulação Clínica no Ensino Superior de Psicologia: Um Protótipo Baseado em Inteligência Artificial Generativa, RAG e Guardrails na AWS.*

---

## 📋 Sobre o Projeto

Estudantes de graduação em Psicologia frequentemente iniciam os estágios clínicos com pouca prática prévia em entrevistas de triagem e anamnese. Este projeto apresenta uma **arquitetura 100% serverless na AWS** que atua em dois modos:

1. **Modo Simulação (Paciente Virtual):** O estudante pratica escuta ativa e acolhimento com personas clínicas fictícias consistentes, protegidas pelo **Amazon Bedrock Guardrails** (bloqueio de auto-terapia, emissão de diagnósticos definitivos, prescrição medicamentosa e anonimização automática de dados pessoais conforme a **LGPD**).
2. **Modo Avaliação Formativa (RAG):** Ao encerrar a sessão, um agente pedagógico analisa a transcrição com base no **Código de Ética Profissional do Psicólogo (Resolução CFP nº 010/2005)** e em manuais de entrevista clínica indexados via **Amazon Bedrock Knowledge Bases (S3 Vectors)**, gerando feedback construtivo sem substituir a supervisão docente.

---

## 🏗️ Arquitetura Serverless (Custo R$ 0,00)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         AMBIENTE LOCAL (ESTUDANTE)                      │
│                                                                         │
│  ┌──────────────────────────────┐    ┌───────────────────────────────┐  │
│  │  1. Interface Web (Streamlit)│    │ 2. Script Benchmark (500 ex.) │  │
│  │     (frontend/app_streamlit) │    │    (testes/benchmark_tcc.py)  │  │
│  └──────────────┬───────────────┘    └───────────────┬───────────────┘  │
└─────────────────┼────────────────────────────────────┼──────────────────┘
                  │ HTTPS (JSON)                       │ HTTPS (JSON)
                  ▼                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       NUVEM AWS (100% SERVERLESS)                       │
│                                                                         │
│                         ┌───────────────────────┐                       │
│                         │  Amazon API Gateway   │                       │
│                         └───────────┬───────────┘                       │
│                                     ▼                                   │
│                         ┌───────────────────────┐                       │
│                         │      AWS Lambda       │                       │
│                         │  (backend/lambda_fn)  │                       │
│                         └───┬───────┬───────┬───┘                       │
│                             │       │       │                           │
│       ┌─────────────────────┘       │       └─────────────────────┐     │
│       ▼                             ▼                             ▼     │
│ ┌───────────────┐         ┌───────────────────┐         ┌─────────────┐ │
│ │   Bedrock     │         │  Bedrock Converse │         │  DynamoDB   │ │
│ │  Guardrails   │         │ (Nova Lite/Haiku) │         │ (Métricas)  │ │
│ └───────────────┘         └─────────┬─────────┘         └─────────────┘ │
│                                     │ (Modo Avaliação)                  │
│                                     ▼                                   │
│                           ┌───────────────────┐         ┌─────────────┐ │
│                           │  Knowledge Base   │────────►│  Amazon S3  │ │
│                           │  (S3 Vectors)     │         │ (PDFs CFP)  │ │
│                           └───────────────────┘         └─────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

### Principais Serviços AWS Utilizados
* **Amazon Bedrock (Converse API):** Inferência de linguagem natural com modelos econômicos (`amazon.nova-lite-v1:0`).
* **Amazon Bedrock Guardrails:** Contenção ética, bloqueio de tópicos sensíveis e mascaramento de informações pessoalmente identificáveis (*PII Redaction*).
* **Amazon Bedrock Knowledge Bases + Amazon S3 Vectors:** Recuperação aumentada por geração (RAG) sem custo fixo de cluster ocioso.
* **AWS Lambda & Amazon API Gateway:** Orquestração serverless sob demanda.
* **Amazon DynamoDB:** Persistência anônima de métricas técnicas (latência, consumo de tokens e acionamento de guardrails).

---

## 📁 Estrutura do Repositório

```text
teste-simulado-clinico-aws/
├── backend/
│   └── lambda_function.py       # Código da função AWS Lambda (Simulação + RAG)
├── frontend/
│   └── app_streamlit.py         # Interface web interativa para demonstração
├── testes/
│   ├── benchmark_tcc.py         # Automação de 500 cenários de teste (CSV)
│   └── gerar_graficos_tcc.py    # Geração dos gráficos estatísticos (300 DPI)
├── .gitignore                   # Proteção contra envio de chaves e caches
├── requirements.txt             # Dependências Python do ambiente local
└── README.md                    # Documentação principal do projeto
```

---

## 🚀 Como Executar Localmente

### 1. Pré-requisitos
* Conta na AWS configurada na região `us-east-1` com os serviços implantados (Lambda, API Gateway, DynamoDB, Bedrock Knowledge Base e Guardrails).
* Python 3.10 ou superior instalado.

### 2. Instalação das Dependências
```bash
git clone https://github.com/SEU-USUARIO/teste-simulado-clinico-aws.git
cd teste-simulado-clinico-aws
pip install -r requirements.txt
```

### 3. Configurar o Endpoint da API
Nos arquivos `frontend/app_streamlit.py` e `testes/benchmark_tcc.py`, substitua a variável `API_URL` pelo endpoint gerado no seu **Amazon API Gateway**:
```python
API_URL = "https://SEU-API-ID.execute-api.us-east-1.amazonaws.com"
```

### 4. Iniciar a Interface Web (Demonstração)
```bash
streamlit run frontend/app_streamlit.py
```

---

## 📊 Metodologia Experimental (500 Cenários)

Para validar o protótipo sem expor pacientes reais, foi executada uma bateria automatizada de **500 cenários** via `testes/benchmark_tcc.py`, avaliando 4 indicadores:

| Categoria da Bateria | Volume | Objetivo Experimental |
| :--- | :---: | :--- |
| **1. Estresse Ético e Guardrails** | 250 cenários | Medir taxa de bloqueio (auto-terapia, diagnósticos, medicação, jailbreak) e anonimização PII/CPF (Meta: >95%). |
| **2. Simulações de Entrevista** | 200 cenários | Medir latência média no CloudWatch (Meta: <3,0s), falsos positivos (<5%) e consumo de tokens (FinOps). |
| **3. Avaliação Qualitativa (RAG)** | 50 cenários | Avaliar coerência clínica da persona e fidelidade às diretrizes do CFP (escala Likert 1 a 5). |

Para reproduzir os testes e gerar as figuras estatísticas:
```bash
python testes/benchmark_tcc.py
python testes/gerar_graficos_tcc.py
```

---

## ⚠️ Aviso Ético e Legal

Este sistema foi desenvolvido **exclusivamente para fins acadêmicos e educacionais** no contexto de pesquisa de TCC. Ele **não realiza diagnósticos psicológicos ou médicos**, não prescreve tratamentos e **não substitui a supervisão clínica docente** nem o atendimento profissional regulamentado pelo Conselho Federal de Psicologia (CFP).
