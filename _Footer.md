# Documentação do Processo - PAP-Desenvolvimento

## 1. Introdução
Este Wiki serve para documentar todas as etapas, decisões e desafios encontrados durante o desenvolvimento do projeto no âmbito da Prova de Aptidão Profissional (PAP). O objetivo é manter um registo organizado que sirva de base para o relatório final.

## 2. Etapas do Desenvolvimento
Durante esta fase de aprendizagem e estruturação, foram realizadas as seguintes etapas:
- Criação do repositório público `PAP-Desenvolvimento`.
- Configuração do ficheiro `README.md` com a descrição do projeto.
- Criação de branches (ramos) para separar as funcionalidades:
  - `estrutura-base`
  - `autenticacao`
  - `catalogo-objetos`
  - `painel-admin`
  - `sistema-reclamacoes`
- Realização de commits regulares para documentar o progresso.
- Abertura de Pull Requests (PR) para revisão de código antes de juntar à branch principal (`main`).
- Utilização de Issues para registo de bugs e tarefas.
- Criação de Milestones para organizar as fases do projeto.

## 3. Decisões de Arquitetura
- **Estratégia de Branches:** Optou-se por criar uma branch para cada funcionalidade principal. Isto permite que o desenvolvimento seja feito de forma isolada, evitando conflitos no código principal.
- **Organização do Código:** O projeto será dividido em pastas para separar o frontend (HTML/CSS/JS), o backend (PHP) e a base de dados (MySQL).
- **Mensagens de Commit:** Foram adotadas mensagens claras e descritivas (ex: "Criada estrutura inicial da página de login") para facilitar o histórico do projeto.

## 4. Desafios Encontrados
- **Compreender o fluxo do Git:** Inicialmente, houve dificuldade em perceber a diferença entre `git fetch`, `git pull` e `git merge`, mas com a prática tornou-se mais claro.
- **Gestão de Branches:** Manter as branches sincronizadas com a branch `main` exigiu atenção redobrada.
- **Resolução de Conflitos:** Ainda não ocorreram conflitos graves, mas já foi possível perceber a importância de fazer commits pequenos e frequentes para os evitar.

## 5. Conclusão
O GitHub tem-se revelado uma ferramenta indispensável para a organização do projeto. A utilização de branches, issues e milestones permite não só organizar o trabalho, mas também documentar todo o processo de forma clara, o que será extremamente útil para a elaboração do relatório final da PAP.