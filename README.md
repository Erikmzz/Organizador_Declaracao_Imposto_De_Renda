
# SAFE MONEY

Uma ferramenta desenvolvida em Excel para facilitar a organização de informações financeiras e reunir dados importantes para auxiliar na preparação da declaração de Imposto de Renda.

O **SAFE MONEY** foi desenvolvido com o objetivo de centralizar informações pessoais, dados bancários e registros de rendimentos em um único lugar, tornando o preenchimento e a consulta dessas informações mais simples e organizados.

## 💡 Organização das informações

A ferramenta está dividida em três áreas principais, cada uma destinada a um conjunto específico de informações.

### 👤 Dados do titular

Nesta seção, o usuário pode cadastrar suas informações pessoais, incluindo:

- Nome e CPF;
- Data de nascimento;
- Título de eleitor;
- Informações de endereço;
- CEP;
- Telefone e celular;
- E-mail;
- Informações complementares relacionadas à declaração.

Também existem campos de seleção para indicar situações específicas, como alterações em relação à declaração anterior, existência de dependente cônjuge e residência no exterior.

Essas informações ficam centralizadas para facilitar a consulta e o preenchimento dos dados necessários.

### 🏦 Informes de rendimentos bancários

Nesta área, é possível registrar os bancos utilizados e organizar os respectivos informes de rendimentos.

Para cada instituição, a ferramenta permite informar:

- Instituição bancária;
- Valor atual;
- Nome do arquivo PDF correspondente ao informe de rendimentos.

Os dados são organizados em três espaços disponíveis para cadastro de instituições financeiras.

Uma das melhorias implementadas foi permitir que o usuário selecione a opção **"Sem Banco"**, indicando que não possui uma instituição adicional para cadastrar.

Quando essa opção é selecionada, o valor correspondente àquela instituição deixa de ser considerado no cálculo do montante total.

Dessa maneira, a ferramenta não obriga o preenchimento de três instituições bancárias, tornando o cadastro mais flexível e adequado à realidade de cada usuário.

### 📄 Notas bancárias ou extratos

Nesta seção, o usuário pode registrar outras fontes de rendimentos e seus respectivos valores.

Os registros permitem informar:

- Data;
- Origem do rendimento;
- Valor recebido.

Para facilitar o preenchimento e manter a padronização das informações, foi implementada uma lista de seleção para identificar a origem dos rendimentos, contemplando opções como:

- Holerite;
- CNPJ;
- Freelance.

Essa organização permite reunir diferentes fontes de entrada financeira em um único ambiente.

## ⚙️ Recursos utilizados no Excel

O projeto utiliza diferentes funcionalidades do Excel para proporcionar uma experiência mais organizada e prática.

Entre os principais recursos estão:

- **Validação de dados:** utilização de listas de seleção para padronizar informações e facilitar o preenchimento.
- **Fórmulas condicionais:** aplicação de condições para identificar quando uma instituição bancária não deve ser considerada nos cálculos.
- **SOMAR:** utilização da função de soma para consolidar os valores dos informes bancários.
- **Organização por abas:** separação das informações pessoais, bancárias e financeiras para facilitar a navegação.
- **Tabelas auxiliares:** utilização de uma base de instituições financeiras para alimentar as opções de seleção.

## ✨ Melhorias implementadas

Além da estrutura proposta no desafio original da DIO, foi adicionada uma funcionalidade para tornar o cadastro de instituições bancárias mais flexível.

Na versão original, a ferramenta considerava obrigatoriamente o preenchimento de três instituições bancárias.

Nesta versão, foi adicionada a possibilidade de selecionar **"Sem Banco"** nos dois últimos campos de seleção.

Com essa alteração:

- O usuário não precisa cadastrar três instituições financeiras.
- É possível utilizar apenas a quantidade de bancos que realmente possui.
- Os campos não utilizados podem ser identificados pela opção "Sem Banco".
- O cálculo do montante total desconsidera automaticamente os valores associados aos campos identificados como "Sem Banco".

Essa melhoria torna a ferramenta mais adaptável às diferentes situações dos usuários, sem comprometer a organização dos dados ou o cálculo dos valores.

## 🎯 Objetivo do projeto

O SAFE MONEY busca demonstrar a aplicação prática de recursos do Excel na construção de uma ferramenta funcional, organizada e de fácil utilização.

O desenvolvimento permitiu trabalhar com validação de dados, fórmulas condicionais, organização de informações, listas de seleção e automatização de cálculos, além de implementar melhorias para tornar a experiência do usuário mais intuitiva.

---

**SAFE MONEY** — organização e praticidade para reunir suas informações financeiras em um só lugar.
