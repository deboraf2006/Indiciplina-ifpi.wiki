# 1.Escopo do projeto
**Delimitar as caracteristicas do projeto.Descrever do que se trata . Deixando claro o contexto abordado.**

O projeto visa uma atualização do suap, com o desenvolvimento de um sistema automatizado para registro das infrações com
descrição, tipo e evidências. Garantindo a comunicação e transparencia entre professores , equipe escolar, diretoria e responsáveis. Com foco na necessidade de garantia e agilização da notificação aos pais e responsáveis do aluno sobre a sua suposta infração e punição; ou em casos mais graves a convocação dos responsáveis (caso o aluno tenha -18) ate a escola para ouvidoria das partes envolvidas e da equipe pedagógica.
 O sistema deverá permitir notificações imediatas ,com confirmação de leitura e melhorias em todo o processo que diz respeito ao registro de infrações. Respeitando os diferentes perfis de acesso.
# 2. Problema
--> Problemas com  quantidade de infrações registradas em relação ao aluno no sistema. É preciso automatizar.

--> Demora, burocrácia, falta de confirmação e comunicação nos processos de aviso .

--> Ausência de uma garantia de que os responsáveis estão cientes das reuniões, infrações cometidas pelo aluno , e das possiveis penalidades aplicadas a ele.

## 2.1 Instrução do problema
|     |     |
|---|---|
|**O problema é**|Ocorre excesso de registros de infrações, além da falta de garantia de que os responsáveis sejam devidamente avisados quando há um registro contra o aluno. Também há demora no processo de notificação das partes responsáveis, o que pode atrasar a resolução das ocorrências.|
|**Quem afeta** | Coordenação, equipe escolar ,professores.|
|**O impacto do problema é** |Atraso para resolver as ocorrências, falta de informações dos responsáveis em relação aos alunos e falhas na comunicação. Isso pode gerar confusão, desentendimentos e dificultar a tomada de decisões.|
|**Uma solução seria** |Automatizar o controle da quantidade de infrações registradas no cadastro do aluno(a), enviando mensagens automáticas aos responsáveis sobre a infração cometida pelo aluno, bem como realizar a convocação dos pais para comparecer à escola caso o discente seja menor de idade.|

## 2.2  Problemas a serem resolvidos.
Implementação de aviso automático conforme a quantidade de advertências.

Implementação de um sistema automatizado garantindo que o  aviso chegue ate os responsáveis, com direito de confirmação de leitura,
sem demora e burocracia.


# 3. Descrição da parte interessada e do Usuário.
## 3.1 Resumo das partes interessadas
|       |       |      |
|---|---|---|
|**Nome**|**Descrição**|**Função**|
|**Equipe de desenvolvimento**| Alunos do Módulo II de Análise e desenvolvimento de sistemas| Modelar e estruturar o sistema para seu desenvolvimento .
|**Supervisor**|Professor da disciplina de Análise e projeto de sistemas.| Orientar a equipe desenvolvedora.
|**Servidor(Equipe escolar)**|Representa todos os funcionários da instituição como: Professores, coordenador, equipe pedagógica e direção).| Registra infrações, analisa ocorrências, aplica penalidades, acompanha processos disciplinares e visualiza o histórico de infrações.
|**Usuário(Responsável/Aluno)**|Representa o responsável legal e o aluno vinculado.| Visualizar notificações de infração tomando ciência, confirma leitura da notificação e acompanha o histórico de ocorrências.|

## 3.2 Resumo dos servidores e usuários 
|     |     |
|---|---|
|**SERVIDORES**|**DESCRIÇÃO**|
|**Professor**| Registra as advertencias em poucos cliques, que será enviada  aos demais servidores e responsáveis para dar andamento ao processo.|
|**Coordenador do curso**| Avalia infração registrada e encaminhada a equipe pedagógica.|
|**Equipe pedagógica**| Recebe ocorrência da infração , tomando conhecimento do caso e acompanha processo disciplinar.|
|**Diretora geral**| Recebe ocorrência e aplica a devida punição (Pode aplicar qualquer tipo de punição).|
|     |      |
|---|---|---|
|**USUÁRIOS**|**DESCRIÇÃO**|
|**Aluno**|Tem conhecimento das infrações registradas no seu cadastro, e pode a marcar como lida.|
|**Responsável**|Toma ciência das infrações registradas contra o discente, e marca notificação como lida.|

# 4. Visão geral do produto.
## 4.1 Perspectiva do produto.
O sistema será uma **ferramenta digital de apoio à gestão disciplinar
intuitiva, de fácil utilização e com gerenciamento ágil, permitindo que os registros e acompanhamentos ocorram de forma rápida e organizada**.
Estará disponível para Usuários (alunos, responsáveis) e Servidores (professores, coordenadores, Direção Geral e equipe pedagógica), com acesso controlado às informações conforme o perfil de cada usuário que tentar acessar o sistema. Com a finalidade de aproximar os responsáveis da escola, possibilitando que acompanhem, em tempo real, notificações e ocorrências relacionadas ao discente, promovendo maior transparência e participação familiar.
O sistema tambem visa otimizar o trabalho dos professores, facilitando e padronizando o registro de infrações.

## 4.2 Resumo dos recursos.
|    |     |
|---|---|
|**Benefícios para os usuários**|**Recursos de suporte**|
| Redução da burocracia      | Registro de infrações em poucos cliques |
| Comunicação mais rápida    | Notificação instantânea |
| Acompanhamento em tempo real | Confirmação de leitura |
| Maior segurança            | Controle de acesso por perfis |
| Facilidade de uso          | Interface simples e intuitiva |
# 5. Recursos do produto.--> FUNCIONALIDADES.
|       |        |
|---|---|
|**Requisitos**| **Descrição**|
|**Registro de infrações:**|Padronizada, conectando o registro da infração direto aos dados do aluno(turma ,professor, motivo, data). O sistema deve permitir que o registro seja fácil e rápido.|
|**Notificar infração:**|Notificação instantanea para os responsáveis e equipe escolar ,assim que a advertência é registrada;|Convocação automática dos responsáveis em casos críticos: excesso de advertências ou punições mais graves.|
|**Confirmação de leitura**|O sistema deve permitir que o responsável confirme o recebimento da notificação.|
|**Visualização de Histórico**|O sistema deve permitir a consulta do histórico de infrações do aluno.|

# 6.Casos de uso 
## 6.1 Diagrama de Casos de Uso

<img width="703" height="556" alt="Diagrama de Casos de uso 2 drawio" src="https://github.com/user-attachments/assets/4969e59d-c40b-4f1d-a3b9-d42edebc041c" />

## 6.2 Fluxo de Casos de Uso
Ator Servidor representa: Professor, Coordenador de Curso, Equipe Pedagógica, Diretoria.

Ator Usuário representa: Aluno e Responsável.
Casos de Uso: Registrar infração, Validar infração, acompanhar andamento do processo, visualizar processos ativos, aplicar penalidade, visualizar histórico de infrações.

## 6.3 Descrição do fluxo
O professor registra a infração no sistema.
Essa ocorrência é encaminhada ao coordenador do curso em que o discente está matriculado, que faz a validação.

Após a validação, o aluno e o responsável são notificados, juntamente com a equipe escolar.

A equipe pedagógica toma conhecimento da ocorrência e acompanha o andamento dos processos ativos.

Em seguida, a ocorrência é encaminhada à Direção, que define a medida disciplinar a ser aplicada. Para isso, considera a gravidade da infração, o histórico do discente e possíveis reincidências.

Após a definição e aplicação da penalidade, o responsável é notificado novamente informando a medida adotada. Dependendo da gravidade da infração e da situação do aluno, o responsável poderá ser convocado para comparecer à escola.


# 7. Restrições 
## 7.1 Restrições do design
--> Design limpo, intuitivo, claro nas informações.

--> A interface deve ser responsiva, permitindo o acesso em dispositivos moveis (Notebooks e Celulares)

## 7.2 Restrições de segurança
--> Deve ser acessado por login e senha, com diferentes tipos de permissão para diferentes tipos de visão (Professores e etc) .

--> Notificação de alerta assim que um dispositivo acessar o sistema , notificando o tipo de dispositivo e o registro das atividades feitas por ele.

## 7.3 Restrições de metodologia(Processos e ferramentas).
A metologia deve seguir restrições: controle de acesso baseado em perfis de usuário, padronização dos processos, garantia de segurança da informação, rastreabilidade das ações realizadas no sistema e conformidade com o regulamento institucional.Além disso, o projeto consiste em uma atualização da plataforma SUAP, desenvolvida em Python com o framework Django, devendo portanto respeitar a arquitetura já existente, seus padrões de desenvolvimento, estrutura de banco de dados e diretrizes tecnológicas previamente estabelecidas pela instituição.

## 8. Fluxo do processo
O processo inicia quando o professor registra uma ocorrência no sistema, preenchendo as informações necessárias como aluno, turma, data, motivo e descrição da infração.

Após o registro, a ocorrência é encaminhada automaticamente ao coordenador do curso ao qual o discente está vinculado. O coordenador realiza a validação da infração, analisando as informações registradas.

Uma vez validada, o sistema envia notificação ao aluno e ao responsável, informando que uma infração foi registrada. Ao mesmo tempo, a equipe escolar também é notificada para acompanhamento.

A equipe pedagógica toma ciência da ocorrência e passa a acompanhar o andamento do processo disciplinar, especialmente nos casos que exigem maior atenção.

Em seguida, a ocorrência é encaminhada à Direção de Ensino, que analisa o caso considerando:

A gravidade da infração

O histórico disciplinar do aluno

A existência de reincidências

Com base nesses critérios, a Direção define e aplica a medida disciplinar adequada, registrando oficialmente a penalidade no sistema.

Após a aplicação da penalidade, o responsável é notificado novamente, sendo informado sobre a medida adotada.

Dependendo da gravidade da situação, o responsável poderá ser convocado para comparecer à escola para reunião ou esclarecimentos.

O sistema mantém o registro completo das infrações e penalidades aplicadas, permitindo o acompanhamento contínuo dos processos ativos e do histórico disciplinar do discente.

