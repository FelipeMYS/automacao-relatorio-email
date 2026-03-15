# Automação de Relatórios de Vendas - PyAutoGUI, Pandas & Pyperclip

Este projeto automatiza o fluxo completo de geração e envio de relatórios: desde o download de uma base de dados na nuvem, passando pelo processamento dos indicadores de vendas, até o envio automático de um e-mail com os resultados para a diretoria.

## Estrutura do Projeto

O script foi desenvolvido para realizar uma automação "ponta a ponta" (End-to-End):

### 1. Automação de Navegação e Download
* **Ferramenta**: `PyAutoGUI`.
* **Ação**: O script abre o navegador, acessa o Google Drive, navega pelas pastas coordenadas por cliques e teclas de atalho e realiza o download da base de dados atualizada.

### 2. Processamento de Dados com Pandas
* **Ferramenta**: `Pandas`.
* **Ação**: Assim que o download é concluído, o Python lê o arquivo de vendas e calcula automaticamente:
    * **Faturamento Total**: Soma de todos os valores vendidos.
    * **Quantidade de Produtos**: Volume total de itens comercializados.
* **Eficiência**: O cálculo é instantâneo, independentemente do tamanho da base de dados.

### 3. Comunicação Automática (E-mail)
* **Ferramenta**: `Pyperclip` e `PyAutoGUI`.
* **Ação**: O script abre o Gmail, redige uma nova mensagem e utiliza f-strings para preencher o corpo do e-mail com os indicadores calculados em tempo real, garantindo que os dados estejam sempre atualizados.

## Lógica de Implementação

* **Sincronização**: O uso da biblioteca `time` e `pyautogui.PAUSE` garante que o código espere o tempo de carregamento das páginas web, evitando erros de execução.
* **Tratamento de Strings**: Utilização do `Pyperclip` para lidar com caracteres especiais e acentuação ao colar textos no navegador, superando limitações padrão de teclado.
* **Dinamicidade**: O relatório final é gerado dinamicamente. Se a base de dados mudar, o corpo do e-mail é atualizado automaticamente sem necessidade de alterar o código.

## Tecnologias Utilizadas

* **Python 3.x**
* **PyAutoGUI**: Automação de interface gráfica (mouse e teclado).
* **Pandas**: Manipulação e análise de dados.
* **Pyperclip**: Gerenciamento de área de transferência para colagem de textos.
* **Time**: Controle de intervalos e sincronia.

## Como Utilizar

1. **Instale as dependências**:
   ```bash
   pip install pyautogui pandas pyperclip
2. **Configuração de Tela**: Certifique-se de que a resolução da sua tela e a posição dos ícones no navegador correspondam às coordenadas `(x, y)` definidas nos comandos `pyautogui.click()`.

3. **Execução**: Abra e execute o arquivo `main.ipynb` em seu ambiente Jupyter ou VS Code.

4. **Importante**: Mantenha as mãos longe do mouse e teclado enquanto o script estiver rodando para não interromper o fluxo da automação ou causar cliques em locais indesejados.