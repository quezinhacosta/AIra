## SenseCV — IA para Compatibilidade entre Currículo e Vaga

Sistema de IA que analisa um currículo e uma descrição de vaga de tecnologia, extrai informações estruturadas de ambos os documentos, realiza o *matching* entre requisitos e competências e gera um **score de aderência** acompanhado de um **feedback explicável**.

---

## Objetivo

Ajudar candidatos a entenderem **o quão aderente o currículo está à etapa de triagem inicial (ATS / screening)** de uma vaga de tecnologia.

O sistema **não prevê contratação final**. Ele estima a compatibilidade entre os requisitos da vaga e as informações presentes no currículo.

---

## Funcionalidades

* Upload de currículo em **PDF**
* OCR automático para PDFs escaneados
* Extração de texto
* Extração estruturada de:

  * Skills técnicas
  * Ferramentas
  * Frameworks
  * Banco de dados
  * Cloud / DevOps
  * Formação acadêmica
  * Experiência profissional
  * Idiomas
  * Certificações
* Processamento da descrição da vaga
* Matching semântico entre vaga e currículo
* Score de aderência (0–100%)
* Explicação do score
* Recomendações para melhorar o currículo
* Histórico de análises

---

## Exemplo de saída

### Compatibilidade geral

**84%**

### Skills encontradas

* Python
* Docker
* Git
* SQL
* Linux

### Skills ausentes

* AWS
* Kubernetes

### Experiência

Compatível

### Formação

Compatível

### Recomendações

* Destacar experiência com APIs REST
* Adicionar projetos usando AWS
* Incluir práticas de CI/CD no currículo

---

## Arquitetura

```text
                 Front-end (Next.js)
                         │
                         ▼
                   FastAPI (API)
                         │
        ┌────────────────┴────────────────┐
        ▼                                 ▼
  Extractor da vaga               Extractor do currículo
        │                                 │
        └──────────────┬──────────────────┘
                       ▼
              Dados estruturados (JSON)
                       ▼
                 Modelo de Matching
                       ▼
                 Score de aderência
                       ▼
               Gerador de Feedback
                       ▼
                    Front-end
```

---

## Fluxo completo

### 1. Upload

O usuário envia:

* Currículo (PDF)
* Descrição da vaga (texto ou PDF)

### 2. OCR

Se o PDF for uma imagem, o sistema executa OCR.

Tecnologias possíveis:

* Tesseract
* Surya OCR
* Chandra OCR

### 3. Extração de texto

O conteúdo textual é normalizado:

* remoção de ruído
* padronização de acentos
* lowercase
* limpeza de caracteres especiais

### 4. Extração estruturada

Exemplo:

```json
{
  "skills": ["python", "docker", "sql", "git"],
  "frameworks": ["fastapi", "django"],
  "cloud": [],
  "education": {
    "degree": "ciência da computação"
  },
  "experience_years": 2,
  "languages": ["português", "inglês"]
}
```

### 5. Matching

O sistema compara:

* skills obrigatórias
* skills desejáveis
* experiência
* formação
* idiomas
* certificações

Além da correspondência exata, o modelo utiliza **similaridade semântica**.

Exemplos:

* FastAPI ≈ Flask
* PostgreSQL ≈ MySQL
* Docker ≈ Containers
* GitHub Actions ≈ CI/CD

### 6. Geração do score

Exemplo de pesos:

| Critério                | Peso |
| ----------------------- | ---- |
| Skills obrigatórias     | 45%  |
| Skills desejáveis       | 15%  |
| Experiência             | 20%  |
| Formação                | 10%  |
| Idiomas / Certificações | 10%  |

Fórmula:

```text
score = 0.45*S_obr + 0.15*S_des + 0.20*Exp + 0.10*Form + 0.10*Extra
```

Resultado final: **0–100%**.

### 7. Feedback explicável

O sistema transforma o resultado em linguagem natural.

Exemplo:

> Seu currículo possui forte aderência técnica para a vaga. As principais lacunas identificadas foram AWS e Kubernetes, mencionados como requisitos desejáveis.

---

## Tecnologias

### Backend

* Python 3.12+
* FastAPI
* Uvicorn
* Pydantic

### NLP / IA

* spaCy
* sentence-transformers
* transformers
* scikit-learn

### OCR

* Tesseract OCR
* Surya OCR (opcional)
* Chandra OCR (opcional)

### Processamento de PDF

* PyMuPDF (fitz)
* pdfplumber

### Banco de dados

* PostgreSQL
* SQLAlchemy
* Alembic

### Frontend

* Next.js 15
* React
* TypeScript
* Tailwind CSS

### Infraestrutura

* Docker
* Docker Compose

---

## Estrutura do projeto

```text
matchcv/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── services/
│   │   │   ├── ocr/
│   │   │   ├── extractor/
│   │   │   ├── matcher/
│   │   │   └── feedback/
│   │   └── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## Como rodar localmente

### Pré-requisitos

* Python 3.12+
* Node.js 22+
* Docker
* Docker Compose

---

## Backend

### Clonar o projeto

```bash
git clone https://github.com/seu-usuario/matchcv.git
cd matchcv
```

### Criar ambiente virtual

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
```

### Instalar dependências

```bash
pip install -r requirements.txt
```

### Executar API

```bash
uvicorn app.main:app --reload
```

API disponível em:

```text
http://localhost:8000
```

Documentação Swagger:

```text
http://localhost:8000/docs
```

---

## Frontend

### Instalar dependências

```bash
cd frontend
npm install
```

### Executar

```bash
npm run dev
```

Aplicação disponível em:

```text
http://localhost:3000
```

---

## Executar com Docker

Na raiz do projeto:

```bash
docker compose up --build
```

Serviços:

* Frontend: http://localhost:3000
* Backend: http://localhost:8000
* PostgreSQL: localhost:5432

---

## Variáveis de ambiente

### Backend (.env)

```env
DATABASE_URL=postgresql://postgres:postgres@db:5432/matchcv
MODEL_NAME=sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
OCR_ENGINE=tesseract
```

### Frontend (.env.local)

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## Endpoints principais

### Analisar currículo

```http
POST /analyze
```

Multipart:

* `resume`: arquivo PDF
* `job_description`: texto

Resposta:

```json
{
  "score": 84,
  "matched_skills": ["python", "docker", "sql"],
  "missing_skills": ["aws", "kubernetes"],
  "experience_match": 0.8,
  "education_match": 1.0,
  "feedback": "Seu currículo apresenta boa aderência para a vaga."
}
```

### Histórico

```http
GET /analyses
```

### Detalhe da análise

```http
GET /analyses/{id}
```

---

## Modelo de IA

### Estratégia

O projeto utiliza **embeddings semânticos**.

Cada documento é convertido em um vetor numérico.

* Vaga → embedding
* Currículo → embedding

A compatibilidade é calculada por **similaridade do cosseno**.

### Modelo inicial recomendado

```text
sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
```

Vantagens:

* suporte a português
* leve (~120 MB)
* rápido em CPU
* excelente para matching semântico

---

## Avaliação do modelo

Métricas:

* Precision
* Recall
* F1-score
* ROC-AUC
* Spearman (ranking)

Dataset:

* currículos
* descrições de vagas
* rótulo (aprovado / rejeitado na triagem)

---

## Segurança e privacidade

* Os PDFs não devem ser compartilhados com terceiros.
* Os arquivos podem ser removidos após a análise.
* Dados pessoais (CPF, telefone, e-mail) podem ser mascarados antes do processamento.

Exemplo:

```text
CPF: ***.***.***-**
Telefone: (** ) *****-****
```

---

## Roadmap

### MVP

* Upload PDF
* Extração de texto
* Extração de skills
* Matching
* Score
* Feedback

### Próxima versão

* OCR avançado (Surya/Chandra)
* Histórico de análises
* Exportação em PDF
* Dashboard de evolução

### Futuro

* Fine-tuning supervisionado
* Learning to Rank
* Benchmark com vagas reais
* Recomendações automáticas de cursos
* Reescrita assistida do currículo

---

## Diferenciais do projeto

* NLP em português
* OCR para documentos reais
* Similaridade semântica
* IA explicável
* Pipeline completo de documentos
* Aplicação prática de Machine Learning

---

## Possíveis resultados para o currículo

Este projeto demonstra experiência em:

* Processamento de Linguagem Natural (NLP)
* OCR e processamento de documentos
* Extração de informação
* Embeddings e Transformers
* Machine Learning supervisionado
* APIs com FastAPI
* React / Next.js
* Docker
* PostgreSQL
* Engenharia de software

Exemplo de descrição no currículo:

> Desenvolvi um sistema de IA para análise de compatibilidade entre currículos e vagas de tecnologia, utilizando OCR, NLP e embeddings semânticos. O sistema extrai informações estruturadas de PDFs, calcula aderência técnica entre candidato e vaga e gera feedback explicável com recomendações de melhoria.

---

## Licença

MIT

---

## Autor

**Quezia Beatriz da Silva Costa**

Estudante de Ciência da Computação — UNICAP

Centro de Inteligência Artificial — Universidade Católica de Pernambuco

GitHub: https://github.com/quezinhacosta
