# fullstack-test

Teste de proficiência técnica KS-Labs

## Objetivo

Desenvolver uma aplicação full stack mínima, contendo autenticação, CRUD de tarefas e pelo menos uma regra de negócio testável.

Demonstrar suas habilidades ao utilizar um framework adonisjs ou nestjs, com alguma biblioteca de frontend vuejs/nuxtjs, integração com serviço Firebase Authentication, e persistência de dados com migrations/seeds, e implementação de lógica de negócio testável.

## Descrição do Projeto

Crie um sistema de gerenciamento de tarefas (To-Do List) com autenticação de usuários, utilizando Firebase para autenticação e um banco de dados relacional de sua escolha para armazenamento.

## Fluxo de autenticação

1. Usuário faz login/registro no Firebase (frontend)
   1. Comunicação deve ser segura
2. Endpoints devem ser protegidos
3. Backend verifica se usuário existe no banco local (por firebase_uid)
4. Se não existe, cria novo registro automaticamente
   1. Requisição prossegue com dados do usuário autenticado

## 6. Regra de Negócio

Implementar **pelo menos uma** das seguintes regras:

**Opção A - Regra de Prioridade:**

* Tarefas de alta prioridade (`high`) só podem ser marcadas como concluídas se NÃO houver tarefas de média prioridade (`medium`) ainda pendentes ao usuário
* Validar tanto no backend (retornar erro 400) quanto no frontend (exibir mensagem)
* **Criar teste automatizado** que valide esta regra

**Opção B - Regra de Limite:**

* Usuário só pode ter no máximo 10 tarefas ativas (não concluídas) simultaneamente
* Ao tentar criar a 11ª tarefa, retornar erro 400 e exibir mensagem
* Permitir criação somente após concluir ou deletar tarefas existentes
* **Criar teste automatizado** que valide esta regra

## 7. Databases a serem usados

1. SQLite (Mais Simples)
2. PostgreSQL/MySQL/MariaDB (Necessita de docker-compose.yml)
3. Usar o Firebase apenas para autenticação; o armazenamento de dados deve ser feito em um banco relacional à escolha.

## Frontend

* Desenvolver interface usando Vue.js ou Next.js (escolha um)
* Utilizar alguma biblioteca de frontend como primevue ou shadcnvue
* Funcionalidades necessárias:
* Tela de login/registro via Firebase
* Dashboard com lista de tarefas
* Formulário para adicionar nova tarefa
* Capacidade de marcar tarefa como concluída
* Botão para deletar tarefa
* Interface responsiva e limpa

## Requisitos

Necessário seguir

**Backend**:

* Evitar vazamento de dados por ataques básicos (ex.: alterar id no caminho da url conseguir acessar tarefa de outros).
* Projeto testável com unico comando `npm run test`
* Boas práticas de desenvolvimento e ambiente limpo

**Frontend:**

* Design responsivo e amigável
* Framework de ui que beneficie a UX
* Interface com feedback visual adequado (loading states, mensagens de erro)

**Testes:**

* Use banco de dados em **memória** ou database **separado** para testes garantindo idempotência ao `npm run test` (executar o teste repetidas vezes sem problemas)
* Seeds de teste devem ser executadas automaticamente antes dos testes

## Diferenciais

* Testes unitários e de integração para garantir database funcionando (Jest, Vitest)
* Tratamento de erros robusto pelo backend e exibição no frontend
* Uso de Git Flow com commits semânticos
* Capacidade de deploy funcional da aplicação
* Validação de dados no frontend e backend
* Dockerfile para executar em produção

## Prazo

* 3 a 5 dias para conclusão e entrega.

## Observações

* Foque em qualidade sobre quantidade de features
* Código limpo e bem organizado é mais importante que funcionalidades extras
* Não precisa ser perfeito, queremos ver sua forma de resolver problemas e onde você foca
* Dúvidas envie por e-mail ou issue e a encorajamos durante o desenvolvimento

Boa sorte! Estamos ansiosos para ver sua solução! 🚀
