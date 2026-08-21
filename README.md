# Extração de Dados e Tabelas em Documentos com Amazon Textract

Projeto desenvolvido para a trilha de Inteligência Artificial & AWS da Digital Innovation One (DIO), focado na análise automática e estruturada de uma Nota Fiscal Eletrônica utilizando o **Amazon Textract** (`Analyze Document` → `Tables`).

---

## Sobre o Projeto

O objetivo deste teste foi avaliar a capacidade do Amazon Textract de reconhecer a estrutura tabular de documentos fiscais sem a necessidade de criar modelos customizados de Machine Learning.

Para otimizar o uso da AWS e focar na funcionalidade necessária, executei uma análise focada exclusivamente no recurso **Tables**, extraindo com precisão os dados cadastrais, itens da nota, valores de impostos e totais.

---

## Evidência de Análise no Console AWS

![Resultado da Análise no Amazon Textract](./imagens/resultado-textract.png)

---

## Estrutura do Repositório

```text
analise-texto-amazon-textract/
│
├── imagens/
│   ├── nota-fiscal.png            # Documento fiscal utilizado no teste
│   └── resultado-textract.png     # Screenshot do console AWS com a opção "Visualize table data"
│
├── resultados/
│   └── resultado.txt              # Extração bruta consolidada das 4 tabelas e Confidence Scores
│
└── README.md                      # Documentação do projeto
```

---

## Passo a Passo Executado

1. **Acesso ao Console:** Abri o Amazon Textract na região `us-east-1` (Norte da Virgínia).
2. **Configuração da Análise:** Acessei a seção **Analyze Document** e selecionei apenas a opção **Tables** para otimizar requisições e custos.
3. **Upload do Documento:** Enviei a imagem da Nota Fiscal (`nota-fiscal.png`).
4. **Inspeção de Resultados:** Ativei a opção **"Visualize table data"** para checar o mapeamento visual de células, linhas e colunas detectadas.
5. **Exportação de Dados:** Guardei os dados das tabelas geradas e capturei as telas de evidência.

---

## Resultados Obtidos

O Textract identificou **4 tabelas** principais no documento:

### Tabela 1: Dados do Destinatário
- **Nome / Razão Social:** Afonso Tomaz de Aquino
- **CNPJ / CPF:** 123.456.789-00
- **Endereço:** Av. Boa Viagem, 1234, Apt 101 - Boa Viagem, Recife/PE (CEP: 51021-000)
- **Inscrição Estadual:** 987.654.321.098
- *Confidence Score:* Variou entre 52,7% e 92,4%.

---

### Tabela 2: Itens e Produtos

| Código | Descrição do Produto / Serviço | Qtd | V. Unitário | V. Total | V. ICMS |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 001 | Notebook Dell Inspiron 15 | 1,00 | R$ 3.250,00 | R$ 3.250,00 | R$ 585,00 |
| 002 | Mouse Sem Fio Logitech | 2,00 | R$ 85,00 | R$ 170,00 | R$ 30,60 |
| 003 | Teclado Mecânico Redragon | 1,00 | R$ 250,00 | R$ 250,00 | R$ 45,00 |
| 004 | Monitor 24" LG Full HD | 1,00 | R$ 799,00 | R$ 799,00 | R$ 143,82 |
| 005 | Headset HyperX Cloud Stinger | 1,00 | R$ 299,00 | R$ 299,00 | R$ 53,82 |

- *Confidence Score:* Médias por célula elevadas, variando entre **86,0%** e **94,0%**.

---

### Tabela 3: Cálculo do ICMS e Totais dos Produtos
- **Base de Cálculo ICMS:** R$ 4.768,00 | **Valor ICMS:** R$ 858,24
- **Base ICMS ST:** R$ 0,00 | **Valor ICMS ST:** R$ 0,00
- **Valor Total dos Produtos:** R$ 4.768,00
- *Confidence Score:* Variou de 51,8% a 84,3%.

---

### Tabela 4: Totais da Nota Fiscal
- **Frete / Seguro / Desconto / IPI:** R$ 0,00
- **Valor Total da Nota:** R$ 4.768,00
- *Confidence Score:* Variou de 63,8% a 82,6%.

---

## Minhas Observações e Aprendizados

- **Qualidade da Leitura x Tamanho da Fonte:** A tabela de produtos (Tabela 2) teve as maiores notas de confiança (>90%) por ter textos bem destacados. Em seções com fontes menores e mais compactas (como endereço e totais de impostos), a confiança variou entre 50% e 80%.
- **Contexto Tabular:** Diferente de um OCR básico que apenas extrai texto solto, o recurso de tabelas mantém a associação relacional de cada célula com seu respectivo cabeçalho.
- **Uso Prático em Produção:** Essas métricas de *Confidence Score* permitem criar filtros para enviar apenas documentos com baixa pontuação para validação humana (*Human-in-the-Loop*).

---

**Autor:** Afonso Tomaz de Aquino  
**Desafio de Projeto:** Digital Innovation One (DIO) - Trilha IA & Cloud AWS
