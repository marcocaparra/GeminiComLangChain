# Gemini e LangChain — Aplicações de IA multimodal com Python

Projeto de estudo de Marco Caparra desenvolvido durante o curso **Python e Gemini com LangChain**, da **Alura**. Os exemplos exploram duas formas de organizar chamadas a modelos de linguagem: uma sequência fixa para analisar gráficos e um agente que escolhe uma ferramenta conforme a pergunta.

<img width="991" alt="Demonstração original do projeto Python e Gemini com LangChain" src="https://github.com/user-attachments/assets/fb8cfae2-ba6f-4348-987e-04ab46d7bfd0">

**Disponibilidade:** o Google [desativou o Gemini 1.5 Flash em 29 de setembro de 2025](https://ai.google.dev/gemini-api/docs/changelog#09-29-2025). Os dois exemplos ainda usam esse modelo em [my_models.py](my_models.py). Para executar consultas reais, é preciso adaptar a configuração a um modelo disponível e verificar a compatibilidade com as dependências do curso.

## Análise de um gráfico

O script [lang_chain.py](lang_chain.py) lê o [gráfico de exemplo](dados/exemplo_grafico.jpg) e usa [my_helper.py](my_helper.py) para codificar a imagem em Base64. O primeiro prompt pede ao Gemini uma descrição da imagem. O segundo transforma essa descrição em um resumo em português.

O `JsonOutputParser` usa o [esquema Pydantic](detalhes_imagem_modelo.py) para orientar a saída: título, descrição e uma lista de rótulos. O prompt pede três rótulos. O script imprime o resultado no terminal.

## Agente e ferramentas

O [main.py](main.py) envia uma pergunta de exemplo sobre desvios condicionais ao [agente ReAct](orquestrador.py). O agente usa o Gemini para escolher entre duas ferramentas e carrega o prompt `hwchase17/react` do LangChain Hub.

| Ferramenta | Entrada e comportamento |
| --- | --- |
| [Análise de imagem](ferramenta_analisadora_imagem.py) | Recebe o nome de um JPEG na pasta `dados/`, solicita a análise ao Gemini e devolve o resultado ao agente. |
| [Explicação de conteúdo](ferramenta_explicadora.py) | Recebe um tema e usa o modelo `sabia-3` da Maritaca AI, via ChatMaritalk, para responder diretamente em português. |

## Preparação do ambiente

Use Git e Python 3.12. Na raiz do projeto, mantenha a pasta `dados/` ao lado dos scripts.

```bash
git clone https://github.com/marcocaparra/GeminiComLangChain.git
cd GeminiComLangChain
python -m venv .venv
```

Ative o ambiente com `.\.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux e macOS. Instale as [dependências](requirements.txt) com `python -m pip install -r requirements.txt`.

O [carregador de configuração](my_keys.py) usa python-dotenv. Crie um arquivo `.env` local, ignorado pelo Git, e preencha apenas no seu computador as variáveis necessárias:

```dotenv
GEMINI_API_KEY=
MARITACA_API_KEY=
```

A análise direta usa a chave do Gemini. Para o agente com a ferramenta de explicação, configure também a chave da Maritaca AI.

## Validação e execução

Para verificar a leitura do JPEG sem enviar dados a serviços externos, execute na raiz:

```bash
python -c "from my_helper import encode_image; print(len(encode_image('dados/exemplo_grafico.jpg')))"
```

O comando deve imprimir um número positivo. Depois de atualizar o modelo e configurar as credenciais, escolha um dos exemplos:

- `python lang_chain.py` executa a análise do gráfico. O caminho atual usa uma barra invertida e pode falhar em sistemas Unix. O script ativa a depuração, que pode imprimir o conteúdo da solicitação.
- `python main.py` executa o agente com a pergunta definida no código e mostra as etapas no terminal.

Use apenas imagens que possam ser enviadas aos provedores e revise os registros antes de compartilhá-los.
