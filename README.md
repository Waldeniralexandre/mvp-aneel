# Acidentes típicos e exposição na distribuição elétrica

Waldenir Alexandre da Silva Cruz • PUC-Rio • versão 0.5

O notebook compara contagens e taxas por vínculo no período 2023–2025. A fonte é o [catálogo da ANEEL](https://dadosabertos.aneel.gov.br/dataset/seguranca-do-trabalho-e-das-instalacoes). Os dois CSVs são recortes da edição de 05/12/2026, disponíveis sob [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), com atribuição à Agência Nacional de Energia Elétrica. Foram preservados os campos, a vírgula decimal e o separador ponto e vírgula. Os recortes usam UTF-8.

- [Arquivo principal](https://dadosabertos.aneel.gov.br/dataset/65e3b443-aadf-4d7c-bc61-827101cca4a7/resource/ebe17185-a400-4f7a-a680-87c7d67f43dc/download/seguranca-trabalho-instalacoes.csv) • 466.986 linhas, filtradas por ano e pelos códigos NACPTP, NACTTP, HHRISACP e HHRISACT. Restam 13.461 linhas.
- [Domínio](https://dadosabertos.aneel.gov.br/dataset/65e3b443-aadf-4d7c-bc61-827101cca4a7/resource/f5afe5c7-75b2-47e3-97d6-06b2bdd142dc/download/dominio-indicadores.csv) • 484 linhas, quatro códigos selecionados.

No Colab abra MVP_ANEEL_0.5.ipynb e execute em ordem. A seção 3 importa os dois CSVs da versão fixada no GitHub.

Os cálculos de taxas usam a razão entre os totais anuais de acidentes e horas de cada vínculo, multiplicada por um milhão. O painel principal usa todos os pares válidos. A alternativa exige 36 meses por CNPJ. A análise descreve os agentes selecionados.


[Abrir no Google Colab](https://colab.research.google.com/drive/1tRymJ3f6O8u_BMlRPVBqqQe6N_jTZFWp)