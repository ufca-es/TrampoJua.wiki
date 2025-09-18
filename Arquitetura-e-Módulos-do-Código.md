 - main.py: O arquivo principal. Ele atua como o "orquestrador" do ChatBot, instanciando as classes dos outros módulos e gerenciando o menu de interação.

 - data_manager.py: Módulo genérico para carregar e salvar dados em arquivos JSON, evitando a duplicação de código.

 - vagas_manager.py: Módulo dedicado à lógica de gerenciamento de vagas (cadastro, busca, listagem).

 - conversation_manager.py: Módulo que concentra toda a lógica de conversação, incluindo a base de conhecimento, o aprendizado de novas respostas e a busca por correspondências.

 - history_manager.py: Módulo responsável por carregar, salvar e limpar o histórico das interações do ChatBot.