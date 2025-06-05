# Declaração do Problema
Grande parte das empresas de pequeno e médio porte enfrentam dores quando se trata da capacitação de seus colaboradores. Em uma jornada onde os recursos financeiros são minuciosamente contados a falta de métodos de treinamento acessíveis e de qualidade fortalecem as barreiras e dificuldades para o desenvolvimento profissional na empresa. Nesse contexto, tarefas simples se tornam demoradas, trabalhos precisam ser refeitos e a produtividade individual e, consequentemente, coletiva tendem a diminuir ou estagnar.

# Declaração da Solução
Estruturamos um site de cursos online, onde os usuários podem se cadastrar, fazer login e selecionar os treinamentos disponíveis conforme suas necessidades. O modelo de ensino segue uma abordagem flexível, permitindo acesso individual ou por meio de planos empresariais, nos quais gestores podem inscrever suas equipes e acompanhar o progresso dos colaboradores. Também entendemos que parte de nosso público alvo pode ser leigo à novas tecnologias profissionalizantes, dessa forma criamos a interface pensando na intuitividade e praticidade que proporcionarão uma boa comunicação com nossos usuários.

###  Requisitos Funcionais: 
1. Sistema de cadastro individual e empresarial.
2. Enviar mensagens de conteúdos e promoções para o email dos usuários cadastrados.
3. O plano empresarial deve ter uma área de controle de usuários para um usuário gerente.
4. Registro de progresso por usuário.
5. Gerar relatórios de desempenhos individuais e coletivos (para planos empresarial).

### Requisitos Não Funcionais:
1. Interface acessível e amigável.
2. Plataforma responsiva deve adequar a dispositivos desktop e móveis.
3. Todos os usuários devem possuir contas criptografadas.
4. Ser modular para futuras modificações, manutenções e expansões.
5. Deve manter estabilidade online ao menos 95% do tempo.
6. Não ultrapassar 5 segundos de carregamento entre as páginas.
7. Segurança contra ataques comuns.

# Diagrama de Caso de Uso
![Diagrama de Caso de uso](https://github.com/user-attachments/assets/ece957c9-41e6-456a-a04a-253c0732effb)

### Atores
* Alunos possui ligação direta em todas as etapas do diagrama de caso de uso. Ex: Realizar inscrição -> Assistir as aulas -> Receber o(s) certificado(s).
* Professores agem diretamente na produção do conteúdo didático e correção das avalições.
* Instituição conclui a validação dos documento e finaliza a matrícula do aluno; gera o certificado para entregar ao aluno após a conclusão.

# Diagrama de Atividade (Processo de inscrição)
![Fazer Inscrição](https://github.com/user-attachments/assets/61344fd1-6822-417e-b873-db7035a38bda)  
Optamos por iniciar o processo de inscrição pela ator Instituição por criar um cenário em que ela se empenhe em se promover, a fim de alcançar de forma orgânica alunos que estão a procura de qualificação. Seguindo esse contexto, o Aluno recebe as ofertas imperdíveis, escolhe o curso e entrega sua inscrição, com seus dados e curso da escolha. A instituição recebe os dados, faz a validação deles e, caso sejam inválidos, será retornada uma mensagem de cunho 'Indeferido' para o aluno, até que o aluno entregue dados válidos, do contrário, finaliza a matrícula do aluno.


# Diagrama de Atividade (Processo de Aulas)
![Realizar Aulas](https://github.com/user-attachments/assets/16b3688e-0a84-4e1f-a9eb-bbc967f38c00)
O professor produz o material didático