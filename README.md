# Teste de QA - Caderno de Testes para Login, Cadastro e CRUD de Contatos

## Objetivo:
Você deverá criar um **caderno de testes** completo para um sistema que envolva as seguintes funcionalidades:
1. **Login e Cadastro** de usuários com **Email** e **Senha**.
2. **CRUD de Contatos**, com os campos:
   - **Name**
   - **Birthdate**
   - **Email**
   - **Phone**
   - **Street Address**
   - **City, State/Province, Postal Code**
   - **Country**

O seu caderno de testes deve cobrir todos os aspectos dessas funcionalidades, como **validação de dados** e **tratamento de erros**. O foco é garantir que o sistema funcione corretamente em todas as operações e que as entradas sejam validadas de forma adequada.

---

## Direcionamento para a Montagem do Caderno de Testes:

### **1. Introdução:**
Descreva brevemente o que será testado no sistema, incluindo as funcionalidades de **login e cadastro** de usuários, além do **CRUD de contatos**. O caderno de testes deverá validar o correto funcionamento de todas as operações (login, cadastro, criação, leitura, atualização e exclusão de contatos).


## **Critérios de Avaliação do Caderno de Testes:**

1. **Cobertura:** O caderno de testes deve cobrir todas as funcionalidades (login, cadastro, CRUD de contatos) e cenários de erro relevantes.
2. **Clareza e Organização:** Cada caso de teste deve ser bem descrito, com passos claros e objetivos.
3. **Detalhamento:** Os testes devem cobrir tanto **cenários positivos** quanto **cenários negativos** (validação de dados, erros de login, etc.).
4. **Testes de Segurança:** O candidato deve demonstrar preocupação com **segurança** e **vulnerabilidades** (SQL Injection, XSS).
5. **Pensamento Crítico:** O candidato deve pensar em **cenários não óbvios**, como **performance**, **carga** e **responsividade**.

---

## **Formato do Caderno:**
O caderno de testes deve conter no mínimo os seguintes campos:

1. **Objetivo:** Descrição clara do que será testado (por exemplo, "Verificar se o login funciona corretamente com credenciais válidas").
2. **Passos:** Passos detalhados para reproduzir o teste (exemplo: "
   1. Acesse a página de login
   2. Insira um e-mail válido
   3. Insira uma senha válida
   4. Clique no botão 'Entrar'
   ").
4. **Resultado Esperado:** O comportamento correto ou esperado do sistema ao realizar os passos (exemplo: "O sistema deve redirecionar para a página inicial e exibir uma mensagem de boas-vindas").
5. **Resultado Obtido:** Em branco
6. **Gravidade:** Em Branco

---

## **Critérios de Aceitação:**
- Todos os testes de CRUD e validação de dados devem ser mapeadors e documentados adequadamente.
- O sistema deve tratar corretamente os erros de entrada, como e-mails inválidos, campos obrigatórios não preenchidos e dados inconsistentes.
- O sistema deve exibir mensagens claras de erro e garantir que os dados sejam manipulados corretamente.

---

## **Entrega**
- A entrega deverá ser enviada por e-mail, em formato de arquivo **.xlsx** ou **.docx**, como o candidato preferir.
- O caderno de testes deve ser bem organizado, fácil de entender e cobrir todos os cenários relevantes.
- O candidato deve fornecer detalhes suficientes para cada teste, com foco na clareza e documentação dos campos mapeados.
