🏥 Projeto Integrador — Histórias de Usuário (Clínica Médica)
📘 Descrição da Atividade
Esta atividade tem como objetivo escrever as histórias de usuários referentes ao sistema de Clínica Médica , com base no capítulo 17 do livro “Java Web – Desenvolvimento de Aplicações” , disponível na plataforma Minha Biblioteca .
O desenvolvimento não será web , mas sim uma aplicação Java Swing , utilizando o livro como guia conceitual e de requisitos .

🧭 Objetivo
Crie cartões de histórias de usuário que descrevam, de forma clara e objetiva, funcionalidades do sistema sob a perspectiva do usuário final , seguindo o formato Ágil:

Como [persona], quero [intenção], para que [benefício].

Essas histórias ajudaram na compreensão e organização das funcionalidades que serão rompidas posteriormente na aplicação Java Swing.

📚 referência obrigatória
Para entender o contexto do sistema e suas funcionalidades, acesse o capítulo 17 do livro:

📖 Java Web – Desenvolvimento de Aplicações (Capítulo 17)

⚠️ Importante: o link só funciona se você já estiver logado na plataforma “Minha Biblioteca” antes de clicar.

🧩 Estrutura do Cartão de História do Usuário
Cada cartão deve conter os seguintes elementos:

✅ Exemplo
História de Usuário:

Como administrador do sistema,
quero cadastrar, editar, desativar e visualizar médicos/colaboradores, vinculando-os às suas respectivas especialidades,
para que eu possa manter um controle atualizado da equipe médica e garantir que apenas profissionais habilitados tenham disponibilidade para agendamento de consultas.

🎯 Critérios de Aceitação (recomendado incluir)
O administrador deve poder criar novos médicos/colaboradores informando dados pessoais, CRM (ou registro equivalente) e especialidade.
O sistema deve permitir editar informações de médicos/colaboradores.
Deve ser possível desativar um médico/colaborador sem excluí-lo do histórico.
O administrador deve poder visualizar uma lista com filtros por nome, especialidade e status (ativo/inativo).
O sistema deve impedir cadastro duplicado de CRM.
Toda deve alterar os dados do registrador, hora e usuário responsável.
🧠 Dicas para Escrever Boas Histórias de Usuário
Foco no usuário final: descreva o que ele precisa e por quê.
Evite linguagem técnica: escreva como se fosse uma demanda real do cliente.
Clareza e valor: cada história deve entregar valor ao usuário.
Granularidade: cada história deve representar uma funcionalidade pequena e testável .
Critérios de acessibilidade: ajudam a validar quando a história está concluída com sucesso.
🧑‍💻 Desenvolvimento em Grupo
Esta atividade faz parte do Projeto Integrador e deverá ser realizada em grupo .
Siga o fluxo de versionamento abaixo:

O professor criará o repositório principal no GitHub.
Cada grupo deve criar uma filial nova com o nome do grupo.
Exemplo: grupo01, grupoClinica, etc.
Dentro da filial do grupo, cada integrante deve criar sua própria filial para registrar suas histórias.
Exemplo: everton-historia1, joao-historia2, etc.
Cada membro fará seu próprio commit e push .
As histórias podem ser colocadas em um arquivo de texto ( historias.txt) ou em um arquivo markdown ( historias.md).
🛠️Estrutura sugerida do arquivo ( historias.md)
# Histórias de Usuário — Sistema de Clínica Médica

## História 1 — Gerenciamento de Médicos
Como administrador do sistema,
quero cadastrar, editar, desativar e visualizar médicos/colaboradores,
para que eu possa manter um controle atualizado da equipe médica e garantir que apenas profissionais habilitados estejam disponíveis para agendamento de consultas.

**Critérios de Aceitação:**
- [ ] Cadastro com nome, CRM e especialidade.
- [ ] Edição de dados.
- [ ] Inativação sem exclusão.
- [ ] Filtro por nome, especialidade e status.
- [ ] Bloqueio de CRM duplicado.

---

## História 2 — Agendamento de Consultas
Como recepcionista da clínica,
quero agendar consultas entre pacientes e médicos disponíveis,
para que o atendimento ocorra de forma organizada e sem conflitos de horários.

**Critérios de Aceitação:**
- [ ] Exibir apenas médicos ativos e horários livres.
- [ ] Validar conflito de agenda.
- [ ] Enviar confirmação de agendamento.
- [ ] Permitir reagendamento e cancelamento controlado.