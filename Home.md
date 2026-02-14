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
## 3.1 Partes interessadas
|       |       |      |
|---|---|---|
|**Nome**|**Descrição**|**Função**|
|**Equipe de desenvolvimento**| Alunos do Módulo II de Análise e desenvolvimento de sistemas| Modelar o sistema para seu desenvolvimento .
|**Supervisor**|Professor da disciplina de Análise e projeto de sistemas.|Orientar a equipe desenvolvedora.
|**Equipe pedagógica**|Equipe responsável por realiza o acompanhamento e encaminhamento das ocorrências, e pela informação das medidas disciplinares| Fornece informações e acompanha processos disciplinares.
|**Direção geral**|Diretora geral do campus(Samara)|Responsável pela aplicação das medidas disciplinares|
|**Responsáveis**|Teriam acesso direto as infrações cometidas pelo discente.| Visualizariam as notificações de infração enviadas e marcariam como lidas.
|**Resumindo usuarios**|Professores, equipe pedagógica, direção geral, responsáveis pelo discencente e aluno.|Utilização do sistema para agilizar os processos de disciplina, aplicação de punições ,melhor  comunicação com os responsáveis, conhecimento de todos os processos ativos.
## 3.2 Resumo dos usuários
|     |     |
|---|---|
|**Usuário**|**Descrição**|
|**Professor**| Registra as ocorrências em poucos cliques, que será enviada  aos demais servidores e responsáveis para dar andamento ao processo.|
|**Coordenador do curso**| Avalia infração. Que é encaminhada a equipe pedagógica.|
|**Equipe pedagógica**| Recebe ocorrência da infração , tomando conhecimento.|
|**Diretora geral**| Recebe ocorrência e aplica a devida punição (Pode aplicar qualquer tipo de punição).|
|**Aluno**|Tem conhecimento das infrações registradas no seu cadastro, e pode a marcar como lida.|
|**Responsável**|Toma ciência das infrações registradas contra o discente, e marca notificação como lida.|

# 4. Visão geral do produto.
## 4.1 Perspectiva do produto.
O sistema será uma **ferramenta digital de apoio à gestão disciplinar
intuitiva, de fácil utilização e com gerenciamento ágil, permitindo que os registros e acompanhamentos ocorram de forma rápida e organizada**.
Estará disponível para alunos, responsáveis, professores, Direção Geral e equipe pedagógica, com acesso controlado às informações conforme o perfil de cada usuário.Com a finalidade de aproximar os responsáveis da escola, possibilitando que acompanhem, em tempo real, notificações e ocorrências relacionadas ao discente, promovendo maior transparência e participação familiar.
O sistema tambem visa otimizar o trabalho dos professores, facilitando e padronizando o registro de ocorrências

## 4.2 Resumo dos recursos.
|    |     |
|---|---|
|**Benefícios para os usuários**|**Recuros de suporte**|
 Redução do tempo e da burocracia nos procedimentos disciplinares.
Maior transparência na comunicação entre escola e responsáveis.
Acompanhamento em tempo real das ocorrências.
Maior organização e controle das informações.Registro de advertências em poucos cliques.
|Notificação instantânea aos responsáveis e equipe escolar.
Confirmação de leitura das notificações.
Controle de acesso por perfis de usuário.
Interface simples e intuitiva.|

# 5. Recursos do produto.--> FUNCIONALIDADES.
|       |        |
|---|---|
|**Requisitos**| **Descrição**|
|**Registro de ocorrencias:**|Padronizada, conectando a ocorrencia direto aos dados do aluno(turma,professor,motivo,data). O sistema deve permitir que o registro seja fácil e rápido.|
|**Notificar ocorrencia:**|Notificação instantanea para os responsáveis e equipe escolar ,assim que a advertência é registrada;|Convocação automática dos responsáveis em casos críticos: excesso de advertências ou punições mais graves.



|     |      |
|---|---|
|**Parte interessada**|**Descrição**|
|**Professores:**| Teriam ajuda no gerenciamento das ocorrencias e garantia de que os responsáveis e toda a equipe escolar estão cientes das advertencias.
|**Coordenador**| Arbitrio, autonomia total e conhecimento  dos processos registrados. Gerencia do histórico do aluno em relação as advertencias ->(Funcionalidade restrita).
|**Responsáveis:**|Conhecimento e proximidade ao comportamento do aluno .Confirmação de leitura da notificação (responsável precisa confirmar recebimento).







# 6.Casos de uso 
## 6.1 Diagrama de Casos de Uso
<img width="656" height="691" alt="Diagrama de Casos de uso 1 drawio" src="https://github.com/user-attachments/assets/b1154112-c963-415f-b719-6cb4a8f964b4" />




## 6.2 Fluxo de Casos de Uso
Atores: Professor, Coordenador de Curso, Equipe Pedagógica, Diretora de ensino, Aluno e Responsável.
Casos de Uso: Registrar ocorrência de indisciplina, Validar ocorrencia , acompanhar andamento do processo, visualizar processos ativos, aplicar penalidade, manter advertências, visualizar histórico e visualizar processos nos quais um discente está envolvido.

## 6.3 Descrição do fluxo
O professor registra a ocorrência e esta é encaminhada ao coordenador do curso no qual o discente está matriculado, ao responsável ao discente e a equipe escolar.
O coordenador do curso valida a ocorrência que chega a equipe pedagógica. O coordenador acompanha o andamento do processo.
O sistema informa o discente e uma mensagem automática é disparada pelo sistema por meio do WhatsApp para o responsável do discente, caso seja menor de idade.
A equipe pedagógica então acompanha os processos ativos.
A ocorrência chega a diretoria de ensino, que faz a inferência da medida a ser aplicada usando como critério a gravidade da infração e o histórico de infrações do discente, o que inclui o controle de reincidências.
A direção de ensino mantém as advertências.
O discente ou seus responsáveis podem visualizar o histórico de infrações e visualizar processos nos quais o discente está envolvido.
# 7. Restrições 
## 7.1 Restrições do design
--> Design limpo, intuitivo, claro nas informações.
--> Deve ser acessível em dispositivos moveis (Notebooks e Celulares)

## 7.2 Restrições de segurança
--> Deve ser acessado por login e senha, com diferentes tipos de permissão (Para diferentes tipos de visão) para professores , equipe escolar e responsáveis).
--> Notificação de alerta assim que um dispositivo acessar o sistema , notificando o tipo de dispositivo e o registro das atividades feitas por ele.

## 7.3 Restrições de metodologia(Processos e ferramentas).
A metologia deve seguir restrições: controle de acesso baseado em perfis de usuário, padronização dos processos, garantia de segurança da informação, rastreabilidade das ações realizadas no sistema e conformidade com o regulamento institucional.Além disso, o projeto consiste em uma atualização da plataforma SUAP, desenvolvida em Python com o framework Django, devendo portanto respeitar a arquitetura já existente, seus padrões de desenvolvimento, estrutura de banco de dados e diretrizes tecnológicas previamente estabelecidas pela instituição.
