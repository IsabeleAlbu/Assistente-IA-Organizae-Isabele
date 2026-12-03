```markdown
# Requisitos do assistente

## Problema e público-alvo

O Organizaê foi desenvolvido com a proposta de auxiliar pessoas que enfrentam dificuldades para organizar suas atividades diárias, administrar horários, estabelecer prioridades e cumprir compromissos.

O público-alvo inclui qualquer pessoa que deseja melhorar a organização da sua rotina por meio de um assistente virtual simples,prático e acessível.

## Requisitos funcionais

- **RF01** – Permitir o cadastro de tarefas.
- **RF02** – Permitir adicionar datas, horários e duração estimada às atividades.
- **RF03** – Permitir definir prioridades para as tarefas.
- **RF04** – Permitir editar tarefas cadastradas.
- **RF05** – Permitir excluir tarefas cadastradas, com confirmação antes da exclusão.
- **RF06** – Permitir marcar tarefas como concluídas.
- **RF07** – Exibir tarefas pendentes e concluídas.
- **RF08** – Apresentar um planejamento diário das atividades.
- **RF09** – Permitir interação com o assistente por meio de um chatbot.
- **RF10** – Interpretar mensagens enviadas pelo usuário com informações sobre suas atividades.
- **RF11** – Organizar automaticamente as tarefas em uma programação diária, considerando horários disponíveis, duração e prioridades.
- **RF12** – Permitir ajustar a programação sugerida, incluindo horário, data, duração e prioridade das atividades.
- **RF13** – Permitir que o usuário informe sua disponibilidade diária e seus horários ocupados.
- **RF14** – Permitir alternar entre o modo claro e o modo escuro da interface.

## Regras de organização

- Tarefas com prioridade alta devem receber preferência na programação.
- Conflitos de horário devem ser identificados e apresentados ao usuário.
- Quando não houver horário disponível para uma tarefa, o assistente deverá sugerir uma reorganização ou outra data.
- Alterações feitas pelo usuário devem prevalecer sobre as sugestões automáticas.
- Tarefas sem horário definido poderão ser organizadas em horários disponíveis conforme sua prioridade.

## Requisitos não funcionais

- **RNF01** – Apresentar uma interface simples, intuitiva e agradável.
- **RNF02** – Possuir design responsivo, adaptável a diferentes dispositivos.
- **RNF03** – Armazenar as tarefas de maneira organizada.
- **RNF04** – Apresentar respostas claras e compreensíveis.
- **RNF05** – Utilizar uma identidade visual consistente, com paleta baseada nos conceitos de acolhimento e criatividade.
- **RNF06** – Garantir contraste adequado entre textos e fundos, conforme padrões de acessibilidade.
- **RNF07** – Permitir navegação acessível por teclado e com fácil utilização.
- **RNF08** – Garantir uma boa experiência visual tanto no modo claro quanto no modo escuro.
- **RNF09** – Manter a interface funcional em celulares, tablets e computadores.

## Prioridades — MoSCoW

# Must Have — Deve ter

- Cadastro, edição e exclusão de tarefas.
- Definição de datas, horários, duração e prioridades.
- Cadastro da disponibilidade e dos horários ocupados.
- Marcação de tarefas concluídas.
- Visualização das tarefas pendentes e concluídas.
- Chatbot para receber informações sobre as atividades.
- Alternância entre modo claro e modo escuro.

# Should Have — Deveria ter

- Organização automática da rotina.
- Sugestões de horários conforme as prioridades.
- Ajuste manual da programação sugerida.
- Visualização do planejamento diário.

# Could Have — Poderia ter

- Mensagens motivacionais.
- Indicadores visuais de produtividade.
- Personalização de algumas preferências da interface.

# Won't Have — Não terá nesta versão

- Controle financeiro.
- Integração com aplicativos externos.
- Sincronização com calendários de terceiros.
- Gerenciamento de projetos complexos.

## Escopo: dentro e fora

# Dentro do escopo

- Organização de tarefas pessoais.
- Planejamento da rotina diária.
- Definição de prioridades, horários e duração.
- Cadastro da disponibilidade do usuário.
- Interação com o chatbot.
- Sugestões automáticas de organização.
- Acompanhamento das atividades concluídas e pendentes.
- Interface com modo claro e modo escuro.

# Fora do escopo

- Gerenciamento financeiro.
- Controle de contas e despesas.
- Gestão empresarial ou de equipes.
- Integração com redes sociais.
- Sincronização com aplicativos externos.
- Gerenciamento de projetos complexos.

## Limitações

- O assistente dependerá das informações fornecidas pelo usuário para organizar a rotina.
- As sugestões de horários poderão precisar de ajustes conforme imprevistos e mudanças na disponibilidade do usuário.
- A primeira versão terá funcionalidades limitadas ao planejamento e à organização de atividades pessoais.
- O funcionamento do assistente dependerá das tecnologias e dos recursos implementados durante o desenvolvimento.
- O assistente não poderá detectar automaticamente compromissos externos sem integração com outros sistemas.

## Critérios de sucesso

# O Organizaê será considerado bem-sucedido quando conseguir:

- Permitir o cadastro e o gerenciamento de tarefas em até três etapas principais.
- Organizar corretamente as atividades em uma programação diária.
- Identificar e respeitar as prioridades informadas pelo usuário.
- Detectar conflitos entre horários e informar ao usuário.
- Interpretar mensagens do chatbot e gerar sugestões coerentes de planejamento.
- Permitir que o usuário confirme, edite ou rejeite uma programação sugerida.
- Permitir a alternação entre os modos claro e escuro.
- Apresentar uma interface simples, responsiva e utilizável em dispositivos diferentes.
- Facilitar a visualização e o acompanhamento das atividades pendentes e concluídas.
- Permitir a utilização das principais funcionalidades por meio do teclado.