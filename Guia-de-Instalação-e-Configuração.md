Guia de Instalação e Configuração
Esta seção deve ser um manual prático para que qualquer pessoa consiga rodar o chatbot em sua máquina.

- Passo 1: Clonar o Repositório
 - git clone [link-do-seu-repositorio]
 - cd [nome-do-repositorio]

- Passo 2: Instalar Dependências
 - pip install -r requirements.txt (Assumindo que você tenha um arquivo requirements.txt).
 - Se não tiver, liste as bibliotecas necessárias: pip install difflib collections

- Passo 3: Estrutura de Arquivos
 - Confirme que os arquivos de dados (vagas.json, knowledge_base.json, historico.txt, etc.) estão na mesma pasta que o main.py.

- Passo 4: Executar o Chatbot
 - python main.py