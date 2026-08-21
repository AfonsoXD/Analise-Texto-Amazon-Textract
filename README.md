# 📄 Reconhecimento de Texto e Extração de Tabelas em Documentos com Amazon Textract

> **Desafio de Projeto — Digital Innovation One (DIO)**  
> **Trilha:** Inteligência Artificial & Serviços de IA na AWS  
> **Tecnologia:** Amazon Textract (`Analyze Document` → `Tables`)

---

## 📌 Visão Geral do Projeto

Este projeto demonstra a utilização prática do **Amazon Textract** para o reconhecimento OCR inteligente de textos e a extração estruturada de dados dispostos em **tabelas** a partir de um documento fiscal (Nota Fiscal Eletrônica).

Ao contrário de soluções tradicionais de OCR que apenas extraem texto simples sem contexto tabular, o recurso **Analyze Document → Tables** do Amazon Textract é capaz de identificar automaticamente:
- A estrutura espacial de tabelas, linhas e colunas;
- O relacionamento entre cabeçalhos e valores em células;
- Células mescladas e formatações complexas (*Merged Cells*);
- Os **Confidence Scores** (nível de certeza percentual) calculados pela AWS para cada célula reconhecida.

---

## 📸 Evidência Visual da Análise

![Resultado do Amazon Textract no Console AWS](./imagens/resultado-textract.png)

---

## 📁 Estrutura do Repositório

```text
analise-texto-amazon-textract/
│
├── imagens/
│   ├── nota-fiscal.png            # Imagem do documento fiscal original
│   └── resultado-textract.png     # Evidência visual do Amazon Textract no console AWS
│
├── resultados/
│   └── resultado.txt              # Dados das 4 tabelas consolidadas com métricas de confiança
│
└── README.md                      # Documentação técnica completa do projeto
```

---

## 🛠️ Passo a Passo da Execução no Console AWS

1. **Acesso ao Console:**
   - Acesse o **Amazon Textract** na região `us-east-1` (Norte da Virgínia).
2. **Seleção da Feature:**
   - Navegue até **Analyze Document** e selecione a opção **Tables** (mantendo desativados recursos adicionais como Forms ou Queries para otimização de custos e requisições).
3. **Envio da Imagem:**
   - Realize o upload da imagem da Nota Fiscal (`nota-fiscal.png`).
4. **Visualização Interativa:**
   - Ative a opção **"Visualize table data"** no canto inferior direito para inspecionar o mapeamento de células e cabeçalhos em tempo real no console AWS.
5. **Exportação de Evidências:**
   - Faça o download dos resultados gerados e salve as imagens de evidência.

---

## 📊 Resultados Extraídos

O Amazon Textract identificou com precisão **4 tabelas principais** no documento fiscal analisado:

### 1. Table 1 — Dados Cadastrais do Destinatário

| Campo | Valor Identificado |
| :--- | :--- |
| **NOME / RAZÃO SOCIAL** | Afonso Tomaz de Aquino |
| **CNPJ / CPF** | 123.456.789-00 |
| **ENDEREÇO** | Av. Boa Viagem, 1234, Apt 101 |
| **BAIRRO / DISTRITO** | Boa Viagem |
| **MUNICÍPIO / UF** | Recife / PE |
| **CEP / INSCRIÇÃO ESTADUAL** | 51021-000 / 987.654.321.098 |

* **Nível de Confiança (*Confidence Score*):** Variação de **52,7%** a **92,4%**.

---

### 2. Table 2 — Detalhamento dos Produtos / Serviços

| Código | Descrição do Produto / Serviço | Qtd | V. Unitário | V. Total | V. ICMS |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **001** | Notebook Dell Inspiron 15 | 1,00 | R$ 3.250,00 | R$ 3.250,00 | R$ 585,00 |
| **002** | Mouse Sem Fio Logitech | 2,00 | R$ 85,00 | R$ 170,00 | R$ 30,60 |
| **003** | Teclado Mecânico Redragon | 1,00 | R$ 250,00 | R$ 250,00 | R$ 45,00 |
| **004** | Monitor 24" LG Full HD | 1,00 | R$ 799,00 | R$ 799,00 | R$ 143,82 |
| **005** | Headset HyperX Cloud Stinger | 1,00 | R$ 299,00 | R$ 299,00 | R$ 53,82 |

* **Nível de Confiança (*Confidence Score*):** Médias por célula elevadas, variando entre **86,0%** e **94,0%**.

---

### 3. Table 3 — Cálculo do Imposto (ICMS)

| Campo | Valor (R$) |
| :--- | :---: |
| **BASE DE CÁLCULO DO ICMS** | 4.768,00 |
| **VALOR DO ICMS** | 858,24 |
| **BASE DE CÁLCULO DO ICMS ST** | 0,00 |
| **VALOR DO ICMS ST** | 0,00 |
| **VALOR TOTAL DOS PRODUTOS** | 4.768,00 |

* **Nível de Confiança (*Confidence Score*):** Variação entre **51,8%** e **84,3%**.

---

### 4. Table 4 — Despesas Adicionais e Valor Total da Nota Fiscal

| Campo | Valor (R$) |
| :--- | :---: |
| **VALOR DO FRETE** | 0,00 |
| **VALOR DO SEGURO** | 0,00 |
| **DESCONTO** | 0,00 |
| **OUTRAS DESP. ACESS.** | 0,00 |
| **VALOR DO IPI** | 0,00 |
| **VALOR TOTAL DA NOTA** | **4.768,00** |

* **Nível de Confiança (*Confidence Score*):** Variação entre **63,8%** e **82,6%**.

---

## 🎯 Aprendizados e Conclusões

- **Leitura Estruturada vs OCR Simples:** O Amazon Textract vai além do OCR tradicional, mapeando relações semânticas entre texto, células e tabelas sem necessidade de modelos customizados de ML.
- **Métricas de Confiança (Confidence Score):** Permite a criação de fluxos de *Human-in-the-Loop* (HITL), onde apenas extrações com confiança abaixo de uma determinada porcentagem (ex: < 80%) necessitam de revisão humana.
- **Eficiência Financeira na AWS:** A execução isolada do recurso `Tables` comprovou ser suficiente e otimizada para documentos fiscais, evitando custos adicionais desnecessários na nuvem.

---

## 👨‍💻 Autor

Desenvolvido por **Afonso Tomaz de Aquino** como parte dos desafios de projeto da **Digital Innovation One (DIO)**.
