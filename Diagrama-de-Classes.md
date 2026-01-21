# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

[Diagrama Classes NOVO.drawio (1).pdf](https://github.com/user-attachments/files/24769425/Diagrama.Classes.NOVO.drawio.1.pdf)

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuário|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome,senha,cpf, telefone,email|
|Aluno|Subclasse de Usuário. Representa o estudante que cometeu a infração.|matricula, turma,idade|
|Responsável| Subclasse de Usuário. Representa o responsável pelo aluno.|
|Servidor|Subclasse de usuário. Representa os professores, coodenadores e demais gestores da escola.|Siape, cargo.|
|Curso|Classe  que tem ligação com Aluno e Servidor.|Nome,codigo,coordenador, carga horaria.
|Cargo|Classe que tem ligação com o servidor. |cargo ,id_cargo.
|Infração|Classe que tem ligação com servidor.| Guarda o registro de infração cometido pelo o aluno|Tipo-penalidade,nome_aluno,id_do_registrador,duração.
|Tipo_penalidade|Classe que tem relação com infração,e guarda o tipo de penalidade que sera aplicada.|Nome, descrição, duração_padrão.
|Notificação|Classe que tem ligação com infração.|Guarda informações sobre o registro de infrações. | data_criacao,data_envio,_destinatario,nome_registrador,mensagem.
|Ata de relatorio|Guarda informações sobre o relato das partes envolvidas em uma reunião.|data,hora, descricao.

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Usuário|nome|String(100)|Nome completo da pessoa.|Obrigatório|
| |senha|string(50)| para entrar no aplicativo|Obrigatoria, unica.
| |cpf|string(14)|Identificador único|Obrigatório ,único.
| |telefone|string(11)|para notificações e mensagens|Obrigatorio.
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||turma|string(10)|identificador do aluno|Obrigatória.
||idade| int||Obrigatória.
|Servidor|siape|string(7)|identificador do servidor.|Obrigatório.
||cargo|string(30)||Obrigatorio.
|Cargo| nome do cargo|string(30)||Obrigatório.
||id_cargo|string(10)|codigo do cargo|Obrigatório.
|Curso|nome|string(20)||Obrigatorio.
||codigo|string(10)|identificador do curso|Obrigatório.
||coordenador|string(100)|nome do coordenador do curso|Obrigatório.
||carga_horária|string(4)||Obrigatoria.
|Notificação|data_criacao|string(10)|data em que a notificação foi gerada.|Obrigatoria.
||data_envio|string(10)|data em que a notificação foi enviada|Obrigatoria.
||destinatario|string(30)|para quem a notificação foi enviada.|Obrigatorio.
||nome_registrador|string(100)|nome de quem fez o registro da infração.
||mensagem|string(100)|mensagem de descrição na notificação|Obrigatória.
|Ata de relatorio|data|string(10)|data do registro da ata.| Obrigatorio.
||hora|string(5)|hora em que o registro da ata foi feito.|Obrigatorio.
||descrição|string (1000)|relata e descreve tudo que aconteceu na reunião|Obrigatório.

