# Diário de bordo

Este projeto realiza a análise de um arquivo de informação de transportes utilizando o <b>Apache Spark (PySpark)</b> no ambiente <b>Databricks Community Edition</b>.

---

🚀 Tecnologias Utilizadas

- <b>Python 3.5 (com PySpark)</b>
- <b>Apache Spark</b>: Processamento distribuído de dados em larga escala
- <b>Databricks Community Edition</b>: - Plataforma gratuita com notebooks colaborativos
- <b>Unittest</b>: Framework de testes unitários do Python
- <b>DQX</b>: Biblioteca para qualidade de dados

## ⚙️ Instalação e Configuração
### 1. Criar Conta no Databricks Community Edition

- Acesse: [Databricks Community](https://community.cloud.databricks.com/login.html)
- Crie uma conta gratuita

### 2. Importar os Arquivos

- Vá até: `Workspace > [seu usuário] > Create > Folder`
- Crie uma pasta chamada `Assesment`
- Dentro dela, importe os seguintes arquivos:
   - `diario-de-bordo.ipynb`
    - (Opcional) `test_diario_de_bordo.ipynb` – caso deseje rodar os testes unitários

### 3. Criar a Tabela no Databricks

- Abra o notebook `diario-de-bordo`
- Vá em `File > Add Data > Create or Modify Table`
- Importe o arquivo `info_transporte.csv`
- Aguarde o preview da tabela e se houver apenas uma coluna, vá em `Advanced attributes -> Column delimiter -> ;` e clique em `"Create Table"`

---

## Como Executar o Projeto

Abra o notebook diario-de-bordo.ipynb e:

1. Altere o caminho do arquivo, se necessário

    Ex: `workspace.default.info_transportes`

2. Execute todas as células para:
    -    Carregar os dados
    -    Rodar os testes de qualidade da tabela
    -    Criar a tabela `info_corridas_do_dia`
---

## 🧪 Executando os Testes

- Crie um notebook separado com o conteúdo de `test_diario_de_bordo.ipynb`
- Execute o notebook
- Os testes verificarão:
  - Leitura correta da tabela  
  - Schema correto  
  - Mínimo de 10 datas distintas  
  - Ausência de datas futuras  
  - Se existem distâncias negativas  

---
## 🛠️ Justificativas Técnicas

- **Apache Spark com PySpark**: Escolhido pela escalabilidade e eficiência para processar grandes volumes de dados  
- **Databricks Community Edition**: Permite desenvolvimento com Spark gratuitamente, com ambiente interativo e gerenciado  
- **Unittest**: Leve, robusto e integrado ao Python, facilita a validação e reprodutibilidade  
- **DQX**: Biblioteca escolhida por ser nativa do Databricks, garatindo alta qualidade nos dados.
- **Arquitetura Medalhão**: Utilizada para organizar e validar dados em camadas, garantindo integridade e governança (ACID)

---
## 📝 Notas

Durante o desenvolvimento, busquei aplicar:

- Boas práticas de codificação com PySpark  
- Uma estrutura reutilizável e escalável  
- Testes unitários para validar transformações críticas

---

## 🔮 Melhorias Futuras

- Criar um pipeline de monitoramento contínuo com agendamento automático  
- Testar também as funções de transformação e as queries SQL de qualidade  

---

## 🙏 Obrigado!

Este projeto mostrou como o **Databricks Community Edition** pode ser uma excelente porta de entrada para trabalhar com **Spark** de forma prática e gratuita — ideal para quem está aprendendo ou prototipando soluções em larga escala.