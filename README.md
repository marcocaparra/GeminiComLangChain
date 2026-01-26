<img width="991" alt="image" src="https://github.com/user-attachments/assets/fb8cfae2-ba6f-4348-987e-04ab46d7bfd0">

![](https://img.shields.io/github/license/alura-cursos/android-com-kotlin-personalizando-ui)

# Python + Gemini: Inteligência Artificial Multimodal com LangChain 🤖🐍

Este repositório contém o projeto prático desenvolvido durante o curso de **Python e Gemini com LangChain** na **Alura**. O foco do projeto é a criação de aplicações inteligentes que utilizam Modelos de Linguagem de Grande Escala (LLMs) para processar textos e analisar imagens.

---

## 🛠️ Tecnologias e Frameworks Principais

* **Python 3.12+**: Linguagem base do projeto.
* **LangChain**: Framework utilizado para orquestrar as chamadas aos modelos, gerenciar prompts e criar correntes (chains) de execução.
* **Google Gemini API (Modelos Flash e Pro)**: Engine de IA Generativa para processamento de texto e visão computacional.
* **Maritalk**: Integração com modelos de linguagem focados em português.

---

## 📂 Estrutura de Arquivos

Com base na arquitetura modular aplicada:

| Arquivo | Descrição |
| :--- | :--- |
| `main.py` | Ponto de entrada da aplicação. |
| `orquestrador.py` | Coordena a execução entre os diferentes módulos e ferramentas. |
| `lang_chain.py` | Define os templates de prompt e a lógica de encadeamento das LLMs. |
| `ferramenta_analisadora_imagem.py` | Módulo especializado em extrair dados e descrever imagens. |
| `my_models.py` | Centraliza as configurações de temperatura e versões dos modelos utilizados. |
| `my_helper.py` | Funções utilitárias (como codificação de imagens em Base64). |
