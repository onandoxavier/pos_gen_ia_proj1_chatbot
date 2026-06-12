# 🤖 Chatbot de Engenharia de Prompt com Llama na Oracle Cloud

> Artigo técnico — Disciplina de Produtos de GenAI · UFPR

---

## Introdução

### Objetivo da Atividade

Esta atividade teve como objetivo desenvolver e implantar um chatbot baseado em Inteligência Artificial Generativa utilizando um modelo open source disponibilizado pela NVIDIA. A aplicação foi construída em Python com Streamlit e publicada em uma máquina virtual na Oracle Cloud, tornando-se acessível publicamente por meio de um endereço IP.

### Visão Geral da Solução

O resultado é um assistente especializado em **Engenharia de Prompt**: um chatbot interativo que responde dúvidas sobre técnicas de prompting, modelos de linguagem (LLMs), agentes, RAG e avaliação de prompts. O usuário acessa a aplicação pelo navegador, digita perguntas em linguagem natural e recebe respostas geradas em tempo real pelo modelo Llama 3.3 70B da Meta, acessado via API da NVIDIA.

---

## Infraestrutura

### Configuração da Máquina Virtual

A aplicação foi hospedada em uma instância da **Oracle Cloud Infrastructure (OCI)**, utilizando o nível gratuito (Always Free). A VM foi configurada com uma regra de ingress na VCN para liberar a porta `8501` (padrão do Streamlit) ao tráfego externo.

| Item | Detalhe |
|---|---|
| Provedor | Oracle Cloud Infrastructure (OCI) |
| Tipo de instância | VM.Standard.E2.1.Micro — Always Free |
| vCPUs | 1 |
| Memória RAM | 1 GB |
| Armazenamento | 47 GB (boot volume) |
| Sistema Operacional | Canonical Ubuntu 24.04 LTS |
| Porta exposta | 8501 (TCP) |

> **Nota:** Para reproduzir o ambiente, é necessário criar uma conta na OCI e provisionar uma instância com as configurações acima. A regra de firewall na VCN e no firewall do SO (`ufw allow 8501`) são obrigatórias para o acesso externo.

---

## Modelo Escolhido

### Nome do Modelo

**Meta Llama 3.3 70B Instruct** — acessado via [NVIDIA NIM API](https://build.nvidia.com/meta/llama-3_3-70b-instruct).

### Justificativa da Escolha

1. **Open source** — permite uso sem restrições de licença para fins acadêmicos.
2. **Alta capacidade de instrução** — a variante se mostrou consistente para seguir system prompts detalhados, o que é essencial para especializar o assistente em Engenharia de Prompt.
3. **Disponibilidade via NVIDIA NIM** — elimina a necessidade de infraestrutura local para rodar um modelo de 70 bilhões de parâmetros, tornando o acesso acessível por API REST sem custos para o projeto.

### Principais Características

- 70 bilhões de parâmetros
- Contexto de até 128 mil tokens
- Treinado para seguir instruções (RLHF)
- Multilíngue, com forte desempenho em português
- Endpoint compatível com a especificação OpenAI (`/v1/chat/completions`)

---

## Desenvolvimento

### Arquitetura da Aplicação

```
┌─────────────────────────────────┐
│        Navegador do usuário     │
└────────────────┬────────────────┘
                 │ HTTP :8501
┌────────────────▼────────────────┐
│     Streamlit (app.py)          │
│  - Gerencia histórico de chat   │
│  - Renderiza interface          │
│  - Monta contexto da conversa   │
└────────────────┬────────────────┘
                 │ HTTPS (API REST)
┌────────────────▼────────────────┐
│  NVIDIA NIM — Llama 3.3 70B     │
│  integrate.api.nvidia.com/v1    │
└─────────────────────────────────┘
```

O fluxo é simples: o Streamlit mantém o histórico da conversa em `st.session_state`, monta um único prompt contendo o system prompt e todo o histórico, envia à API da NVIDIA e exibe a resposta ao usuário.

### Bibliotecas Utilizadas

| Biblioteca | Versão mínima | Função |
|---|---|---|
| `streamlit` | 1.45.0 | Interface web interativa |
| `chatlas` | 0.11.0 | Abstração para chamadas a LLMs |
| `openai` | 1.99.0 | Cliente HTTP (dependência do chatlas) |
| `python-dotenv` | 1.1.0 | Carregamento de variáveis de ambiente |

### Estratégia de Gerenciamento de Credenciais

A chave de API da NVIDIA (`NVIDIA_API_KEY`) é armazenada em um arquivo `.env` na raiz do projeto, **nunca versionado** (incluído no `.gitignore`). Em produção, na VM da OCI, o arquivo `.env` é criado manualmente via SSH antes de iniciar a aplicação. O `python-dotenv` carrega a variável em tempo de execução sem expô-la no código-fonte.

---

## Implantação

### Processo de Publicação na Oracle Cloud

**1. Copiar o projeto para a VM via SCP (Windows)**

O projeto foi transferido diretamente da máquina local para a VM usando `scp`, sem passar por repositório Git intermediário.

```powershell
scp -i "C:\Users\fernando\keys\ssh-key-2026-05-31.key" `
    -r "C:\Users\fernando\UFPR\chatbot_curso" `
    ubuntu@204.216.184.5:/home/ubuntu/
```

> `-i` indica a chave SSH privada; `-r` copia o diretório recursivamente.

**2. Conectar na VM via SSH**

```powershell
ssh -i "C:\Users\fernando\keys\ssh-key-2026-05-31.key" ubuntu@204.216.184.5
```

**3. Ajustar permissões da pasta**

A pasta chegou sem permissão de escrita; o comando abaixo corrigiu isso:

```bash
chmod 700 /home/ubuntu/chatbot_curso
```

**4. Entrar na pasta do projeto**

```bash
cd /home/ubuntu/chatbot_curso
```

**5. Instalar suporte a ambientes virtuais**

```bash
sudo apt update
sudo apt install python3-venv -y
```

**6. Criar e ativar o ambiente virtual**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

O prompt passa a exibir `(.venv)` confirmando a ativação.

**7. Instalar as dependências**

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**8. Liberar a porta 8501 — Security List da OCI**

Na console da OCI, foi adicionada uma **Ingress Rule** na Security List da subnet da VM:

| Campo | Valor |
|---|---|
| Stateless | No |
| Source CIDR | `0.0.0.0/0` |
| Protocol | TCP |
| Destination Port | `8501` |

Sem essa regra, a conexão é bloqueada antes de chegar à VM.

**9. Liberar a porta 8501 — firewall do SO**

Além da Security List, o próprio Linux bloqueia a porta por padrão. O comando abaixo insere a regra no `iptables`:

```bash
sudo iptables -I INPUT 4 -p tcp --dport 8501 -j ACCEPT
```

**10. Executar a aplicação em background**

```bash
nohup ./.venv/bin/streamlit run app.py \
  --server.address 0.0.0.0 \
  --server.port 8501 \
  > streamlit.log 2>&1 &
```

Mantém a aplicação rodando após fechar a sessão SSH. Os logs ficam em `streamlit.log`.

**11. Acessar a aplicação**

```
http://204.216.184.5:8501
```

### Principais Desafios Encontrados

- **Perder a primeira chave ssh criada** - Tive que criar outra VM para conseguir ter uma maquina que eu tivesse a chave ssh.
- **Firewall em duas camadas** — a OCI bloqueia o tráfego na Security List da subnet *e* o Linux bloqueia via `iptables`; liberar apenas um dos dois impede o acesso. Ambos precisaram ser configurados.
- **Permissão de escrita na pasta** — a transferência via `scp` preservou as permissões originais do Windows, que impediram a criação de arquivos na VM. O `chmod 700` resolveu.
- **Persistência do processo** — o Streamlit encerra quando a sessão SSH é fechada; o `nohup` mantém a aplicação ativa em background.

---

## Instalação e Execução Local

### Pré-requisitos

- Python 3.10+
- Chave de API NVIDIA NIM ([obtenha aqui](https://build.nvidia.com))

### Passo a Passo

```bash
# 1. Baixo o projeto do moodle

# 2. Crie e ative o ambiente virtual
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Execute a aplicação
streamlit run app.py
```

A aplicação estará disponível em `http://localhost:8501`.

---

## Discussão

### Lições Aprendidas

**A camada de abstração.** Utilizar o `chatlas` com o endpoint compatível com OpenAI da NVIDIA permite trocar de modelo sem alterar uma linha de código da aplicação — basta mudar a string do model ID. Essa portabilidade é importante para evitar ficar preso a uma unica ferramenta ou arquitetura.

**Infraestrutura como serviço reduz a barreira de entrada.** Hospedar um modelo de 70B localmente seria inviável na máquina gratuita da OCI. O acesso via API da NVIDIA torna viavel um projeto mesmo com uma hospedagem mais simples.

**System prompt é essencial.** A especialização do assistente em Engenharia de Prompt foi inteiramente definida pelo system prompt, sem nenhum fine-tuning. Isso mostra o valor central da disciplina: a importancia da qualidade do prompt para garantir uma entrega consistente.

### Possíveis Melhorias Futuras

- **Memória persistente** — salvar o histórico de conversas em banco de dados (ex.: SQLite) para que o usuário retome sessões anteriores.
- **Autenticação** - inserir um sistema de autenticação para multiplos usuarios ou apenas garantir a privacidade de quem usa o serviço.
- **Seleção de modelos** — adicionar um seletor na sidebar para escolher entre diferentes modelos disponíveis na NVIDIA NIM.
- **Deploy com processo gerenciado** — substituir `nohup` por `systemd` para reinício automático em caso de falha ou reboot da VM.
- **HTTPS** — configurar um domínio com certificado TLS via Nginx + Let's Encrypt para trafegar dados criptografados.

---

*Desenvolvido como atividade prática da disciplina de Produtos de GenAI — UFPR, 2026.*
