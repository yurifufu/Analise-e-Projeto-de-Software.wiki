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

O diagrama de casos de uso tem como objetivo representar, de forma clara e resumida, as principais funcionalidades oferecidas pela plataforma Auctus, bem como os atores que interagem com o sistema. Nesse diagrama, são identificados três atores principais: o aluno, o professor e a instituição. O aluno é o usuário central da plataforma, tendo acesso às três funcionalidades essenciais: fazer inscrição, realizar aulas e gerar certificado (após concluir com êxito o curso). O professor, por sua vez, participa do processo de realização de aulas, sendo responsável por ministrar o conteúdo e corrigir as avaliações dos alunos. Já a instituição tem um papel administrativo e validatório: ela participa da etapa de fazer inscrição, ao verificar os dados e confirmar a matrícula, e também atua na emissão dos certificados, assegurando sua autenticidade e entrega ao aluno. Cada caso de uso está representado por elipses e mostra claramente as responsabilidades atribuídas a cada ator externo ao sistema. Este diagrama é fundamental para entender o escopo funcional da plataforma, servindo como base para a modelagem dos fluxos internos mais detalhados.

# Diagrama de Atividade (Processo de inscrição)
![Fazer Inscrição](https://github.com/user-attachments/assets/61344fd1-6822-417e-b873-db7035a38bda) 
 
O diagrama de atividade referente ao processo de fazer inscrição apresenta todas as etapas envolvidas na matrícula de um aluno em um curso da plataforma Auctus. O fluxo se inicia com a instituição, responsável por gerar ofertas de cursos, adotando uma postura ativa na divulgação, com o objetivo de alcançar, de forma orgânica, alunos que buscam qualificação. Essas ofertas são recebidas pelo aluno, que navega pelas opções, escolhe o curso de seu interesse e realiza a inscrição, enviando seus dados pessoais e informações do curso escolhido. A instituição então recebe a inscrição e valida os dados fornecidos. Caso estejam inválidos, uma mensagem de indeferimento é enviada ao aluno, solicitando o reenvio das informações corrigidas, reiniciando o ciclo de validação. Se os dados forem validados com sucesso, a matrícula do aluno é oficialmente efetivada, encerrando o processo.

# Diagrama de Atividade (Processo de Aulas)
![Realizar Aulas](https://github.com/user-attachments/assets/16b3688e-0a84-4e1f-a9eb-bbc967f38c00)

O diagrama de atividade voltado para o processo de realização de aulas ilustra detalhadamente todas as interações entre os três principais envolvidos: o aluno, o professor e a instituição. O processo começa com o professor, responsável por dar aula e elaborar a prova que será aplicada ao final da unidade. O aluno, por sua vez, inicia sua jornada ao assistir à aula, podendo também desenvolver uma documentação ou resumo sobre o conteúdo estudado. Após assistir todas as aulas previstas, o aluno finaliza a unidade e então é liberado para realizar a prova. Essa avaliação é posteriormente corrigida pelo professor, que define se o aluno foi aprovado ou reprovado com base no desempenho. Caso o aluno seja reprovado, o ciclo retorna para a etapa de realizar prova, podendo haver uma nova tentativa. Se for aprovado, o professor envia os resultados para a instituição, que então gera o certificado de conclusão do curso. Este certificado é posteriormente entregue ao aluno, encerrando o fluxo. O diagrama deixa claro os pontos de decisão (representados por losangos), os fluxos de trabalho entre os atores e o encadeamento das atividades até a conclusão. Essa representação reforça a lógica pedagógica da plataforma, onde há um compromisso com o acompanhamento do progresso do aluno e a certificação baseada em mérito.

# Diagrama de Classe
<img width="1830" height="1218" alt="Auctus" src="https://github.com/user-attachments/assets/0e333289-0b02-45c6-9bfb-6d5155cbe46e" />

Foi criada uma classe Abstrata genérica chamada ‘Pessoa’ que armazena os atributos em comum dos usuários da Plataforma Auctus e possui associação com a classe 'Acessibilidade'. Suas classes filhas são: 

* Pessoa Física: os usuários que podem acessar a plataforma utilizando o CPF como ID;
* Pessoa Jurídica: os usuários que podem acessar a plataforma utilizando o CNPJ como ID.
-----------------------------------------------------------------------
As classes que herdam de Pessoa Física:
* Aluno: possui os atributos progresso, cursos e certificados. Podem realizar operações de inscrição de curso, baixar certificado e visualizar o progresso pessoal;
* Professor: contém uma biografia e lista de cursos ministrados. Pode criar novos cursos.
-----------------------------------------------------------------------
As classes que herdam de Pessoa Jurídica:
* Instituição: representa a entidade que oferece os cursos. Mantém listas de usuários e cursos disponíveis. Registra usuários e recebe pagamentos.
* Corporação: composta por Gerentes, lista de colaboradores (alunos) e seus pagamentos. A classe Corporação realiza o Pagamento e possui a classe Gerente como subclasse.
------------------------------------------------------------------------ 
* Gerente: responsável por acompanhar o progresso de colaboradores, gerar relatórios e gerenciar a participação de alunos.
* Pagamento: representa a transação entre corporação e instituição, com código, valor, data e status. Pode ser confirmado.
* Curso: contém título, datas, descrição e participantes (lista de Aluno). Emite certificados para os alunos ao final.
* Certificado: contém dados como código, dataEmissao, curso relacionado e aluno. Validável via método próprio.
* Acessibilidade: módulo auxiliar que permite ativar recursos como Libras, texto ampliado e alto contraste, vinculado a Pessoa.


