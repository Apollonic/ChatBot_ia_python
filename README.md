# BombIA — Chatbot com Python, Streamlit e Groq

Aplicação web de chat com inteligência artificial desenvolvida em **Python** e **Streamlit**, consumindo o modelo **Llama 3.3 70B (`llama-3.3-70b-versatile`)** através da API compatível com OpenAI da **Groq**.

🔗 **Aplicação online:** [Acessar no Streamlit](https://chatbotiapython-9curfhtz5orfl9xscnvat8.streamlit.app)

---

## 🚀 Tecnologias

- **Python 3**
- **Streamlit** (interface web e gerenciamento de estado da conversa via `st.session_state`)
- **OpenAI Python SDK** (configurado com `base_url` da Groq)
- **python-dotenv** (gerenciamento de variáveis de ambiente locais)

---

## ✨ Funcionalidades

- Histórico de mensagens mantido durante a sessão do usuário.
- Prompt de sistema configurado para respostas em português do Brasil.
- Chave de API isolada em variável de ambiente (`GROQ_API_KEY`), sem credenciais no código-fonte.

---

## ▶️ Como executar localmente

1. Clone o repositório e entre na pasta:
   ```bash
   git clone https://github.com/Apollonic/ChatBot_ia_python.git
   cd ChatBot_ia_python
   ```

2. Crie e ative um ambiente virtual:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure a variável de ambiente `GROQ_API_KEY` (usando um arquivo `.env` baseado no `.env.example` ou exportando no terminal):
   ```env
   GROQ_API_KEY=sua_chave_groq_aqui
   ```

5. Execute a aplicação:
   ```bash
   streamlit run main.py
   ```

---

## 📄 Licença

Este projeto está sob a licença MIT.
