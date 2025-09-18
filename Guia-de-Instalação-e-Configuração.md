Guia de Instalação e Configuração

- Passo 1: Clonar o Repositório
 - git clone https://github.com/ufca-es/TrampoJua.git
 - cd TrampoJua

- Passo 2: Instalar Dependências
Guia de Instalação: Gradio
Para instalar a biblioteca Gradio, que será usada para criar a interface do chatbot, siga os passos abaixo.

Pré-requisitos: Certifique-se de que a versão do Python instalada em sua máquina seja a 3.8 ou superior.

Abra o terminal: Navegue até a pasta raiz do projeto usando o terminal ou prompt de comando.

Execute o Comando de Instalação:

Use o gerenciador de pacotes pip para instalar a biblioteca Gradio e suas dependências automaticamente:
pip install gradio

Verificação:

Para confirmar que a instalação foi bem-sucedida, você pode executar um pequeno script de teste.
- Passo 3: Estrutura de Arquivos
 - Confirme que os arquivos de dados (vagas.json, knowledge_base.json, historico.txt, etc.) estão na mesma pasta que o main.py.

- Passo 4: Executar o Chatbot
 - python main.py